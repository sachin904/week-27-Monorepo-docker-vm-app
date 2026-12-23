# Monorepo deploy to a VM with Docker and GitHub Actions

A Bun + Turborepo monorepo with three apps that share one Prisma/PostgreSQL database. Every push to `main` builds a Docker image for each app, pushes it to Docker Hub, and redeploys it on an AWS EC2 VM over SSH.

```
git push ──▶ GitHub Actions ──▶ docker build ──▶ Docker Hub ──▶ SSH to EC2 ──▶ docker run
```

## Apps and packages

| Path | What it is | Port |
|---|---|---|
| `apps/backend` | Express HTTP API (`GET /users`, `POST /user`) | 8080 |
| `apps/ws` | Bun WebSocket server. Echoes each message and creates a random user | 8081 |
| `apps/web` | Next.js frontend that lists all users | 3000 |
| `packages/db` | Prisma schema, migrations and the shared `prismaClient` | – |
| `packages/ui`, `packages/eslint-config`, `packages/typescript-config` | Shared UI and config | – |

Database models (`packages/db/prisma/schema.prisma`): `User` and `Todo`.

## Project structure

```
.
├── apps/
│   ├── backend/          # Express API
│   ├── web/              # Next.js frontend
│   └── ws/               # WebSocket server
├── packages/
│   └── db/               # Prisma schema + client
├── docker/
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── Dockerfile.ws
├── .github/workflows/
│   ├── cd_backend.yml
│   ├── cd_frontend.yml
│   └── cd_ws.yml
├── docker-compose.yml    # local: build and run everything
└── .dockerignore
```

## Run locally without Docker

You need [Bun](https://bun.sh) and a running PostgreSQL.

1. Start Postgres in Docker:
   ```sh
   docker run -d --name postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 postgres:17
   ```
2. Create `packages/db/.env`:
   ```
   DATABASE_URL="postgresql://postgres:mysecretpassword@localhost:5432/postgres"
   ```
   Add the same `.env` to `apps/backend`, `apps/ws` and `apps/web`.
3. Install, generate the Prisma client and create the tables:
   ```sh
   bun install
   bun run db:generate
   cd packages/db && bunx prisma migrate deploy && cd ../..
   ```
4. Start the apps, each in its own terminal:
   ```sh
   bun run start:backend
   bun run start:websocket
   cd apps/web && bun run build && cd ../.. && bun run start:frontend
   ```

## Build and run with Docker

Run all commands from the repository root. The Dockerfiles copy from `./packages` and `./apps`.

### Build the images

`prisma generate` needs `DATABASE_URL` to exist during the build. It never connects, so any well-formed URL works:

```sh
docker build -f docker/Dockerfile.backend  --build-arg DATABASE_URL="postgresql://dummy:dummy@localhost:5432/dummy" -t user-app-backend .
docker build -f docker/Dockerfile.ws       --build-arg DATABASE_URL="postgresql://dummy:dummy@localhost:5432/dummy" -t user-app-ws .
docker build -f docker/Dockerfile.frontend --build-arg DATABASE_URL="postgresql://dummy:dummy@localhost:5432/dummy" -t user-app-frontend .
```

### Run the containers

Put Postgres and the apps on one Docker network so the apps can reach the database by its container name:

```sh
docker network create myapp

docker run -d --name postgres --network myapp --restart unless-stopped \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -v pgdata:/var/lib/postgresql/data postgres:17

# create the tables (once)
docker run --rm --network myapp \
  -e DATABASE_URL="postgresql://postgres:mysecretpassword@postgres:5432/postgres" \
  user-app-backend sh -c "cd packages/db && bunx prisma migrate deploy"

docker run -d --name backend  --network myapp --restart unless-stopped -p 8080:8080 \
  -e DATABASE_URL="postgresql://postgres:mysecretpassword@postgres:5432/postgres" user-app-backend
docker run -d --name ws       --network myapp --restart unless-stopped -p 8081:8081 \
  -e DATABASE_URL="postgresql://postgres:mysecretpassword@postgres:5432/postgres" user-app-ws
docker run -d --name frontend --network myapp --restart unless-stopped -p 3000:3000 \
  -e DATABASE_URL="postgresql://postgres:mysecretpassword@postgres:5432/postgres" user-app-frontend
```

### Or with Docker Compose

```sh
docker compose up -d --build
docker compose exec backend sh -c "cd packages/db && bunx prisma migrate deploy"
```

Each service in `docker-compose.yml` must pass `DATABASE_URL` under `build.args` (for `prisma generate`) and under `environment` (for the running app).

## CI/CD

Each app has its own workflow in `.github/workflows/`. On every push to `main`, each workflow:

1. Checks out the code.
2. Logs in to Docker Hub.
3. Builds the app's image and pushes it as `<DOCKERHUB_USERNAME>/user-app-<app>:<commit-sha>`.
4. SSHes into the VM, pulls the new image, removes the old container and starts the new one on the `myapp` network.

### GitHub secrets

Add these under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub personal access token with Read & Write access |
| `DATABASE_URL` | `postgresql://postgres:<password>@postgres:5432/postgres` (used at build time and passed to the containers) |
| `SSH_PRIVATE_KEY` | The full contents of the VM's `.pem` key, including the `BEGIN`/`END` lines |

The VM address is hardcoded in the deploy step of each workflow. If the instance gets a new public IP, update it in all three files, or attach an Elastic IP so it never changes.

## One-time VM setup (Ubuntu on AWS EC2)

1. Install Docker Engine and the Compose plugin ([docs](https://docs.docker.com/engine/install/ubuntu/)).
2. Let the `ubuntu` user run Docker without `sudo`, then log out and back in:
   ```sh
   sudo usermod -aG docker ubuntu
   ```
3. Create the network and start Postgres:
   ```sh
   docker network create myapp
   docker run -d --name postgres --network myapp --restart unless-stopped \
     -e POSTGRES_PASSWORD=<password> -v pgdata:/var/lib/postgresql/data postgres:17
   ```
4. In the instance's **Security group**, allow inbound TCP on 22 (SSH from GitHub Actions), 3000, 8080 and 8081. Do not open 5432.
5. Give the instance at least 20 GB of disk. Each deploy pulls about 3 GB of new images.
6. After the first deploy, create the tables:
   ```sh
   docker exec backend sh -c "cd packages/db && bunx prisma migrate deploy"
   ```

## Testing

Replace `<host>` with `localhost` or the VM's public IP.

**Backend**
```sh
curl http://<host>:8080/users
curl -X POST http://<host>:8080/user -H "Content-Type: application/json" -d '{"username":"alice","password":"secret"}'
```

**Frontend:** open `http://<host>:3000`. It lists all users.

**WebSocket:** in the browser console on the frontend page:
```js
const ws = new WebSocket("ws://<host>:8081");
ws.onopen = () => ws.send("hello");
ws.onmessage = (e) => console.log("got back:", e.data);
```
Each message is echoed back and creates a user with a random name.

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `PrismaConfigEnvError: Cannot resolve environment variable: DATABASE_URL` during build | `DATABASE_URL` not passed to the build | Pass `--build-arg DATABASE_URL=...`, or check the GitHub secret exists |
| `relation "User" does not exist` | Tables not created | Run `prisma migrate deploy` (see above) |
| `The container name "/backend" is already in use` | Old container still exists | `docker rm -f backend` |
| `permission denied ... docker.sock` | User not in the `docker` group | `sudo usermod -aG docker ubuntu`, then log in again |
| `no space left on device` | Old images filled the disk | `docker image prune -a -f`, or grow the EBS volume |
| Works on the VM with `curl localhost`, times out from outside | Port closed in the security group | Add an inbound rule for the port |

## Notes

- Passwords are stored in plain text and the API has no authentication. This project is for learning Docker and CI/CD, not for production use.
- Build args are saved in the image history, so never put a real production password in `DATABASE_URL` at build time.
