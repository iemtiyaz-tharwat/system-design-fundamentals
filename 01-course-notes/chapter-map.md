# Chapter Map — System Design Fundamentals

This chapter map follows the supplied course transcript. The course uses a photo-sharing application to introduce each concept in context.

## Introduction — What is System Design?
System design is the skill of choosing components and placing them appropriately to solve a software problem. The course emphasizes evolving a real application and understanding why each component is needed.

**Key note:** Do not collect technologies without a problem to solve. Start from the system's requirements and constraints.

## Before Chapter 1 — What Is a Server and Where Does Code Live?
A server is a computer in a data center that responds to application requests. A simple initial deployment may place the web application, database, and uploaded photos on one server.

**Key note:** A single-server setup is often a sensible starting point because it is simple to build and operate. Its limitations become visible as traffic and reliability requirements grow.

## Chapter 1 — Failure #1: CPU and RAM Run Out (Load Balancer)
As concurrent traffic grows, one server may run out of CPU or memory. Adding application servers distributes work, while a load balancer directs incoming requests among them.

**Key note:** More servers require a traffic-distribution mechanism. The load balancer itself becomes an important component whose availability matters.

## Chapter 2 — Failure #2: Database Overloaded (Caching)
Repeated requests for popular content cause the database to perform similar work many times. A cache stores frequently requested results in faster memory.

**Key note:** Caching is justified by repeated access patterns; it is not an automatic requirement for every application.

## Chapter 3 — Failure #3: The Machine Dies (Replication and Backups)
A machine failure can make the application unavailable and put data at risk. The course introduces database replicas and external object storage such as S3 for uploaded files.

**Key note:** Replication and backups solve different problems. Replicas copy changes—including accidental destructive changes—so independent backups are still necessary.

## Chapter 4 — HLD vs. LLD
- **High-Level Design:** major system components, their relationships, and request/data flow.
- **Low-Level Design:** the internal design of a feature or component, including functions, classes, and data structures.

**Interview note:** Confirm the expected design level. Avoid answering a low-level question with a broad infrastructure diagram, or a high-level question with implementation details.

## Chapter 5 — Functional vs. Non-Functional Requirements
Functional requirements describe what the application does, such as sign-up, photo upload, following users, feeds, likes, and comments. Non-functional requirements describe qualities such as latency, durability, scalability, availability, and cost.

**Key note:** Components should be justified by non-functional requirements. These requirements can conflict—for example, higher availability may require extra infrastructure and cost.

## Chapter 6 — Five Questions Before You Design Anything
The course asks:
1. How many users are expected, and how quickly are they growing?
2. Is the workload read-heavy or write-heavy?
3. Which data must never be lost, and what can tolerate temporary inaccuracy?
4. How much latency can each operation tolerate?
5. What is the cost constraint?

**Key note:** The right design is not the one with the most components. It is the least costly design that satisfies the actual requirements.

## Chapter 7 — Monolith vs. Microservices (When to Split)
A monolith keeps application functionality in one deployable application. Microservices split functionality into independently deployable services. The course discusses the ability to scale one heavily used part independently and the complexity introduced by service boundaries.

**Key note:** Start simple when appropriate. Split services when independent scaling or clear ownership justifies the additional operational and communication complexity.

## Chapter 8 — Vertical vs. Horizontal Scaling
- **Vertical scaling:** increase the resources of a machine.
- **Horizontal scaling:** add machines and distribute the workload.

**Key note:** Scaling choices depend on workload, capacity limits, and the cost/complexity of distributing work.

## Chapter 9 — How a Request Actually Travels
The course traces the request through the application architecture and the components that process it.

**Key note:** Be able to explain the path of a request and where routing, application logic, cache, and database access occur—not merely name the components.

## Chapter 10 — Load Balancer: Health Checks and Distribution
The load balancer distributes requests and uses health checks to avoid sending traffic to unhealthy application servers. The course also discusses distribution decisions based on server condition/load.

**Key note:** Load balancing is not only splitting traffic evenly; the system must account for whether a destination is healthy and able to serve requests.

## Chapter 11 — Stateless vs. Stateful
A stateful server keeps relevant user state locally. With multiple application servers, a later request may reach a different server that does not have the local session. A stateless application server relies on shared external storage for state such as sessions.

**Key note:** Shared session storage allows any healthy application server to handle a user's request, supporting horizontal scaling.

## Chapter 12 — Data Modeling: Identifying Access Patterns
The course emphasizes understanding how application data is accessed before deciding how to model and store it.

**Key note:** Data modeling should reflect the operations the application needs to perform. Start by identifying access patterns rather than designing tables or collections in isolation.

## Chapter 13 — SQL vs. NoSQL
The course compares relational data and structured relationships with NoSQL use cases involving flexible or unstructured data and large-scale distribution. In the photo app example, structured entities such as users, photos, likes, comments, and follows are considered separately from data such as preferences and user behavior.

**Key note:** The choice should follow the data model, access patterns, consistency needs, and scaling requirements—not popularity of a database product.

## Chapter 14 — Database Indexes
Indexes help a database locate rows for selected queries without scanning the entire table. The course discusses the role of indexes in improving query performance and the need to maintain index entries as data changes.

**Key note:** Indexes improve reads for matching access patterns but consume storage and add overhead to writes. Use query plans to verify whether an index helps.

## Chapter 15 — Caching
The course covers caching frequently accessed data, stale values, TTL (time to live), cache invalidation, and cache stampede when many requests attempt to refill an expired popular entry. It also discusses adding randomness to TTLs to avoid synchronized expirations.

**Key note:** TTL limits how long a cached value remains, but does not guarantee immediate consistency. Choose expiration and invalidation behavior according to how stale the data may safely become.

## Chapter 16 — Replication
A primary database accepts writes while replicas maintain copies and can serve reads. The course introduces replication lag and the fact that replicas may temporarily be behind the primary. It also explains why replication does not replace backups.

**Key note:** Decide which reads can tolerate stale data. Replicas improve read capacity and can support availability, but they do not guarantee zero lag or protect against every logical data-loss event.

## Chapter 17 — Sharding
Sharding divides a large dataset across multiple database machines. A shard key determines where a record is placed. The course discusses hot shards and the data movement caused by changing the shard count with a simple modulo-based distribution. Consistent hashing is introduced as a way to reduce the amount of data that must move when adding shards.

**Key note:** Choose a shard key that distributes load well. Sharding adds substantial complexity and should be delayed until a single database machine is no longer sufficient.

## Chapter 18 — The Design We Made So Far
The course revisits the complete architecture: a load balancer routes requests to stateless application servers; sessions are stored in shared Redis; cache holds hot data; PostgreSQL stores structured data and uses indexes; a primary handles writes while replicas serve reads; MongoDB stores flexible/unstructured information such as preferences and behavior; sharding is an option when the data exceeds one machine's capacity.

**Key note:** The architecture is the result of earlier requirements and trade-offs. Each component has a reason to exist and a cost to manage.

---

## Interview reminders from the course

- State whether you are answering at HLD or LLD level.
- Ask clarifying questions before drawing an architecture.
- Tie every major component to a requirement.
- Explain trade-offs and failure modes, not only the happy path.
- Avoid introducing complexity before the system needs it.
