# Runtime & Tooling Guide

This module details how to operate the OpenSlides local containerized development stack, analyze startup logs, perform system diagnostics, and master the underlying build tools.

---

## ⚙️ 1. Local Development Runtime

OpenSlides is containerized using Docker and choreographed via a series of shell scripts called by a root `Makefile`. This ensures that all developers execute identical compiler configurations and database versions, regardless of their host Operating System.

### The Orchestrator Script
Most core make targets delegate to the shell runner:
* `dev/scripts/makefile/make-dev.sh`: Dynamically generates the docker compose configurations, syncs the Go workspace (`go.work`), and manages the startup lifecycle of the client and backend submodules.

---

## 🌐 2. Environment Variables (`services.env`)

The core connection parameters and networking boundaries for the services are defined inside `dev/docker/services.env`.

Key parameters you must know:
* `DATABASE_HOST=postgres`: Directs Go/Python services to the PostgreSQL service container.
* `MESSAGE_BUS_HOST=redis`: Defines the location of the central Redis pub/sub broker channel.
* `DATASTORE_READER_HOST=datastore-reader` & `DATASTORE_WRITER_HOST=datastore-writer`: Mediate low-level database reads and writes.
* `RESTRICTER_URL=http://autoupdate:9012/internal/autoupdate`: Configures where the backend and proxy delegate user data restriction checks in Go.

---

## 🪵 3. Startup Logs: Success vs. Failure

### Expected Success Logs

When running `make dev`, expect to see the services initialize in this order:

1. **PostgreSQL Database Ready**:
   ```
   postgres_1         | database system is ready to accept connections
   ```
2. **Datastore Migrations Complete**:
   ```
   backend_1          | Start backend migrations...
   backend_1          | Migration index is up to date (current: 1).
   ```
3. **Go Autoupdate Connected to Redis**:
   ```
   autoupdate_1       | autoupdate: listening to message bus redis:6379
   ```
4. **Proxy Route Active**:
   ```
   proxy_1            | proxy: starting server on :8000
   ```

---

### Common Startup Failures & Logs

#### ❌ Failure 1: Port Collision
* **The Log**:
  ```
  Error starting userland proxy: listen tcp 0.0.0.0:8000: bind: address already in use.
  ```
* **The Cause**: Another local development server (like a local Node/React app) is already running on port `8000`.
* **The Fix**: Stop the local service blocking port `8000` or change the external port mapping in `dev/docker/docker-compose.dev.yml`.

#### ❌ Failure 2: Redis Connection Refused
* **The Log**:
  ```
  autoupdate_1       | panic: connect redis: connection refused
  ```
* **The Cause**: The Go autoupdate container booted before the Redis container was fully operational.
* **The Fix**: Docker Compose health checks are designed to prevent this. If it happens, run `make dev-restart autoupdate` or `docker compose restart autoupdate`.

---

## 🩺 4. Diagnostic Check-up Commands

Run these diagnostic commands inside your terminal to verify system health:

### Check 1: Container Status
Assert that all core microservices are in `Up` status (none should be marked as `Exit 1` or `Restarting`):
```powershell
docker compose -f dev/docker/docker-compose.dev.yml ps
```

### Check 2: PostgreSQL Health & Schema Verify
Verify that you can connect to the postgres instance and query the database table mappings:
```bash
docker compose -f dev/docker/docker-compose.dev.yml exec postgres psql -U openslides -d openslides -c "\dt"
```

### Check 3: Redis Pub/Sub Monitor
Listen in real-time to the message bus to confirm that write operations are broadcasting change keys:
```bash
docker compose -f dev/docker/docker-compose.dev.yml exec redis redis-cli monitor
```

### Check 4: Git Submodule Integrity
Ensure submodules are synchronized to their expected commits:
```powershell
git submodule status
```

---

## 🏗️ 5. Build Tools & Workspaces

OpenSlides implements advanced multi-language building constructs:

### Go Workspaces (`go.work`)
To coordinate multiple internal Go services (autoupdate, auth, proxy, icc) without publishing temporary modules to GitHub, OpenSlides uses **Go Workspaces**:
* The root directory contains a `go.work` file (or `dev/docker/workspaces/go.work`) listing the subdirectories of all Go microservices.
* This allows local compilation to resolve dependencies across folder boundaries instantly.

### Multi-stage Docker Builds
Production images utilize multi-stage compilations to minimize artifact sizes:
* **Stage 1 (Build)**: A heavyweight image (with Go compiler / Python build-essential) compiles binaries and installs wheels.
* **Stage 2 (Run)**: A lightweight, stripped-down alpine/slim image extracts the compiled assets, leaving behind development tools to keep container footprints small and secure.

---

## 🏋️ Drill: Inspecting Container Health Check Configurations

Open [dev/docker/docker-compose.dev.yml](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/dev/docker/docker-compose.dev.yml):

1. Find the `healthcheck` block for the `postgres` service container. What is the verification script, interval, and retries limit?
2. Locate the `depends_on` block for `backend` and `autoupdate`. How do they use `service_healthy` conditions to guarantee proper startup sequencing?
3. **Self-Grade Drill**: Write down a diagnostic CLI command to tail the last 50 log lines of *only* the `autoupdate` service in real-time.
