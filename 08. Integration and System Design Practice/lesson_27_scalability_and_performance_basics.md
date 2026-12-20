# Lesson 27: Scalability and Performance Basics

## 1. What You Will Learn

In the previous lesson, you connected the main components of an application into one architecture.

Now imagine that your application becomes popular.

At first, 100 people use it. Later, 10,000 people use it. During a sale, 100,000 people may visit within a short period.

Your application may become slow or unavailable because its resources are no longer enough.

This lesson introduces two important ideas:

- **Scalability:** the ability of a system to handle growth in workload.
- **Performance:** how efficiently and quickly a system handles work.

By the end, you should understand:

- Vertical and horizontal scaling.
- Stateless application design.
- Throughput, latency, and response time.
- Common system bottlenecks.
- Load balancing and autoscaling.
- Database scaling basics.
- Caching and CDN as performance tools.
- Queues, backpressure, and traffic spikes.
- How to approach a basic scalability problem.

<br>

## 2. What Is Scalability?

Scalability means that a system can handle an increase in workload by adding or improving resources.

Workload may grow in different ways:

- More users.
- More requests per second.
- More data to store.
- More simultaneous connections.
- Larger files.
- More background jobs.
- More traffic during short periods.

For example, a shopping application may work well when 500 customers browse at the same time. During a major sale, 50,000 customers may browse simultaneously.

A scalable design should have a plan for handling that growth.

### Scalability is not just adding servers

Adding servers may help, but it does not automatically solve every problem.

If all application servers depend on one overloaded database, adding more application servers may make the database problem worse.

You need to identify which part of the system is reaching its limit.

<br>

## 3. Vertical Scaling

Vertical scaling means increasing the resources of one machine.

For example:

- More CPU cores.
- More memory.
- Faster storage.
- Higher network capacity.

Imagine that your application runs on one server with:

- 2 CPU cores.
- 4 GB RAM.

You upgrade it to:

- 8 CPU cores.
- 32 GB RAM.

The same server now has more resources.

### Advantages

- Simple to understand and operate.
- May require few application changes.
- Can be a good first step for a small system.
- Avoids some distributed-system complexity.

### Disadvantages

- There is a practical hardware limit.
- A larger machine can be expensive.
- The machine may remain a single point of failure.
- Upgrades may require downtime or a restart.

Vertical scaling is often useful early in a product's life, but it cannot provide unlimited growth.

<br>

## 4. Horizontal Scaling

Horizontal scaling means adding more machines or application instances.

Instead of one application server, you might run four:

```text
                 +----------------+
                 | Load Balancer  |
                 +----------------+
                    /    |    \
                   /     |     \
                  v      v      v
             +------+ +------+ +------+
             | App 1| | App 2| | App 3|
             +------+ +------+ +------+
```

The load balancer distributes requests among the available instances.

If traffic increases, you may add more instances.

### Advantages

- Can support larger workloads.
- Can improve availability when instances are distributed properly.
- Capacity can be increased incrementally.
- Different workloads can be scaled independently.

### Disadvantages

- Requires more operational work.
- Network failures and timeouts become important.
- Shared state must be handled carefully.
- Data consistency and coordination may become more complicated.

### Vertical vs. horizontal scaling

| Area | Vertical scaling | Horizontal scaling |
|---|---|---|
| Meaning | Make one machine bigger | Add more machines |
| Complexity | Usually simpler | Usually more complex |
| Capacity limit | Limited by machine size | Can grow by adding instances, within system limits |
| Failure risk | One machine can be a single point of failure | Multiple instances can improve resilience |
| State management | Local state may be easier | Shared or external state is often needed |
| Example | Upgrade 4 GB RAM to 32 GB | Add three application servers |

Neither approach is always best. Many real systems use both.

<br>

## 5. Stateless Application Design

Horizontal scaling is easier when application instances are stateless.

A stateless application instance does not depend on information stored only in its own local memory or local disk to handle the next request.

Consider this situation:

1. A user logs in through App Server 1.
2. App Server 1 stores the session only in its local memory.
3. The next request goes to App Server 2.
4. App Server 2 does not know about the session.

The user may appear logged out.

### A better design

Store shared session state in a shared system, or use a suitable token-based approach.

```text
                 +----------------+
                 | Load Balancer  |
                 +----------------+
                    /          \
                   v            v
             +----------+  +----------+
             | App 1    |  | App 2    |
             +----------+  +----------+
                   \          /
                    \        /
                     v      v
                  +------------+
                  | Shared     |
                  | Session    |
                  | Store      |
                  +------------+
```

Now either application instance can access the session information.

Other examples of state that should not exist only on one application instance include:

- Shopping cart state that must be shared.
- Uploaded files.
- Background job status.
- User session data.
- Important workflow state.

This does not mean every kind of state must be moved to Redis. Choose a suitable durable or shared store based on the data's purpose and reliability requirements.

### What about sticky sessions?

A load balancer can try to send the same user's requests to the same application instance. This is often called session affinity or sticky sessions.

It may help some legacy applications, but it does not fully solve the underlying local-state problem:

- The instance can fail.
- The user may be routed elsewhere.
- Scaling and deployments become less flexible.

Shared state or a stateless authentication design is generally more flexible.

<br>

## 6. Understand Performance Metrics

To improve performance, you need to measure it.

Three important concepts are latency, throughput, and concurrency.

### Latency

Latency is the time taken for an operation or request to complete, as measured from a defined starting point to a defined endpoint.

For an API request, you might measure the time from when the server receives the request until it sends the response.

Example:

- Request A takes 100 milliseconds.
- Request B takes 800 milliseconds.

Request B has higher latency.

### Throughput

Throughput is how much work a system completes in a given amount of time.

For an API, throughput is often measured in requests per second (RPS).

Example:

- System A handles 100 requests per second.
- System B handles 2,000 requests per second.

System B has higher throughput under the measured conditions.

### Concurrency

Concurrency is the number of operations or requests being handled at the same time.

A system may receive 1,000 requests per second, with many requests overlapping in time.

### Important performance metrics

| Metric | Meaning |
|---|---|
| Latency | Time taken by an operation |
| Throughput | Amount of work completed per unit of time |
| Concurrency | Number of operations in progress at once |
| Error rate | Percentage or count of failed requests |
| CPU utilization | How much CPU capacity is being used |
| Memory utilization | How much memory is being used |
| Queue depth | Number of jobs waiting to be processed |
| Database connection usage | How many database connections are in use |

A system is not healthy just because it has high throughput. It may also have high latency or a high error rate.

<br>

## 7. Average Latency Is Not Enough

Imagine that most API requests finish quickly, but a small number take several seconds.

The average may hide those slow requests.

This is why engineers often look at percentiles.

| Metric | Meaning |
|---|---|
| p50 | 50% of requests finish at or below this latency |
| p90 | 90% of requests finish at or below this latency |
| p95 | 95% of requests finish at or below this latency |
| p99 | 99% of requests finish at or below this latency |

Example:

Suppose p95 latency is 500 ms.

This means 95% of measured requests completed in 500 ms or less, and about 5% took longer.

The percentile does not tell you the maximum latency. It describes a point in the distribution.

Tail latency matters because a small number of very slow requests can still create a poor user experience, especially when one user action depends on several services.

<br>

## 8. Find the Bottleneck

A bottleneck is the part of a system that limits overall performance or capacity.

Imagine a restaurant:

- Many customers arrive.
- There are enough waiters.
- The kitchen has only one cook.
- Orders wait because the kitchen cannot prepare meals quickly enough.

The kitchen is the bottleneck.

A software system can have similar bottlenecks.

| Component | Possible bottleneck |
|---|---|
| Application server | CPU, memory, thread or connection limits |
| Database | Slow queries, locks, connection limits, disk I/O |
| Redis | Memory, network, slow commands, hot keys |
| Message broker | Broker capacity, partitions, consumer lag |
| Worker pool | Too few workers or slow jobs |
| Object storage | Request limits, bandwidth, upload patterns |
| External API | Provider latency or rate limits |
| Network | Bandwidth, packet loss, connection limits |

### How to investigate

1. Measure the user-visible problem.
2. Check application latency and error rate.
3. Inspect traces or logs for slow operations.
4. Check CPU, memory, network, and connection metrics.
5. Inspect database query performance.
6. Check queue depth and consumer lag.
7. Identify the limiting component.
8. Change one thing at a time and measure again.

Do not guess that the database is slow simply because the application feels slow.

<br>

## 9. Load Balancing and Application Scaling

When you run multiple application instances, a load balancer distributes requests among them.

A load balancer may consider:

- Whether an instance is healthy.
- How many active connections it has.
- A configured distribution algorithm.
- Whether a particular request needs session affinity.

Common algorithms include:

| Algorithm | Basic idea |
|---|---|
| Round robin | Send requests to instances in turn |
| Weighted round robin | Send more requests to instances with higher weights |
| Least connections | Prefer the instance with fewer active connections |
| IP hash | Use the client's IP to select an instance |

The best algorithm depends on request duration, traffic patterns, connection behavior, and infrastructure.

### Health checks

The load balancer can periodically check whether an instance is healthy.

If an instance fails its health check, the load balancer can stop sending it new requests.

A good health check should indicate whether the instance can safely serve traffic. Avoid checks that are so complicated that a temporary failure in an unrelated dependency removes every application instance from service.

### Autoscaling

Autoscaling automatically adds or removes application instances based on signals such as:

- CPU utilization.
- Memory utilization.
- Request rate.
- Active connections.
- Queue depth.
- Custom application metrics.

Autoscaling needs sensible minimums, maximums, cooldown periods, and health checks. It may take time to start new instances, so it does not instantly solve every traffic spike.

<br>

## 10. Database Performance and Scaling Basics

Databases are frequent bottlenecks because many application operations depend on them.

Before adding more database machines, improve the way the application uses the database.

### 10.1 Indexes

An index helps the database find rows without scanning an entire table in many query patterns.

Suppose you often search for users by email:

```sql
SELECT *
FROM users
WHERE email = 'user@example.com';
```

An index on `email` may make this lookup faster.

Indexes are not free:

- They consume storage.
- They add work to inserts, updates, and deletes.
- Poorly chosen indexes may not help a query.

Create indexes based on real query patterns and inspect query plans.

### 10.2 Avoid unnecessary queries

If a page needs 20 products, avoid making 20 separate database requests when one suitable query can retrieve them.

Also watch for the N+1 query problem:

1. Query a list of 50 orders.
2. For each order, issue another query to retrieve its customer.
3. The page causes 51 database queries instead of a more efficient approach.

Batching, joins, or other data-access strategies can reduce unnecessary round trips.

### 10.3 Connection pooling

Opening a new database connection for every request can be expensive.

A connection pool reuses a controlled number of database connections.

But the pool must be sized carefully. If every application instance opens too many connections, the database can become overwhelmed.

### 10.4 Read replicas

A read replica receives copies of data from a primary database and can serve suitable read queries.

```text
             +------------------+
             | Primary Database |
             | Writes           |
             +------------------+
                      |
                Replication
                      |
            +---------+---------+
            |                   |
            v                   v
     +-------------+     +-------------+
     | Read Replica|     | Read Replica|
     +-------------+     +-------------+
```

This can help when read traffic is much larger than write traffic.

Important: replication may be asynchronous. A replica can temporarily return stale data.

For example, after a customer updates their address, an immediate read from a replica might still show the old address.

Use the primary or a consistency-aware read strategy when the application requires read-after-write behavior.

### 10.5 Database partitioning and sharding

Partitioning divides a large table or dataset into smaller parts according to a rule.

Sharding distributes data across multiple database nodes.

These techniques can help with very large datasets or workloads, but they introduce complexity:

- Choosing a partition or shard key.
- Handling queries across partitions.
- Rebalancing data.
- Managing transactions across shards.
- Avoiding hot partitions or hot shards.

Do not begin with sharding unless the workload and scale justify it.

<br>

## 11. Caching as a Performance Tool

Caching stores a copy of data so that future requests can retrieve it faster.

For example:

```text
Application
    |
    v
Redis Cache
    |
    +---- hit ----> Return cached result
    |
    +---- miss ---> Database
                       |
                       v
                  Store in cache
                       |
                       v
                  Return result
```

Caching can reduce database load and improve latency.

Common cache locations include:

- Browser cache.
- CDN cache.
- Reverse-proxy cache.
- Application memory.
- Redis or another distributed cache.

### What should you cache?

Good candidates may include:

- Frequently viewed product details.
- Public configuration.
- Read-heavy reference data.
- Computed results that are expensive to generate.

Be careful with:

- Highly sensitive user-specific data.
- Data that changes very frequently.
- Data where stale values could cause serious business errors.

### Cache invalidation

When source data changes, the cached copy may become outdated.

Possible strategies include:

- Time-to-live (TTL).
- Explicit invalidation after updates.
- Versioned cache keys.
- Event-driven cache updates.

Caching is a trade-off: faster reads in exchange for more complexity around freshness and consistency.

<br>

## 12. CDN and Static Content Performance

A Content Delivery Network caches suitable content at edge locations closer to users.

Without a CDN, users in distant regions may need to fetch every image or static file from one origin location.

With a CDN:

```text
User in Region A ---> Nearby CDN Edge ---+
                                         |
User in Region B ---> Nearby CDN Edge ---+---> Origin Storage
                                         |
User in Region C ---> Nearby CDN Edge ---+
```

A CDN can help with:

- Product images.
- Profile pictures.
- CSS and JavaScript files.
- Public documents.
- Video segments.

Use appropriate cache headers and versioned URLs. Private content needs an access-control design; do not accidentally make private files publicly cacheable.

<br>

## 13. Queues and Background Workers for Traffic Spikes

Some work does not need to finish before the user receives an API response.

Examples:

- Sending emails.
- Generating reports.
- Processing images.
- Updating search indexes.
- Exporting data.

A queue can absorb temporary bursts of work.

```text
Incoming requests
       |
       v
Application
       |
       v
Message Queue
       |
       +----> Worker 1
       +----> Worker 2
       +----> Worker 3
```

If 10,000 jobs arrive quickly but workers can process only 1,000 per minute, the remaining jobs wait in the queue.

This is useful only if the application can tolerate the delay.

### Queue depth and consumer lag

Monitor:

- Number of waiting messages.
- Age of the oldest message.
- Processing rate.
- Failure and retry rate.
- Consumer lag, where applicable.

A growing queue means producers are creating work faster than consumers are completing it.

### Backpressure

Backpressure is a way to prevent an overloaded part of a system from receiving unlimited additional work.

Possible approaches include:

- Rejecting requests with a clear retryable response.
- Applying per-user or per-tenant quotas.
- Limiting concurrent uploads.
- Limiting queue growth.
- Slowing producers.
- Returning a job identifier and processing later.
- Prioritizing critical work.

A queue is not infinite storage. If incoming work continuously exceeds processing capacity, the queue will keep growing until resources are exhausted.

<br>

## 14. Rate Limiting and Traffic Management

Rate limiting controls how frequently a client can make requests.

For example:

- 100 requests per minute per user.
- 10 login attempts per minute per account or source, with a carefully designed policy.
- 5 large uploads at a time per account.

Rate limiting can protect against:

- Accidental request loops.
- Abusive clients.
- Brute-force attempts.
- Sudden traffic bursts.
- One tenant consuming too much shared capacity.

The limit should reflect the endpoint's cost and business purpose. A cheap read endpoint and an expensive report-generation endpoint may need different limits.

Rate limiting is not a complete denial-of-service defense, but it is one useful traffic-control layer.

<br>

## 15. Capacity Estimation: A Simple Example

You do not always need detailed mathematics in an introductory design. But you should be able to make rough estimates.

Suppose an application receives 60,000,000 API requests per day.

To estimate the average requests per second:

\[
\text{Average RPS} =
\frac{\text{Requests per day}}{86,400}
\]

\[
= \frac{60,000,000}{86,400}
\approx 694.4
\]

So the average load is about 694 requests per second.

But traffic is rarely perfectly even. If peak traffic is five times the average:

\[
\text{Peak RPS} \approx 694.4 \times 5
\approx 3,472
\]

The system should be tested against an appropriate peak workload, not only the daily average.

### Another simple estimate: storage

Suppose users upload 20,000 images per day and each image averages 2 MB.

Daily new storage before compression, variants, replication, or deletion:

\[
20,000 \times 2\text{ MB} = 40,000\text{ MB}
\]

That is approximately 40 GB per day using decimal units.

In one year:

\[
40\text{ GB} \times 365 = 14,600\text{ GB}
\]

Approximately 14.6 TB of original uploads per year, before considering additional image variants and storage overhead.

The estimate helps identify whether lifecycle policies, image resizing, and storage-cost controls matter.

<br>

## 16. Performance Testing

Do not assume that a design is fast because it looks good on a diagram.

Test it.

Common testing types include:

| Test type | Purpose |
|---|---|
| Load test | Measure behavior under an expected workload |
| Stress test | Increase load beyond normal capacity to find limits |
| Spike test | Observe behavior during a sudden traffic increase |
| Soak test | Run sustained load for a longer period |
| Benchmark | Measure a particular component or operation |

Before a test, define:

- Which user flows are being tested.
- Expected request rate and concurrency.
- Test data and environment.
- Acceptable latency and error rate.
- Which metrics will be collected.
- How the test will stop safely.

Do not run high-volume tests against production systems without explicit authorization and a safe plan.

<br>

## 17. Common Scalability Mistakes

1. **Adding application servers without checking the database.** More application traffic may overload the database.
2. **Keeping sessions only in local memory.** Requests routed to another instance may lose session context.
3. **Caching everything.** Cache freshness, memory use, and invalidation become difficult.
4. **Ignoring p95 and p99 latency.** Averages can hide slow requests.
5. **Creating too many database connections.** The database may run out of connection capacity.
6. **Adding workers without checking downstream limits.** Workers may overload a database or external API.
7. **Allowing queues to grow forever.** Delayed jobs can consume large amounts of storage and become useless.
8. **Using retries without limits.** Retries can amplify an outage.
9. **Sharding too early.** Distributed data management adds substantial complexity.
10. **Assuming autoscaling is instant.** New instances need time to start and become healthy.
11. **Ignoring expensive endpoints.** A small number of costly requests can consume disproportionate resources.
12. **Optimizing without measurement.** Changes may not solve the real bottleneck.

<br>

## 18. Interview Questions and Answers

### Q1. What is scalability?

Scalability is the ability of a system to handle increased workload by adding or improving resources while continuing to meet its requirements.

### Q2. What is the difference between vertical and horizontal scaling?

Vertical scaling makes one machine more powerful. Horizontal scaling adds more machines or instances.

### Q3. Why is stateless application design useful?

Any healthy application instance can handle a request without depending on state stored only on another instance. This makes load balancing and horizontal scaling easier.

### Q4. What is latency?

Latency is the time taken for an operation or request, measured between defined start and end points.

### Q5. What is throughput?

Throughput is the amount of work a system completes per unit of time, such as requests per second.

### Q6. What is a bottleneck?

A bottleneck is the component or resource that limits the performance or capacity of the overall system.

### Q7. What does p99 latency mean?

It is the latency value at or below which 99% of measured requests completed. About 1% took longer.

### Q8. Why use a load balancer?

It distributes requests across multiple instances and can stop routing new traffic to unhealthy instances.

### Q9. Why use database indexes?

Indexes can help the database locate rows more efficiently for suitable queries. They consume storage and add write overhead, so they should be chosen based on query patterns.

### Q10. What is a read replica?

A read replica is a database copy that receives changes from a primary database and can serve suitable read queries. It may temporarily lag behind the primary.

### Q11. What is a cache stampede?

It happens when many requests try to rebuild or fetch the same expired or missing cache entry at once, potentially overwhelming the underlying data source.

### Q12. How can a queue help during traffic spikes?

A queue can absorb a temporary burst of asynchronous work so workers can process it at a manageable rate. It does not remove the need for enough long-term processing capacity.

### Q13. What is backpressure?

Backpressure prevents producers or upstream components from overwhelming downstream components by slowing, limiting, or rejecting additional work.

### Q14. What is autoscaling?

Autoscaling automatically changes the number of running instances based on configured metrics or policies.

### Q15. Why is average latency insufficient?

It can hide slow requests experienced by a smaller portion of users. Percentiles such as p95 and p99 help reveal tail latency.

<br>

## 19. Exercises

Try these before reading the suggested answers.

### Exercise 1: Choose a scaling approach

Your application runs on one server. CPU usage is consistently high, but traffic is still moderate and the application is simple.

Would you first consider vertical scaling, horizontal scaling, or both? Explain your choice.

### Exercise 2: Find the bottleneck

You add four application servers behind a load balancer. The application is still slow. Database CPU is at 95%, and many queries are slow.

What is the likely bottleneck? Name three actions you could investigate.

### Exercise 3: Fix local session state

A user logs in through App Server 1. Their next request reaches App Server 2 and returns an unauthenticated response.

Explain the likely cause and two possible design improvements.

### Exercise 4: Understand percentiles

An API has:

- p50 latency: 80 ms
- p95 latency: 400 ms
- p99 latency: 2,500 ms

What does this tell you? Why should the team investigate the p99 value?

### Exercise 5: Handle a queue backlog

A worker system receives 5,000 image-processing jobs per minute but can process only 2,000 per minute.

What happens to the queue over time? Suggest ways to address the problem.

### Exercise 6: Estimate peak traffic

An application receives 12,000,000 requests per day. Assume peak traffic is four times the average.

Calculate the average RPS and estimated peak RPS.

### Exercise 7: Database read scaling

Your product catalog is read much more often than it is updated. What database scaling option might help? What consistency issue should you remember?

### Exercise 8: Avoid premature complexity

A small application has 50 users and one database. A team proposes sharding, Kafka, and ten application services.

How would you decide whether these are necessary?

<br>

## 20. Suggested Exercise Answers

### Answer 1: Choose a scaling approach

Vertical scaling may be a simple first step if the server has room to grow and the application is small. Horizontal scaling may be useful if availability or additional capacity is needed. Measure resource usage and consider the database and other dependencies before choosing.

### Answer 2: Find the bottleneck

The database is a likely bottleneck. Investigate slow query plans, missing or ineffective indexes, unnecessary repeated queries, connection-pool settings, locks, and whether suitable caching or read replicas could help.

### Answer 3: Fix local session state

App Server 1 stored session information only in its own memory. App Server 2 cannot see it. Use shared session storage or an appropriate stateless authentication design. Sticky sessions may be a temporary workaround but do not remove the underlying limitation.

### Answer 4: Understand percentiles

Half the requests finish in 80 ms or less, 95% finish in 400 ms or less, and 99% finish in 2,500 ms or less. The p99 value suggests a small portion of requests are much slower. Investigate traces, slow dependencies, database queries, lock contention, and resource contention.

### Answer 5: Handle a queue backlog

The queue grows by about 3,000 jobs per minute if the rates remain constant. Increase worker capacity if downstream systems can handle it, optimize processing, reduce unnecessary jobs, apply quotas, and consider prioritization or backpressure. If the imbalance continues, the queue will keep growing.

### Answer 6: Estimate peak traffic

Average RPS:

\[
\frac{12,000,000}{86,400} \approx 138.9
\]

Estimated peak RPS:

\[
138.9 \times 4 \approx 555.6
\]

So the average is about 139 requests per second and the estimated peak is about 556 requests per second.

### Answer 7: Database read scaling

Read replicas may help distribute suitable read traffic. Remember that replicas can lag behind the primary, so an immediate read after a write may return stale data.

### Answer 8: Avoid premature complexity

Start with the simplest architecture that meets current requirements. Measure actual traffic, bottlenecks, data size, and team needs. Add sharding, Kafka, or separate services only when a clear requirement justifies their operational and development cost.

<br>

## 21. Final Summary

Scalability is about handling growth. Performance is about how efficiently and quickly work is completed.

Remember these ideas:

- **Vertical scaling:** make one machine more powerful.
- **Horizontal scaling:** add more machines or instances.
- **Stateless design:** avoid depending on state stored only on one application instance.
- **Latency:** time taken by an operation.
- **Throughput:** work completed per unit of time.
- **Concurrency:** work happening at the same time.
- **Bottleneck:** the limiting part of the system.
- **Load balancer:** distributes traffic across instances.
- **Database optimization:** indexes, efficient queries, pooling, replicas, and—when justified—partitioning or sharding.
- **Caching and CDN:** reduce repeated work and improve delivery speed.
- **Queues:** absorb asynchronous work and separate producers from consumers.
- **Backpressure:** prevent overloaded components from receiving unlimited work.
- **Measurement:** use metrics and tests instead of guessing.

The most important principle is:

**Find the bottleneck before trying to scale the system.**

<br>

## 22. Readiness Checklist

You are ready to move on when you can:

- [ ] Explain vertical and horizontal scaling.
- [ ] Explain why stateless application instances are easier to scale.
- [ ] Define latency, throughput, and concurrency.
- [ ] Explain p50, p95, and p99 latency.
- [ ] Identify likely bottlenecks in an application architecture.
- [ ] Explain how load balancing and autoscaling work.
- [ ] Describe database indexes, connection pools, and read replicas.
- [ ] Explain the trade-offs of caching.
- [ ] Explain how queues absorb bursts and why backpressure matters.
- [ ] Estimate average and peak requests per second.
- [ ] Explain why sharding and microservices should not be added without a reason.

**Study recommendation:** Work through Exercise 6 yourself, then draw a simple horizontally scaled application. Explain what happens when application traffic grows, the database becomes overloaded, and the worker queue starts growing.
