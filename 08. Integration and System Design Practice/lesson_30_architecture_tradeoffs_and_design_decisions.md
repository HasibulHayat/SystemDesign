# Lesson 30: Architecture Trade-offs and Design Decisions

## 1. What You Will Learn

This is the final lesson of Phase 2.

You have studied many system design components:

- APIs, HTTP, REST, GraphQL, and gRPC.
- Monoliths, load balancers, reverse proxies, and API gateways.
- Caching, Redis, and CDNs.
- Background jobs, message queues, Kafka, and event-driven architecture.
- Authentication, authorization, and API security.
- WebSockets, object storage, and media delivery.
- Scalability, reliability, and observability.

Now comes one of the most important skills in system design: deciding what to use, what not to use, and why.

There is rarely one perfect architecture. Every design has advantages, disadvantages, costs, and risks.

By the end of this lesson, you should be able to:

- Explain what an architecture trade-off is.
- Compare common design choices.
- Choose between a monolith and microservices.
- Choose between synchronous and asynchronous communication.
- Evaluate consistency, availability, latency, and complexity.
- Think about cost and operational effort.
- Explain decisions clearly in a system design interview.
- Present a design with assumptions, alternatives, and trade-offs.

<br>

## 2. What Is a Trade-off?

A trade-off happens when improving one quality or property makes another quality harder to achieve.

For example, caching can make an application faster, but cached data may become stale.

You gain performance, but take on a consistency and invalidation problem.

Another example: microservices can allow teams to deploy and scale components independently, but they introduce network communication, distributed failures, and operational complexity.

You gain independence, but take on more coordination and infrastructure work.

| Design choice | Benefit | Cost or risk |
|---|---|---|
| Add caching | Faster reads, less database load | Stale data and invalidation complexity |
| Use microservices | Independent deployment and scaling | Network and operational complexity |
| Use synchronous calls | Immediate response and simpler request flow | Caller depends on downstream availability |
| Use asynchronous jobs | Decoupling and better handling of bursts | Delayed results and eventual consistency |
| Add replicas | Better read capacity or availability | Replication lag and failover complexity |
| Use strong consistency | More predictable reads | May increase latency or reduce availability during failures |

A good system designer does not simply list technologies. They explain why a choice fits the requirements and what it costs.

<br>

## 3. Start With Requirements, Not Technology

Suppose someone asks:

"Should we use Kafka?"

That is not enough information to make a good decision.

First ask:

- What problem are we solving?
- How many events are produced?
- How quickly must consumers receive them?
- Do we need replay?
- Do multiple independent consumers need the same events?
- How important is ordering?
- What is the team's ability to operate the technology?

The same principle applies to Redis, microservices, GraphQL, Kubernetes, and every other technology.

### Functional requirements

These describe what the system must do.

For an e-commerce application:

- Customers can browse products.
- Customers can create orders.
- Customers can pay.
- Sellers can upload product images.
- Customers receive notifications.

### Non-functional requirements

These describe qualities the system should provide.

Examples:

- Low latency.
- High availability.
- Data durability.
- Security.
- Scalability.
- Maintainability.
- Cost efficiency.

The requirements determine which trade-offs matter.

<br>

## 4. Monolith vs. Microservices

This is one of the most common architecture decisions.

### Monolith

A monolith is an application deployed as one unit. It can still contain well-separated internal modules.

```text
+----------------------------------+
|         One Application          |
|                                  |
|  +---------+  +---------------+ |
|  | Users   |  | Products      | |
|  +---------+  +---------------+ |
|                                  |
|  +---------+  +---------------+ |
|  | Orders  |  | Notifications | |
|  +---------+  +---------------+ |
+----------------------------------+
                 |
                 v
           +-----------+
           | Database  |
           +-----------+
```

Advantages:

- Simpler deployment.
- Easier local development.
- Function calls are often simpler than network calls.
- Easier to use one database transaction across modules.
- Fewer distributed-system failure modes.

Disadvantages:

- Independent scaling of modules is harder.
- A deployment may affect the whole application.
- Poorly structured code can become tightly coupled.
- Large teams may conflict over the same codebase and release process.

### Microservices

A microservices architecture separates application capabilities into independently deployed services.

```text
+-------------+   +-------------+   +-------------+
| User        |   | Product     |   | Order       |
| Service     |   | Service     |   | Service     |
+-------------+   +-------------+   +-------------+
      |                 |                 |
      v                 v                 v
  User DB           Product DB          Order DB
```

Advantages:

- Independent deployment.
- Independent scaling.
- Clearer ownership by teams.
- Services can evolve at different speeds.

Disadvantages:

- Network calls can fail.
- Distributed data consistency is harder.
- Monitoring and debugging are more complex.
- Deployment and infrastructure are more demanding.
- Service boundaries and API contracts need careful management.

### How to decide

| Situation | Possible choice |
|---|---|
| Small team and early product | Modular monolith |
| One codebase is easy to operate | Monolith |
| One workload needs independent scaling | Consider extracting that workload |
| Several teams need independent ownership and releases | Consider service boundaries |
| Strong cross-module transactions are common | A monolith may be simpler |
| Clear domain boundaries and mature operations | Microservices may be suitable |

A practical approach is to start with a modular monolith unless there is a strong reason to distribute the application. Keep module boundaries clear so that a future extraction is possible.

Microservices are not automatically more scalable, faster, or more reliable.

<br>

## 5. Synchronous vs. Asynchronous Communication

Another important decision is whether a caller should wait for the result.

### Synchronous communication

The caller sends a request and waits for a response.

```text
Client
  |
  | Request
  v
Service A
  |
  | Calls Service B
  v
Service B
  |
  | Response
  v
Service A
  |
  | Response
  v
Client
```

Advantages:

- The caller receives an immediate result.
- The request flow can be easy to understand.
- Suitable when the result is needed before continuing.

Disadvantages:

- The caller depends on downstream availability.
- Slow dependencies increase response time.
- Timeouts and retries need careful design.
- Long chains of synchronous calls can be fragile.

### Asynchronous communication

The caller sends work or an event and does not need to wait for the final processing result.

```text
Service A
   |
   | Publish message
   v
Message Broker
   |
   v
Worker / Service B
   |
   v
Process later
```

Advantages:

- Producers and consumers are more loosely coupled.
- Work can be buffered during traffic spikes.
- Slow tasks can happen outside the request.
- Consumers can scale independently.

Disadvantages:

- Results may be delayed.
- The system needs retry and duplicate-message handling.
- Eventual consistency may be visible.
- Debugging workflows across time can be harder.

### How to decide

| Requirement | Suitable approach |
|---|---|
| User needs an immediate answer | Synchronous |
| Work takes a long time | Often asynchronous |
| Email after order confirmation | Asynchronous |
| Validate a password during login | Synchronous |
| Generate a large report | Often asynchronous |
| Check a small amount of critical data before checkout | Usually synchronous, or use a carefully designed reservation workflow |

You can use both approaches in the same system.

<br>

## 6. REST vs. GraphQL vs. gRPC

These technologies solve related but different communication needs.

| Consideration | REST | GraphQL | gRPC |
|---|---|---|---|
| Common interface | Resource-oriented HTTP endpoints | Client-defined data query | Service methods |
| Payload | Commonly JSON | Commonly JSON | Commonly Protocol Buffers |
| Good fit | Public and web APIs | Flexible client data needs | Service-to-service communication |
| Browser support | Broad and direct | Broad with suitable clients | Often needs gRPC-Web or a gateway |
| Contract | HTTP API conventions and schemas | GraphQL schema | Protobuf service definition |
| Streaming | Usually separate patterns such as SSE or WebSockets | Subscription support depends on implementation | Built-in streaming patterns |

### How to decide

- Use REST when resource-oriented HTTP APIs are a natural fit and broad compatibility is important.
- Consider GraphQL when clients need flexible combinations of related data and the team can manage query complexity and authorization carefully.
- Consider gRPC for strongly defined service contracts, efficient binary serialization, and streaming between compatible services.

Do not choose a protocol just because it is newer or faster in a benchmark. Consider client support, team skills, debugging, versioning, and operational needs.

<br>

## 7. SQL vs. NoSQL

Choosing a database is a major design decision.

### Relational databases

Examples include PostgreSQL and MySQL.

They commonly provide:

- Tables and relationships.
- SQL queries.
- Constraints.
- Transactions.
- Strong relational modeling.

They are often a good fit for business data such as orders, payments, users, and inventory where relationships and transaction rules matter.

### NoSQL databases

NoSQL is a broad category that includes document, key-value, wide-column, and graph databases.

They may be useful when:

- The data model fits a specific NoSQL structure.
- The workload needs particular scaling characteristics.
- Flexible document storage is useful.
- Key-based access patterns are dominant.
- A specialized graph or wide-column query model is required.

### How to decide

| Requirement | Consider |
|---|---|
| Complex relationships and transactions | Relational database |
| Flexible document records | Document database |
| Very fast key-based access | Key-value store |
| Graph relationship traversal | Graph database |
| Large distributed write/read workloads with known access patterns | Suitable wide-column or distributed database |

Do not choose NoSQL simply because you expect high traffic. Relational databases can scale substantially when designed and operated well.

<br>

## 8. Strong Consistency vs. Eventual Consistency

Consistency describes what users can observe after data changes.

### Strong consistency

After a successful write, subsequent reads under the defined consistency model observe that write.

Example: after a customer changes a critical account setting, the next relevant read should show the new value.

### Eventual consistency

Different parts of the system may temporarily show different values, but they are expected to converge after updates propagate.

Example: after an order is confirmed, an analytics dashboard may update a few seconds later.

### How to decide

| Data or operation | Consistency need |
|---|---|
| Payment status | Strong correctness; verify authoritative result |
| Inventory reservation | Strong coordination or carefully designed concurrency control |
| Analytics dashboard | Eventual consistency is often acceptable |
| Search index update | Eventual consistency is often acceptable |
| Product recommendation data | Eventual consistency is often acceptable |
| User-facing profile update | Depends on whether immediate read-after-write behavior is required |

Do not treat eventual consistency as permission to lose data. The system still needs reliable event delivery, retries, reconciliation, and clear state transitions.

<br>

## 9. Availability vs. Consistency During Network Failures

Distributed systems can experience network partitions: two parts of a system cannot communicate reliably.

A common conceptual framework is the CAP theorem.

CAP describes a trade-off involving:

- **Consistency:** reads behave according to a single-copy consistency model.
- **Availability:** every request to a non-failing node receives a response.
- **Partition tolerance:** the system continues operating despite communication failures between parts of the system.

When a network partition occurs, a distributed data system cannot guarantee both full consistency and full availability for every operation under the CAP model.

In practice, systems make choices based on the operation and failure scenario.

For example:

- A payment operation may reject or delay a request rather than risk an incorrect result.
- A product-view counter may accept updates in a way that allows temporary divergence.
- A shopping recommendation service may return an older cached result.

CAP is not a rule that says a system can only ever have two of three properties in all circumstances. The trade-off becomes important when a partition occurs.

<br>

## 10. Caching vs. Reading Directly From the Database

Caching can improve performance, but it adds complexity.

### Without caching

```text
Client -> Application -> Database
```

Every request reads from the database.

Advantages:

- Fewer cache invalidation problems.
- Simpler data flow.
- Database reads reflect the database's consistency behavior.

Disadvantages:

- More database load.
- Repeated queries may increase latency.
- The database may become a bottleneck.

### With caching

```text
Client -> Application -> Cache
                         |
                         +--> hit: return cached data
                         |
                         +--> miss: read database and cache result
```

Advantages:

- Faster reads for cache hits.
- Reduced repeated database queries.
- Can help absorb read-heavy traffic.

Disadvantages:

- Cached data may be stale.
- Invalidation is difficult.
- Cache failures need fallback behavior.
- Cache memory and operations add cost.

### How to decide

Cache data when the performance or load benefit is meaningful and the application can tolerate or manage the freshness behavior.

Do not cache every database query by default.

<br>

## 11. Push vs. Pull

This decision appears in notifications, event delivery, and real-time systems.

### Pull

The client asks the server for updates.

Examples:

- Polling an API.
- A worker polling a queue.
- A scheduled process checking for new records.

Advantages:

- The client controls when it checks.
- The design can be simple.
- No persistent server-to-client connection is required.

Disadvantages:

- Updates may be delayed until the next poll.
- Repeated polling can waste resources.
- Frequent polling can create unnecessary traffic.

### Push

The server sends an update when an event occurs.

Examples:

- WebSockets.
- Server-Sent Events.
- Webhooks.
- Broker-based event delivery.

Advantages:

- Updates can arrive quickly.
- Avoids repeated polling when events are infrequent.
- Can be efficient for event-driven workflows.

Disadvantages:

- Connection or delivery management is required.
- Clients may disconnect.
- Delivery, retries, ordering, and duplicate handling need design.

Choose based on how quickly updates are needed, who controls the receiving system, and what delivery guarantees are required.

<br>

## 12. Build vs. Buy

System design is not only about architecture patterns. It also includes deciding whether to build a capability yourself or use a managed or third-party service.

Examples:

- Build your own authentication system or use an identity provider.
- Operate your own message broker or use a managed broker.
- Run your own database or use a managed database.
- Build a media-processing pipeline or use a specialized service.

### Build advantages

- More control.
- Custom behavior.
- Potentially better fit for unique requirements.
- Less dependency on one vendor for that capability.

### Buy or use a managed service advantages

- Faster implementation.
- Less infrastructure to operate.
- Provider may handle upgrades, backups, and availability features.
- Access to specialized expertise.

### Costs and risks

| Choice | Potential cost or risk |
|---|---|
| Build yourself | Engineering time, maintenance, security, on-call burden |
| Managed service | Subscription cost, provider limits, vendor dependency |
| Third-party API | Network dependency, rate limits, outages, data-sharing considerations |

Compare total cost of ownership, not only the initial price.

<br>

## 13. Performance vs. Cost

A system can often be made faster by spending more money:

- Use larger servers.
- Add more replicas.
- Use more cache memory.
- Add more workers.
- Store data in faster storage.
- Use more CDN capacity.

But the most expensive architecture is not necessarily the best.

Ask:

- Does the user experience need this level of performance?
- Is the current bottleneck measured?
- Would a query optimization solve the issue more cheaply?
- Is the extra capacity needed all the time or only during peaks?
- Can autoscaling or a queue handle the workload more efficiently?

The goal is to meet the required performance at an acceptable cost.

<br>

## 14. Security vs. Convenience

Security controls can introduce additional steps, but they protect users and the business.

Examples:

- MFA adds a login step but reduces account-takeover risk.
- Short-lived signed URLs expire, but limit the time a leaked link can be used.
- Strict authorization checks add work, but prevent unauthorized access.
- Rate limits may reject some legitimate bursts, but reduce abuse and resource exhaustion.

The correct choice depends on the risk.

Do not remove important security controls merely to make a flow slightly simpler. Instead, design controls that are proportionate to the data and operation being protected.

<br>

## 15. A Decision Framework

When comparing two architecture choices, use a repeatable process.

### Step 1: State the requirement

Example: Product pages must load quickly during a sale.

### Step 2: Identify constraints

- Expected request volume.
- Data freshness requirements.
- Budget.
- Team experience.
- Operational capacity.

### Step 3: List realistic options

For example:

- Query the database directly.
- Add Redis caching.
- Use a CDN for public product images.
- Optimize database queries and indexes.

### Step 4: Compare benefits and costs

Consider:

- Latency.
- Throughput.
- Availability.
- Consistency.
- Complexity.
- Security.
- Cost.
- Maintainability.

### Step 5: Choose the simplest option that meets the requirement

Avoid unnecessary infrastructure.

### Step 6: State what would make you change the decision

Example:

"We will start with database indexes and query optimization. If measured read load remains high, we will add Redis caching for popular product data."

This shows that your design can evolve as evidence changes.

<br>

## 16. How to Explain Trade-offs in an Interview

Interviewers are not only checking whether you know technology names. They want to understand your reasoning.

A useful answer structure is:

1. State the requirement.
2. Explain the chosen option.
3. Explain why it fits.
4. Mention the main disadvantage.
5. Explain how you will manage that disadvantage.
6. Mention an alternative and when you would choose it.

### Example: Why use a queue for email?

**Requirement:** Order confirmation emails should be sent, but checkout should not wait for the email provider.

**Choice:** Publish an order-confirmed event and process email delivery asynchronously.

**Benefit:** Checkout can finish without waiting for the email provider. Workers can retry temporary failures.

**Trade-off:** Email delivery is delayed and may happen more than once if messages are redelivered.

**Mitigation:** Use bounded retries, a dead-letter queue, and idempotent notification handling.

**Alternative:** Send email synchronously for a very small application, if the latency and availability trade-off is acceptable.

That is a much stronger answer than simply saying, "We use Kafka because it is scalable."

<br>

## 17. Complete Example: Make Architecture Decisions for an E-commerce Application

Suppose we are designing an online store for a growing business.

### Requirements

- Customers browse products and images.
- Customers register and log in.
- Customers add products to carts.
- Customers place and pay for orders.
- Sellers upload product images.
- Customers receive order notifications.
- Traffic is expected to grow, but the team is small.

### Initial decisions

| Area | Initial decision | Reason and trade-off |
|---|---|---|
| Application architecture | Modular monolith | Easier for a small team to build and operate |
| API style | REST | Straightforward resource-oriented API |
| Main database | Relational database | Orders, users, and inventory have important relationships and transactions |
| Cache | Add Redis for measured hot reads | Faster reads, but introduces freshness management |
| Images | Object storage plus CDN | Keeps file bytes outside the database and improves delivery |
| Email | Background job queue | Checkout does not wait for email delivery |
| Authentication | Established secure session or token approach | Avoids inventing a custom password protocol |
| Load balancing | Multiple app instances when needed | Supports capacity and instance failure handling |
| Observability | Metrics, logs, and traces | Helps find performance and reliability problems |

### Decisions to postpone

- Kafka, unless event volume, replay, or multiple independent consumers justify it.
- Microservices, unless team ownership, deployment, or scaling needs justify the added complexity.
- Database sharding, until data volume and workload require it.
- Multi-region active-active deployment, unless recovery and latency requirements justify the cost.

### How the architecture can evolve

As traffic grows:

1. Add application instances behind a load balancer.
2. Measure database load and optimize queries.
3. Add caching for suitable hot data.
4. Scale background workers independently.
5. Extract a service only when a clear boundary and operational need exist.
6. Add more advanced database scaling when simpler options are insufficient.

This is an evolutionary design: start simple, measure, and add complexity when it solves a real problem.

<br>

## 18. Common Architecture Decision Mistakes

1. **Choosing technology before understanding requirements.** A tool may be powerful but unsuitable for the actual problem.
2. **Assuming microservices are always better.** They introduce distributed-system complexity.
3. **Using asynchronous processing for everything.** Some operations need an immediate, authoritative answer.
4. **Caching data without a freshness strategy.** Users may see outdated or incorrect information.
5. **Choosing NoSQL only because the system may grow.** Relational databases can support substantial workloads.
6. **Treating eventual consistency as data loss being acceptable.** Events and state changes still need reliable handling.
7. **Ignoring operational complexity.** Every new component needs deployment, monitoring, security, and recovery.
8. **Optimizing for hypothetical traffic.** Build for requirements and plausible growth, then measure.
9. **Ignoring cost.** More replicas and larger machines may not provide enough benefit to justify their price.
10. **Failing to mention disadvantages.** A good design explains what it gives up.
11. **Using fashionable technologies without a clear purpose.** Complexity should solve a problem.
12. **Treating the first architecture as permanent.** Good systems evolve as requirements and evidence change.

<br>

## 19. Interview Questions and Answers

### Q1. What is an architecture trade-off?

It is a decision where improving one quality or property creates a cost or limitation in another. For example, caching improves read performance but introduces stale-data and invalidation concerns.

### Q2. Why might you choose a monolith over microservices?

A monolith can be easier for a small team to develop, test, deploy, and operate. Microservices are useful when independent ownership, scaling, or deployment benefits justify their added complexity.

### Q3. When would you choose asynchronous communication?

When work can happen later, should be decoupled from the request, or needs buffering and independent processing. Examples include sending emails and generating reports.

### Q4. When would you choose synchronous communication?

When the caller needs an immediate result to continue safely, such as checking credentials during login or validating a critical operation.

### Q5. Why might you choose a relational database?

When relationships, constraints, transactions, and structured queries are important, as they often are for orders, payments, and inventory.

### Q6. Does NoSQL automatically scale better than SQL?

No. Scaling depends on the database, workload, data model, access patterns, and operational design. Relational databases can scale substantially.

### Q7. What is eventual consistency?

It means different parts of a distributed system may temporarily show different values, but should converge after updates propagate successfully.

### Q8. What does CAP describe?

It describes a trade-off among consistency, availability, and partition tolerance in distributed systems. When a network partition occurs, a system cannot guarantee both full consistency and full availability for every operation under the CAP model.

### Q9. Why use caching if it creates complexity?

Caching can reduce latency and database load. It is worthwhile when those benefits are important and the application can manage cache freshness and failures.

### Q10. Why might you use a managed database?

It can reduce the team's operational burden for tasks such as maintenance, backups, and availability features. The trade-offs include provider cost, service limits, and vendor dependency.

### Q11. How do you choose between building and buying a capability?

Compare business differentiation, engineering time, security, maintenance, total cost, provider reliability, and vendor dependency.

### Q12. How do you explain a design decision in an interview?

State the requirement, describe the chosen option, explain its benefits, acknowledge its disadvantages, describe mitigations, and say when an alternative would be better.

### Q13. Why should a system evolve gradually?

Starting with unnecessary complexity increases cost and failure modes. A simpler design can meet current needs, while measurement and changing requirements guide future improvements.

### Q14. What is the danger of adding too many infrastructure components?

Each component introduces operational work, security configuration, monitoring needs, failure modes, and potential cost. The overall system can become harder to operate.

### Q15. Is the most scalable design always the best design?

No. The best design meets the actual requirements with acceptable performance, reliability, security, cost, and complexity.

<br>

## 20. Exercises

Try these before reading the suggested answers.

### Exercise 1: Monolith or microservices?

A team of four developers is building its first e-commerce product. Traffic is low, and the team has limited operations experience.

Would you begin with a monolith or microservices? Explain the trade-off.

### Exercise 2: Synchronous or asynchronous?

Choose synchronous or asynchronous communication for each operation and explain why:

- Checking a password during login.
- Sending an order confirmation email.
- Generating a large monthly report.
- Checking whether a product is available before confirming a purchase.

### Exercise 3: SQL or NoSQL?

Choose a likely database category for each case:

- Orders with customers, line items, and payment records.
- A cache of values accessed by key.
- A document-oriented content system with flexible record shapes.
- A graph of people and their relationships.

Explain why the data model matters.

### Exercise 4: Cache or database?

A product detail page is requested thousands of times per minute. Product descriptions change only occasionally.

Would caching help? What freshness strategy might you use?

### Exercise 5: Strong or eventual consistency?

Choose the more suitable consistency approach for:

- A payment confirmation.
- A recommendation list.
- An analytics dashboard.
- A user's profile update immediately after saving.

Explain any assumptions.

### Exercise 6: Build or buy?

Your startup needs email delivery. Should it build its own email delivery infrastructure or use a provider? Discuss the trade-offs.

### Exercise 7: Identify hidden costs

A proposed architecture adds microservices, Kafka, Redis, a service mesh, and multi-region deployment to a small application.

List at least five types of complexity or cost this design introduces.

### Exercise 8: Explain a decision in interview style

A team asks why you use a queue for sending order confirmation emails.

Write a short answer that includes the requirement, decision, benefit, trade-off, and mitigation.

<br>

## 21. Suggested Exercise Answers

### Answer 1: Monolith or microservices?

Start with a modular monolith. It is easier for a small team to develop and operate, and it avoids unnecessary network and distributed-data complexity. Keep module boundaries clear so that a service can be extracted later if a real need appears.

### Answer 2: Synchronous or asynchronous?

- Password verification during login: synchronous, because the login flow needs the result immediately.
- Order confirmation email: asynchronous, because checkout should not wait for the email provider.
- Large monthly report: asynchronous, because generation may take a long time.
- Product availability before confirming a purchase: usually synchronous or part of a carefully coordinated reservation flow, because the purchase needs an authoritative decision.

### Answer 3: SQL or NoSQL?

- Orders and related records: relational database is a strong fit because relationships and transactions matter.
- Cache values by key: key-value store.
- Flexible content records: document database may fit.
- Relationship traversal: graph database may fit.

The best choice depends on the access patterns and consistency requirements, not only the name of the data.

### Answer 4: Cache or database?

Caching is likely useful because the page is read frequently and changes only occasionally. Use a TTL, explicit invalidation after updates, or versioned keys. The right choice depends on how quickly changes must appear.

### Answer 5: Strong or eventual consistency?

- Payment confirmation: strong correctness is important; use authoritative provider verification and safe state transitions.
- Recommendations: eventual consistency is often acceptable.
- Analytics dashboard: eventual consistency is usually acceptable.
- Profile update: if the user expects to see the new value immediately, use read-after-write behavior for that flow.

### Answer 6: Build or buy?

Using an email provider is usually faster and avoids operating mail infrastructure, managing deliverability, and handling reputation. The trade-offs include provider cost, rate limits, outages, and vendor dependency. The application should use retries, monitoring, and a provider abstraction where appropriate.

### Answer 7: Identify hidden costs

Possible costs include:

- More deployments and configuration.
- Service-to-service authentication and authorization.
- Network timeouts and retries.
- Distributed tracing and log correlation.
- Kafka operations, partitions, and consumer management.
- Redis availability and cache invalidation.
- Service mesh configuration and troubleshooting.
- Multi-region replication and failover.
- Higher infrastructure bills.
- More on-call and incident-response work.

### Answer 8: Explain a decision in interview style

"We need order confirmation emails to be sent, but checkout should not wait for the email provider. I would publish an order-confirmed event and send the email asynchronously using a worker. This keeps checkout responsive and lets us retry temporary email failures. The trade-off is delayed or duplicate delivery, so I would use bounded retries, a dead-letter queue, and idempotent notification handling."

<br>

## 22. Final Summary

System design is about making decisions that fit the requirements.

Remember:

- Every architecture choice has benefits and costs.
- Start with requirements, not technology.
- A modular monolith is often a sensible starting point for a small team.
- Microservices can provide independent scaling and ownership, but add distributed complexity.
- Synchronous communication provides immediate results but creates runtime dependencies.
- Asynchronous communication decouples work but introduces delay and delivery concerns.
- SQL and NoSQL databases serve different data models and access patterns.
- Strong and eventual consistency suit different business requirements.
- Caching improves performance but requires freshness management.
- Build-versus-buy decisions should consider total cost and operational burden.
- The best architecture is not necessarily the most complex or fashionable one.
- Explain both the reason for a decision and the disadvantage you accept.

The most important principle is:

**Choose the simplest architecture that meets the real requirements, and make every added complexity earn its place.**

<br>

## 23. Phase 2 Completion Checklist

You have completed Phase 2 when you can explain and apply these areas:

- [ ] Design APIs using HTTP and REST fundamentals.
- [ ] Explain GraphQL and gRPC at a high level.
- [ ] Compare monolithic and microservices architectures.
- [ ] Explain load balancers, reverse proxies, and API gateways.
- [ ] Choose suitable service communication patterns.
- [ ] Explain caching, Redis, and CDN.
- [ ] Design background processing with queues and workers.
- [ ] Explain Kafka and event-driven architecture.
- [ ] Design authentication, authorization, and API security.
- [ ] Explain WebSockets and real-time communication.
- [ ] Design file uploads and media delivery.
- [ ] Explain scalability and performance bottlenecks.
- [ ] Design for reliability and failure handling.
- [ ] Use metrics, logs, and traces to investigate systems.
- [ ] Explain architecture trade-offs with clear reasoning.

<br>

## 24. What Comes Next: Phase 3

Phase 2 focused on the components and foundations used to build modern backend systems.

Phase 3 should focus on applying those concepts to complete system design problems.

Suggested topics include:

1. Requirements gathering and capacity estimation.
2. Designing a URL shortener.
3. Designing a rate limiter.
4. Designing a notification system.
5. Designing a chat or messaging system.
6. Designing a news feed.
7. Designing a file storage and sharing system.
8. Designing an e-commerce platform end to end.
9. Designing a video streaming platform.
10. Mock system design interviews and architecture reviews.

**Study recommendation:** Before starting Phase 3, revisit Lessons 26–30 and practice explaining the complete e-commerce architecture. For every component, explain what problem it solves, what alternative you considered, and what trade-off you accepted.
