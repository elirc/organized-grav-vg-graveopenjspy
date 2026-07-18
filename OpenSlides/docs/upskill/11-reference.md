# Quick Reference & Cheatsheet

This guide compiles essential terminal commands, file mappings, environment configurations, and domain terminology for immediate developer reference.

---

## 🏃 1. Developer CLI Cheatsheet

Save these commands in your shell buffer for fast local operations:

### Stack Lifecycle Management
```powershell
# Boot the entire development stack (Docker)
make dev

# Shut down the dev stack, deleting database volumes
make dev-down

# Restart a single target service container (e.g. autoupdate)
docker compose -f dev/docker/docker-compose.dev.yml restart autoupdate
```

### Logging & Monitoring
```powershell
# Tail logs for all containers (last 50 lines, real-time follow)
docker compose -f dev/docker/docker-compose.dev.yml logs -f --tail 50

# Tail logs for the python backend service only
docker compose -f dev/docker/docker-compose.dev.yml logs -f --tail 50 backend

# Monitor Redis pub/sub traffic in real-time
docker compose -f dev/docker/docker-compose.dev.yml exec redis redis-cli monitor
```

### Database Diagnostics
```powershell
# Open interactive PostgreSQL shell (psql) inside database container
docker compose -f dev/docker/docker-compose.dev.yml exec postgres psql -U openslides -d openslides

# List all database table relations
# (Inside psql)
\dt

# View the current database migration index
# (Inside psql)
SELECT * FROM migration_index;
```

---

## 📁 2. Key Codebase File Map

Navigate straight to the source files for core features:

| Component | Path / File | Purpose |
| :--- | :--- | :--- |
| **Python Models** | [openslides-backend/.../models/models.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/models/models.py) | Shared entity definitions and field schemas. |
| **Action Orchestrator** | [openslides-backend/.../action/action.py](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-backend/openslides_backend/action/action.py) | Main action execution loop (`validate`, `check_permissions`, `perform`). |
| **Go Autoupdate SSE** | [openslides-autoupdate-service/.../http.go](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/http/http.go) | Real-time Server-Sent Events router and keep-alive loops. |
| **Go Restrictor** | [openslides-autoupdate-service/.../restrict/](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-autoupdate-service/internal/restrict/) | Dynamic field-level read permission filter. |
| **Client Sw-autoupdate** | [openslides-client/.../sw-autoupdate.ts](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/openslides-client/client/src/app/worker/sw-autoupdate.ts) | Service Worker stream multiplexer and debouncer. |

---

## 🌐 3. Environment Variables (`dev/docker/services.env`)

These variables govern connection pathways across internal bridge networks:

* `DATABASE_HOST=postgres`: Address of PostgreSQL backing container.
* `MESSAGE_BUS_HOST=redis`: Message bus host for inter-service notifications.
* `DATASTORE_READER_HOST=datastore-reader`: HTTP reader proxy service address (Port `9010`).
* `DATASTORE_WRITER_HOST=datastore-writer`: HTTP writer proxy service address (Port `9011`).
* `AUTOUPDATE_HOST=autoupdate`: Go SSE streaming port boundary (Port `9012`).

---

## 📖 4. Domain Glossary

Ensure you speak the native OpenSlides terminology in stand-ups and design reviews:

* **FQID (Fully Qualified ID)**: A structural string representing a specific entity instance (format: `<collection>/<id>`). Examples: `motion/4`, `meeting/1`.
* **FQField (Fully Qualified Field)**: A structural string representing a specific property inside an entity (format: `<collection>/<id>/<field>`). Examples: `motion/4/title`, `meeting/1/name`.
* **SSE (Server-Sent Events)**: A lightweight streaming protocol over HTTP where the server pushes updates automatically, bypassing the overhead of full-duplex WebSockets.
* **CQRS (Command Query Responsibility Segregation)**: Architectural pattern separating state mutations (Python writes) from streaming states (Go reads).
* **Datastore**: The centralized Go broker services (`datastore-reader` and `datastore-writer`) acting as the exclusive gateways for database CRUD transactions.
