# 02 - Docker Labs and Practice

These labs work with Docker Desktop (Windows, macOS, Linux) or Docker Engine on Linux.

**Before you start:**

- Commands are written for a **bash** shell. On Windows, use WSL2 (recommended) or Git Bash. Most commands also work in PowerShell, but file creation with `cat <<'EOF'` needs bash.
- Create a practice folder and work inside it:

```bash
mkdir -p ~/docker-labs && cd ~/docker-labs
docker version
docker compose version
```

- Clean up after each lab with the commands in its "Clean up" line, so labs do not conflict on ports or names.

| Lab | Topic |
|-----|-------|
| 1 | Run nginx and learn the container lifecycle |
| 2 | Look inside: processes, layers, and the writable layer |
| 3 | Build an image for a small Python app and use the build cache |
| 4 | Multi-stage build and compare image sizes |
| 5 | Non-root user, ENTRYPOINT vs CMD, PID 1 and signals |
| 6 | Volumes, bind mounts, and tmpfs |
| 7 | User-defined network between an app and a database |
| 8 | Docker Compose: app + database + cache |
| 9 | Scan images with Trivy and create an SBOM |
| 10 | Debug crashing and unreachable containers |
| 11 | Limit memory and CPU, see an OOM kill, use restart policies |
| 12 | Local registry, tags vs digests, BuildKit cache and secrets |

---

## Lab 1: Run nginx and learn the container lifecycle

**Goal:** Run a web server in a container, publish a port, and practice start, stop, logs, and remove.

**Steps:**

```bash
# 1. Run nginx in the background and publish host port 8080 to container port 80
docker run -d --name web -p 8080:80 nginx:1.27-alpine

# 2. Check it is running
docker ps

# 3. Call it
curl -I http://localhost:8080

# 4. Read the logs (you will see your curl request)
docker logs web

# 5. Stop, list all containers, and start again
docker stop web
docker ps -a
docker start web

# 6. Open a shell inside and change the home page
docker exec -it web sh
#   inside the container:
echo "<h1>Hello from my container</h1>" > /usr/share/nginx/html/index.html
exit

curl http://localhost:8080

# 7. Remove the container and start a new one from the same image
docker rm -f web
docker run -d --name web -p 8080:80 nginx:1.27-alpine
curl http://localhost:8080
```

**Expected result:**
- `curl -I` returns `HTTP/1.1 200 OK` and `Server: nginx`.
- After step 6, you see your custom heading.
- After step 7, the default "Welcome to nginx!" page is back. Changes in the writable layer were lost when the container was removed.

**Break it & fix it:**
- Run a second container on the same host port: `docker run -d --name web2 -p 8080:80 nginx:1.27-alpine`. You get "port is already allocated". Fix: use a different host port, `-p 8081:80`.
- Run `docker run -d --name web nginx:1.27-alpine` again. You get "name already in use". Fix: `docker rm -f web` or choose another name.

**Clean up:** `docker rm -f web web2 2>/dev/null`

---

## Lab 2: Look inside - processes, layers, and the writable layer

**Goal:** See that a container is an isolated process, and see image layers and the copy-on-write layer.

**Steps:**

```bash
# 1. Start a container
docker run -d --name inspectme nginx:1.27-alpine

# 2. Processes seen from Docker and from inside the container
docker top inspectme
docker exec inspectme ps
#   inside, nginx master is PID 1

# 3. Hostname and network are isolated
docker exec inspectme hostname
docker exec inspectme ip addr

# 4. Image layers
docker history nginx:1.27-alpine
docker image inspect -f '{{json .RootFS.Layers}}' nginx:1.27-alpine

# 5. Writable layer: change files and see the diff
docker exec inspectme sh -c 'echo test > /tmp/new.txt && rm /etc/nginx/conf.d/default.conf'
docker diff inspectme

# 6. Storage driver and layer directories
docker info --format '{{.Driver}}'
docker inspect -f '{{json .GraphDriver.Data}}' inspectme

# 7. (Linux host only) The same process is visible from the host
ps -ef | grep "nginx: master" | grep -v grep
```

**Expected result:**
- Inside the container, `ps` shows only a few nginx processes, with the master as PID 1.
- `docker diff` shows lines like `A /tmp/new.txt` (added), `C /tmp` (changed), and `D /etc/nginx/conf.d/default.conf` (deleted).
- The storage driver is usually `overlay2` (or `overlayfs` if the containerd image store is enabled), and `GraphDriver.Data` shows `LowerDir`, `UpperDir`, and `MergedDir` for overlay2.

**Break it & fix it:**
- Restart the container: `docker restart inspectme`. It fails to serve on port 80 because you deleted `default.conf`. Check with `docker exec inspectme wget -qO- localhost` (connection refused). Fix: the original file is still in the image's lower layer, so simply recreate the container: `docker rm -f inspectme && docker run -d --name inspectme nginx:1.27-alpine`. Lesson: never "fix" containers by hand; rebuild or recreate them.

**Clean up:** `docker rm -f inspectme`

---

## Lab 3: Build an image for a small Python app and use the build cache

**Goal:** Write a Dockerfile, build an image, and see how layer order affects the build cache.

**Steps:**

```bash
mkdir -p ~/docker-labs/pyapp && cd ~/docker-labs/pyapp

cat > app.py <<'EOF'
import os
import socket
from flask import Flask

app = Flask(__name__)

@app.get("/")
def index():
    return f"Hello from {socket.gethostname()} (APP_ENV={os.getenv('APP_ENV', 'dev')})\n"

@app.get("/health")
def health():
    return "ok\n"
EOF

cat > requirements.txt <<'EOF'
flask==3.0.3
gunicorn==23.0.0
EOF

cat > .dockerignore <<'EOF'
.git
__pycache__/
*.pyc
.env
*.log
EOF

cat > Dockerfile <<'EOF'
# syntax=docker/dockerfile:1
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
EOF

# Build and run
docker build -t pyapp:1.0 .
docker run -d --name pyapp -p 8000:8000 -e APP_ENV=lab pyapp:1.0
curl http://localhost:8000/
curl http://localhost:8000/health

# Change only the code and rebuild - watch the cache
sed -i.bak 's/Hello from/Hi from/' app.py && rm -f app.py.bak
docker build -t pyapp:1.1 .
```

**Expected result:**
- `curl` prints `Hello from <container-id> (APP_ENV=lab)`.
- In the second build, the `pip install` step shows `CACHED`. Only `COPY . .` and later steps run again, so the build takes seconds.

**Break it & fix it:**
- Move `COPY . .` above `RUN pip install` and remove `COPY requirements.txt .`. Change `app.py` and rebuild twice. Now `pip install` runs every time because the code layer changed before it. Fix: restore the original order (dependencies first, code last).
- Remove `.dockerignore` and create a `secret.env` file with `PASSWORD=123`. Rebuild and run `docker run --rm pyapp:1.1 ls -a /app`. The secret is inside the image. Fix: add `*.env` to `.dockerignore`, rebuild, delete the bad image.

**Clean up:** `docker rm -f pyapp`

---

## Lab 4: Multi-stage build and compare image sizes

**Goal:** Build the same Go program with a single-stage and a multi-stage Dockerfile and compare sizes.

**Steps:**

```bash
mkdir -p ~/docker-labs/goapp && cd ~/docker-labs/goapp

cat > main.go <<'EOF'
package main

import (
	"fmt"
	"net/http"
	"os"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		host, _ := os.Hostname()
		fmt.Fprintf(w, "Hello from Go in %s\n", host)
	})
	fmt.Println("listening on :8080")
	http.ListenAndServe(":8080", nil)
}
EOF

cat > go.mod <<'EOF'
module example.com/goapp

go 1.23
EOF

# Single-stage: compiler and source stay in the final image
cat > Dockerfile.single <<'EOF'
FROM golang:1.23
WORKDIR /src
COPY . .
RUN go build -o /app .
EXPOSE 8080
CMD ["/app"]
EOF

# Multi-stage: only the static binary goes into a distroless image
cat > Dockerfile <<'EOF'
# syntax=docker/dockerfile:1
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /out/app .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["/app"]
EOF

docker build -f Dockerfile.single -t goapp:single .
docker build -t goapp:multi .
docker image ls goapp

docker run -d --name goapp -p 8080:8080 goapp:multi
curl http://localhost:8080/
docker exec goapp sh            # this fails - there is no shell
```

**Expected result:**
- `goapp:single` is around 800 MB to 1 GB. `goapp:multi` is only a few MB (roughly 5 to 10 MB).
- `curl` prints `Hello from Go in <id>`.
- `docker exec goapp sh` fails with an error like "executable file not found". Distroless images have no shell, which reduces the attack surface.

**Break it & fix it:**
- Remove `CGO_ENABLED=0` and use `FROM scratch` as the final stage. The container may fail with `exec /app: no such file or directory`, because the binary is dynamically linked and the C library is missing. Fix: build a static binary (`CGO_ENABLED=0`) or use a base image that contains libc (for example `distroless/base-debian12`).
- To debug a distroless container without a shell, share its namespaces with a tools container: `docker run -it --rm --network container:goapp --pid container:goapp busybox sh`, then run `ps` and `wget -qO- localhost:8080`.

**Clean up:** `docker rm -f goapp`

---

## Lab 5: Non-root user, ENTRYPOINT vs CMD, PID 1 and signals

**Goal:** Run as a non-root user, see how ENTRYPOINT and CMD combine, and see why PID 1 signal handling matters.

**Steps - Part A: non-root user:**

```bash
cd ~/docker-labs/pyapp

cat > Dockerfile.nonroot <<'EOF'
# syntax=docker/dockerfile:1
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=app:app . .
USER 10001
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
EOF

docker build -f Dockerfile.nonroot -t pyapp:nonroot .
docker run --rm pyapp:1.0 id
docker run --rm pyapp:nonroot id
```

**Steps - Part B: ENTRYPOINT vs CMD:**

```bash
mkdir -p ~/docker-labs/entry && cd ~/docker-labs/entry
cat > Dockerfile <<'EOF'
FROM alpine:3.20
ENTRYPOINT ["echo", "Hello"]
CMD ["world"]
EOF
docker build -t greet .
docker run --rm greet                  # Hello world
docker run --rm greet DevOps learner   # Hello DevOps learner
docker run --rm --entrypoint date greet
```

**Steps - Part C: PID 1 and signals:**

```bash
# sleep as PID 1 has no SIGTERM handler, and PID 1 ignores signals without a handler
docker run -d --name nosig alpine:3.20 sleep 300
time docker stop nosig        # about 10 seconds: Docker had to send SIGKILL

# --init adds a tiny init (tini) as PID 1 that forwards signals
docker run -d --name withinit --init alpine:3.20 sleep 300
docker exec withinit ps       # PID 1 is the init process, sleep is a child
time docker stop withinit     # under 1 second

# Shell as PID 1 (two commands, so the shell cannot just exec the last one)
docker run -d --name shellpid1 alpine:3.20 sh -c "sleep 300; echo done"
docker exec shellpid1 ps      # PID 1 is sh, not sleep
time docker stop shellpid1    # about 10 seconds
docker inspect -f '{{.State.ExitCode}}' shellpid1   # 137 = killed by SIGKILL
```

**Expected result:**
- `pyapp:1.0` runs as `uid=0(root)`. `pyapp:nonroot` runs as `uid=10001(app)`.
- `greet` prints `Hello world`, then `Hello DevOps learner`, then the date.
- `nosig` and `shellpid1` take about 10 seconds to stop and exit with 137. `withinit` stops almost immediately.

**Break it & fix it:**
- Run the non-root image and try to install a package: `docker run --rm pyapp:nonroot apt-get update`. It fails with `Permission denied`, because only root can write to the package folders. Fix: install OS packages in a `RUN` step **before** the `USER` line. For a one-time debug session on a running container, you can use `docker exec -u 0 -it <name> sh`.
- Write an entrypoint script without `exec`:
  ```bash
  printf '#!/bin/sh\necho starting\nsleep 300\n' > entry.sh
  ```
  The shell stays PID 1 and stop takes 10 seconds. Fix: use `exec sleep 300` (or `exec "$@"` in a generic script).

**Clean up:** `docker rm -f nosig withinit shellpid1`

---

## Lab 6: Volumes, bind mounts, and tmpfs

**Goal:** Prove that data in the writable layer is lost, data in a volume survives, and learn when to use bind mounts and tmpfs.

**Steps:**

```bash
cd ~/docker-labs

# 1. Writable layer: data is lost when the container is removed
docker run --name temp alpine:3.20 sh -c 'echo "lost soon" > /data.txt'
docker rm temp
docker run --rm alpine:3.20 cat /data.txt     # No such file

# 2. Named volume: data survives
docker volume create notes
docker run --rm -v notes:/data alpine:3.20 sh -c 'echo "note 1" >> /data/notes.txt'
docker run --rm -v notes:/data alpine:3.20 sh -c 'echo "note 2" >> /data/notes.txt'
docker run --rm -v notes:/data alpine:3.20 cat /data/notes.txt
docker volume inspect notes

# 3. A database with a volume
docker run -d --name pg -e POSTGRES_PASSWORD=example -v pgdata:/var/lib/postgresql/data postgres:16-alpine
sleep 5
docker exec pg psql -U postgres -c "CREATE TABLE t(x int); INSERT INTO t VALUES (42);"
docker rm -f pg
docker run -d --name pg -e POSTGRES_PASSWORD=example -v pgdata:/var/lib/postgresql/data postgres:16-alpine
sleep 5
docker exec pg psql -U postgres -c "SELECT * FROM t;"

# 4. Bind mount: live edit of a website from your host folder
mkdir -p site && echo "<h1>Version 1</h1>" > site/index.html
docker run -d --name site -p 8080:80 -v "$(pwd)/site":/usr/share/nginx/html:ro nginx:1.27-alpine
curl http://localhost:8080
echo "<h1>Version 2</h1>" > site/index.html
curl http://localhost:8080

# 5. tmpfs with a read-only root filesystem
docker run --rm --read-only alpine:3.20 sh -c 'echo x > /tmp/x'                  # fails
docker run --rm --read-only --tmpfs /tmp alpine:3.20 sh -c 'echo x > /tmp/x && cat /tmp/x && mount | grep /tmp'
```

**Expected result:**
- Step 1 prints `No such file or directory`.
- Step 2 prints both notes. Step 3 prints `42` after the container was deleted and recreated.
- Step 4 shows `Version 1` and then `Version 2` without restarting the container.
- Step 5: the first command fails with `Read-only file system`; the second prints `x` and shows a `tmpfs` mount.

**Break it & fix it:**
- Run `docker volume rm pgdata` while `pg` is running. Docker refuses: "volume is in use". Fix: remove the container first. Lesson: volumes are protected while in use.
- Run `docker compose down -v` or `docker volume prune -a` on a real project and the database is gone. Fix: back up first, for example:
  `docker run --rm -v pgdata:/data -v "$(pwd)":/backup alpine:3.20 tar czf /backup/pgdata.tgz -C /data .`
- Bind mount a host folder into a non-root container and get "Permission denied". Fix: make the host folder owned by the same UID (`sudo chown -R 10001:10001 folder`) or run with a matching `--user`.

**Clean up:** `docker rm -f pg site; docker volume rm notes pgdata`

---

## Lab 7: User-defined network between an app and a database

**Goal:** Connect containers by name using a user-defined bridge network, and see why the default bridge is not enough.

**Steps:**

```bash
# 1. On the default bridge, names do not resolve
docker run -d --name db1 -e POSTGRES_PASSWORD=example postgres:16-alpine
docker run --rm alpine:3.20 ping -c 1 db1          # bad address 'db1'

# 2. Create a user-defined network
docker network create appnet
docker run -d --name db --network appnet -e POSTGRES_PASSWORD=example postgres:16-alpine
sleep 5

# 3. A client on the same network can use the name "db"
docker run --rm --network appnet alpine:3.20 nslookup db
docker run --rm --network appnet -e PGPASSWORD=example postgres:16-alpine \
  psql -h db -U postgres -c "SELECT 'connected by name' AS result;"

# 4. Look at the embedded DNS server
docker run --rm --network appnet alpine:3.20 cat /etc/resolv.conf   # nameserver 127.0.0.11

# 5. Network aliases: one more name for the same container
docker network disconnect appnet db
docker network connect --alias database appnet db
docker run --rm --network appnet alpine:3.20 nslookup database

# 6. Isolation: a container on another network cannot reach db
docker network create othernet
docker run --rm --network othernet alpine:3.20 ping -c 1 -W 2 db   # fails

# 7. Inspect the network
docker network inspect appnet --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
```

**Expected result:**
- Step 1 fails to resolve `db1`.
- Step 3 returns `connected by name`.
- Step 4 shows `nameserver 127.0.0.11`.
- Step 5 resolves `database` to the db container IP.
- Step 6 fails, because `othernet` is isolated from `appnet`.
- Note: the database port 5432 was never published with `-p`. Containers on the same network can reach each other directly. Only publish ports that must be reached from outside the host.

**Break it & fix it:**
- Run the client with `-h localhost` instead of `-h db`. It fails with "connection refused", because `localhost` inside a container is the container itself. Fix: use the service/container name.
- Start the client without `--network appnet`. Name resolution fails. Fix: attach it to the network, or run `docker network connect appnet <container>` for a running container.

**Clean up:** `docker rm -f db1 db; docker network rm appnet othernet`

---

## Lab 8: Docker Compose - app + database + cache

**Goal:** Run a three-service application with one command, using health checks, a named volume, and service-name DNS.

**Steps:**

```bash
mkdir -p ~/docker-labs/compose-app && cd ~/docker-labs/compose-app

cat > app.py <<'EOF'
import os
import psycopg
import redis
from flask import Flask

app = Flask(__name__)
cache = redis.Redis(host=os.getenv("REDIS_HOST", "cache"), port=6379)

@app.get("/")
def index():
    visits = cache.incr("visits")
    with psycopg.connect(os.environ["DATABASE_URL"]) as conn:
        version = conn.execute("SELECT version()").fetchone()[0]
    return f"Visits: {visits}\nDatabase: {version.split(',')[0]}\n"

@app.get("/health")
def health():
    return "ok\n"
EOF

cat > requirements.txt <<'EOF'
flask==3.0.3
gunicorn==23.0.0
redis==5.0.8
psycopg[binary]==3.2.3
EOF

cat > Dockerfile <<'EOF'
# syntax=docker/dockerfile:1
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN useradd --system --uid 10001 app
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=app . .
USER 10001
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
EOF

cat > .env <<'EOF'
POSTGRES_PASSWORD=change-me
EOF

cat > compose.yaml <<'EOF'
services:
  web:
    build: .
    image: compose-app-web:dev
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
      REDIS_HOST: cache
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  cache:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
EOF

docker compose config           # check the final config (variables filled in)
docker compose up -d --build
docker compose ps
curl http://localhost:8000/
curl http://localhost:8000/
docker compose logs web --tail 20
docker compose exec db psql -U app -d app -c '\l'
docker compose exec cache redis-cli get visits

# Stop and start again - volume data stays
docker compose down
docker compose up -d
curl http://localhost:8000/
```

**Expected result:**
- `docker compose ps` shows `db` and `cache` as `healthy`, and `web` as running. `web` starts only after the others are healthy.
- `curl` prints `Visits: 1`, then `Visits: 2`, and a line like `Database: PostgreSQL 16.x`.
- After `down` and `up`, the visit counter starts again at 1 because Redis has no volume, but the Postgres data stays in the `pgdata` volume.

**Break it & fix it:**
- Change `@db:5432` to `@localhost:5432` in `DATABASE_URL` and run `docker compose up -d`. `curl` returns an HTTP 500 error, and `docker compose logs web` shows "connection refused". Fix: use the service name `db`.
- Run `docker compose down -v`. The `pgdata` volume is deleted, so all database data is gone. Fix: only use `-v` when you really want to reset data; back up volumes first.
- Remove `.env` and run `docker compose config`. Compose warns that `POSTGRES_PASSWORD` is not set and uses an empty string; Postgres then refuses to start. Fix: provide the variable (in `.env`, the shell, or a secret).

**Clean up:** `docker compose down -v`

---

## Lab 9: Scan images with Trivy and create an SBOM

**Goal:** Find vulnerabilities, misconfigurations, and secrets, use a CI-style gate, and produce an SBOM.

**Steps:**

```bash
cd ~/docker-labs/pyapp

# Option A: Trivy is installed locally - use it directly.
# Option B: run Trivy as a container (cache in a volume so the database is downloaded once):
alias trivy='docker run --rm -v trivy-cache:/root/.cache/ -v /var/run/docker.sock:/var/run/docker.sock -v "$(pwd)":/work -w /work aquasec/trivy:latest'
# In real CI, pin a specific Trivy version instead of "latest".

# 1. Compare a full image and a slim image
trivy image --scanners vuln --severity HIGH,CRITICAL python:3.12 | grep "Total"
trivy image --scanners vuln --severity HIGH,CRITICAL python:3.12-slim | grep "Total"

# 2. Scan your own images
trivy image --severity HIGH,CRITICAL pyapp:1.0
trivy image --severity HIGH,CRITICAL goapp:multi

# 3. CI-style gate: non-zero exit code if fixable CRITICAL issues exist
trivy image --exit-code 1 --severity CRITICAL --ignore-unfixed pyapp:1.0
echo "Trivy exit code: $?"

# 4. Misconfiguration scan of Dockerfiles
trivy config .

# 5. Secret scan of the folder
echo 'GITHUB_TOKEN=ghp_aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789' > leaked.env
trivy fs --scanners secret .

# 6. Create an SBOM (CycloneDX) and scan the SBOM
trivy image --format cyclonedx --output sbom.cdx.json pyapp:1.0
head -c 400 sbom.cdx.json; echo
trivy sbom sbom.cdx.json --severity HIGH,CRITICAL
```

**Expected result:**
- The full `python:3.12` image has many more findings than `python:3.12-slim`. The distroless `goapp:multi` has very few or none (Go module findings may still appear if the Go version has known issues).
- Step 3 prints `Trivy exit code: 1` if a fixable critical CVE exists, otherwise `0`. In CI, exit code 1 fails the pipeline.
- Step 4 reports a finding for `Dockerfile` such as "Image user should not be root" (no `USER` instruction), and probably a low-severity note about a missing `HEALTHCHECK`.
- Step 5 reports a GitHub personal access token in `leaked.env`.
- Step 6 writes a JSON SBOM listing OS packages and Python packages (flask, gunicorn, ...).

**Break it & fix it:**
- Add `COPY leaked.env /app/` to the Dockerfile, build `pyapp:leak`, and scan it with `trivy image --scanners secret pyapp:leak`. The secret is found **inside the image**. Fix: delete the file, add `*.env` to `.dockerignore`, rebuild, delete the leaked image, and rotate (replace) the real secret if this ever happens.
- If a HIGH CVE comes from the base image, fix it by pulling a newer patch tag (`docker build --pull ...`) instead of ignoring it.

**Clean up:** `rm -f leaked.env sbom.cdx.json; docker rmi pyapp:leak 2>/dev/null; unalias trivy 2>/dev/null`

---

## Lab 10: Debug crashing and unreachable containers

**Goal:** Practice a repeatable debugging process: state -> logs -> inspect -> get inside.

**Steps:**

```bash
mkdir -p ~/docker-labs/debug && cd ~/docker-labs/debug

# Scenario A: command not found
docker run --name bad-cmd python:3.12-slim pythn --version
docker ps -a --filter name=bad-cmd
docker inspect -f 'exit={{.State.ExitCode}} error={{.State.Error}}' bad-cmd

# Scenario B: app crashes because a required env var is missing (with restart policy)
cat > Dockerfile <<'EOF'
FROM python:3.12-slim
CMD ["python", "-c", "import os, time; print('connecting to', os.environ['DB_HOST']); time.sleep(3600)"]
EOF
docker build -t needs-env .
docker run -d --name crashy --restart on-failure:5 needs-env
sleep 10
docker ps -a --filter name=crashy
docker logs crashy | tail -5
docker inspect -f 'exit={{.State.ExitCode}} restarts={{.RestartCount}}' crashy
# Fix:
docker rm -f crashy
docker run -d --name crashy -e DB_HOST=db.example.internal needs-env
docker logs crashy

# Scenario C: container runs but the port does not answer (listens on 127.0.0.1)
docker run -d --name loopback -p 8090:8000 python:3.12-slim \
  python -m http.server 8000 --bind 127.0.0.1
curl -sS http://localhost:8090 || echo "FAILED from host"
docker exec loopback python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000').status)"
docker exec loopback cat /proc/net/tcp | head -3     # 0100007F = 127.0.0.1
# Fix:
docker rm -f loopback
docker run -d --name loopback -p 8090:8000 python:3.12-slim \
  python -m http.server 8000 --bind 0.0.0.0
curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:8090

# Scenario D: container exits immediately with code 0
docker run -d --name quick ubuntu:24.04
docker ps -a --filter name=quick       # Exited (0)
# Reason: the default command is bash; with no terminal it has nothing to do and exits.
# A container lives only as long as its main process (PID 1).

# Scenario E: get a shell in an image whose entrypoint keeps failing
docker run -it --rm --entrypoint sh needs-env
#   inside: env, ls, python --version, then exit

# Scenario F: debug networking with a tools container sharing the network namespace
docker run -d --name target nginx:1.27-alpine
docker run --rm --network container:target nicolaka/netshoot \
  sh -c 'ss -tlnp; curl -sI http://localhost:80 | head -1'
```

**Expected result:**
- A: an error like `exec: "pythn": executable file not found in $PATH`, exit code `127`. The container status is `Created` or `Exited (127)`, depending on the Docker version, because the process never started.
- B: status shows `Restarting` or `Exited (1)`, logs show `KeyError: 'DB_HOST'`, restarts reach 5. After the fix, logs show `connecting to db.example.internal`.
- C: curl from the host fails (connection reset or empty reply), but the request from inside the container returns `200`. After binding to `0.0.0.0`, the host gets `200`.
- D: `Exited (0)` within a second.
- E: you get a shell even though the normal command would crash.
- F: `ss` shows nginx listening on port 80, and curl prints `HTTP/1.1 200 OK`.

**Break it & fix it:**
- Make your own broken setup: run `nginx:1.27-alpine` with a bind-mounted config file that contains a typo (`listen 80` without `;`). Use `docker logs` to find the line number of the error, fix the file, and `docker restart`. Tip: validate config before restart with `docker exec <c> nginx -t`.

**Clean up:** `docker rm -f bad-cmd crashy loopback quick target`

---

## Lab 11: Limit memory and CPU, see an OOM kill, use restart policies

**Goal:** Apply cgroup limits and observe what happens when a container goes over them.

**Steps:**

```bash
# 1. Memory: try to use 200 MB inside a 64 MB limit (swap disabled for the container)
docker run --name oom --memory 64m --memory-swap 64m python:3.12-slim \
  python -c "x = b'a' * (200 * 1024 * 1024); print('allocated')"
echo "exit code: $?"
docker inspect -f 'exit={{.State.ExitCode}} oomkilled={{.State.OOMKilled}}' oom

# 2. Same program with enough memory
docker run --rm --memory 512m python:3.12-slim \
  python -c "x = b'a' * (200 * 1024 * 1024); print('allocated')"

# 3. CPU: a busy loop limited to half a CPU
docker run -d --name cpuhog --cpus 0.5 alpine:3.20 sh -c 'while :; do :; done'
sleep 3
docker stats --no-stream cpuhog          # CPU % around 50%
docker update --cpus 1 cpuhog
sleep 3
docker stats --no-stream cpuhog          # CPU % around 100%

# 4. PIDs limit: stop a runaway process count
docker run --rm --pids-limit 20 alpine:3.20 \
  sh -c 'for i in $(seq 1 50); do sleep 30 & done; wait' 2>&1 | head -3

# 5. Restart policy on-failure with a retry limit
docker run -d --name flaky --restart on-failure:3 alpine:3.20 sh -c 'echo "failing"; exit 1'
sleep 15
docker inspect -f 'status={{.State.Status}} restarts={{.RestartCount}}' flaky
docker logs flaky

# 6. unless-stopped: a manual stop is respected
docker run -d --name always-on --restart unless-stopped nginx:1.27-alpine
docker stop always-on
docker ps -a --filter name=always-on
```

**Expected result:**
- Step 1: exit code `137` and `oomkilled=true`. "allocated" is never printed.
- Step 2: prints `allocated`.
- Step 3: about 50% CPU, then about 100% after `docker update`.
- Step 4: errors such as `can't fork: Resource temporarily unavailable`.
- Step 5: `status=exited restarts=3`, and the logs show "failing" 4 times (first run + 3 restarts).
- Step 6: the container stays `Exited` after a manual stop. With `unless-stopped` it also stays stopped after a Docker daemon restart; with `always` it would start again when the daemon restarts.

**Break it & fix it:**
- Run step 1 without `--memory-swap 64m` on a Linux host with swap enabled. The program may become very slow instead of being killed, because the container can use swap. Fix: set `--memory-swap` equal to `--memory` for predictable behavior (Kubernetes nodes usually run without swap for the same reason).
- Set `--memory 4m`. Docker refuses: the minimum memory limit is 6 MB. Fix: use realistic limits based on measured usage (`docker stats`) plus headroom.

**Clean up:** `docker rm -f oom cpuhog flaky always-on`

---

## Lab 12: Local registry, tags vs digests, BuildKit cache and secrets

**Goal:** Push to a registry, see that tags move but digests do not, and use BuildKit cache and secret mounts.

**Steps - Part A: registry, tags, digests:**

```bash
cd ~/docker-labs/pyapp

# 1. Start a local registry
docker run -d --name registry -p 5000:5000 registry:2

# 2. Tag and push
docker tag pyapp:1.0 localhost:5000/pyapp:1.0
docker push localhost:5000/pyapp:1.0          # note the "digest: sha256:..." line
curl -s http://localhost:5000/v2/_catalog
curl -s http://localhost:5000/v2/pyapp/tags/list

# 3. Save the digest
OLD_DIGEST=$(docker image inspect -f '{{index .RepoDigests 0}}' localhost:5000/pyapp:1.0)
echo "$OLD_DIGEST"

# 4. Move the tag to a different image and push again
docker tag pyapp:1.1 localhost:5000/pyapp:1.0
docker push localhost:5000/pyapp:1.0          # a different digest

# 5. The old digest still points to the old content
docker rmi localhost:5000/pyapp:1.0
docker pull "$OLD_DIGEST"
docker run --rm -d --name olddigest -p 8001:8000 "$OLD_DIGEST"
sleep 2 && curl http://localhost:8001/          # "Hello from" (the 1.0 code)
docker rm -f olddigest
```

**Steps - Part B: BuildKit secret mount vs ARG:**

```bash
mkdir -p ~/docker-labs/secrets && cd ~/docker-labs/secrets
echo "super-secret-value" > token.txt

cat > Dockerfile.bad <<'EOF'
FROM alpine:3.20
ARG API_TOKEN
RUN echo "using token of length ${#API_TOKEN}"
EOF

cat > Dockerfile.good <<'EOF'
# syntax=docker/dockerfile:1
FROM alpine:3.20
RUN --mount=type=secret,id=api_token \
    echo "using token of length $(wc -c < /run/secrets/api_token)"
EOF

docker build -f Dockerfile.bad --build-arg API_TOKEN=super-secret-value -t secret:bad .
docker history --no-trunc secret:bad | grep -o "API_TOKEN=[^ ]*"

docker build -f Dockerfile.good --secret id=api_token,src=token.txt -t secret:good .
docker history --no-trunc secret:good | grep -c super-secret-value
docker run --rm secret:good ls /run/secrets 2>&1
```

**Steps - Part C: BuildKit cache mount:**

```bash
cd ~/docker-labs/pyapp
cat > Dockerfile.cache <<'EOF'
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
COPY . .
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
EOF
docker build -f Dockerfile.cache -t pyapp:cache .
echo "requests==2.32.3" >> requirements.txt
docker build --progress=plain -f Dockerfile.cache -t pyapp:cache . 2>&1 | grep -iE "Using cached|Downloading" | head
```

**Expected result:**
- Part A: the two pushes print different digests. Pulling by the old digest gives you exactly the old image, even though tag `1.0` now points to new content. This is why production deploys should pin digests or use immutable tags.
- Part B: `docker history` of `secret:bad` shows `API_TOKEN=super-secret-value`. For `secret:good`, the count is `0` and `/run/secrets` does not exist in the final image.
- Part C: the second build shows `Using cached` for flask and gunicorn (from the cache mount) and only downloads `requests`, even though the `pip install` layer itself was rebuilt.

**Break it & fix it:**
- Push to `localhost:5000/pyapp` without a tag. Docker pushes `latest` (or fails if no `latest` exists locally). Fix: always tag explicitly with a version and/or Git SHA.
- On a remote registry without HTTPS, `docker push` fails with "server gave HTTP response to HTTPS client". Fix: use TLS (correct fix), or for a lab only, add it to `insecure-registries` in the Docker daemon settings.

**Clean up:**
```bash
docker rm -f registry
docker rmi secret:bad secret:good pyapp:cache 2>/dev/null
cd ~/docker-labs/pyapp && sed -i.bak '/requests==/d' requirements.txt && rm -f requirements.txt.bak
```

---

## Practice tasks

Try each task yourself first. Open the solution only after you try.

**Task 1.** Run `httpd:2.4-alpine` (Apache) on host port 9090 and confirm it answers.
<details><summary>Solution</summary>

```bash
docker run -d --name apache -p 9090:80 httpd:2.4-alpine
curl http://localhost:9090      # "It works!"
docker rm -f apache
```
</details>

**Task 2.** Show only the names and status of all containers (running and stopped).
<details><summary>Solution</summary>

```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
```
</details>

**Task 3.** Print the IP address of a running container named `web`.
<details><summary>Solution</summary>

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
```
</details>

**Task 4.** Copy `/etc/nginx/nginx.conf` out of a running nginx container to your current folder.
<details><summary>Solution</summary>

```bash
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
```
</details>

**Task 5.** Run an Ubuntu container that deletes itself after you exit its shell.
<details><summary>Solution</summary>

```bash
docker run -it --rm ubuntu:24.04 bash
```
</details>

**Task 6.** Find the three largest images on your machine.
<details><summary>Solution</summary>

```bash
docker image ls --format '{{.Size}}\t{{.Repository}}:{{.Tag}}' | sort -h -r | head -3
docker system df -v     # alternative with more detail
```
</details>

**Task 7.** Show the environment variables baked into the `postgres:16-alpine` image without running it.
<details><summary>Solution</summary>

```bash
docker image inspect -f '{{json .Config.Env}}' postgres:16-alpine
```
</details>

**Task 8.** Show the default command and entrypoint of `nginx:1.27-alpine`.
<details><summary>Solution</summary>

```bash
docker image inspect -f 'Entrypoint={{json .Config.Entrypoint}} Cmd={{json .Config.Cmd}}' nginx:1.27-alpine
```
</details>

**Task 9.** Write a Dockerfile for a Node.js app (`server.js`, `package.json`) that installs only production dependencies, runs as the built-in `node` user, and uses exec form.
<details><summary>Solution</summary>

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```
(`npm ci` needs a `package-lock.json`.)
</details>

**Task 10.** Add a `HEALTHCHECK` to the Lab 3 Python image and confirm Docker reports `healthy`.
<details><summary>Solution</summary>

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health').status == 200 else 1)"
```
```bash
docker build -t pyapp:health . && docker run -d --name ph pyapp:health
sleep 15 && docker ps --filter name=ph     # (healthy)
docker inspect -f '{{.State.Health.Status}}' ph
```
python is used because `python:3.12-slim` does not include curl.
</details>

**Task 11.** Create a volume, write a file into it from one container, and read it from a second container running at the same time.
<details><summary>Solution</summary>

```bash
docker volume create shared
docker run -d --name writer -v shared:/data alpine:3.20 sh -c 'while true; do date >> /data/log.txt; sleep 2; done'
docker run --rm -v shared:/data:ro alpine:3.20 tail -3 /data/log.txt
docker rm -f writer && docker volume rm shared
```
</details>

**Task 12.** Run two containers on a new network `labnet` and make one reach the other by the alias `api`.
<details><summary>Solution</summary>

```bash
docker network create labnet
docker run -d --name backend --network labnet --network-alias api nginx:1.27-alpine
docker run --rm --network labnet alpine:3.20 wget -qO- http://api | head -4
docker rm -f backend && docker network rm labnet
```
</details>

**Task 13.** Start nginx so that it is reachable only from your own machine (not from other machines on the network).
<details><summary>Solution</summary>

```bash
docker run -d --name localonly -p 127.0.0.1:8080:80 nginx:1.27-alpine
```
</details>

**Task 14.** Run a container with a read-only root filesystem, all capabilities dropped, no privilege escalation, and a writable `/tmp`.
<details><summary>Solution</summary>

```bash
docker run --rm --read-only --tmpfs /tmp --cap-drop ALL \
  --security-opt no-new-privileges alpine:3.20 sh -c 'touch /tmp/ok && echo works; touch /etc/x || echo blocked'
```
</details>

**Task 15.** Configure log rotation for one container (max 3 files of 5 MB) and verify it.
<details><summary>Solution</summary>

```bash
docker run -d --name logrot --log-opt max-size=5m --log-opt max-file=3 nginx:1.27-alpine
docker inspect -f '{{json .HostConfig.LogConfig}}' logrot
```
</details>

**Task 16.** See the Docker events while you start and stop a container.
<details><summary>Solution</summary>

```bash
# terminal 1
docker events --filter type=container
# terminal 2
docker run --rm alpine:3.20 echo hi
```
</details>

**Task 17.** Remove all stopped containers, dangling images, and build cache older than 24 hours, without touching volumes.
<details><summary>Solution</summary>

```bash
docker container prune -f
docker image prune -f
docker builder prune -f --filter until=24h
```
</details>

**Task 18.** Build the Lab 4 Go app for both `linux/amd64` and `linux/arm64`.
<details><summary>Solution</summary>

```bash
docker buildx create --name multi --use        # a builder that supports multi-platform
docker buildx build --platform linux/amd64,linux/arm64 -t localhost:5000/goapp:multi --push .
docker buildx imagetools inspect localhost:5000/goapp:multi
```
Multi-platform results are usually pushed to a registry (or exported), because the classic local image store holds one platform per tag. If the local registry runs on `localhost`, the `docker-container` builder cannot reach it; use the default builder with the containerd image store enabled, or push to a real registry.
</details>

**Task 19.** In Compose, start only the `db` and `cache` services from Lab 8 (not `web`).
<details><summary>Solution</summary>

```bash
docker compose up -d db cache
```
</details>

**Task 20.** Find which process inside a container uses the most memory.
<details><summary>Solution</summary>

```bash
docker stats --no-stream <container>
docker top <container> -o pid,rss,cmd     # Linux host; or:
docker exec <container> ps aux             # if ps exists in the image
```
</details>

---

## Challenges

### Challenge 1: Shrink an image

You are given this Dockerfile for a Python API. Make the image as small and secure as possible while keeping it working.

```dockerfile
FROM python:3.12
COPY . /app
RUN pip install -r /app/requirements.txt
RUN apt-get update
RUN apt-get install -y curl vim
CMD python /app/app.py
```

<details><summary>Solution</summary>

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS build
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH="/opt/venv/bin:$PATH"
RUN useradd --system --uid 10001 app
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
COPY --chown=app . .
USER 10001
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```
What changed and why:
- `slim` base instead of full image.
- `vim` and `curl` removed (not needed at runtime; debug with `docker exec` or a tools container).
- `apt-get update` alone in a separate layer removed (it bloats the image and causes stale cache).
- Dependencies installed before copying code, for better caching.
- Multi-stage with a virtual environment, so build leftovers are not in the final image.
- Non-root user, exec form, production server (gunicorn, which must be listed in `requirements.txt`).
- Add a `.dockerignore`.
Compare with `docker image ls` before and after; expect roughly 1 GB down to about 150 to 200 MB.
</details>

### Challenge 2: Graceful shutdown

Write an entrypoint script that runs a database migration step (simulate with `echo`) and then starts the app, so that `docker stop` stops the container in under 2 seconds.

<details><summary>Solution</summary>

```bash
mkdir -p ~/docker-labs/graceful && cd ~/docker-labs/graceful
cat > entrypoint.sh <<'EOF'
#!/bin/sh
set -e
echo "running migrations..."
exec "$@"
EOF
chmod +x entrypoint.sh

cat > Dockerfile <<'EOF'
FROM python:3.12-slim
COPY entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
CMD ["python", "-c", "import signal, sys, time; signal.signal(signal.SIGTERM, lambda s, f: (print('got SIGTERM, bye', flush=True), sys.exit(0))); print('app started', flush=True); time.sleep(3600)"]
EOF
docker build -t graceful .
docker run -d --name g graceful
time docker stop g          # well under 2 seconds
docker logs g               # running migrations / app started / got SIGTERM, bye
docker inspect -f '{{.State.ExitCode}}' g   # 0
docker rm g
```
Key ideas: `exec "$@"` makes the app PID 1, and the app handles SIGTERM. On Windows, make sure the script has LF line endings, otherwise you get `exec format error` or `no such file or directory`.
</details>

### Challenge 3: Three-tier app with network isolation

Using Compose, run `proxy` (nginx), `web` (the Lab 8 app), and `db` (Postgres). The proxy must reach `web`, `web` must reach `db`, but the proxy must **not** reach `db`. Only the proxy publishes a port.

<details><summary>Solution</summary>

```yaml
services:
  proxy:
    image: nginx:1.27-alpine
    ports: ["8080:80"]
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [frontend]
    depends_on: [web]

  web:
    build: .
    environment:
      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
      REDIS_HOST: cache
    networks: [frontend, backend]
    depends_on:
      db: { condition: service_healthy }
      cache: { condition: service_started }

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: app
    volumes: [pgdata:/var/lib/postgresql/data]
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      retries: 10

  cache:
    image: redis:7-alpine
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true      # no outbound internet for the backend network

volumes:
  pgdata:
```
`nginx.conf`:
```nginx
server {
  listen 80;
  location / { proxy_pass http://web:8000; }
}
```
Test:
```bash
docker compose up -d --build
curl http://localhost:8080/                                  # works through the proxy
docker compose exec proxy sh -c 'nc -zv -w 2 db 5432' || echo "proxy cannot reach db (expected)"
```
The proxy cannot even resolve `db`, because they share no network.
</details>

### Challenge 4: Find the leaked secret

A teammate built an image like this, then said "it is safe because I deleted the file":

```dockerfile
FROM alpine:3.20
COPY credentials.txt /tmp/credentials.txt
RUN cat /tmp/credentials.txt > /dev/null && rm /tmp/credentials.txt
CMD ["sh"]
```
Prove the secret is still in the image, then fix the Dockerfile.

<details><summary>Solution</summary>

```bash
mkdir -p ~/docker-labs/leak && cd ~/docker-labs/leak
echo "password=hunter2" > credentials.txt
# create the Dockerfile above, then:
docker build -t leaky .
docker save leaky -o leaky.tar
mkdir extracted && tar -xf leaky.tar -C extracted
# search every layer tar for the file
for layer in $(find extracted -type f -size +0 ! -name '*.json'); do
  tar -tf "$layer" 2>/dev/null | grep -q 'tmp/credentials.txt' && tar -xOf "$layer" tmp/credentials.txt && echo "found in $layer"
done
```
The `COPY` layer still contains the file; `rm` in a later layer only adds a whiteout. Tools like `dive` or `trivy image --scanners secret` also show it.

Fix: never copy secrets into the build context. Use a BuildKit secret mount:
```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.20
RUN --mount=type=secret,id=creds cat /run/secrets/creds > /dev/null
CMD ["sh"]
```
```bash
docker build --secret id=creds,src=credentials.txt -t notleaky .
```
Then delete the leaky image everywhere it was pushed, and rotate the password.
</details>

### Challenge 5: Debug a mystery

This command "works on my laptop" but on the server the container keeps restarting:

```bash
docker run -d --name api --restart always --memory 128m -p 8000:8000 \
  -e DB_HOST=localhost myorg/api:latest
```
List at least five possible causes and the exact command you would use to check each.

<details><summary>Solution</summary>

| Possible cause | How to check |
|---|---|
| App crashes on start (bad config, missing env var) | `docker logs --tail 100 api` |
| OOM kill: 128 MB is too small on the server's data size | `docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' api` (true / 137) |
| `DB_HOST=localhost` points to the container itself, not the database | `docker exec api getent hosts localhost`; use the DB service name or real host instead |
| `latest` is a different image on the server than on the laptop | `docker image inspect -f '{{index .RepoDigests 0}}' myorg/api:latest` on both machines; pin a version or digest |
| Wrong CPU architecture (laptop arm64, server amd64): `exec format error` | `docker image inspect -f '{{.Architecture}}' myorg/api:latest` and `uname -m` |
| Port conflict or missing file/volume on the server | `docker inspect -f '{{.State.Error}}' api`, `ss -tlnp | grep 8000` |
| Healthcheck or dependency failing (e.g. DB not reachable from that network) | `docker inspect -f '{{json .State.Health}}' api`, `docker run --rm --network container:api nicolaka/netshoot nc -zv <db-host> 5432` |

Also look at the restart count and events: `docker inspect -f '{{.RestartCount}}' api` and `docker events --filter container=api --since 30m`.
</details>

---

You finished the labs. Next, review [03-Cheat-Sheet.md](03-Cheat-Sheet.md) and test yourself with [04-Interview-QA.md](04-Interview-QA.md).

