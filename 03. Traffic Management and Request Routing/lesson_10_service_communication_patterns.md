# Lesson 10: Service Communication Patterns

## What You Will Learn

By the end of this lesson, you should be able to:

- Explain why services communicate.
- Understand synchronous and asynchronous communication.
- Compare request-response, fire-and-forget, publish-subscribe, and message queues.
- Choose between REST, gRPC, and messaging for common situations.
- Understand timeouts, retries, idempotency, duplicate messages, and dead-letter queues.

<br>

## 1. Why Do Services Communicate?

In a microservices architecture, an application is split into smaller services. Each service owns a particular business area.

For example, an e-commerce application may have:

- User Service — manages customer accounts.
- Product Service — manages product information.
- Order Service — manages orders.
- Payment Service — processes payments.
- Notification Service — sends emails or messages.

When a customer places an order, the Order Service may need to check product availability, request payment processing, and arrange a confirmation email.

```text
Customer
   |
   v
Order Service
   |
   +------> Product Service
   |
   +------> Payment Service
   |
   +------> Notification Service
```

The important question is: **How should one service communicate with another?**

There is no single answer. It depends on whether the caller needs an immediate response, how independent the services should be, and what should happen when a service is unavailable.

<br>

## 2. The Two Main Communication Styles

Most service-to-service communication can be understood through two broad styles: synchronous and asynchronous.

### 2.1 Synchronous Communication

Synchronous communication means the calling service sends a request and waits for a response before continuing that part of its work.

Example: the Order Service asks the Product Service whether an item is in stock.

```text
Order Service              Product Service
     |                            |
     |---- Is item in stock? ---->|
     |                            |
     |       checks stock         |
     |                            |
     |<------ Yes, in stock ------|
     |                            |
 continues processing order
```

The caller waits for the answer. Common technologies include HTTP APIs such as REST and gRPC.

**Real-world analogy:** You ask a shop assistant whether a product is available and wait for the answer before deciding what to do.

Advantages:
- Easy to understand.
- The caller gets an immediate result.
- Useful when the next step depends on the response.

Disadvantages:
- The caller depends on the other service being available and responsive.
- A slow dependency can make the whole request slow.
- Timeouts and failures need careful handling.

### 2.2 Asynchronous Communication

Asynchronous communication means a service sends a message or schedules work for another service without waiting for that service to finish.

Example: after an order is placed, the Order Service sends a message asking the Notification Service to send an email.

```text
Order Service        Message Broker       Notification Service
     |                      |                       |
     |--- OrderPlaced ----->|                       |
     |                      |--- message --------->|
     | continues its work   |                       |
     |                      |             sends email
```

The Order Service does not need to wait for the email to be sent. Common technologies include message brokers such as RabbitMQ and Kafka, depending on the design.

**Real-world analogy:** You submit a request at a service counter, receive a ticket, and continue with your day. The staff handles the request afterward.

Advantages:
- The sender does not wait for the receiver to finish.
- Services can be more loosely coupled.
- Queues can absorb temporary bursts of work.
- Messages can wait until a consumer is ready, depending on broker configuration.

Disadvantages:
- The result may not be available immediately.
- The system is harder to trace because work happens later.
- Messages may be delivered more than once, so consumers need to handle duplicates.
- Queues and consumers need monitoring and operational care.

### Synchronous vs Asynchronous

| Point | Synchronous | Asynchronous |
|---|---|---|
| Does caller wait? | Usually yes | Usually no |
| Response timing | Immediate response expected | Work may finish later |
| Common approach | Direct API call | Message or event |
| Typical technologies | REST, gRPC | RabbitMQ, Kafka |
| Useful for | Data needed now | Work that can happen later |
| Main challenge | Slow or unavailable dependency | Delayed processing and message handling |

<br>

## 3. Pattern 1: Request-Response

Request-response is a common synchronous pattern. One service sends a request to another service. The receiving service processes it and returns a response.

```text
Service A                    Service B
   |                            |
   |--------- Request --------->|
   |                            |
   |                       processes it
   |                            |
   |<--------- Response --------|
   |                            |
 continues
```

Example: the Order Service asks the Product Service:

```http
GET /products/25/availability
```

The Product Service responds:

```json
{
  "productId": 25,
  "available": true
}
```

Use request-response when the caller needs information immediately, the next step depends on the result, or the operation is naturally an API call.

**Watch out:** the caller depends on the other service being responsive. Set timeouts, handle errors, and avoid waiting indefinitely.

<br>

## 4. Pattern 2: Fire-and-Forget

Fire-and-forget means a service sends a message or request and does not wait for the receiver to return a result.

Example: after an order is confirmed, the Order Service sends a message asking the Notification Service to email the customer.

```text
Order Service                  Message Broker
     |                               |
     |------ Send email task ------->|
     |                               |
     | continues                     |
                                     |
                              Notification Worker
                                     |
                                sends email
```

The sender's work is not blocked while the email is being sent.

Important: fire-and-forget does not mean "send it and assume it definitely happened." Important work still needs reliable delivery, retry, and failure-handling arrangements.

Common uses:
- Sending confirmation emails.
- Generating reports.
- Creating thumbnails after an image upload.
- Recording analytics events.
- Other work that does not need to finish before the main response.

<br>

## 5. Pattern 3: Publish-Subscribe (Pub/Sub)

Publish-subscribe is a messaging pattern where a publisher announces an event, and interested subscribers receive it. The publisher does not need to know every subscriber.

Example: when an order is placed, several services may care:

- Notification Service sends an email.
- Analytics Service records the order.
- Shipping Service starts fulfillment.

```text
                       +--> Notification Service
                       |
Order Service --> Topic+--> Analytics Service
                       |
                       +--> Shipping Service
```

The Order Service publishes an event:

```json
{
  "eventType": "OrderPlaced",
  "orderId": 900,
  "customerId": 42
}
```

Interested services subscribe to the relevant topic or event stream.

Without pub/sub, the Order Service might need to call every interested service directly. With pub/sub, it publishes the event and subscribers process it independently.

### Event vs Command

An **event** describes something that has already happened, such as `OrderPlaced`.

A **command** asks someone to do something, such as `SendOrderConfirmationEmail`.

This distinction helps make messages easier to understand.

<br>

## 6. Pattern 4: Message Queue and Competing Consumers

A message queue allows producers to place work items into a queue. Consumers take messages from that queue and process them.

With competing consumers, multiple workers read from the same queue, and each message is handled by one worker under the queue's delivery rules.

```text
                 +--> Worker 1
                 |
Producer --> Queue+--> Worker 2
                 |
                 +--> Worker 3
```

Example: an image processing service receives 10,000 image-processing tasks. Instead of processing all images inside the upload request, it places tasks on a queue. Several workers process them.

Why use multiple consumers?
- Process more tasks in parallel.
- Increase processing capacity.
- Let work wait in the queue during traffic bursts.

### Queue vs Pub/Sub

| Message queue with competing consumers | Publish-subscribe |
|---|---|
| Work is shared among consumers | An event can be delivered to multiple subscribers |
| Often used to distribute tasks | Often used to notify interested services |
| Example: process an uploaded image once | Example: several services react to `OrderPlaced` |

The exact delivery behavior depends on the messaging technology and its configuration.

<br>

## 7. Pattern 5: Request-Reply over Messaging

Sometimes a service needs a response but does not want to use a direct HTTP or gRPC call. It can send a request message through a broker. The receiving service processes it and sends a reply message.

```text
Service A             Message Broker             Service B
   |                         |                       |
   |---- Request message --->|---------------------->|
   |                         |                  processes
   |                         |<---- Reply message ---|
   |<------ Reply message ---|                       |
```

The request may include a **correlation ID** so the caller can match the reply to the original request.

This can be useful when services already communicate through a broker or when work should be buffered. It is more complex than a direct request-response call: the caller must manage correlation IDs, waiting, timeouts, and missing replies.

<br>

## 8. Choosing Between REST, gRPC, and Messaging

These technologies are not exact substitutes for one another. They support different communication needs.

| Option | Typical style | Good fit |
|---|---|---|
| REST over HTTP | Synchronous request-response | Public APIs and straightforward service calls |
| gRPC | Usually synchronous request-response; also supports streaming | Efficient typed communication between services |
| Message broker | Usually asynchronous messaging | Background tasks, events, decoupled processing |

Example choices:
- A mobile app asks for current product details: REST may be a good fit.
- One internal service needs a fast, strongly defined call: gRPC may be a good fit.
- An order confirmation email can be sent later: a message queue is a good fit.
- Several services need to react to an order being placed: pub/sub is a good fit.

Choose based on the communication requirement, not just because a technology is popular.

<br>

## 9. Important Reliability Concepts

Communication between services can fail. A reliable design plans for that.

### 9.1 Timeout

A timeout is the maximum time a caller is willing to wait for a response.

For example, the Order Service may wait up to two seconds for a stock check. If there is no response by then, it stops waiting and handles the timeout.

Without timeouts, a service may keep waiting for a dependency that is stuck or unavailable. This can consume threads, connections, and other resources.

### 9.2 Retry

A retry means trying an operation again after a failure.

Retries can help with temporary network problems, but they must be used carefully. Retrying a read-only request is often safer than retrying a payment operation.

A payment may have succeeded even if the response was lost. Retrying it without protection could charge the customer twice.

### 9.3 Idempotency

An operation is **idempotent** when repeating it has the same intended effect as performing it once.

For example, setting an account's preferred language to English is naturally idempotent: setting it to English again does not create another change.

Creating a payment is not automatically idempotent. An idempotency key can help the service recognize that repeated requests represent the same intended operation.

### 9.4 Duplicate Messages

Message systems may deliver a message more than once, depending on the broker and delivery configuration. A consumer should be designed to handle duplicate messages safely.

For example, if the Notification Service receives the same `OrderPlaced` event twice, it should avoid accidentally sending two identical emails if the business requirement is one email per order.

### 9.5 Dead-Letter Queue

A dead-letter queue (DLQ) is a place where messages may be moved after they cannot be processed successfully under the configured retry or rejection rules.

```text
Main Queue --> Consumer
                 |
            repeated failure
                 |
                 v
          Dead-Letter Queue
```

A DLQ does not fix a failed message automatically. It gives operators a way to isolate and investigate it.

<br>

## 10. What Is Tight Coupling?

Two services are tightly coupled when one depends heavily on the details, availability, or behavior of another.

Example:

```text
Order Service --> Product Service
             --> Payment Service
             --> Notification Service
             --> Shipping Service
```

If the Order Service must call all four services directly before it can finish its main request, the request may become slow and fragile. A failure in one dependency can affect the whole operation.

Asynchronous messaging can reduce some runtime dependency. For example, the Order Service can record the order and publish an `OrderPlaced` event. Notification and analytics consumers can process it separately.

However, asynchronous messaging does not remove all coupling. Services still depend on message formats, event meanings, and delivery expectations.

<br>

## 11. Practical E-Commerce Example

Let's design the communication for a simple order.

### Step 1: Check product availability

The Order Service needs an immediate answer from the Product Service.

Use synchronous request-response:

```text
Order Service -- request --> Product Service
Order Service <-- response -- Product Service
```

### Step 2: Process payment

The Order Service needs to know whether payment succeeded before confirming the order. A synchronous call to the Payment Service may be suitable for a simple design. More complex payment workflows may use asynchronous status updates and a longer-running process.

### Step 3: Send confirmation email

The customer does not need to wait for the email to be delivered before the order confirmation page is shown.

Use asynchronous messaging:

```text
Order Service --> Queue --> Notification Worker
```

### Step 4: Update analytics and shipping

Multiple services may need to know that an order was placed.

Publish an `OrderPlaced` event:

```text
                         +--> Analytics Service
                         |
Order Service --> Topic -+--> Shipping Service
                         |
                         +--> Notification Service
```

### Summary of choices

| Task | Suitable pattern | Why |
|---|---|---|
| Check current stock | Synchronous request-response | Order flow needs an answer |
| Confirm payment result | Synchronous call or designed payment workflow | Order needs a reliable payment outcome |
| Send confirmation email | Asynchronous message | Email can be sent later |
| Notify analytics and shipping | Publish-subscribe | Multiple services react to the event |

This is an example design, not the only possible architecture. Real payment and order workflows need careful handling of partial failures and state transitions.

<br>

## 12. Common Beginner Mistakes

1. **Using synchronous calls for every task.** This can make a user request wait for work that could happen later.
2. **Using asynchronous messaging when an immediate answer is required.** A background message alone may not provide the result the user needs now.
3. **Assuming a message is processed exactly once.** Design consumers to handle duplicates unless your full messaging setup provides and guarantees the behavior you need.
4. **Retrying without considering duplicate effects.** Retrying payment or order creation can cause problems without idempotency.
5. **Forgetting timeouts.** A caller should not wait forever for another service.
6. **Making every service call every other service.** This can create a tangled dependency graph.
7. **Treating events and commands as the same thing.** An event says something happened; a command asks for something to happen.

<br>

## 13. Interview Questions and Answers

### Q1. What are service communication patterns?
They are common ways for services to exchange requests, responses, messages, or events.

### Q2. What is synchronous communication?
The caller sends a request and waits for the receiving service to respond before continuing that part of its work.

### Q3. What is asynchronous communication?
The sender sends a message or schedules work without waiting for the receiver to finish processing it.

### Q4. What is request-response?
One service sends a request to another service and receives a response, commonly over HTTP or gRPC.

### Q5. What is fire-and-forget?
A sender sends a message or request and does not wait for the receiver to return a result. Important work still needs reliable delivery and failure handling.

### Q6. What is publish-subscribe?
A publisher sends an event to a topic or event channel, and multiple interested subscribers can receive it.

### Q7. What is the difference between a queue and pub/sub?
A competing-consumer queue generally shares work among workers. Pub/sub allows multiple subscribers to receive an event independently.

### Q8. What is a timeout?
A limit on how long a caller waits for an operation or response.

### Q9. Why can retries be dangerous?
The first attempt may have succeeded even if its response was lost. Repeating the operation could create duplicate effects.

### Q10. What is idempotency?
Repeating an operation has the same intended effect as performing it once.

### Q11. What is a dead-letter queue?
A queue used to isolate messages that cannot be processed successfully under the configured handling rules.

### Q12. When would you use asynchronous communication?
For work that can happen later, such as sending emails, processing images, or notifying multiple services about an event.

### Q13. When would you use synchronous communication?
When the caller needs an immediate result to decide what to do next, such as checking current availability.

### Q14. What is tight coupling between services?
It is when one service depends heavily on another service's availability, timing, or internal behavior.

<br>

## 14. Exercises

Try to answer these before reading the suggested answers.

### Exercise 1
Explain synchronous and asynchronous communication in your own words.

### Exercise 2
Your Order Service needs to know immediately whether a product is in stock. Which communication style would you choose, and why?

### Exercise 3
After an order is placed, the system needs to send a confirmation email. Does the Order Service need to wait for the email to be sent? Which pattern could you use?

### Exercise 4
When an order is placed, both Analytics Service and Shipping Service need to know. Which pattern is a good fit?

### Exercise 5
A service calls another service but waits forever when that service becomes unavailable. What reliability mechanism is missing?

### Exercise 6
A payment request times out. Why should the caller not blindly send the same payment request again?

### Exercise 7
What is the difference between a command and an event? Give one example of each.

### Exercise 8
A message fails processing repeatedly. Where might the messaging system place it for investigation?

<br>

## 15. Suggested Answers

### Answer 1
Synchronous communication means the caller waits for a response. Asynchronous communication means the caller can continue while the receiver processes the message later.

### Answer 2
Use synchronous request-response, because the Order Service needs the stock answer before it can decide whether to proceed.

### Answer 3
No. The email can be sent later. The Order Service can publish a message to a queue for a Notification Worker.

### Answer 4
Publish-subscribe. The Order Service publishes an `OrderPlaced` event, and both services subscribe to it.

### Answer 5
A timeout.

### Answer 6
The first payment attempt may have succeeded even though its response was lost. A repeated request could create a duplicate charge. Use an idempotency mechanism and check the payment's status.

### Answer 7
A command asks for an action, such as `SendConfirmationEmail`. An event describes something that happened, such as `OrderPlaced`.

### Answer 8
A dead-letter queue (DLQ), if the broker and consumer configuration are set up to use one.

<br>

## 16. Final Summary

Remember these key ideas:

- Services communicate to complete workflows across business areas.
- Synchronous communication means the caller waits for a response.
- Asynchronous communication lets the sender continue while work is handled later.
- Request-response is useful when an immediate answer is needed.
- Fire-and-forget is useful for work that can happen later.
- Publish-subscribe lets multiple services react to an event.
- Competing consumers can share queued tasks among workers.
- Timeouts prevent callers from waiting forever.
- Retries need care because operations may have already succeeded.
- Idempotency helps protect against duplicate effects.
- A dead-letter queue isolates messages that repeatedly fail.

<br>

## 17. Readiness Checklist

You are ready to move on when you can explain these without looking at the lesson:

- [ ] Why services need to communicate.
- [ ] Synchronous vs asynchronous communication.
- [ ] Request-response.
- [ ] Fire-and-forget.
- [ ] Publish-subscribe.
- [ ] Competing consumers and message queues.
- [ ] Request-reply over messaging.
- [ ] When REST, gRPC, or a message broker may be appropriate.
- [ ] Timeouts, retries, and idempotency.
- [ ] Duplicate messages and dead-letter queues.
- [ ] How to choose communication patterns for an e-commerce order flow.

**Study recommendation:** Focus first on Sections 2–7. Make sure you can explain the difference between synchronous request-response and asynchronous messaging. Then study Section 11 and decide why each step uses its chosen communication pattern. You do not need to memorize broker-specific configuration yet; focus on the communication ideas.
