<br>

# System Design

A structured learning repository covering software fundamentals, backend architecture, traffic management, caching, messaging, API security, real-time communication, storage, and system design practice.

<br>

## Learning Roadmap

| Module | Folder | Lessons |
|---|---|---:|
| 01 | Fundamentals | 4 |
| 02 | Backend Architecture & Core System Components | 6 |
| 03 | Traffic Management and Request Routing | 4 |
| 04 | Caching and Content Delivery | 3 |
| 05 | Background Processing and Messaging | 5 |
| 06 | API Protection and Security | 4 |
| 07 | Real-Time Communication and Storage | 3 |
| 08 | Integration and System Design Practice | 5 |
| **Total** | **8 modules** | **34 lessons** |

<br>

## Repository Structure

```text
SystemDesign/
│
├── 01. Fundamentals/
│   ├── 01. Lesson 1 Understanding Application Components.md
│   ├── 02. Lesson 2 How Computers Communicate.md
│   ├── 03. Lesson 3 Operating Systems & Computer Fundamentals.md
│   └── 04. Lesson 4 Software Architecture Fundamentals.md
│
├── 02. Backend Architecture & Core System Components/
│   ├── 01. Lesson 1 Introduction to APIs.md
│   ├── 02. Lesson 2 HTTP Fundamentals for API Design.md
│   ├── 03. Lesson 3 REST API Design.md
│   ├── 04. Lesson 4 GraphQL.md
│   ├── 05. Lesson 5 gRPC & Protocol Buffers.md
│   └── 06. Lesson 6 Monolithic Architecture.md
│
├── 03. Traffic Management and Request Routing/
│   ├── 01. Lesson 1 Load Balancers.md
│   ├── 02. Lesson 2 Reverse Proxy & Nginx.md
│   ├── 03. Lesson 3 API Gateway.md
│   └── 04. Lesson 4 Service Communication Patterns.md
│
├── 04. Caching and Content Delivery/
│   ├── 01. Lesson 1 Caching Fundamentals.md
│   ├── 02. Lesson 2 Redis & Caching Strategies.md
│   └── 03. Lesson 3 CDN.md
│
├── 05. Background Processing and Messaging/
│   ├── 01. Lesson 1 Background Job Processing.md
│   ├── 02. Lesson 2 Message Queues.md
│   ├── 03. Lesson 3 Kafka Fundamentals.md
│   ├── 04. Lesson 4 Event Driven Architecture.md
│   └── 05. Lesson 5 Webhooks & Event Delivery.md
│
├── 06. API Protection and Security/
│   ├── 01. Lesson 1 Rate Limiting & Throttling.md
│   ├── 02. Lesson 2 Authentication Fundamentals.md
│   ├── 03. Lesson 3 Authorization & OAuth.md
│   └── 04. Lesson 4 API Security Fundamentals.md
│
├── 07. Real-Time Communication and Storage/
│   ├── 01. Lesson 1 WebSockets & Real Time Systems.md
│   ├── 02. Lesson 2 Object Storage & File Management.md
│   └── 03. Lesson 3 File Upload & Media Delivery Architecture.md
│
└── 08. Integration and System Design Practice/
    ├── 01. Lesson 1 Putting Components Together.md
    ├── 02. Lesson 2 Scalability & Performance Basics.md
    ├── 03. Lesson 3 Reliability & Failure Handling.md
    ├── 04. Lesson 4 Observability Fundamentals.md
    └── 05. Lesson 5 Architecture Tradeoffs & Design Decisions.md
```

<br>

## After Completing These Modules

Completing all eight modules gives you a foundation in software architecture, backend components, and the main concepts used in system design. However, understanding individual components is only one part of becoming a system designer.

The next step is to **combine those components to design complete systems**. You will practise turning a problem statement into requirements, choosing an architecture, designing data and communication flows, identifying bottlenecks, and explaining the trade-offs behind your decisions.

Do not treat the projects below as lessons to memorize. Treat each one as a design exercise. There can be several valid solutions, depending on the requirements and constraints.

### 1. Move From Learning Components to Designing Complete Systems

For each case study, work through the same design process:

1. **Understand the problem.** Describe what the system does and who uses it.
2. **Clarify the requirements.** Separate functional requirements from non-functional requirements.
3. **Set the scope.** Decide which features are essential for the first version and which can be left out.
4. **Estimate the scale.** Make reasonable estimates for users, requests, storage, bandwidth, and peak traffic.
5. **Define the interfaces.** Identify the important API endpoints, events, or communication contracts.
6. **Design the data model.** Identify the main entities, relationships, indexes, and data access patterns.
7. **Draw the high-level architecture.** Show clients, application services, databases, caches, queues, storage, and external dependencies where needed.
8. **Walk through important flows.** Explain what happens during the most important user actions.
9. **Plan for growth.** Identify likely bottlenecks and explain how the system could scale.
10. **Plan for failure.** Consider timeouts, retries, duplicate requests, unavailable services, data recovery, and graceful degradation.
11. **Review security.** Consider authentication, authorization, input validation, sensitive data, and abuse prevention.
12. **Explain the trade-offs.** Compare alternatives and justify why your chosen design fits the requirements.

Start with a simple design. Add components such as Redis, Kafka, microservices, or multiple regions only when you can explain which requirement justifies them.

### 2. Recommended System Design Case Studies

Work through these projects in roughly this order. The early projects introduce a smaller number of concepts. Later projects combine more components and involve more complex data flows.

#### Beginner Case Studies

| Project | What you will practise |
|---|---|
| URL Shortener | API design, unique ID generation, database indexes, redirects, caching, and read-heavy traffic |
| Rate Limiter | Request control, fixed and sliding windows, token bucket, Redis counters, and distributed limits |
| Pastebin or Notes Service | CRUD APIs, data modeling, expiration, access control, and storage design |
| Notification System | Background jobs, queues, retries, delivery status, preferences, and multiple notification channels |

#### Intermediate Case Studies

| Project | What you will practise |
|---|---|
| E-commerce Platform | Users, products, carts, inventory, orders, payments, caching, and asynchronous processing |
| Chat and Messaging System | WebSockets, message persistence, delivery status, presence, ordering, and reconnect handling |
| Social Media News Feed | Feed generation, fan-out strategies, ranking, caching, and high-volume reads |
| File Storage and Sharing System | Object storage, metadata, pre-signed URLs, permissions, uploads, and CDN delivery |
| Ticket Booking System | Inventory reservation, concurrency, temporary holds, payment coordination, and overselling prevention |

#### Advanced Case Studies

| Project | What you will practise |
|---|---|
| Video Streaming Platform | Media uploads, transcoding, object storage, CDN, adaptive streaming, and high-bandwidth delivery |
| Ride-Hailing or Location Tracking System | Geospatial queries, live location updates, matching, event processing, and real-time communication |
| Distributed Search System | Indexing pipelines, query processing, ranking, sharding, and index updates |
| Large-Scale Analytics Platform | Event ingestion, stream or batch processing, data storage, aggregation, and reporting |

You do not need to design every project perfectly on the first attempt. Revisit earlier designs after learning new concepts and improve them.

### 3. What to Produce for Every Case Study

Keep a design document for each project. It should contain:

- **Problem statement:** A short description of the system and its users.
- **Requirements:** Functional and non-functional requirements.
- **Assumptions and scope:** Expected scale, constraints, and excluded features.
- **Capacity estimates:** Approximate request rates, storage needs, and bandwidth where relevant.
- **API design:** Main endpoints, request and response examples, or event contracts.
- **Data model:** Tables or collections, relationships, indexes, and important queries.
- **Architecture diagram:** The major components and how they connect.
- **Key flows:** Step-by-step request, event, payment, upload, or delivery flows.
- **Scaling plan:** How the design handles increasing traffic or data volume.
- **Reliability plan:** Failure scenarios, retries, timeouts, idempotency, backups, and recovery.
- **Security plan:** Authentication, authorization, validation, privacy, and abuse protection.
- **Trade-off analysis:** Alternatives considered, benefits, disadvantages, and reasons for the final choice.

A design document does not need to be extremely long. It needs to make your reasoning clear.

### 4. Deepen Your Distributed Systems Knowledge

After you have completed several case studies, study the deeper concepts that explain how large distributed systems coordinate and recover from failures.

Recommended topics:

1. Distributed systems fundamentals and partial failure.
2. Consistency models and read/write guarantees.
3. CAP theorem and the practical impact of network partitions.
4. Replication, leader-follower systems, and failover.
5. Sharding, partition keys, and data distribution.
6. Consistent hashing and rebalancing.
7. Distributed locks and coordination.
8. Consensus concepts, including Raft and Paxos.
9. Distributed transactions and the Saga pattern.
10. Idempotency, deduplication, and delivery guarantees.
11. Multi-region architecture and disaster recovery.
12. Time, ordering, and clock-related problems in distributed systems.

Study these topics alongside relevant projects. For example, learn concurrency control while designing ticket booking, and learn replication and consistency while designing a distributed database-backed service.

### 5. Learn How Systems Are Deployed and Operated

A system design is incomplete if it only describes how components work when everything is healthy. You should also understand how an application is deployed, monitored, secured, and maintained.

Recommended practical skills:

- **Linux and command-line basics:** Processes, files, permissions, networking tools, and service logs.
- **Docker:** Build images and run applications and dependencies in containers.
- **CI/CD:** Understand automated testing, builds, deployments, and rollback.
- **Cloud fundamentals:** Learn core compute, networking, database, storage, and identity services from one cloud provider.
- **Infrastructure as Code:** Understand how infrastructure configuration can be versioned and repeated.
- **Kubernetes:** Learn container orchestration after you understand containers and basic deployment.
- **Monitoring and alerting:** Track service health, latency, errors, traffic, and resource usage.
- **Load testing:** Test how an application behaves under normal, peak, and excessive traffic.
- **Incident response:** Practise diagnosing failures and recovering safely.
- **Cost management:** Understand how architecture choices affect infrastructure and operational costs.

You do not need to master every cloud provider or tool. Learn the underlying concepts and become comfortable with one practical toolchain.

### 6. Build a Portfolio Project

After practising smaller case studies, choose one project and develop it beyond diagrams. The e-commerce platform is a useful capstone because it combines many topics from this repository.

A possible scope:

- User registration and login.
- Product listing and product details.
- Search and filtering.
- Shopping cart.
- Order creation and order history.
- Simulated payment workflow.
- Background email or notification processing.
- Product image uploads.
- Administrative product management.

Build it incrementally. Begin with a working modular backend and database. Then add caching, background processing, object storage, and other components when the requirements call for them.

For the project, keep:

- Source code and setup instructions.
- Architecture and data-flow diagrams.
- API documentation.
- Database schema.
- Tests for important behavior.
- Deployment instructions.
- Monitoring and failure-handling notes.
- A short explanation of major architecture decisions.

A smaller, working, well-explained project is more useful than an unfinished system with many technologies added without a clear purpose.

### 7. Prepare for System Design Interviews

If your goal includes interviews, practise explaining your decisions out loud rather than only writing notes.

For each practice interview:

1. Spend the opening part clarifying the problem and requirements.
2. State assumptions and define the scope.
3. Estimate the expected scale.
4. Propose a high-level design before discussing implementation details.
5. Explain the data model and important APIs.
6. Walk through one or two critical flows.
7. Identify bottlenecks and failure scenarios.
8. Discuss alternatives and trade-offs.
9. Summarize the design and its limitations.

After each practice session, review:

- Did you clarify the requirements before choosing technology?
- Did you identify the most important read and write paths?
- Did you explain why each major component exists?
- Did you consider security and failure handling?
- Did you avoid adding complexity without a requirement?
- Could another engineer understand your diagrams and reasoning?

Practise with time limits gradually. First aim for a clear, complete design; then work on speed and depth.

### 8. Suggested Order for Your Next Learning Stage

A practical sequence after this repository is:

| Step | Focus | Suggested outcome |
|---|---|---|
| 1 | URL Shortener | Complete a first end-to-end design document |
| 2 | Rate Limiter | Practise algorithms, Redis, and distributed request control |
| 3 | Notification System | Practise queues, retries, and delivery guarantees |
| 4 | E-commerce Platform | Combine APIs, databases, caching, payments, and background jobs |
| 5 | Chat System | Practise WebSockets, persistence, ordering, and real-time scaling |
| 6 | Ticket Booking System | Practise concurrency, reservations, and consistency |
| 7 | Advanced Distributed Systems | Study coordination, replication, sharding, and multi-region design |
| 8 | Production Capstone | Build, deploy, test, monitor, and document one complete project |
| 9 | Mock Interviews | Practise explaining designs independently under time limits |

### 9. Completion Checklist

Use this checklist to evaluate whether you are applying the material rather than only recognizing terminology.

- [ ] I can clarify requirements and define a sensible project scope.
- [ ] I can estimate basic traffic, storage, and bandwidth.
- [ ] I can design APIs and data models for a new problem.
- [ ] I can draw and explain a high-level architecture.
- [ ] I can describe the important request and event flows.
- [ ] I can identify likely bottlenecks and scaling options.
- [ ] I can explain caching and data consistency choices.
- [ ] I can design background processing with retries and idempotency.
- [ ] I can identify security and authorization requirements.
- [ ] I can reason about failures, recovery, and graceful degradation.
- [ ] I can compare alternatives and explain architecture trade-offs.
- [ ] I have completed several end-to-end case study documents.
- [ ] I have built or substantially implemented at least one portfolio project.
- [ ] I can present a system design clearly without relying on prepared notes.

**The goal after these modules is not to know every technology. It is to become capable of analysing a problem, choosing suitable building blocks, explaining the trade-offs, and evolving the design as the system grows.**

## Learning Goal

The goal of this repository is to help you progress from understanding individual software components to designing complete systems.

By the end, aim to be able to:

- Explain how common backend and infrastructure components work.
- Choose suitable components for a given set of requirements.
- Design APIs and data models.
- Describe request flows and asynchronous workflows.
- Identify performance bottlenecks and failure points.
- Explain scalability, reliability, security, and observability concerns.
- Communicate architecture decisions and trade-offs clearly.
