# OpenSlides Codebase Training Lab

Welcome to the **OpenSlides Codebase Training Lab**. This training suite is specifically engineered for working JavaScript/TypeScript developers who are bridging into Python, targeting mid-level CRUD web development roles at enterprise/Fortune-500-style companies. By exploring a real, production-grade enterprise system like OpenSlides, you will anchor new Python concepts to the JS/TS design patterns you already know.

## The Identity of OpenSlides

OpenSlides is an enterprise-grade, real-time presentation and assembly system for managing agendas, motions, elections, and participants during meetings and assemblies. It is designed to run in environments with high concurrency and strict real-time requirements, such as political conventions or corporate shareholder assemblies. Architecturally, it utilizes a highly decoupled multi-stack system: a Python-based execution engine (`openslides-backend`) for processing actions and business logic, an Angular-based Single Page Application (`openslides-client`) for the user interface, and multiple highly optimized Go-based microservices (such as `openslides-autoupdate-service` and `openslides-auth-service`) for real-time SSE stream delivery and token verification. The backend stores structured state in PostgreSQL and uses Redis as a reactive message bus to publish events immediately to the autoupdate streams. This decoupled design allows the python backend to remain completely stateless, offloading the state-synchronization and connection management overhead to Go's lightweight concurrency model.

## How to Use This Suite

This training lab is structured to be consumed in multiple ways depending on your available time:
* **The Weekend Sprint (Fast Track)**: Focus on starting local development, tracing the primary write flow (`motion.create`), running tests, and making a single safe modification. Use `00-fast-track.md` as your guide.
* **The Two-Week Deep Dive**: Dedicate 1–2 hours per evening. Read through one major section per day (Cartography, Request Flows, Language Bridge, Architecture, Quality, and Contribution). Complete the drills in each module and grade yourself.
* **Ongoing Reference & Interview Prep**: Before an interview, practice the structured answers in `10-interview-prep.md` out loud and review the Rosetta Quick Cards in `11-reference.md` to speak confidently about microservice boundaries, transaction management, and real-time syncing.

### Recommended Path Per Starting Level

* **Junior Path**: Focus on understanding *how* a request gets routed, how parameters are validated via json-schema, and how basic ORM/datastore queries work. (Read files: Cartography, Request Flows 01, Language Bridge 01).
* **Mid-Level Path**: Focus on business logic isolation, relation management, database transaction boundaries, writing unit and integration tests, and resolving typical CRUD design tasks. (Read files: Request Flows 01/02/03, Quality, Architecture 01, Contribution).
* **Senior Path**: Focus on performance constraints (e.g. N+1 queries, missing database indexes), system security, data consistency across boundaries, microservices contracts, and the architectural critique. (Read files: Architecture 02, Critique, Performance & Security, Interview Prep).

---

## The Senior Mindset: A Multi-tier Perspective

As you advance in your engineering career, the questions you ask when reading a codebase change fundamentally:

* **Junior Mindset: "Make it work."**
  * *Focus*: Syntax, fixing compiler or linter errors, and getting the feature to pass the basic success test.
  * *Question*: *"How do I write a query to fetch the motion object and save its new title?"*
* **Mid-Level Mindset: "Is this the right pattern?"**
  * *Focus*: Clean code, separation of concerns, DRY (Don't Repeat Yourself), and testability.
  * *Question*: *"Should this validation live in the view layer or be encapsulated inside a reusable Action class? How do I write a mock for the datastore so my unit tests run in isolation?"*
* **Senior Mindset: "What does this commit us to, who pays, and how do we reduce blast radius?"**
  * *Focus*: Lifecycle maintenance cost, database load, transaction boundaries, eventual consistency risks, security implications (IDOR, privilege escalation), and operational scalability.
  * *Question*: *"If the Redis subscription disconnects, how does the client reconcile its state? What is the database lock duration during a nested cascading delete, and does it block the read path for concurrent clients? How do we prevent an N+1 query when loading a motion block with hundreds of sub-motions?"*

---

## Map of the 20-File Suite

Here is how the training files connect to form a cohesive learning system:

```
                  ┌──────────────────────────────────────────┐
                  │              README.md                   │
                  │   (Orientation & The Senior Mindset)     │
                  └────────────────────┬─────────────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
│ 00-fast-track   │           │ 01-cartography  │           │ 03-lang-bridge  │
│ (Weekend Wins)  │           │ (System Maps,   │           │ (Rosetta Cards, │
└────────┬────────┘           │  Tooling)       │           │  Python Mastery)│
         │                    └────────┬────────┘           └────────┬────────┘
         │                             │                             │
         └─────────────────────────────┼─────────────────────────────┘
                                       │
                                       ▼
                          ┌─────────────────────────┐
                          │    02-request-flows     │
                          │ (Replays: motion.create,│
                          │  presenters, etc.)      │
                          └────────────┬────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
│ 05-architecture │           │ 07-quality      │           │ 04-fullstack    │
│ (Boundaries,    │           │ (Testing,       │           │ (Client-Server  │
│  Data & Auth)   │           │  Debugging)     │           │  Contract)      │
└────────┬────────┘           └────────┬────────┘           └────────┬────────┘
         │                             │                             │
         └─────────────────────────────┼─────────────────────────────┘
                                       │
                                       ▼
                          ┌─────────────────────────┐
                          │   08-contrib-practice   │
                          │ (Easy/Med/Hard tickets) │
                          └────────────┬────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌─────────────────┐           ┌─────────────────┐           ┌─────────────────┐
│ 06-arch-critique│           │ 09-reading-gym  │           │ 10-interview    │
│ (Technical Debt,│           │ (Kataclasses,   │           │ (STAR Stories,  │
│  Tradeoffs)     │           │  Diff Drills)   │           │  System Design) │
└─────────────────┘           └─────────────────┘           └─────────────────┘
                                       │
                                       ▼
                          ┌─────────────────────────┐
                          │      11-reference       │
                          │ (Cheat sheets, Glossary)│
                          └─────────────────────────┘
```

The journey starts with **00-fast-track.md** to get a quick local setup, moves into **01-cartography** and **02-request-flows** to understand the execution layout, bridges language differences in **03-language-bridge**, dives into structural patterns, security, and quality in **04-fullstack-contract**, **05-architecture**, and **07-quality**, exercises your skills via **08-contribution-practice** and **09-code-reading-gym**, and wraps up with career-focused tools in **06-architecture-critique**, **10-interview-prep**, and **11-reference**.
