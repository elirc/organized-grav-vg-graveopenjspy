# Fullstack JavaScript/TypeScript Rewrite Specification

This directory contains the detailed engineering specifications, architectural blueprints, development subtasks, and user stories for rewriting the OpenSlides application entirely in a JavaScript/TypeScript-centric ecosystem.

---

## 🎯 1. Target Tech Stack Selection

To achieve the same high scalability, low latency, and robust validation of the current dual Python-Go stack, the rewrite leverages a modern TS/JS microservice architecture:

| Component | Current Stack | Proposed TS/JS Stack | Rationale |
| :--- | :--- | :--- | :--- |
| **Write Gateway / Command API** | Python (Gunicorn WSGI) | **NestJS (Fastify)** | NestJS provides robust dependency injection, decorator-driven routing, and enterprise-grade TS architectures. Fastify offers twice the throughput of Express. |
| **Read Streaming / SSE** | Go (autoupdate-service) | **Node.js (Fastify SSE / uWebSockets)** | uWebSockets.js or Fastify SSE under native Node.js event loops provides extreme low-memory concurrent connection multiplexing. |
| **Auth Gateway** | Go (auth-service) | **NestJS Microservice** | Consolidated JWT validation and cookie encryption middleware utilizing fast crypto bindings. |
| **Database Broker** | Go (datastore-service) | **Prisma / TypeORM / Drizzle** | Drizzle ORM provides type-safe SQL construction and synchronous database query maps, cutting serialization overhead. |
| **Message Broker & Cache** | Redis & PostgreSQL | **Redis & PostgreSQL** | Retained. Redis acts as the ultra-fast pub/sub bus, PostgreSQL is the relational source of truth. |
| **Frontend Client** | Angular | **React (Next.js / Vite + Tailwind)** | React provides a larger, more fluid ecosystem for modular component design, faster rendering loops, and standard state managers (Zustand/Redux Toolkit). |

---

## 🗺️ 2. Architectural Evolution

The target architecture replaces the fragmented multi-language stack with a **unified TypeScript monorepo** (managed via turborepo or npm workspaces):

```
                        ┌─────────────────────────────────┐
                        │       React Frontend Client     │
                        │   (Next.js App Router / Vite)   │
                        └────────┬────────────────┬───────┘
                                 │                │
            1. REST HTTP Writes  │                │ 3. Persistent Real-Time SSE Streams
                                 ▼                ▼
                        ┌────────────────┐ ┌───────────────┐
                        │  NestJS Write  │ │ Node SSE Read │
                        │  (Command API) │ │ (Query API)   │
                        └────────┬───────┘ └──────┬────────┘
                                 │                │
             2. DB Write Event   │                │ 4. Read DB / In-memory Cache
                                 ▼                ▼
                        ┌────────────────┐ ┌───────────────┐
                        │  PostgreSQL    │ │ Redis Cache & │
                        │  (Primary DB)  │ │ Message Bus   │
                        └────────────────┘ └───────────────┘
```

### Next Specification Modules
* **[System Architecture](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/rewrite-plan/architecture.md)**: Dynamic Command/Query pipelines, schemas, and security.
* **[Development Subtasks](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/rewrite-plan/subtasks.md)**: Phased implementation checklist.
* **[User Stories & Requirements](file:///c:/Users/Owner/Desktop/graveopenjspy/OpenSlides/docs/rewrite-plan/user-stories.md)**: High-level system requirements and product maps.
