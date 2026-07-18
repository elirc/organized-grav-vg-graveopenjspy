# System Architecture: TypeScript Monorepo Blueprint

This document details the software architecture, package isolation, data flows, validation pipelines, and real-time streaming infrastructure for a unified TypeScript rewrite.

---

## 📁 1. Monorepo Structural Layout

Using **turborepo** and npm/yarn workspaces, the application is consolidated into a single codebase to guarantee zero-overhead schema sync:

```
openslides-ts/
├── apps/
│   ├── client/                  # React / Next.js SPA frontend
│   ├── command-api/             # NestJS write service (Port 8001)
│   ├── query-api/               # Fastify SSE streaming service (Port 8002)
│   └── auth-service/            # Token generation & encryption service (Port 8003)
├── packages/
│   ├── db-schema/               # Shared Drizzle/Prisma schema declarations
│   ├── validation/              # Shared Zod validation schemas
│   ├── types/                   # Shared TypeScript interfaces & types
│   └── config/                  # Shared ESLint, TSConfig, Prettier assets
├── package.json
└── turbo.json
```

---

## ⚡ 2. The Command API (NestJS Write Pipeline)

The `command-api` service handles state modifications, transactional integrity, and validation.

```
 Client POST Payload ────> [ NestJS ZodValidationPipe ]
                                     │
                                   (Pass)
                                     ▼
                           [ NestJS AuthGuard ] ────> (Verify token context)
                                     │
                                   (Pass)
                                     ▼
                          [ NestJS PermissionGuard ] ──> (Verify meeting permission)
                                     │
                                   (Pass)
                                     ▼
                          [ Action Service Class ] ──> Run business calculations
                                     │
                                     ▼
                          [ Drizzle ORM Tx Commit ] ──> Writes to PostgreSQL DB
                                     │
                                     ▼
                          [ Redis Pub/Sub Publish ] ──> Broadcasts FQID event to Query API
```

### Core Technologies
* **Validation**: **Zod** compiles runtime payload sanitizers, avoiding raw parameter injection.
* **ORM**: **Drizzle ORM** runs lightweight SQL queries and transactional commits.
* **Metaclass Registries**: Standardized NestJS Custom Decorators (e.g. `@Action("motion.create")`) dynamically bind HTTP endpoints to Action handlers.

---

## 🔄 3. The Query API (Fastify SSE Streaming Service)

The `query-api` service is fully read-only, engineered to hold thousands of concurrent Server-Sent Events (SSE) connections.

```
 Client SSE Channel ──> [ Fastify /system/autoupdate ] ──> Registers Connection
                                                                │
                                                                ▼
                                                     [ Active Goroutine Loop ]
                                                                ▲
                                                                │ Subscribes
                                                                │
                                                    [ Redis Pub/Sub Message Bus ]
                                                                ▲
                                                                │
                                               Intercepts Changed FQField FQID Keys
                                                                │
                                                                ▼
                                                     [ Drizzle DB Reads ]
                                                                │
                                                                ▼
                                                    [ TS restrict() Filter ]
                                                                │
                                                                ▼
                                                     Streams Sanitized JSON
```

### Core Technologies
* **Connection Handler**: **Fastify** with `@fastify/sse-v2` handles client sockets using non-blocking node event-loops.
* **Access Restrictor**: A dedicated TS module `restrict.ts` checks user session group tables and dynamically strips forbidden object fields from streamed JSON objects in real-time.

---

## 🤝 4. Shared Contract Specifications

By placing model structures inside `packages/db-schema`, both write and read paths utilize the identical source of truth:

```typescript
// packages/db-schema/src/models/motion.ts
import { pgTable, integer, varchar, text, timestamp } from "drizzle-orm/pg-core";

export const motions = pgTable("motion", {
  id: integer("id").primaryKey().generatedAlwaysAsIdentity(),
  meetingId: integer("meeting_id").notNull(),
  title: varchar("title", { length: 255 }).notNull(),
  text: text("text").notNull(),
  stateId: integer("state_id").notNull(),
  created: timestamp("created").defaultNow().notNull(),
  lastModified: timestamp("last_modified").defaultNow().notNull(),
});
```

Using Drizzle, we export the dynamic Zod schema compiler automatically:
```typescript
// packages/validation/src/motion.ts
import { createInsertSchema } from "drizzle-zod";
import { motions } from "@openslides-ts/db-schema";

export const motionCreateSchema = createInsertSchema(motions).pick({
  meetingId: true,
  title: true,
  text: true,
});
```
This guarantees that if a field type is altered in the database package, the validation compiler and compiler types break *instantly* at compilation time, eliminating frontend-backend sync bugs.
