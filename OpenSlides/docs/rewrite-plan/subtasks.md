# Phased Engineering Roadmap: Development Subtasks

This specification outlines the execution roadmap for a JavaScript/TypeScript rewrite, broken down into six sequential development phases.

---

## 🏗️ Phase 1: Monorepo Foundation & Database Setup

Goal: Establish the workspaces monorepo structure, shared libraries, and relational SQL schema.

- [ ] **Subtask 1.1: Monorepo Bootstrapping**
  - Initialize Turborepo workspaces using npm/yarn workspaces.
  - Setup shared configurations (`@openslides-ts/config` for ESlint, TSConfig, and Prettier).
- [ ] **Subtask 1.2: Database Migration & Schema Mapping**
  - Setup Postgres Docker container targets.
  - Write Drizzle DB schemas (`packages/db-schema`) reproducing the complete model hierarchy (`Motion`, `Meeting`, `User`, `AgendaItem`).
  - Configure database connection pool parameters in TypeORM or Drizzle.
- [ ] **Subtask 1.3: Shared Validation Schema Design**
  - Setup Zod type-infer compilers (`packages/validation`).
  - Port core fastjsonschema definitions (e.g., `motion.create`, `user.create`) into strictly compiled Zod schemas.

---

## 🔒 Phase 2: Authentication & Context Gateways

Goal: Secure internal communication and session verification pathways.

- [ ] **Subtask 2.1: NestJS Authentication Microservice**
  - Build `apps/auth-service` supporting secure username/password authentication.
  - Implement JWT token signature loops and encrypted sessions cookies.
- [ ] **Subtask 2.2: Context Interceptor Gateway**
  - Design a unified NestJS `AuthGuard` to decrypt cookies, verify user scopes, and attach `user_id` context objects.
  - Setup Redis cache stores to track revoked user sessions dynamically.

---

## ⚡ Phase 3: NestJS Command Engine (Writes)

Goal: Implement transactional, validation-heavy write endpoints in NestJS.

- [ ] **Subtask 3.1: Metaclass Action Router**
  - Build custom NestJS decorators (`@Action()`) and lifecycle controllers.
  - Map dynamic payload validation pipes using Zod middlewares.
- [ ] **Subtask 3.2: Transactional Cascade Services**
  - Implement the relational update cascading services (e.g., creating a motion automatically executing the sub-actions creating submitters).
  - Enforce atomic transaction scope: all related modifications commit together or rollback on errors.
- [ ] **Subtask 3.3: Redis Change Publisher**
  - Write action middleware that publishes modified entity key arrays (`["motion/4/title", "motion/4/state_id"]`) over the Redis `keys_changed` channel immediately upon transactional database commit.

---

## 🔄 Phase 4: Node.js/Fastify Query Engine (SSE Streams)

Goal: Build high-concurrency, low-latency Server-Sent Events (SSE) streaming connections.

- [ ] **Subtask 4.1: Fastify SSE Route Setup**
  - Create the `apps/query-api` service utilizing Fastify and `@fastify/sse-v2`.
  - Establish connection registries keeping thousands of open sockets active.
- [ ] **Subtask 4.2: Redis Channel Subscriber Listener**
  - Implement the background Redis subscription listener. When change events arrive, wake up connection loops.
- [ ] **Subtask 4.3: Dynamic Permission Restrictor**
  - Code the `restrict.ts` engine matching Go's field-level restriction. Filter JSON payloads by user group before writing to network sockets.
- [ ] **Subtask 4.4: Heartbeat Heartbeat Keep-Alive Loop**
  - Implement the heartbeat ticker. Send empty chunks every 15 seconds to prevent intermediate reverse proxy drops.

---

## 🎨 Phase 5: React Frontend SPA

Goal: Rebuild the client browser application inside React, Next.js, and Zustand.

- [ ] **Subtask 5.1: SPA Shell Setup**
  - Boot Vite React SPA inside `apps/client` using Tailwind CSS for UI design system alignment.
- [ ] **Subtask 5.2: State Management & Real-time Client Sync**
  - Configure **Zustand** stores acting as in-memory caches.
  - Create a custom React Hook `useAutoupdateStream` subscribing to Fastify's SSE endpoint and automatically updating Zustand client states on events.
- [ ] **Subtask 5.3: Core Modules UI Components**
  - Develop modular React interfaces (Motions List, Speakers list, Projector slides, Live vote casting cards) optimized with smooth CSS micro-animations.

---

## 🧪 Phase 6: Integration, E2E QA & Performance Tuning

Goal: Validate data alignment, verify security boundaries, and load-test concurrency.

- [ ] **Subtask 6.1: Mock System Integration Testing**
  - Port backend tests using **Jest** or **Vitest** to assert NestJS schemas, actions, and security boundaries.
- [ ] **Subtask 6.2: High Concurrency Load Testing**
  - Execute simulated user testing using **K6** or **Autocannon**, loading 2,000 concurrent client streams casting votes to ensure Redis and Fastify loops maintain sub-second response margins.
