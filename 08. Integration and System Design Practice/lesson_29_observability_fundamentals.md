# Lesson 29: Observability Fundamentals

## 1. What You Will Learn

In the previous lesson, you learned how to design systems that handle failures.

But when a real application is running, how do you know that something has gone wrong?

For example:

- Customers say the website is slow.
- Checkout requests are failing.
- A background queue is growing.
- One application instance is using too much CPU.
- A payment provider is responding slowly.
- A worker is repeatedly failing on the same job.

You need a way to understand what is happening inside the system.

That is the purpose of **observability**.

In this lesson, you will learn:

- What observability means.
- The difference between monitoring and observability.
- Metrics, logs, and traces.
- How distributed tracing works.
- Important metrics for applications and infrastructure.
- How to use correlation IDs.
- Dashboards, alerts, and incident investigation.
- How to observe queues, databases, caches, and external services.
- How to approach a production incident.

<br>

## 2. What Is Observability?

Observability is the ability to understand the internal state and behavior of a system by examining the information it produces.

Think about a car.

You cannot see everything happening inside the engine while driving. But the dashboard gives you useful information:

- Speed.
- Fuel level.
- Engine temperature.
- Warning lights.

Software systems need similar visibility.

An application should produce enough information for engineers to answer questions such as:

- Is the application healthy?
- How many requests are arriving?
- How long do requests take?
- Which endpoints are failing?
- Which dependency is slow?
- Why did a particular request fail?
- Are background jobs falling behind?

Observability is especially important in distributed systems because one user request may pass through many services.

<br>

## 3. Monitoring vs. Observability

These ideas are related, but they are not exactly the same.

### Monitoring

Monitoring usually means tracking known signals and checking whether they cross predefined thresholds.

For example:

- CPU usage is above 90%.
- Error rate is above 5%.
- Database connections are nearly exhausted.
- Queue depth is growing.

Monitoring helps answer: **Is something wrong according to the conditions we already know to check?**

### Observability

Observability helps investigate behavior that may not have been anticipated.

For example:

- Why are only customers from one region experiencing slow checkout?
- Which downstream service caused this request to take five seconds?
- Why do requests fail only when a particular product type is selected?

Observability helps answer: **Why is the system behaving this way?**

| Monitoring | Observability |
|---|---|
| Tracks known signals | Helps explore system behavior |
| Often uses predefined thresholds | Supports investigation of unexpected problems |
| Can alert that something is wrong | Helps explain where and why it is wrong |
| Uses metrics and alerts | Uses metrics, logs, traces, and context together |

You need both. Observability does not replace monitoring or alerting.

<br>

## 4. The Three Main Pillars

Observability is commonly introduced through three types of telemetry:

1. **Metrics:** Numeric measurements collected over time. They help you see trends and detect unusual behavior. Example: API error rate is 4%.
2. **Logs:** Timestamped records of events that happened in the application. Example: a payment request failed because the provider timed out.
3. **Traces:** Show how one request travels through multiple services and how much time each step takes. Example: checkout spent 2.4 seconds waiting for Inventory Service.

The three pillars work best together.

<br>

## 5. Metrics: Measure What Is Happening

A metric is a numeric measurement collected over time.

Examples:

- Requests per second.
- Request latency.
- Error count.
- CPU utilization.
- Memory usage.
- Database connections.
- Queue depth.

Metrics help you understand trends and detect problems.

### 5.1 Request rate

Request rate measures how many requests the application receives in a period.

For example:

```text
GET /products: 1,500 requests/second
POST /orders:     120 requests/second
POST /login:       40 requests/second
```

A sudden increase may be normal during a sale, or it may indicate an unexpected traffic pattern.

### 5.2 Error rate

Error rate measures the proportion of requests that fail according to a defined rule.

For example:

\[
\text{Error Rate} =
\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
\]

If 500 out of 10,000 requests fail:

\[
\frac{500}{10,000}\times100 = 5\%
\]

Be clear about what counts as an error. A client sending invalid input may produce a 4xx response but may not indicate an application outage. A 5xx response often indicates a server-side failure, though the exact classification depends on the application.

### 5.3 Latency

Latency measures how long an operation takes.

Track percentiles such as:

- p50.
- p90.
- p95.
- p99.

Do not rely only on average latency. A small group of very slow requests can be hidden by the average.

### 5.4 Resource metrics

Useful infrastructure metrics include:

| Metric | What it helps reveal |
|---|---|
| CPU utilization | Whether processing capacity is under pressure |
| Memory usage | Memory pressure or possible leaks |
| Disk usage | Whether storage is approaching capacity |
| Disk I/O | Storage read/write pressure |
| Network traffic | Bandwidth use and unusual traffic |
| Open connections | Connection pressure or leaks |
| Container restarts | Crashes or repeated process failures |

### 5.5 Business metrics

Not all useful metrics are technical.

An e-commerce application may also track:

- Orders created.
- Orders paid.
- Payment failure rate.
- Cart abandonment.
- Upload completion rate.
- Email delivery success.
- Refund rate.

Business metrics help determine whether the application is delivering the expected business outcome.

<br>

## 6. Logs: Understand Individual Events

A log is a record of something that happened.

For example:

```text
2026-12-20 10:15:23 INFO  User login succeeded
2026-12-20 10:15:25 WARN  Payment provider response was slow
2026-12-20 10:15:28 ERROR Order creation failed
```

Logs are useful when you need details about a particular event or request.

### 6.1 Log levels

Common log levels include:

| Level | Typical use |
|---|---|
| TRACE | Very detailed diagnostic information |
| DEBUG | Information useful during development or troubleshooting |
| INFO | Normal important application events |
| WARN | Unexpected condition that does not necessarily stop the operation |
| ERROR | An operation failed |
| FATAL | A severe failure that may prevent the application from continuing |

Not every logging library uses every level in exactly the same way.

### 6.2 Structured logging

Instead of writing only free-form sentences, applications can write structured logs, often as JSON.

Example:

```json
{
  "timestamp": "2026-12-20T10:15:28Z",
  "level": "ERROR",
  "service": "order-service",
  "event": "order_creation_failed",
  "orderId": "ord_123",
  "correlationId": "req_abc789",
  "errorCode": "INVENTORY_TIMEOUT"
}
```

Structured logs are easier for log systems to search, filter, and aggregate.

### 6.3 What should you log?

Useful information may include:

- Timestamp.
- Service name.
- Environment.
- Log level.
- Event name.
- Request or correlation ID.
- Relevant resource ID.
- Error type or code.
- Duration of an operation.

Avoid logging:

- Passwords.
- Access tokens.
- Session secrets.
- Full payment-card details.
- Private personal information that is not needed.
- Complete signed URLs containing temporary credentials.

Logs should be useful without exposing sensitive information.

<br>

## 7. Tracing: Follow a Request Across Services

A trace represents the journey of one operation through a system.

Imagine a customer places an order.

The request may travel through:

1. API Gateway.
2. Order Service.
3. Inventory Service.
4. Payment Service.
5. Message Broker.

A trace helps you see how long each step took.

```text
Customer Request
      |
      v
+------------------+
| API Gateway      |  30 ms
+------------------+
      |
      v
+------------------+
| Order Service    |  80 ms
+------------------+
      |
      +----------------------+
      |                      |
      v                      v
+------------------+  +------------------+
| Inventory Service|  | Payment Service  |
| 120 ms           |  | 900 ms           |
+------------------+  +------------------+
      |                      |
      +----------+-----------+
                 |
                 v
          Response returned
```

This is a simplified illustration. Real traces may contain nested spans, parallel work, asynchronous boundaries, and additional services.

### Trace and span

- A **trace** represents the complete journey of an operation.
- A **span** represents one unit of work within that trace.

For example:

- The full checkout operation is one trace.
- The API Gateway request is a span.
- The Order Service operation is another span.
- The Inventory Service call is another span.

Each span can record its start time, duration, operation name, status, and relevant attributes.

### Why tracing matters

Suppose checkout takes 2 seconds.

Application logs may show that checkout started and completed, but a trace can reveal that 1.5 seconds were spent waiting for the Payment Service.

That tells the team where to investigate.

<br>

## 8. Correlation IDs and Trace Context

A correlation ID is an identifier used to connect related events across components.

Imagine that a customer reports that an order failed.

If the application assigns a request ID at the entry point and passes it through downstream services, engineers can search for related logs.

Example:

```text
Request ID: req_abc789

API Gateway       -> req_abc789
Order Service     -> req_abc789
Inventory Service -> req_abc789
Payment Service   -> req_abc789
```

This makes it easier to reconstruct the request journey.

### Correlation ID vs. trace ID

These terms are related, but not always identical.

- A correlation ID is a general identifier used to connect related operations or logs.
- A trace ID identifies a distributed trace in a tracing system.

A system may use the trace ID as its correlation identifier, or it may maintain a separate business/request correlation ID.

### Propagate context

When one service calls another, it should propagate the relevant tracing context using the tracing format supported by the system.

If context is lost at a service boundary, the trace may appear disconnected.

For asynchronous messaging, trace context can be carried in message metadata so that a consumer's work can be connected to the originating operation where appropriate.

<br>

## 9. The RED Method for Services

The RED method is a simple way to monitor request-driven services.

RED stands for:

- **Rate:** requests per second.
- **Errors:** failed requests per second or error ratio.
- **Duration:** time taken to process requests.

For example, a dashboard for the Order Service might show:

| Signal | Example |
|---|---:|
| Rate | 300 requests/second |
| Error ratio | 1.2% |
| p95 duration | 420 ms |

If the request rate stays steady but errors and latency suddenly rise, the service may be overloaded or a dependency may be failing.

RED is useful for services that handle requests. Other components, such as databases and queues, need additional metrics.

<br>

## 10. The USE Method for Resources

The USE method helps investigate resource bottlenecks.

USE stands for:

- **Utilization:** how busy a resource is.
- **Saturation:** how much work is waiting because the resource is busy.
- **Errors:** errors associated with the resource.

For example, when investigating a database server:

| Signal | Example question |
|---|---|
| Utilization | Is CPU usage consistently high? |
| Saturation | Are queries or connections waiting? |
| Errors | Are connections failing or queries timing out? |

For a disk:

- Utilization: how busy is the disk?
- Saturation: how much I/O work is waiting?
- Errors: are reads or writes failing?

RED focuses on request behavior. USE focuses on resource behavior. They complement each other.

<br>

## 11. Observability for Databases, Caches, and Queues

Each component needs measurements that reflect its role.

### Database

Useful signals include:

- Query latency.
- Slow query count.
- Active connections.
- Connection-pool usage.
- Lock waits.
- Replication lag.
- CPU, memory, and disk I/O.
- Failed connections.

### Redis or another cache

Useful signals include:

- Cache hit ratio.
- Cache miss ratio.
- Memory usage.
- Evictions.
- Connected clients.
- Command latency.
- Rejected connections.
- Hot keys or unusually expensive commands.

A falling cache hit ratio may increase database load.

### Message broker and workers

Useful signals include:

- Queue depth.
- Age of the oldest message.
- Message publish rate.
- Message consumption rate.
- Consumer lag.
- Retry count.
- Dead-letter queue size.
- Job processing duration.
- Worker failures.

A queue that keeps growing indicates that producers are creating work faster than consumers are completing it, or consumers are failing.

### External services

Track:

- Request rate.
- Success and failure rate.
- Latency percentiles.
- Timeout count.
- Retry count.
- Rate-limit responses.
- Circuit-breaker state.

This helps distinguish an application problem from an external dependency problem.

<br>

## 12. Dashboards: Put Important Signals Together

A dashboard displays selected metrics and trends in one place.

A useful service dashboard might include:

- Request rate.
- Error rate.
- p50, p95, and p99 latency.
- CPU and memory.
- Database connection usage.
- Cache hit ratio.
- Queue depth.
- External dependency latency.

A dashboard should answer a practical question.

For example:

**Is checkout healthy right now?**

A checkout dashboard might show:

| Area | Signals |
|---|---|
| API | Request rate, error rate, p95 latency |
| Orders | Order creation success and failure |
| Payments | Provider latency, timeout rate, success rate |
| Database | Query latency, connection usage |
| Queue | Notification queue depth and oldest message age |

Avoid filling dashboards with every metric available. Put the most actionable signals first, and make it easy to investigate deeper.

<br>

## 13. Alerts: Notify People When Action Is Needed

An alert notifies an engineer or operations team when a condition needs attention.

Examples:

- API error rate is above a defined threshold.
- p95 checkout latency is too high.
- Database connections are nearly exhausted.
- The oldest queue message is too old.
- A critical worker has stopped processing jobs.
- Payment provider timeouts have increased sharply.

### Good alerts

A good alert should:

- Indicate a real or likely problem.
- Have a clear severity.
- Explain what is affected.
- Include a useful dashboard or runbook link.
- Be actionable by the receiving team.

### Avoid alert fatigue

If alerts fire constantly for harmless conditions, people may start ignoring them.

Avoid:

- Alerts for every tiny fluctuation.
- Duplicate alerts for the same incident.
- Thresholds that are too sensitive.
- Alerts with no clear action.

Alert on symptoms that matter to users or business operations, and use lower-level signals to help diagnose them.

<br>

## 14. Service Level Indicators and Objectives

Reliability goals can be expressed using service-level concepts.

### SLI — Service Level Indicator

An SLI is a measurement of service behavior.

Examples:

- Percentage of successful API requests.
- p95 latency.
- Percentage of uploads completed successfully.
- Percentage of payment status checks completed correctly.

### SLO — Service Level Objective

An SLO is a target for an SLI over a defined period.

Example:

- 99.9% of eligible product API requests should succeed over a rolling 30-day period.
- 95% of product API requests should complete within 300 ms over a defined period.

These are example targets, not universal recommendations.

### SLA — Service Level Agreement

An SLA is a formal commitment made to customers or another party. It may include consequences if the commitment is not met.

| Term | Meaning |
|---|---|
| SLI | What you measure |
| SLO | The target you aim to meet |
| SLA | A formal service commitment |

### Error budget

If an SLO allows some failures, the remaining permitted failure amount is often called the error budget.

For example, if an availability SLO is 99.9%, the error budget represents the remaining 0.1% of allowed unavailability over the measurement window.

Teams can use error-budget consumption to inform release risk and reliability work.

<br>

## 15. How to Investigate a Production Incident

Imagine that customers report checkout is slow.

A disciplined investigation might look like this:

### Step 1: Confirm the impact

Check:

- Is checkout slow for everyone or only some users?
- When did the issue begin?
- Is the error rate also increasing?
- Are orders still being created correctly?

### Step 2: Check service-level metrics

Look at:

- Checkout request rate.
- Error rate.
- p95 and p99 latency.
- Application CPU and memory.

### Step 3: Follow a slow request

Use a trace to identify which dependency is consuming the most time.

### Step 4: Inspect relevant logs

Search by trace ID, correlation ID, order ID, or another safe identifier.

### Step 5: Check dependencies

Inspect:

- Database query latency.
- Redis latency and hit ratio.
- Payment provider response times.
- Queue depth and worker health.

### Step 6: Mitigate safely

Possible actions might include:

- Rolling back a recent deployment.
- Disabling a nonessential feature.
- Reducing traffic to a failing dependency.
- Increasing worker capacity if downstream systems can handle it.
- Switching to a safe fallback.

Do not make a risky change simply to make a dashboard look better.

### Step 7: Verify recovery

Confirm that user-visible latency and error rates have returned to acceptable levels.

### Step 8: Learn from the incident

Record:

- What happened.
- Who or what was affected.
- The cause.
- How it was detected.
- How it was mitigated.
- What should change to prevent or reduce recurrence.

A blameless review focuses on improving the system rather than blaming an individual.

<br>

## 16. Sampling, Cardinality, and Cost

Observability data can become expensive and difficult to manage.

### Sampling

A busy system may generate millions of traces.

Sampling means collecting only a selected portion of trace data.

For example, a system might keep a small percentage of normal successful traces but retain a higher proportion of errors or slow traces.

The exact strategy depends on the system and the observability platform.

### Cardinality

Cardinality describes the number of unique values a metric label or dimension can have.

For example, a metric labeled by HTTP method may have only a few values:

- GET.
- POST.
- PUT.
- DELETE.

A metric labeled by every unique user ID could have millions of values.

High-cardinality labels can consume large amounts of storage and processing resources.

Avoid putting unbounded values such as user IDs, request IDs, or full URLs with unique parameters into metric labels.

These values may still be useful in logs or traces, where they can be searched more appropriately.

### Cost and retention

Plan for:

- How much telemetry is generated.
- How long it is retained.
- Which data is sampled.
- Which teams can access it.
- How sensitive data is protected.
- How storage and query costs are controlled.

Observability itself needs design and operational management.

<br>

## 17. Tools and Standards: A Brief Introduction

There are many tools in the observability ecosystem.

Examples include:

- Prometheus for metrics collection and querying.
- Grafana for dashboards and visualization.
- Elasticsearch or OpenSearch-based systems for log search.
- Jaeger or Zipkin for distributed tracing.
- OpenTelemetry for generating and exporting telemetry across supported languages and systems.
- Commercial platforms that combine metrics, logs, traces, and alerting.

These are examples, not a required technology stack.

### OpenTelemetry

OpenTelemetry is an open-source set of APIs, SDKs, and tools for generating, collecting, and exporting telemetry.

It supports common observability signals such as:

- Traces.
- Metrics.
- Logs.

A useful design principle is to instrument the application using standard interfaces where practical, so that telemetry can be sent to different backends without rewriting all application instrumentation.

<br>

## 18. Complete Example: Observing an E-commerce Checkout

A customer places an order.

The application creates a trace for the checkout operation.

The trace contains spans for:

1. API Gateway.
2. Order Service.
3. Inventory Service.
4. Payment Service.
5. Database operation.
6. Event publication.

Metrics show:

- Checkout requests per second.
- Checkout error rate.
- p95 checkout latency.
- Payment timeout rate.
- Database connection usage.
- Queue depth.

Logs show:

- Order validation failed.
- Payment provider timed out.
- Inventory reservation succeeded.
- Order status changed.

A trace shows that the Payment Service took 1.8 seconds, while the other steps took only a few milliseconds.

The team can now investigate the payment dependency rather than randomly changing the database or adding application servers.

This is the value of combining metrics, logs, and traces.

<br>

## 19. Common Observability Mistakes

1. **Collecting logs but not making them searchable.** Logs need structure, useful fields, and an appropriate search system.
2. **Using only average latency.** Percentiles help reveal slow requests.
3. **Logging secrets.** Tokens, passwords, and sensitive personal data should not be exposed in telemetry.
4. **Using unique IDs as metric labels.** High cardinality can make metrics expensive.
5. **Creating too many alerts.** Alert fatigue makes important warnings easier to miss.
6. **Not propagating trace context.** Distributed requests become difficult to follow.
7. **Ignoring background jobs.** Queue depth and job age can reveal serious problems.
8. **Monitoring infrastructure but not user outcomes.** A healthy CPU does not guarantee successful checkout.
9. **Keeping telemetry forever.** Retention should reflect usefulness, privacy, and cost.
10. **Treating dashboards as a substitute for investigation.** Dashboards show signals; traces and logs help explain them.
11. **Failing to define ownership.** Alerts need a team or person responsible for responding.
12. **Not reviewing incidents.** Repeated failures may continue if lessons are not turned into improvements.

<br>

## 20. Interview Questions and Answers

### Q1. What is observability?

Observability is the ability to understand a system's internal behavior by examining the telemetry it produces, such as metrics, logs, and traces.

### Q2. What is the difference between monitoring and observability?

Monitoring tracks known signals and alerts on predefined conditions. Observability helps investigate system behavior, including unexpected problems.

### Q3. What are the three pillars of observability?

Metrics, logs, and traces.

### Q4. What is a metric?

A metric is a numeric measurement collected over time, such as request rate, error rate, latency, or CPU utilization.

### Q5. What is a log?

A log is a timestamped record of an event that happened in an application or system.

### Q6. What is a distributed trace?

A distributed trace follows one operation as it travels through multiple services and records the work performed at each step.

### Q7. What is a span?

A span is one unit of work within a trace, such as an API request or a call to another service.

### Q8. What is a correlation ID?

It is an identifier used to connect related events or log records across components.

### Q9. What does RED stand for?

Rate, Errors, and Duration. It is a useful way to monitor request-driven services.

### Q10. What does USE stand for?

Utilization, Saturation, and Errors. It helps investigate resource bottlenecks.

### Q11. What is the difference between an SLI and an SLO?

An SLI is the measurement of service behavior. An SLO is the target set for that measurement over a defined period.

### Q12. What is an SLA?

An SLA is a formal service commitment, often made to customers or another party.

### Q13. What is an error budget?

It is the amount of failure or unavailability allowed by an SLO during its measurement period.

### Q14. Why is high-cardinality metric data a problem?

It can create too many unique time series, increasing storage, processing, and query costs.

### Q15. Why should trace context be propagated between services?

It allows spans from different services to be connected into one distributed trace, making it easier to follow a request.

### Q16. How would you investigate slow checkout?

Check user-visible latency and error metrics, inspect traces to find the slow dependency, search related logs, examine database and external-service metrics, mitigate safely, and verify recovery.

<br>

## 21. Exercises

Try these before reading the suggested answers.

### Exercise 1: Choose the right telemetry

A customer reports that an order failed.

Which telemetry would help you:

- Understand how many orders are failing?
- Find the detailed error message?
- Follow the request across multiple services?

### Exercise 2: Interpret service metrics

The Order Service has:

- Request rate: stable.
- Error rate: increased from 0.2% to 8%.
- p95 latency: increased from 300 ms to 2 seconds.

What does this suggest? What would you investigate next?

### Exercise 3: Find the slow dependency

A checkout trace shows:

| Span | Duration |
|---|---:|
| API Gateway | 20 ms |
| Order Service | 50 ms |
| Inventory Service | 100 ms |
| Payment Service | 1,500 ms |
| Database write | 40 ms |

Which component should you investigate first, and why?

### Exercise 4: Design a useful dashboard

Choose five to eight signals for an e-commerce checkout dashboard. Explain why each signal is useful.

### Exercise 5: Fix the logging problem

An application writes logs like:

```text
Something went wrong.
```

What information could be added to make the log more useful without exposing sensitive data?

### Exercise 6: Understand cardinality

A team adds `user_id` as a label to every API request metric. Why could this cause a problem? Where could the team use the user ID instead, if it is necessary and safe?

### Exercise 7: Define an SLI and SLO

Create one example SLI and one corresponding SLO for a product API.

### Exercise 8: Investigate a queue backlog

The notification queue is growing, and customers are receiving emails late.

Which metrics, logs, and traces would you inspect?

<br>

## 22. Suggested Exercise Answers

### Answer 1: Choose the right telemetry

- Metrics show how many orders are failing and the overall error rate.
- Logs provide the detailed error event and relevant context.
- Traces show the request path across services and how long each step took.

### Answer 2: Interpret service metrics

The service may be experiencing a dependency problem, overload, or a recent application change. Check traces for slow spans, logs for error details, and metrics for database, cache, and external-service behavior. Compare the timing with deployments or traffic changes.

### Answer 3: Find the slow dependency

Investigate the Payment Service first because it takes 1,500 ms, much longer than the other spans. Check provider latency, timeouts, retries, and error responses. Confirm whether the span represents waiting on the provider or local processing.

### Answer 4: Design a useful dashboard

Possible signals:

1. Checkout request rate.
2. Checkout error rate.
3. p95 and p99 checkout latency.
4. Payment provider timeout rate.
5. Order creation success rate.
6. Database query latency.
7. Database connection usage.
8. Queue depth or age of the oldest notification message.

These show user impact, dependency health, and background-processing delays.

### Answer 5: Fix the logging problem

Include a timestamp, severity, service name, event name, safe error code, request or trace ID, and relevant resource identifier. Avoid passwords, tokens, full payment details, and unnecessary personal information.

### Answer 6: Understand cardinality

Every unique user ID creates another metric label combination, potentially producing millions of time series. Use logs or traces for safe, targeted user-level investigation instead of metric labels. Apply privacy and access controls.

### Answer 7: Define an SLI and SLO

Example:

- SLI: percentage of valid product API requests that return a successful response.
- SLO: 99.9% of valid product API requests should succeed over a rolling 30-day period.

The measurement should define which requests are included and how failures are counted.

### Answer 8: Investigate a queue backlog

Check queue depth, oldest message age, publish and consume rates, worker count, job duration, retries, and dead-letter queue size. Inspect worker logs for failures and traces for slow downstream dependencies such as the email provider. Determine whether producers are creating work faster than workers can process it.

<br>

## 23. Final Summary

Observability helps you understand what is happening inside a running system.

Remember:

- **Metrics** show numeric trends and system behavior.
- **Logs** record individual events.
- **Traces** show how one request travels across services.
- **Correlation IDs** connect related events.
- **RED** monitors request rate, errors, and duration.
- **USE** examines utilization, saturation, and errors.
- **Dashboards** bring important signals together.
- **Alerts** notify teams when action may be needed.
- **SLIs** measure service behavior.
- **SLOs** define targets for those measurements.
- **SLAs** are formal service commitments.
- **Error budgets** represent the allowed failure under an SLO.

The most important principle is:

**Do not just detect that a system is slow or failing. Collect enough evidence to understand why.**

<br>

## 24. Readiness Checklist

You are ready to move on when you can:

- [ ] Explain observability and how it relates to monitoring.
- [ ] Describe metrics, logs, and traces.
- [ ] Explain the difference between a trace and a span.
- [ ] Explain why correlation IDs and trace context matter.
- [ ] Describe the RED and USE methods.
- [ ] Identify useful metrics for a database, cache, and message queue.
- [ ] Explain the purpose of dashboards and alerts.
- [ ] Distinguish SLI, SLO, and SLA.
- [ ] Explain error budgets and high-cardinality metrics.
- [ ] Investigate a slow request using metrics, logs, and traces.
- [ ] Explain why telemetry must avoid exposing secrets.

**Study recommendation:** Revisit the checkout example. Imagine the checkout endpoint becomes slow. Practice explaining how metrics reveal the problem, traces locate the slow dependency, and logs provide the detailed failure context.
