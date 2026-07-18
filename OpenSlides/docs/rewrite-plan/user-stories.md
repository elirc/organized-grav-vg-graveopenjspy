# User Stories & High-Level System Requirements

This document maps the core features of OpenSlides into standard Agile User Stories and detailed, high-level functional system requirements for the TypeScript rewrite.

---

## 🗳️ User Story 1: Collaborative Motion Creation

### User Story
```
As a registered meeting delegate,
I want to create a new motion proposal containing a title and rich text,
So that I can present a formal resolution for debate at the assembly.
```

### High-Level Requirements
1. **Schema Validation**: The API must reject any payload missing `meeting_id` or `title`, or containing unmapped fields.
2. **HTML Sanitization**: Rich text fields (`text`, `reason`) must be strictly sanitized using validation filters to strip out potentially malicious scripts, event hooks (e.g. `onload`), and iframes before database persistence.
3. **Transactional Integrity**: The backend must execute the motion creation and submitter relationship binding inside a single database transaction boundary. If either fails, the entire transaction is rolled back.
4. **Change Event Propagation**: Upon successful transactional commit, the application must automatically publish the modified key arrays to the Redis bus to trigger immediate client-side SSE updates.

---

## 🔄 User Story 2: Low-Latency Real-Time State Synchronization

### User Story
```
As an assembly participant browsing the application,
I want to receive instant updates on motion state changes and list changes,
So that my interface reflects the current state of the assembly without needing page refreshes.
```

### High-Level Requirements
1. **SSE Connection Persistence**: The read server must support persistent, long-lived Server-Sent Events (SSE) connections.
2. **Dynamic Restrictors**: The SSE controller must dynamically filter (restrict) entity properties based on the active subscriber's user group in the specific meeting context, stripping out private notes and administrator metrics before streaming the JSON delta.
3. **Heartbeat Keep-Alive Heartbeats**: The SSE processor must flush empty heartbeat chunks to all connected sockets every 15 seconds to prevent intermediate proxy gateways from dropping idle channels.
4. **Client-Side Store Integration**: The frontend client must coordinate SSE listeners and store incoming payload updates inside a global state management engine (Zustand), triggering immediate React DOM re-renders.

---

## 🗳️ User Story 3: Double-Voting Prevention with Ballot Secrecy

### User Story
```
As an authorized assembly voter,
I want to cast my ballot anonymously during a live voting session,
So that my vote is counted correctly without exposing my selection to audit logs.
```

### High-Level Requirements
1. **Atomic Authorization Assert**: The voting service must execute an atomic set operation (`SADD`) recording the user ID as "has voted" for the target poll. If the set operation returns that the user ID already existed in the set, the transaction aborts with a duplicate vote error.
2. **Anonymous Decoupling**: The ballot selection must be written to an entirely separate anonymous memory queue. No relationship, foreign key, or transaction correlation path must link the voter's identity in the voted-set back to the ballot queue.
3. **Asynchronous Batched Write**: To handle peak request concurrency, ballots should be gathered in-memory using fast Redis caches, then flushed asynchronously to postgres in transactional database batches of 500.

---

## 📽️ User Story 4: Active Slide Projector Control

### User Story
```
As an assembly administrator,
I want to project a motion or speaker list onto the main assembly hall hall screen,
So that all delegates in the physical room can view the active debate topic simultaneously.
```

### High-Level Requirements
1. **Projector Registry Modification**: The admin command must update the meeting's active projection slide FQID mapping inside postgres.
2. **Instant Hall Refresh**: The projection change must propagate instantly via Redis and Fastify SSE to the browser viewport running the dedicated Projector Client, causing it to render the new slides immediately.
