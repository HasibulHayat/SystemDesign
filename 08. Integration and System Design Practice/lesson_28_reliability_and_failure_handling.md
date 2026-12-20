# Lesson 28: Reliability and Failure Handling

## 1. What You Will Learn

In the previous lesson, you learned how to scale a system and improve performance.

But a fast system is not necessarily a reliable system.

Imagine that customers are using your shopping application. Suddenly:

- One application server crashes.
- The database becomes unavailable.
- A payment provider stops responding.
- A message worker gets stuck.
- A network request times out.
- A deployment introduces a bug.

A reliable system is designed to handle failures without causing unnecessary damage to the whole application.

In this lesson, you will learn:

- Reliability, availability, and fault tolerance.
- Single points of failure.
- Redundancy and failover.
- Timeouts, retries, and exponential backoff.
- Circuit breakers.
- Idempotency and duplicate requests.
- Graceful degradation.
- Health checks and recovery.
- Backups and disaster recovery.
- How to design a system that expects failures.

<br>

## 2. What Is Reliability?

Reliability is the ability of a system to perform its intended function correctly over time.

A reliable shopping application should not lose confirmed orders, create duplicate charges, or expose private customer information when something goes wrong.

Reliability includes several concerns:

- Does the system continue working when a component fails?
- Does it protect important data?
- Can it recover after an outage?
- Does it avoid repeating harmful operations?
- Can operators detect and understand failures?

Reliability is not the same as never having failures. Real systems depend on hardware, software, networks, databases, and external services that can all fail.

The goal is to limit the impact of failures and recover safely.

<br>

## 3. Reliability vs. Availability

These terms are related, but they do not mean exactly the same thing.

### Reliability

Reliability focuses on whether the system performs correctly over time.

### Availability

Availability describes whether the system is operational and accessible when users need it.

A system may be available but unreliable.

For example, a checkout API might respond successfully every time, but occasionally create two orders for one purchase. It is available, but it is not behaving reliably.

A system may also be reliable in how it handles requests but temporarily unavailable during a planned maintenance window.

### Availability percentage

Availability is often expressed as a percentage of time.

| Availability | Approximate downtime per 30-day month |
|---|---:|
| 99% | 7 hours, 12 minutes |
| 99.9% | 43 minutes, 12 seconds |
| 99.99% | 4 minutes, 19 seconds |
| 99.999% | 26 seconds |

These are approximate values using a 30-day month.

Higher availability targets generally require more investment in redundancy, monitoring, deployment safety, and recovery.

<br>

## 4. What Is Fault Tolerance?

Fault tolerance is the ability of a system to continue providing an acceptable level of service even when some components fail.

Imagine that your application has three instances:

```text
                 +----------------+
                 | Load Balancer  |
                 +----------------+
                    /    |    \
                   v     v     v
                +-----+ +-----+ +-----+
                |App 1| |App 2| |App 3|
                +-----+ +-----+ +-----+
```

If App 2 crashes, the load balancer can stop sending new requests to it. App 1 and App 3 may continue handling traffic.

This is a simple example of fault tolerance.

But fault tolerance depends on the entire architecture. If all three application instances depend on one database and that database fails, the application may still become unavailable.

Redundancy at one layer does not automatically make the whole system fault tolerant.

<br>

## 5. Single Point of Failure

A single point of failure (SPOF) is a component whose failure can cause the entire system, or a critical part of it, to stop working.

Examples:

- One application server with no replacement.
- One database server with no recovery plan.
- One network link connecting all services.
- One message broker with no suitable redundancy.
- One storage location for critical files.

Consider this architecture:

```text
Users
  |
  v
+-------------+
| One App     |
| Server      |
+-------------+
  |
  v
+-------------+
| One Database|
+-------------+
```

If either machine fails, users may lose access to the application.

A more resilient design may use multiple application instances and a database deployment with appropriate redundancy and recovery.

### How to find single points of failure

For every important component, ask:

1. What happens if this component stops?
2. Is there another instance or alternative path?
3. Can traffic move to the alternative automatically?
4. Is data replicated or backed up?
5. Can the system recover without losing important work?

Not every component needs the same level of redundancy. The required design depends on business impact and cost.

<br>

## 6. Redundancy and Failover

Redundancy means having additional resources or components that can take over when a primary component fails.

Failover is the process of switching from a failed component to a healthy alternative.

### Application redundancy

Run multiple application instances behind a load balancer.

If one instance fails, traffic can go to the others.

### Database redundancy

A common database setup has:

- A primary database that accepts writes.
- One or more replicas that receive data from the primary.

If the primary fails, a replica may be promoted according to the database's failover process.

This process needs careful design. Depending on replication mode and failure conditions, some recently committed data may not have reached the replica.

### Active-active and active-passive

| Design | Meaning | Considerations |
|---|---|---|
| Active-active | Multiple instances serve traffic at the same time | Requires coordination and suitable shared state |
| Active-passive | One instance is active; another waits to take over | Failover may take time; standby resources still need testing |

A standby system that has never been tested may not work when needed.

### Redundancy has trade-offs

More replicas can improve availability, but they can also add:

- Infrastructure cost.
- Replication complexity.
- Operational effort.
- Consistency challenges.
- More failure scenarios to test.

<br>

## 7. Timeouts: Do Not Wait Forever

A timeout is a limit on how long an operation is allowed to wait.

Imagine that the Order Service calls a Payment Service.

If the Payment Service stops responding and the Order Service waits forever, requests may pile up and consume resources.

Instead, define a timeout.

```text
Order Service
     |
     | Request payment
     v
Payment Provider
     |
     | No response within allowed time
     v
Timeout
```

A timeout prevents a request from waiting indefinitely.

### Different timeout types

- Connection timeout: how long to wait to establish a connection.
- Request or response timeout: how long to wait for a response.
- Database query timeout: how long a query may run.
- Overall deadline: the total time allowed for an operation, including downstream calls.

### Use sensible timeout budgets

Suppose an API has an overall response budget of 2 seconds.

It calls:

- Product Service.
- Inventory Service.
- Pricing Service.

If each dependency is allowed to wait 2 seconds independently, the total request could take much longer than 2 seconds.

Timeouts should fit within an overall deadline. Pass remaining time to downstream operations where possible.

A timeout is not proof that the remote operation failed. The remote service may have completed the operation even though the response did not reach the caller.

This distinction is especially important for payments and order creation.

<br>

## 8. Retries: Try Again Carefully

A retry means repeating an operation after a failure.

For example, a worker may retry sending an email after the email provider temporarily fails.

Retries are useful for temporary problems such as:

- Short network interruptions.
- Temporary service unavailability.
- Rate limits that provide a retry time.
- Transient storage errors.

But retries can make an outage worse.

Imagine that a service is already overloaded. Every client retries immediately. The service receives even more requests and becomes more overloaded.

This is called a retry storm.

### Exponential backoff

Exponential backoff increases the waiting time between retries.

Example:

| Attempt | Approximate wait |
|---|---:|
| First retry | 1 second |
| Second retry | 2 seconds |
| Third retry | 4 seconds |
| Fourth retry | 8 seconds |

Real systems often add random variation called jitter so that many clients do not retry at exactly the same moment.

A retry policy should define:

- Which errors are retryable.
- Maximum number of attempts.
- Maximum total time.
- Backoff and jitter.
- Whether the operation is safe to repeat.
- What happens after retries are exhausted.

### Do not retry every error

Examples:

- Invalid input usually should not be retried.
- Permission denied usually should not be retried.
- A temporary network failure may be retryable.
- A rate-limit response may be retried after the allowed delay.

Most importantly, retrying a non-idempotent operation can create duplicate side effects.

<br>

## 9. Idempotency: Make Repeated Requests Safe

An operation is idempotent when repeating it produces the same intended effect as performing it once.

For example, setting a user's notification preference to `OFF` is naturally idempotent. Setting it to `OFF` again does not create another change in the intended state.

Creating a payment is not naturally idempotent. Repeating the request might create another charge.

### Idempotency key

A client can send a unique key for one logical operation.

Example:

```http
POST /api/payments
Idempotency-Key: order-payment-123
Content-Type: application/json
```

The server stores the key with the result of the operation.

If the same logical request is received again with the same key, the server can return the original result instead of creating a second payment.

A correct implementation should consider:

- Key uniqueness and scope.
- How long keys are retained.
- Whether the request body matches the original request.
- How concurrent requests with the same key are handled.
- What happens if the operation is still in progress.

### Idempotency is important for

- Payment requests.
- Order creation.
- Webhook processing.
- Queue consumers.
- Inventory updates.
- File-processing jobs.

Idempotency does not mean that every request can be repeated without thought. The application must define what counts as the same logical operation.

<br>

## 10. Circuit Breaker: Stop Calling a Failing Service Temporarily

A circuit breaker protects a service from repeatedly calling a dependency that is failing.

Imagine that the Order Service calls an external shipping provider. The provider is unavailable.

Without protection, the Order Service may continue making requests that are likely to fail. Those requests consume connections and resources.

A circuit breaker can stop calls temporarily.

### Three circuit-breaker states

| State | Behavior |
|---|---|
| Closed | Calls are allowed; failures are monitored |
| Open | Calls are blocked temporarily |
| Half-open | A small number of test calls are allowed to check recovery |

Conceptual flow:

```text
CLOSED
  |
  | Too many failures
  v
OPEN
  |
  | Wait for reset period
  v
HALF-OPEN
  |
  +---- test succeeds ----> CLOSED
  |
  +---- test fails -------> OPEN
```

A circuit breaker does not repair the remote service. It protects the caller and gives the dependency time to recover.

The application still needs a suitable fallback or error response.

<br>

## 11. Graceful Degradation

Graceful degradation means that when part of a system fails, the application continues to provide its most important functions where possible.

Imagine that a shopping application has these features:

- Product browsing.
- Checkout.
- Product recommendations.
- Customer reviews.
- Email notifications.

If the recommendation service fails, the application might hide recommendations but continue to show products.

If the email provider fails, the application can still confirm an order and send the email later.

This is better than making the entire application unavailable because one optional feature failed.

### Critical vs. non-critical functionality

| Feature | Possible failure behavior |
|---|---|
| Product recommendations | Hide recommendations |
| Product reviews | Show product page without reviews |
| Email notifications | Queue for later delivery |
| Product browsing | Use cache or controlled fallback if safe |
| Checkout | Fail safely if critical validation or payment confirmation is unavailable |
| Payment status | Show pending/unknown until verified |

Do not degrade a critical function in a way that risks incorrect business data.

For example, if inventory availability cannot be checked, the application should not simply assume unlimited stock unless the business has explicitly designed for that behavior.

<br>

## 12. Health Checks and Recovery

A health check helps determine whether an application instance or dependency is healthy enough to serve traffic.

Two common concepts are:

### Liveness check

Answers: Is the application process alive, or is it stuck in a state where it should be restarted?

### Readiness check

Answers: Is the application ready to receive traffic right now?

An application may be alive but not ready. For example, it may still be starting or may not have initialized required resources.

### Avoid overly aggressive checks

If a database has a short interruption, a readiness check might fail. That can be appropriate for some services, but if every instance is removed from traffic because of one shared dependency, the whole application may become unavailable.

Health checks should reflect what the instance can safely do and should use sensible timeouts and thresholds.

### Recovery

Recovery may involve:

- Restarting a failed process.
- Replacing an unhealthy instance.
- Promoting a database replica.
- Reconnecting to a dependency.
- Reprocessing a failed job.
- Restoring data from backup.
- Rolling back a faulty deployment.

Recovery should be tested, not just documented.

<br>

## 13. Backups and Disaster Recovery

Redundancy and backups solve different problems.

- Replication can help keep a service available when a machine fails.
- Backups help recover data after deletion, corruption, or a larger disaster.

A replica may copy an accidental deletion or corrupted update from the primary. That is why replication alone is not a complete backup strategy.

### Backup types

| Backup type | Basic idea |
|---|---|
| Full backup | Copy all selected data |
| Incremental backup | Copy changes since a previous backup |
| Differential backup | Copy changes since the last full backup |
| Point-in-time recovery | Restore to a specific time using backups and transaction logs, where supported |

The right approach depends on the database, storage system, and recovery requirements.

### RPO and RTO

Two important disaster-recovery terms are:

**RPO — Recovery Point Objective**

How much data loss, measured in time, can the business tolerate?

For example, an RPO of 15 minutes means the recovery plan aims to lose no more than about 15 minutes of data.

**RTO — Recovery Time Objective**

How long can the service be unavailable before it must be restored?

For example, an RTO of 1 hour means the recovery plan aims to restore service within an hour.

| Term | Question it answers |
|---|---|
| RPO | How much recent data can we afford to lose? |
| RTO | How long can recovery take? |

These are business requirements that influence backup frequency, replication, standby infrastructure, and recovery procedures.

### Test backups

A backup that has never been restored is not proven to be usable.

Regularly test restoration and verify that the restored application and data are correct.

<br>

## 14. Disaster Recovery and Failure Domains

A failure domain is a group of resources that can be affected by one failure.

Examples include:

- One process.
- One server.
- One rack.
- One availability zone.
- One geographic region.
- One cloud account or administrative boundary.

If every replica is in the same building or region, a major regional event may affect all of them.

For critical systems, consider distributing resources across suitable failure domains.

However, multi-region systems add complexity:

- Replication delay.
- Conflict resolution.
- Traffic routing.
- Data residency and compliance.
- Failover testing.
- Cost.

Choose the level of geographic redundancy based on the business's recovery requirements.

<br>

## 15. Message Queues and Reliable Processing

Background processing introduces its own failure scenarios.

A worker might:

- Crash before processing a message.
- Crash after processing but before acknowledging it.
- Process the same message more than once.
- Fail repeatedly on a malformed message.
- Become slower than message production.

### Acknowledgements

A worker usually acknowledges a message after successful processing. The broker can then consider the message handled according to its delivery model.

If the worker crashes before acknowledging, the message may be delivered again.

This is why consumers should be idempotent.

### Dead-letter queue

A dead-letter queue (DLQ) stores messages that could not be processed successfully after the configured retry policy.

Operators can inspect these messages and decide whether to correct the problem and replay them, or discard them according to policy.

### Poison messages

A poison message is a message that repeatedly causes processing to fail.

For example, it might contain invalid data that the worker cannot parse.

Without a retry limit or dead-letter strategy, one poison message can repeatedly consume worker capacity.

<br>

## 16. Deployments Can Cause Failures Too

A system can fail because of a new software release, not just hardware or infrastructure.

Common deployment risks include:

- A new bug.
- Incompatible database changes.
- Incorrect configuration.
- Missing environment variables.
- A service using a new API contract before another service is ready.

### Safer deployment approaches

| Approach | Basic idea |
|---|---|
| Rolling deployment | Replace instances gradually |
| Blue-green deployment | Keep old and new environments, then switch traffic |
| Canary deployment | Send a small portion of traffic to the new version first |
| Rollback | Return to a previously working version |

### Database migration safety

Database changes should often be designed to support old and new application versions during a transition.

A common approach is:

1. Add a new nullable column or compatible structure.
2. Deploy application code that can work with both old and new data.
3. Backfill data if needed.
4. Switch reads and writes to the new structure.
5. Remove old fields only after old application versions no longer need them.

This reduces the risk of deploying code that expects a database schema that is not ready.

<br>

## 17. Complete Example: Handling a Payment Provider Outage

A customer clicks “Pay” for an order.

The Order Service creates a payment operation with a unique idempotency key and sends the request to the payment provider.

The provider takes too long to respond.

What should happen?

1. The Order Service applies a timeout.
2. It does not assume that the payment failed.
3. It records the payment attempt as pending or unknown.
4. It checks the provider's status using the original payment reference or idempotency key.
5. It processes a verified provider response or webhook.
6. If the provider confirms success, the order becomes paid.
7. If the provider confirms failure, the order moves to an appropriate failed state.
8. If the result remains unknown, the application keeps the operation in a recoverable pending state and reconciles it later.
9. The application does not create a second charge just because the first response timed out.

This example combines:

- Timeouts.
- Idempotency.
- Webhooks.
- Retry policies.
- State management.
- Reconciliation.
- Safe failure handling.

The key principle is to treat uncertain outcomes carefully.

<br>

## 18. Common Reliability Mistakes

1. **Assuming retries always solve failures.** Retries can amplify an outage.
2. **Retrying payment operations without idempotency.** This can create duplicate charges.
3. **Using replication as the only backup.** Replication may copy accidental deletion or corruption.
4. **Having multiple application servers but one unprotected database.** The database remains a single point of failure.
5. **Waiting forever for dependencies.** Requests can consume resources indefinitely.
6. **Making optional features critical dependencies.** A recommendation failure should not necessarily stop checkout.
7. **Ignoring duplicate queue messages.** Consumers may repeat side effects.
8. **Never testing failover.** A documented recovery plan may not work in practice.
9. **Using health checks that remove every instance at once.** Poor checks can cause an outage.
10. **Deploying incompatible database changes.** Old and new application versions may fail during rollout.
11. **Treating a timeout as proof of failure.** The remote operation may have succeeded.
12. **Ignoring RPO and RTO.** Backup and recovery plans may not meet business needs.

<br>

## 19. Interview Questions and Answers

### Q1. What is reliability?

Reliability is the ability of a system to perform its intended function correctly over time, including handling failures safely.

### Q2. What is availability?

Availability describes whether a system is operational and accessible when users need it.

### Q3. What is fault tolerance?

Fault tolerance is the ability to continue providing an acceptable level of service when one or more components fail.

### Q4. What is a single point of failure?

It is a component whose failure can stop the whole system or a critical part of it.

### Q5. What is failover?

Failover is switching from a failed component to a healthy alternative.

### Q6. Why are timeouts important?

They prevent requests from waiting indefinitely and consuming resources when a dependency is slow or unavailable.

### Q7. Why can retries be dangerous?

Retries can increase load on an already failing service and can repeat side effects if an operation is not idempotent.

### Q8. What is exponential backoff?

It increases the delay between retries, often with jitter, to reduce repeated pressure on a recovering service.

### Q9. What is idempotency?

An operation is idempotent when repeating the same logical operation does not create additional unintended effects.

### Q10. What is a circuit breaker?

It temporarily stops calls to a failing dependency and later allows limited test calls to determine whether it has recovered.

### Q11. What is graceful degradation?

It means keeping important features available while disabling or reducing nonessential features when dependencies fail.

### Q12. What is the difference between replication and backup?

Replication copies data to another system, often to support availability. Backups preserve recoverable copies for restoration after deletion, corruption, or disaster.

### Q13. What is the difference between RPO and RTO?

RPO is the acceptable amount of data loss measured in time. RTO is the target time to restore service.

### Q14. Why do queue consumers need to be idempotent?

Messages may be delivered more than once, for example after a worker crashes before acknowledging a message. Idempotency prevents repeated delivery from causing duplicate side effects.

### Q15. What is a dead-letter queue?

It stores messages that cannot be processed successfully after the configured retry policy, so they can be investigated and handled separately.

### Q16. What is a canary deployment?

A canary deployment sends a small portion of traffic to a new software version first, allowing the team to monitor it before expanding the rollout.

<br>

## 20. Exercises

Try these before reading the suggested answers.

### Exercise 1: Find the single point of failure

An application has five application servers behind a load balancer, but all of them use one database server with no replica or tested restore process.

What is the main single point of failure? What could improve the design?

### Exercise 2: Choose a retry policy

An email worker fails because the email provider returns a temporary server error.

Should the worker retry immediately forever, or use a bounded retry policy? Describe a sensible approach.

### Exercise 3: Handle a payment timeout

The payment request times out. The provider may have charged the customer, but the application has no response.

What should the application do? Why is sending a completely new payment request dangerous?

### Exercise 4: Design graceful degradation

The recommendation service is down, but product and checkout services are healthy.

What should customers experience?

### Exercise 5: Understand RPO and RTO

A business says it can tolerate losing at most 10 minutes of data and needs service restored within 45 minutes.

What are its RPO and RTO?

### Exercise 6: Handle a poison message

A worker repeatedly fails on the same malformed message.

How can retries and a dead-letter queue help?

### Exercise 7: Choose a deployment strategy

You are releasing a major change to a payment-related service. Why might a canary deployment be safer than sending all traffic to the new version immediately?

### Exercise 8: Replication or backup?

Your database has a replica. Someone says backups are unnecessary.

Explain why this is incorrect.

<br>

## 21. Suggested Exercise Answers

### Answer 1: Find the single point of failure

The database server is a single point of failure. The application instances cannot provide database-backed functionality if it becomes unavailable. Consider database replication or managed high availability, plus tested backups and a recovery plan. Replication and backups address different risks.

### Answer 2: Choose a retry policy

Use a bounded retry policy with exponential backoff and jitter. Retry only errors that are considered temporary. After the retry limit, move the message to a dead-letter queue or another controlled failure path. Do not retry forever.

### Answer 3: Handle a payment timeout

Keep the payment operation in an uncertain or pending state. Query the provider using the original payment reference or idempotency key and process a verified result. A new payment request could create a second charge if the first one actually succeeded.

### Answer 4: Design graceful degradation

Continue showing product pages and allow checkout if all critical checkout dependencies are healthy. Hide or omit recommendations and show a normal page without them. The optional recommendation failure should not take down the shopping experience.

### Answer 5: Understand RPO and RTO

- RPO: 10 minutes.
- RTO: 45 minutes.

The recovery plan should aim to lose no more than 10 minutes of data and restore service within 45 minutes.

### Answer 6: Handle a poison message

Retry the message only according to a bounded policy. If it continues to fail, move it to a dead-letter queue. Operators can inspect the payload and error, correct the underlying issue if possible, and replay it safely.

### Answer 7: Choose a deployment strategy

A canary deployment limits the initial impact of a bug by exposing only a small portion of traffic to the new version. The team can monitor errors and latency, stop the rollout, or roll back before all users are affected.

### Answer 8: Replication or backup?

A replica may copy accidental deletions or corrupted updates from the primary. It may also not protect against region-wide or account-level failures. Backups provide recoverable historical copies, so they are still necessary.

<br>

## 22. Final Summary

Reliable systems expect components to fail.

Remember these core ideas:

- **Reliability:** performs the intended function correctly over time.
- **Availability:** is accessible when needed.
- **Fault tolerance:** continues operating acceptably despite component failures.
- **Single point of failure:** one component can stop a critical part of the system.
- **Redundancy:** provides alternative resources.
- **Failover:** switches to a healthy alternative.
- **Timeout:** prevents indefinite waiting.
- **Retry:** repeats a failed operation according to a policy.
- **Exponential backoff and jitter:** reduce pressure from repeated retries.
- **Idempotency:** makes repeated logical operations safe.
- **Circuit breaker:** temporarily stops calls to a failing dependency.
- **Graceful degradation:** keeps important features working when optional features fail.
- **Backup and recovery:** protect data and restore service.
- **RPO and RTO:** define data-loss and recovery-time objectives.

The most important principle is:

**Design for failure. Do not assume every component will always work.**

<br>

## 23. Readiness Checklist

You are ready to move on when you can:

- [ ] Explain reliability, availability, and fault tolerance.
- [ ] Identify single points of failure.
- [ ] Explain redundancy and failover.
- [ ] Describe why timeouts are necessary.
- [ ] Design a bounded retry policy with backoff.
- [ ] Explain why payment operations need idempotency.
- [ ] Describe the closed, open, and half-open circuit-breaker states.
- [ ] Give examples of graceful degradation.
- [ ] Explain liveness and readiness checks.
- [ ] Distinguish replication from backups.
- [ ] Define RPO and RTO.
- [ ] Explain how a dead-letter queue handles repeatedly failing messages.
- [ ] Describe how canary deployments reduce release risk.

**Study recommendation:** Focus on the payment-provider timeout example. Explain what the system knows, what it does not know, and how it can safely discover the final payment result without charging the customer twice.
