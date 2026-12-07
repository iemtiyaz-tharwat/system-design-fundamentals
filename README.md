# System Design Fundamentals

A learning and hands-on implementation portfolio documenting my study of **System Design** through a practical, progressive course built around designing and scaling a photo-sharing application.

This repository is intended to show more than a list of definitions. It records:
- The course topics I studied and the order in which they build on one another.
- The engineering decisions, constraints, and trade-offs I learned to consider.
- The hands-on labs I completed, the behavior I observed, and the evidence from my own lab environments.

> **Scope note:** The supplied course transcript contains the introduction and Chapters 1–18. This repository documents those verified topics only; it does not assume or invent material for Chapters 19–29.

## Learning approach

The course uses one evolving photo-sharing application to introduce system design concepts when the application encounters a real limitation. The design starts with a simple server and gradually evolves as traffic, data volume, and reliability requirements increase.

The central lesson is that system design is not about adding as many technologies as possible. It is about selecting components that address explicit requirements, understanding the cost of each decision, and anticipating the new problems introduced by each solution.

## Course coverage

| Course section | Topics studied | Main engineering question |
|---|---|---|
| Introduction | What system design is; what a server is; where application code and data live | How do the system's components fit together to solve a problem? |
| Chapters 1–3 | CPU/RAM limits and load balancing; database overload and caching; machine failure, replication, and backups | What fails first as the application grows, and what is the appropriate response? |
| Chapters 4–6 | HLD vs. LLD; functional vs. non-functional requirements; five questions to ask before designing | What are we designing, for whom, and at what level of detail? |
| Chapters 7–8 | Monolith vs. microservices; vertical vs. horizontal scaling | When should an application be split, and how should capacity grow? |
| Chapters 9–11 | Request flow; load-balancer health checks and distribution; stateless vs. stateful services | How does a request move through the system, and can any server handle it? |
| Chapters 12–13 | Data modeling and access patterns; SQL vs. NoSQL | What data do we store, how is it accessed, and which database model fits? |
| Chapters 14–15 | Database indexes; caching, TTL, invalidation, and cache stampede | How can read performance improve without creating unacceptable consistency problems? |
| Chapters 16–17 | Replication, replication lag, backups; sharding, shard keys, hot shards, and consistent hashing | How do we scale reads, improve availability, and eventually distribute data? |
| Chapter 18 | End-to-end review of the evolving photo-sharing architecture | How do the previously introduced components work together? |

## Key engineering notes and takeaways

### 1. Start with requirements, not technology
Before drawing an architecture, clarify:
- How many users are expected, and how quickly is usage growing?
- Is the workload read-heavy or write-heavy?
- Which data must never be lost, and what temporary inaccuracies are acceptable?
- What latency is acceptable for each user action?
- What is the cost constraint?

These answers determine which components are justified. For example, a read-heavy photo feed may justify caching and read replicas, while uploaded photos require strong durability.

### 2. Every solution introduces a trade-off
- A load balancer distributes traffic, but it also becomes another component that must be made reliable.
- A cache reduces database reads, but cached data can become stale.
- Replicas can distribute reads and support failover, but they may lag behind the primary.
- Microservices allow independent scaling, but introduce network calls, deployment, and operational complexity.
- Sharding distributes data across machines, but makes data placement and cross-shard operations more complex.

### 3. Match the design level to the question
- **HLD:** major components, request/data flow, scaling, and system-level trade-offs.
- **LLD:** classes, functions, objects, and data structures within a specific component or feature.

In an interview, establish the expected level before going deep into implementation details.

### 4. Scale deliberately
- Vertical scaling increases the resources of one machine.
- Horizontal scaling adds machines and distributes work.
- A monolith is often a reasonable starting point. Splitting into microservices should be driven by a concrete need, such as independent scaling or team ownership—not by fashion.
- Sharding should be introduced only when a single database machine can no longer hold or serve the required data.

### 5. Data placement and consistency matter
- Stateless application servers can serve requests independently when shared state, such as sessions, is stored outside individual servers.
- Indexes improve selected query patterns but add storage and write-maintenance overhead.
- Cache TTL bounds how long an entry may remain cached, but TTL alone does not guarantee immediate consistency.
- Replication is not a substitute for backups: destructive changes can be copied to replicas.
- A shard key affects data distribution and load balance. A poor choice can create hot shards.
- Consistent hashing reduces the amount of data that must move when the number of shards changes.

## Hands-on implementation

The following labs were completed in practice and are documented separately. Each lab folder contains a README describing the setup, actions, observations, and lessons learned. Original screenshots can be added to its `screenshots/` folder.

| Lab | Practical work | Evidence / observations |
|---|---|---|
| PostgreSQL Indexing | Used `EXPLAIN ANALYZE`, inspected the query plan, and created a B-tree index on `photos.user_id` | Compared the query plan and understood the benefit and maintenance cost of an index |
| Redis Caching | Enabled the cache, tested cache MISS/HIT, updated database data, invalidated a stale key, inspected TTL, and checked session keys | Observed Cache-Aside behavior, stale data, invalidation, TTL expiration, and shared session storage |
| PostgreSQL Streaming Replication | Verified primary/standby roles, tested write propagation and replication lag, confirmed standby read-only behavior, promoted a replica, and restored a backup | Observed asynchronous replication behavior, failover ordering, and why backups are still required |

### Lab environment note
These labs were performed in separate provided environments. Database schemas and container names are specific to each lab; commands from one lab should not be assumed to apply unchanged to another.

## Repository structure

```text
system-design-fundamentals/
│
├── README.md
│
├── 01-course-notes/
│   ├── README.md
│   └── chapter-map.md
│
├── 02-hands-on-labs/
│   ├── README.md
│   ├── postgresql-indexing/
│   │   ├── README.md
│   │   └── screenshots/
│   ├── redis-caching/
│   │   ├── README.md
│   │   └── screenshots/
│   └── postgresql-replication/
│       ├── README.md
│       └── screenshots/
│
└── .gitignore
```

## Screenshots and evidence

Screenshots are intentionally kept in the corresponding lab folder. Add only screenshots captured from your own completed lab sessions. The README files use numbered image placeholders; rename your screenshots to match those references or update the Markdown image paths.

## What this repository demonstrates

- Understanding of core system design concepts and their relationships.
- Ability to reason from requirements, workload characteristics, and constraints.
- Practical familiarity with PostgreSQL indexing, Redis caching, and PostgreSQL replication workflows.
- Awareness of performance, availability, durability, consistency, scalability, and operational trade-offs.

This repository is a record of course learning and hands-on practice. It does not claim production deployment or production-scale benchmarking.
