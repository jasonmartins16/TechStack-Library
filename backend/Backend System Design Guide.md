# Backend System Design: Interview Study Guide

*150 subtopics across 10 categories for Senior Backend / SDE-2 / SDE-3 interviews. Each entry gives the core idea, the trade-off interviewers probe, and what to say out loud.*

## 01. Backend Architecture

**Monolithic Architecture.** One deployable unit with a shared codebase and database. Simple to build, test, and debug, with no network hops; scaling is all-or-nothing and large teams step on each other. The right default for early products.

**Microservices Architecture.** Independently deployable services organized around business capabilities, each owning its data. Gains team autonomy and targeted scaling; costs network latency, distributed failures, data consistency, and operational overhead. Justify with team size and scale, not fashion.

**Service-Oriented Architecture (SOA).** Coarse-grained services shared across the enterprise, often via an enterprise service bus and SOAP. Microservices are a lighter, decentralized evolution: smarter endpoints, dumb pipes.

**Event-Driven Architecture.** Components communicate by publishing and reacting to events instead of direct calls. Gives loose coupling and easy fan-out; makes flow tracing, ordering, and eventual consistency harder.

**Layered Architecture.** Presentation, business logic, and data access layers with downward-only dependencies. Easy to understand; risks anemic domain models and leaky layers when the database dictates the design.

**Clean Architecture.** Concentric rings where dependencies point inward: entities, use cases, interface adapters, frameworks. Business rules stay independent of frameworks and databases, which boosts testability at the cost of boilerplate.

**Domain-Driven Design (DDD).** Model software around the business domain: ubiquitous language, bounded contexts, aggregates, entities, value objects, and domain events. Bounded contexts are the natural seams for microservices.

**Hexagonal Architecture.** Ports and adapters: the core defines ports (interfaces), and adapters (HTTP, DB, queue) plug in. Lets you swap infrastructure and test the core with fakes.

**API Gateway Pattern.** A single entry point that handles routing, authentication, rate limiting, TLS termination, and request aggregation. Simplifies clients; risks becoming a bottleneck or single point of failure, so keep it thin and highly available.

&#91;embedded content: API gateway and microservices · 3 services, each with its own database\]

The gateway authenticates and routes each request; every service owns its database.

**Backend for Frontend (BFF).** A dedicated backend per client type (web, mobile) that shapes data for that experience. Reduces over-fetching and client logic; adds more services to maintain.

**Service Discovery.** How services find each other's changing addresses: client-side (client queries a registry) or server-side (load balancer or DNS). Tools: Consul, Eureka, Kubernetes DNS. Needs health checks and TTLs.

**Service Mesh.** A sidecar proxy layer (Istio, Linkerd) handling mTLS, retries, timeouts, traffic shifting, and telemetry outside application code. Powerful but adds latency, resource cost, and operational complexity.

**Multi-Tenant Architecture.** One system serving many customers. Isolation models: shared schema with a tenant ID, schema per tenant, database per tenant. Trade off cost against isolation, noisy-neighbor risk, and compliance.

**Modular Monolith.** One deployable with strictly enforced internal module boundaries. Delivers most of microservices' organizational benefits without distributed-system costs, and is a safe stepping stone to splitting later.

**Distributed System Fundamentals.** Networks fail, latency is non-zero, clocks drift, and nodes crash independently. Design for partial failure with timeouts, retries, idempotency, replication, and clear consistency choices.

## 02. Database Design & Management

**SQL vs NoSQL.** SQL gives relations, joins, transactions, and a strong schema; NoSQL families (key-value, document, wide-column, graph) trade some of that for flexible schemas and horizontal scale. Choose by access patterns, consistency needs, and scale, not hype.

**Relational Database Design.** Model entities, relationships (1:1, 1:N, M:N via join tables), keys, and constraints from requirements. Use foreign keys and constraints to push integrity into the database.

**Database Normalization.** Remove redundancy through normal forms (1NF, 2NF, 3NF, BCNF). Gives consistency and smaller writes; costs more joins on reads.

**Database Denormalization.** Deliberately duplicate data to speed reads and avoid joins (summary columns, embedded documents). Faster reads, but you must keep copies consistent.

**Indexing Strategies.** B-tree indexes speed lookups and range queries at the cost of write overhead and storage. Index columns used in WHERE, JOIN, and ORDER BY; check selectivity and use `EXPLAIN` to confirm usage.

**Composite Indexes.** Multi-column indexes follow the leftmost-prefix rule, so column order matters: equality columns first, then range, then sort. A covering index can answer a query without touching the table.

**Database Partitioning.** Split a large table into smaller parts inside one database (range, list, hash). Improves query pruning and maintenance such as dropping old partitions; the partition key choice is critical.

**Sharding.** Horizontal partitioning across multiple database servers. Scales writes and storage; adds cross-shard joins and transactions, rebalancing pain, and hot shards. Choose shard keys for even distribution and locality.

**Replication.** Copy data to other nodes for availability and read scaling. Synchronous replication prevents data loss but adds latency; asynchronous is faster but can lose recent writes and serve stale reads.

**Master-Slave Architecture.** One primary accepts writes and replicas serve reads (now often called primary-replica). Simple read scaling and failover; watch replication lag and read-your-writes problems. Multi-primary adds conflict resolution.

**ACID Properties.** Atomicity, Consistency, Isolation, Durability. Know isolation levels (read committed, repeatable read, serializable) and anomalies: dirty, non-repeatable, phantom reads.

**CAP Theorem.** During a network partition, a distributed system must choose consistency or availability. In practice, systems tune trade-offs per operation; also mention PACELC (latency vs consistency when there is no partition).

**Database Transactions.** Group operations into an atomic unit with commit and rollback. Keep them short to reduce lock contention, understand deadlocks, and choose optimistic (version checks) vs pessimistic (locks) concurrency.

**Connection Pooling.** Reuse a bounded set of database connections instead of opening one per request. Size the pool against database limits and app concurrency; PgBouncer or ProxySQL helps when many app instances exist.

**Database Migration Strategies.** Use versioned migrations (Flyway, Alembic) and the expand-contract pattern for zero downtime: add new columns, dual-write, backfill, switch reads, then remove old ones. Avoid long locks and always have a rollback plan.

## 03. API Design & Communication

**REST API Design.** Resource-oriented URLs, proper HTTP verbs and status codes, statelessness, and cacheability. Keep naming consistent and use HATEOAS only where it earns its keep.

**GraphQL.** Clients ask for exactly the fields they need from a typed schema. Solves over- and under-fetching; needs care with N+1 resolvers (DataLoader), query depth and cost limits, and caching.

**gRPC.** Binary RPC over HTTP/2 with Protocol Buffers: fast, strongly typed, supports streaming and code generation. Ideal for internal service-to-service calls; weaker browser support and harder to debug by eye.

**SOAP.** XML-based protocol with WSDL contracts and WS-\* standards. Verbose and heavy, but still found in enterprise and banking integrations that need formal contracts.

**API Versioning.** URL (`/v1`), header, or media-type versioning. Prefer backward-compatible, additive changes, deprecate with clear timelines, and avoid breaking existing clients.

**API Gateway.** Central layer for routing, auth, rate limiting, request transformation, and analytics (Kong, AWS API Gateway). Keep business logic out of it.

**Rate Limiting.** Protect services from abuse and overload. Algorithms: fixed window, sliding window, token bucket, leaky bucket. Enforce per user, key, or IP, using a shared store like Redis in distributed setups, and return `429` with `Retry-After`.

**Pagination Strategies.** Offset (simple, but drifts and gets slow on deep pages), cursor/keyset (stable and fast, no random jumps), and page tokens. Prefer cursors for large or changing datasets.

**Idempotency.** Repeating a request yields the same effect. Use idempotency keys for POSTs such as payments, store the first result keyed by the token, and make consumers safe against duplicates.

**Request Validation.** Validate schema, types, ranges, and business rules at the edge, and fail fast with clear `400/422` errors. Never trust client input; validate again deeper where it matters.

**Error Handling & Status Codes.** Use a consistent error envelope (code, message, details, request ID). Map failures correctly: 400, 401, 403, 404, 409, 422, 429, 500, 503. Never leak internals.

**WebSockets.** Persistent, full-duplex channel for real-time two-way messaging. Needs connection state management, heartbeats, auth, and a pub/sub layer to scale across servers.

**Server-Sent Events (SSE).** One-way streaming from server to client over plain HTTP, with auto-reconnect. Simpler than WebSockets for feeds, notifications, and token streaming.

**Long Polling.** The client holds a request open until data is ready, then re-requests. Works everywhere as a fallback; costs more connections and latency than WebSockets or SSE.

**API Documentation (OpenAPI/Swagger).** Machine-readable contracts enable generated docs, SDKs, mocks, and contract tests. Keep the spec the source of truth and validate it in CI.

## 04. Caching Architecture

**Caching Fundamentals.** Store frequently read data closer to the consumer to cut latency and load. Key metrics are hit ratio, latency, and memory cost; the hard parts are invalidation and consistency.

**Client-Side vs Server-Side Caching.** Client/browser caching saves round trips (HTTP cache headers); server-side caching saves compute and database load and is shared across users. Layer them.

**In-Memory Caching.** Process-local caches (e.g., Caffeine, LRU maps) are the fastest but are not shared and can diverge between instances. Good for small, hot, read-mostly data.

**Redis.** In-memory store with rich types (strings, hashes, lists, sets, sorted sets, streams), persistence options, replication, and clustering. Used for caching, sessions, rate limiting, leaderboards, locks, and pub/sub. Single-threaded command execution keeps operations atomic.

**Memcached.** Simple, multi-threaded, in-memory key-value cache with no persistence or rich types. Great for plain object caching at high throughput; Redis wins when you need data structures or durability.

**Cache-Aside Pattern.** App checks the cache, on a miss loads from the database and populates the cache. Most common pattern; risks stale data and stampedes, and the app owns cache logic.

&#91;embedded content: cache-aside sequence · 5 steps\]

On a hit the flow ends at step 2; on a miss the application refills the cache.

**Read-Through Cache.** The cache itself loads from the database on a miss, simplifying application code. Needs a cache provider that supports loaders; first request is still slow.

**Write-Through Cache.** Writes go to the cache and database together, keeping them consistent. Slower writes, and you may cache data that is never read.

**Write-Behind Cache.** Writes go to the cache and are flushed to the database asynchronously. Very fast writes and batching, but risk data loss if the cache fails before flushing.

**Cache Invalidation.** Keep the cache correct after writes: TTLs, explicit deletes or updates on write, event-driven invalidation, and versioned keys. Deleting on write is usually safer than updating in place.

**TTL & Eviction Policies.** TTL bounds staleness; eviction (LRU, LFU, FIFO, random) decides what to drop when memory is full. Match policy to access patterns and add jitter to TTLs.

**Distributed Caching.** Spread cache across nodes using consistent hashing for partitioning and replicas for availability. Handle node failure, rebalancing, and hot keys.

**CDN Caching.** Cache static (and some dynamic) responses at edge locations. Control with `Cache-Control`, cache keys, purge APIs, and content-hashed filenames.

**Cache Stampede.** Many requests hit the database at once when a hot key expires. Mitigate with request coalescing or locks, probabilistic early refresh, TTL jitter, and serving stale while revalidating.

**Cache Consistency.** Caches and databases can disagree. Accept eventual consistency where possible, shorten TTLs for critical data, invalidate on write, and read from the primary for must-be-fresh paths.

## 05. Distributed Systems & Scalability

**Horizontal vs Vertical Scaling.** Vertical adds resources to one machine (simple, capped, single point of failure); horizontal adds machines (elastic and resilient, but needs stateless design, load balancing, and data partitioning).

**Load Balancing.** Distribute traffic with round robin, least connections, or consistent hashing, with health checks. Know L4 vs L7, sticky sessions, and keeping the balancer itself redundant.

**Consistent Hashing.** Map keys and nodes onto a hash ring so adding or removing a node moves only a small fraction of keys. Virtual nodes even out load. Used in caches, sharded stores, and CDNs.

**CAP Theorem.** Under partition, choose consistency (CP: reject or wait) or availability (AP: serve possibly stale data). Name real examples: Zookeeper/HBase lean CP, Cassandra/Dynamo lean AP.

**Eventual Consistency.** Replicas converge if updates stop. Enables high availability and low latency; requires handling stale reads, conflicts, and sometimes CRDTs or read repair.

**Strong Consistency.** Every read sees the latest write (linearizability). Simpler for developers but costs latency and availability; achieved through consensus or synchronous replication.

**Distributed Transactions.** Atomic operations spanning services or databases. Hard and slow, so prefer designs that avoid them: keep related data together, or use sagas with compensation.

**Two-Phase Commit (2PC).** A coordinator asks participants to prepare, then commits if all agree. Guarantees atomicity but blocks if the coordinator fails and holds locks, so it scales poorly.

**Saga Pattern.** A sequence of local transactions with compensating actions on failure, coordinated by choreography (events) or orchestration (central coordinator). Gives eventual consistency; compensations must be idempotent and handle partial states.

&#91;embedded content: saga with compensation · order, stock, payment\]

If payment fails, each completed step is undone by a compensating step, in reverse order.

**Leader Election.** Choose one coordinator among nodes using consensus (Raft, Paxos) or tools like ZooKeeper, etcd, or lease-based locks. Handle split-brain with terms or fencing tokens.

**Distributed Locking.** Mutual exclusion across processes (Redis with TTL, ZooKeeper, etcd). Use lock expiry plus fencing tokens, because pauses and clock drift can make two holders believe they own the lock.

**Fault Tolerance.** Keep working through failures with redundancy, replication, health checks, failover, and graceful degradation. Define failure domains and test with chaos engineering.

**Circuit Breaker Pattern.** Stop calling a failing dependency after a threshold (closed, open, half-open states), fail fast or fall back, and probe for recovery. Prevents cascading failures.

&#91;embedded content: circuit breaker states · 3 states\]

Closed passes traffic; enough failures open it; after the wait, a few probe calls decide whether it closes.

**Bulkhead Pattern.** Isolate resources (thread pools, connection pools, queues) per dependency or tenant so one failure cannot exhaust everything.

**Retry & Backoff Strategies.** Retry transient failures with exponential backoff plus jitter, capped attempts, and idempotent operations. Use retry budgets to avoid retry storms.

## 06. Message Queues & Event-Driven Systems

**Message Queue Fundamentals.** Producers send messages to a broker, consumers process them asynchronously. Decouples services, smooths traffic spikes, and enables retries; adds latency, operational burden, and delivery-semantics decisions.

**Apache Kafka.** Distributed, partitioned, replicated commit log with high throughput and retention-based replay. Ordering is per partition; consumers track offsets. Great for streaming and event backbones; heavier to operate than a simple queue.

**RabbitMQ.** Broker with flexible routing (exchanges: direct, topic, fanout), acknowledgments, and per-message queues. Strong for task queues and complex routing; lower throughput than Kafka and no built-in long-term replay.

**AWS SQS.** Fully managed queue: Standard (at-least-once, best-effort ordering, near-unlimited throughput) and FIFO (ordering, deduplication, lower throughput). Visibility timeout and DLQs handle failures.

**Publish-Subscribe Pattern.** Publishers emit to topics; many subscribers receive independently. Enables fan-out and loose coupling; subscribers need their own cursor or queue to scale and recover.

**Event Streaming.** Treat events as an ordered, replayable stream processed continuously (Kafka Streams, Flink). Supports real-time analytics and rebuilding state; needs windowing, late-data, and state-management care.

**Event Sourcing.** Store state as an append-only sequence of events instead of current values. Gives full audit and replay; costs query complexity, snapshots, and event schema evolution.

**CQRS.** Separate write models from read models, often with different stores, synced via events. Scales reads and writes independently; introduces eventual consistency and extra complexity. Often paired with event sourcing.

**Dead Letter Queues (DLQ).** Park messages that repeatedly fail so they do not block the main flow. Add alerting, inspection tooling, and a safe redrive process.

**Message Ordering.** Global ordering does not scale; guarantee ordering per key by routing related messages to the same partition or queue. Parallel consumers and retries can still reorder, so design handlers tolerant of it.

**At-Least-Once Delivery.** Messages are never lost but may be delivered more than once (ack after processing). The common default; consumers must be idempotent.

**At-Most-Once Delivery.** Messages may be lost but are never duplicated (ack before processing or fire and forget). Acceptable for metrics or non-critical telemetry.

**Exactly-Once Processing.** True exactly-once delivery is impractical; achieve exactly-once effects through idempotent consumers, deduplication keys, or transactional writes (Kafka transactions within its ecosystem).

**Consumer Groups.** Consumers sharing a group split partitions so each message is handled by one member, enabling horizontal scaling. Parallelism is capped by partition count; rebalances pause consumption.

&#91;embedded content: Kafka topic and consumer group · 3 partitions, 2 consumers\]

Parallelism per group is capped by the partition count; extra consumers sit idle.

**Backpressure Handling.** Prevent fast producers from overwhelming slow consumers: bounded queues, pull-based consumption, rate limiting, load shedding, autoscaling on lag, and monitoring consumer lag.

## 07. Authentication & Backend Security

**Authentication vs Authorization.** Authentication verifies identity; authorization decides permitted actions. Enforce both server-side on every request, never relying on client checks.

**Session-Based Authentication.** Server stores session state and the client holds a session ID in a cookie. Easy revocation and server control; needs a shared session store (Redis) to scale and CSRF defenses.

**JWT Authentication.** Signed, self-contained tokens that enable stateless verification. Keep lifetimes short, validate signature, expiry, issuer, and audience, avoid sensitive payload data, and plan revocation (denylist or short expiry plus refresh).

**OAuth 2.0.** Delegated authorization via access tokens. Know Authorization Code with PKCE, Client Credentials for service-to-service, scopes, and why implicit and password flows are discouraged.

**OpenID Connect.** Identity layer on OAuth 2.0 adding ID tokens and a userinfo endpoint for login. OAuth says what an app may access; OIDC says who the user is.

**Role-Based Access Control (RBAC).** Permissions attach to roles and users get roles. Simple and auditable; can suffer role explosion and coarse granularity.

**Attribute-Based Access Control (ABAC).** Decisions evaluate attributes of user, resource, action, and context through policies. Fine-grained and flexible; harder to design, test, and audit than RBAC.

**Password Hashing (bcrypt/Argon2).** Use slow, salted, memory-hard algorithms (Argon2id preferred, bcrypt acceptable) with tuned cost. Never use plain hashes like SHA-256 for passwords; consider a pepper and breach checks.

**Refresh Token Rotation.** Issue a new refresh token on each use and invalidate the old one; detect reuse of an old token as theft and revoke the whole token family. Limits damage from leaked refresh tokens.

**API Key Management.** Generate high-entropy keys, store only hashes, scope and rotate them, support revocation, rate limit per key, and never put keys in URLs or logs.

**Encryption at Rest & In Transit.** TLS for transit (with mTLS between services where warranted); AES-based disk, database, or field-level encryption at rest, with keys managed in a KMS and rotated.

**SQL Injection.** Untrusted input altering queries. Prevent with parameterized queries or ORMs, least-privilege database accounts, and input validation; never concatenate strings into SQL.

**Cross-Site Scripting (XSS).** Injected script executes in a victim's browser. On the backend: output-encode by context, set CSP, sanitize stored HTML, and use HttpOnly cookies.

**CSRF Protection.** Prevent forged cross-site requests via SameSite cookies, anti-CSRF tokens, origin and referer checks, and not using GET for state changes.

**Secrets Management.** Keep secrets out of code and images; use Vault, AWS Secrets Manager, or Kubernetes secrets with encryption, short-lived credentials, rotation, least-privilege access, and audit logs.

## 08. Performance & Reliability

**Database Query Optimization.** Read `EXPLAIN` plans, add proper indexes, select only needed columns, avoid functions on indexed columns, batch operations, and fix slow queries found via slow-query logs.

**N+1 Query Problem.** One query for a list, then one per item. Fix with joins, eager loading, batching (`WHERE id IN (...)`), or DataLoader in GraphQL.

**Connection Pooling.** Reuse bounded connections to databases and upstream services. Right-size pools, set timeouts, and watch for pool exhaustion under slow queries.

**Asynchronous Processing.** Move slow or non-critical work (emails, reports, media processing) to queues and workers, return fast with a status endpoint. Needs idempotency, retries, and progress tracking.

**Thread Pools.** Bounded worker threads reuse resources and limit concurrency. Size by workload: CPU-bound near core count, I/O-bound larger. Separate pools isolate slow dependencies.

**Non-Blocking I/O.** Event-loop models (Node.js, Netty, asyncio) handle many concurrent connections with few threads. Excellent for I/O-bound loads; a single blocking call can stall everything.

**Memory Management.** Understand heap vs stack, garbage collection pauses, leaks, and object pooling. Tune GC, set memory limits in containers, and watch for unbounded caches and queues.

**CPU Profiling.** Use profilers and flame graphs (pprof, async-profiler, py-spy) to find hot paths before optimizing. Profile in production-like conditions.

**Load Testing.** Simulate expected traffic (k6, JMeter, Locust) to validate latency and throughput against targets. Use realistic data and traffic mix; watch p95 and p99, not averages.

**Stress Testing.** Push beyond limits to find the breaking point and how the system degrades and recovers. Reveals bottlenecks, resource leaks, and failure modes.

**Rate Limiting & Throttling.** Protect capacity by capping request rates per client or globally, and shed or queue excess load. Prefer graceful rejection over collapse.

**Graceful Shutdown.** On SIGTERM, stop accepting new work, finish in-flight requests, drain connections and consumers, then exit within the orchestrator's grace period.

**Health Checks.** Liveness (restart if stuck), readiness (receive traffic only when ready), and startup probes. Keep them cheap and avoid making liveness depend on external services.

**Fault Isolation.** Contain failures with bulkheads, per-tenant limits, cell-based architecture, timeouts, and circuit breakers so a blast radius stays small.

**Performance Monitoring.** Track latency percentiles, throughput, error rate, saturation (the golden signals), plus dependency and queue metrics. Alert on SLO burn rather than raw thresholds.

## 09. DevOps, Deployment & Observability

**CI/CD Pipelines.** Automate build, test, security scan, and deploy on every change. Fast feedback, artifact immutability, environment promotion, and automated rollback make releases routine.

**Docker & Containerization.** Package apps and dependencies into portable images. Use small base images, multi-stage builds, non-root users, and pinned versions; containers share the host kernel and are not VMs.

**Kubernetes.** Orchestrates containers: pods, deployments, services, ingress, config maps, secrets, and controllers reconciling desired state. Know requests and limits, probes, and namespaces.

**Container Orchestration.** Scheduling, scaling, self-healing, service discovery, and rolling updates across a cluster (Kubernetes, ECS, Nomad). Weigh managed offerings against operational burden.

**Blue-Green Deployment.** Run two identical environments and switch traffic from old (blue) to new (green). Instant rollback; doubles infrastructure cost and needs careful database compatibility.

**Canary Deployment.** Release to a small percentage of traffic, watch metrics, then ramp up. Limits blast radius; needs good observability and automated analysis.

**Rolling Deployments.** Replace instances gradually. Resource-efficient with no downtime, but old and new versions run together, so APIs and schemas must be compatible.

**Infrastructure as Code.** Define infrastructure in versioned code (Terraform, CloudFormation, Pulumi) for reproducibility, review, and drift detection. Manage state securely and modularize.

**Horizontal Pod Autoscaling.** Kubernetes scales pod replicas on CPU, memory, or custom metrics (queue depth, RPS). Set sensible min/max, cooldowns, and resource requests; pair with cluster autoscaling.

**Centralized Logging.** Ship structured logs from all services to one searchable store (ELK, Loki, CloudWatch) with correlation IDs, consistent fields, retention policies, and PII scrubbing.

**Metrics & Monitoring.** Time-series metrics (Prometheus, Grafana) covering RED (rate, errors, duration) and USE (utilization, saturation, errors). Use dashboards for diagnosis and alerts for symptoms.

**Distributed Tracing.** Follow a request across services with trace and span IDs propagated in headers. Shows latency breakdowns and dependency maps (Jaeger, Tempo); sample to control cost.

**OpenTelemetry.** Vendor-neutral standard and SDKs for traces, metrics, and logs, with a collector to route data to any backend. Avoids lock-in and unifies instrumentation.

**Alerting & Incident Management.** Alert on user-impacting symptoms and SLO burn, avoid noisy pages, keep runbooks, define on-call rotation and severity levels, and run blameless postmortems.

**Disaster Recovery & Backup Strategies.** Define RPO and RTO, take automated tested backups (and point-in-time recovery), replicate across zones or regions, and rehearse failover. An untested backup is not a backup.

## 10. Real-World Backend System Design

*Use this framework for every problem: 1) clarify functional and non-functional requirements, 2) estimate scale (QPS, storage, bandwidth), 3) define APIs and data model, 4) draw the high-level architecture, 5) deep-dive bottlenecks (storage, caching, consistency), 6) cover failure modes, security, and trade-offs.*

**Design URL Shortener (Bitly).**

**Design WhatsApp Backend.**

**Design Instagram Backend.**

**Design YouTube Backend.**

**Design Netflix Backend.**

**Design Uber Backend.**

**Design Amazon E-commerce Backend.**

**Design Twitter/X Backend.**

**Design Notification Service.**

**Design Payment System.**

**Design Rate Limiter.**

**Design Distributed Job Scheduler.**

**Design File Storage System (Google Drive).**

**Design Search Engine.**

**Design Real-Time Chat System.**
