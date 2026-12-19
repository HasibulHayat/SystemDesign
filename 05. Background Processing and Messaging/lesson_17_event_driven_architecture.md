# Lesson 17: Event-Driven Architecture

## 1. What is event-driven architecture?

Imagine a customer places an order in an online store. Several things may need to happen afterward: inventory reserves products, email sends a confirmation, analytics records the order, and shipping prepares a shipment.

One service could call all the other services directly. But as a system grows, this creates many dependencies.

**Event-driven architecture (EDA)** is a way of designing software in which components communicate by producing and reacting to events.

An **event** is a record of something that has already happened.

Examples:
- `OrderPlaced`
- `PaymentCompleted`
- `UserRegistered`
- `ProductPriceChanged`
- `ShipmentDelivered`

The service that owns the event publishes it. Other services can subscribe and react to it.

```text
Order Service
     |
     | Publishes OrderPlaced
     v
Event Broker
     |
     +------> Inventory Service
     |
     +------> Email Service
     |
     +------> Analytics Service
```

The order service announces what happened. It does not need to know every service that may want to react.

<br>

## 2. What is an event?

An event describes a fact: something that has already happened.

Example:

```json
{
  "event_id": "evt-9001",
  "event_type": "OrderPlaced",
  "order_id": "ORD-1052",
  "customer_id": "CUS-204",
  "occurred_at": "2026-12-19T09:30:00Z"
}
```

A well-designed event usually contains:
- A unique event ID.
- An event type or name.
- The identifier of the entity involved.
- The time the event occurred.
- Relevant data or references to that data.
- A schema or version when needed.

Avoid putting unnecessary sensitive information into events. Consumers should receive only the data they need.

### Event vs command

- An **event** says that something happened.
- A **command** asks a component to do something.

| Event | Command |
|---|---|
| `OrderPlaced` | `ReserveInventory` |
| `PaymentCompleted` | `RefundPayment` |
| `UserRegistered` | `SendWelcomeEmail` |
| Reports a fact | Requests an action |
| Usually written in the past tense | Usually written as an instruction |

An event is a statement about the past. A command is a request that may succeed or fail.

<br>

## 3. The main parts of event-driven architecture

### 3.1 Event producer

The producer is the service that creates and publishes an event.

Example: the order service publishes `OrderPlaced` after successfully recording an order.

### 3.2 Event broker

The broker receives events and makes them available to consumers.

Examples include Apache Kafka, RabbitMQ, Amazon EventBridge, and Google Cloud Pub/Sub. Different brokers offer different delivery, routing, retention, and ordering features.

### 3.3 Event consumer

A consumer receives an event and performs a task in response.

For example:
- Inventory consumes `OrderPlaced` and reserves stock.
- Email consumes `OrderPlaced` and sends a confirmation.
- Analytics consumes `OrderPlaced` and updates reporting data.

### 3.4 Event handler

An event handler is the part of a consumer's application that contains the logic for handling a particular event.

For example, an `OrderPlaced` handler might:
1. Read the order ID.
2. Check whether this event has already been processed.
3. Load the order details.
4. Reserve inventory.
5. Record that the event was handled.

<br>

## 4. How event-driven architecture works

Let's follow an order event.

1. A customer places an order.
2. The order service validates and saves the order.
3. The order service publishes an `OrderPlaced` event.
4. The broker receives the event.
5. The broker makes it available to interested consumers.
6. The inventory consumer handles the event and reserves stock.
7. The email consumer handles the event and sends a confirmation.
8. The analytics consumer handles the event and updates its data.

```text
Customer
   |
   v
Order Service
   |
   | Save order
   v
Order Database

Order Service
   |
   | Publish OrderPlaced
   v
Event Broker
   |
   +------> Inventory Consumer ---> Inventory Database
   |
   +------> Email Consumer -------> Email Provider
   |
   +------> Analytics Consumer --> Analytics Store
```

The consumers can work independently. If the email provider is temporarily unavailable, the analytics consumer may still process the event.

<br>

## 5. Direct communication vs event-driven communication

### Direct communication

```text
                 +----> Inventory Service
                 |
Order Service ---+----> Email Service
                 |
                 +----> Analytics Service
```

This can be simple when there are only a few services and immediate responses are required.

But as the system grows:
- The order service needs to know about more services.
- A slow service can delay the order request.
- A service outage may affect the caller.
- Adding another consumer may require changing the producer.

### Event-driven communication

```text
Order Service
     |
     v
Event Broker
     |
     +----> Inventory Service
     |
     +----> Email Service
     |
     +----> Analytics Service
     |
     +----> Future Consumer
```

The order service does not need to know all the consumers.

| Direct communication | Event-driven communication |
|---|---|
| Caller invokes another service | Producer publishes an event |
| Often synchronous | Often asynchronous |
| Caller may depend on receiver availability | Consumers can process later, depending on broker durability |
| Direct dependencies are more visible | Producers and consumers are more loosely coupled |
| Useful when an immediate result is needed | Useful when several components react to a fact |

Event-driven communication is not automatically better. It adds infrastructure and makes it harder to understand the full request flow.

<br>

## 6. Event choreography

**Choreography** means services react to events independently, without one central service controlling every step.

Example:

```text
OrderPlaced
     |
     +----> Inventory Service
     |          |
     |          +----> StockReserved
     |
     +----> Notification Service
     |          |
     |          +----> CustomerNotified
     |
     +----> Analytics Service
                |
                +----> OrderRecorded
```

Each service decides what to do when it receives an event.

Benefits:
- Services are relatively independent.
- There is no central coordinator for every action.
- New consumers can subscribe without changing the original producer.

Challenges:
- A business workflow can become difficult to follow.
- It may be unclear which service is responsible for the next step.
- Failures across multiple services can be harder to coordinate.
- Event chains can become complicated.

Choreography is useful when reactions are independent and the workflow is not too complex.

<br>

## 7. Event orchestration

**Orchestration** means a central coordinator controls the steps in a workflow.

For example, an order workflow coordinator may:
1. Ask inventory to reserve stock.
2. Wait for the result.
3. Ask the payment service to authorize payment.
4. Ask shipping to create a shipment.
5. Update the order status.

```text
             Order Workflow Coordinator
                /        |        \
               v         v         v
          Inventory    Payment   Shipping
            Service    Service   Service
```

The coordinator tracks progress and decides what happens next.

| Choreography | Orchestration |
|---|---|
| Services react to events | Coordinator directs workflow steps |
| No central workflow controller | Central workflow controller |
| Good for independent reactions | Good for multi-step business workflows |
| Overall flow can be harder to trace | Overall flow is easier to inspect centrally |
| Coordination logic is distributed | Coordination logic is centralized |

Neither approach is always best. Some systems use both.

<br>

## 8. Eventual consistency

Imagine the order service saves an order and publishes `OrderPlaced`. The inventory service may receive the event a little later.

During that short period:
- The order database says the order exists.
- The inventory database may not yet show the stock reservation.

The different services do not become consistent at exactly the same moment.

**Eventual consistency** means that, if no new updates occur and processing succeeds, separate parts of the system are expected to become consistent over time.

```text
Time 1:
Order Service: Order = Placed
Inventory:     Reservation = Not yet created

Time 2:
Inventory consumer processes OrderPlaced

Time 3:
Order Service: Order = Placed
Inventory:     Reservation = Created
```

The user interface should not assume every service updates instantly. For example, show an order as "processing" while inventory is being confirmed.

Eventual consistency can improve independence and scalability, but applications must handle temporary differences in data.

<br>

## 9. Reliability: events can be duplicated or delayed

A reliable event-driven system must expect failures.

### Duplicate events

A broker may redeliver an event if a consumer processes it but fails before acknowledging it.

Solution: make event handlers idempotent. A consumer can store processed event IDs and avoid repeating the same business effect.

### Delayed events

A consumer may be busy or temporarily unavailable.

Solution:
- Monitor event age and processing lag.
- Scale consumers when safe.
- Set reasonable service expectations.
- Keep the user experience aware of pending work.

### Failed event handling

A consumer may repeatedly fail to process an event.

Solution:
- Retry temporary failures.
- Use backoff.
- Route messages that exceed retry limits to a dead-letter destination.
- Alert the team and provide a safe reprocessing process.

### Out-of-order events

Events may be processed in an order different from the business sequence, depending on the broker and architecture.

Solution:
- Use entity keys and partitioning where ordering is supported.
- Include event versions or sequence numbers where useful.
- Validate the current entity state before applying an update.
- Make handlers safe when events arrive late.

<br>

## 10. The transactional outbox pattern

Consider this problem:

1. The order service saves an order in its database.
2. It tries to publish `OrderPlaced`.
3. The database save succeeds.
4. Publishing to the broker fails.

Now the order exists, but consumers never receive the event.

The **transactional outbox pattern** helps solve this problem.

The service writes both the order record and an event record in an outbox table in the same database transaction. A separate process reads the outbox and publishes events to the broker.

```text
Order Service
     |
     | One database transaction
     v
+-----------------------------+
| Database                    |
|                             |
|  Order table                |
|  Outbox table               |
+-----------------------------+
              |
              | Outbox publisher reads event
              v
         Event Broker
              |
              v
          Consumers
```

If the transaction commits, both the order and the outbox event record exist. The publisher can retry publishing if the broker is temporarily unavailable.

The publisher may publish the same event more than once if it crashes at the wrong moment. Consumers should still be idempotent.

<br>

## 11. Schema evolution and event versioning

Events are contracts between producers and consumers.

Original event:

```json
{
  "event_type": "OrderPlaced",
  "order_id": "ORD-1052",
  "total": 125.50
}
```

Later, the producer adds a currency field:

```json
{
  "event_type": "OrderPlaced",
  "order_id": "ORD-1052",
  "total": 125.50,
  "currency": "USD"
}
```

An older consumer may not know about the new field.

Good event design should consider compatibility:
- Add optional fields rather than unexpectedly changing existing fields.
- Avoid changing the meaning or type of an existing field.
- Do not reuse removed field names or identifiers for a different meaning.
- Version event schemas when necessary.
- Test producers against the consumers that depend on their events.
- Document event ownership and expected behavior.

A schema registry can help manage and validate event schemas in systems that use supported formats and tooling.

<br>

## 12. Event-driven architecture vs message queues vs Kafka

These terms describe different things.

- **Event-driven architecture** is an architectural style: components react to events.
- **Message queue** is a messaging mechanism that holds messages for consumers.
- **Kafka** is a distributed event-streaming platform that can store and distribute event streams.

You can build an event-driven architecture using Kafka, RabbitMQ, cloud messaging services, or other technologies.

| Concept | What it describes |
|---|---|
| Event-driven architecture | How components communicate and react |
| Message queue | A mechanism for storing and delivering messages |
| Kafka | A platform for storing and streaming records |

<br>

## 13. When should you use event-driven architecture?

EDA is useful when:
- Several services need to react to the same business event.
- Services should be loosely coupled.
- Work can happen asynchronously.
- You need to absorb bursts of activity.
- Different consumers need to process the same event for different purposes.
- You are building event-based integrations or data pipelines.

EDA may be a poor fit when:
- The workflow needs an immediate answer from another service.
- The system is small and direct calls are simpler.
- The team cannot operate and monitor a broker reliably.
- The business process requires strict, immediate consistency across several steps.
- Debugging and tracing asynchronous flows would create more cost than value.

Start with the simplest architecture that meets the requirements.

<br>

## 14. Practical example: order processing

A customer places an order. The order service publishes an `OrderPlaced` event.

```text
                    Customer
                        |
                        v
                   Order API
                        |
                        v
                  Order Service
                        |
                        | Save order + outbox event
                        v
                    Database
                        |
                        v
                 Outbox Publisher
                        |
                        v
                   Event Broker
                 /       |       \
                v        v        v
           Inventory   Payment  Notification
            Service    Service    Service
                |        |          |
                v        v          v
          Stock state Payment state Email / SMS
```

A simplified workflow might be:

1. The order service validates the order.
2. It saves the order and an outbox event in one transaction.
3. The outbox publisher sends `OrderPlaced` to the broker.
4. Inventory receives the event and attempts to reserve stock.
5. Payment receives the relevant event or command and performs the required payment step.
6. Notification sends updates when the appropriate business event occurs.
7. Each service records its own state and publishes further events when appropriate.

**Important:** This is an illustrative architecture, not a complete payment workflow. Real order and payment systems need explicit state transitions, idempotency, failure handling, and compensation for steps that cannot be rolled back automatically.

<br>

## 15. Interview questions and answers

### Q1. What is event-driven architecture?

It is an architectural style where components communicate by publishing events and reacting to events from other components.

### Q2. What is an event?

An event is a record describing something that has already happened, such as `OrderPlaced`.

### Q3. What is the difference between an event and a command?

An event reports a fact. A command asks a component to perform an action.

### Q4. What is an event producer?

A service or application that creates and publishes events.

### Q5. What is an event consumer?

A service or application that receives events and performs actions in response.

### Q6. What is event choreography?

A pattern where services react to events independently, without one central workflow coordinator controlling every step.

### Q7. What is event orchestration?

A pattern where a central coordinator directs the steps of a multi-service workflow.

### Q8. What is eventual consistency?

It means different parts of a distributed system may temporarily show different states but are expected to become consistent over time if processing succeeds and updates stop.

### Q9. Why should event consumers be idempotent?

Because events may be delivered more than once. Idempotency helps prevent duplicate business effects.

### Q10. What is the transactional outbox pattern?

A pattern where a service writes its business data and an event record to an outbox table in the same database transaction. A separate publisher sends the event to the broker.

### Q11. What is a dead-letter queue used for?

It holds messages that could not be processed successfully under the configured retry policy so they can be inspected and handled.

### Q12. What are the disadvantages of event-driven architecture?

It adds operational complexity, asynchronous debugging, possible duplicate or delayed events, and eventual consistency concerns.

### Q13. Can Kafka be used to build event-driven architecture?

Yes. Kafka can store and distribute event streams that services consume independently.

### Q14. What is event schema evolution?

It is the process of changing event structures over time while managing compatibility with existing consumers.

### Q15. When is orchestration preferable to choreography?

Orchestration can be useful when a business workflow has many ordered steps, complex failure handling, or compensation logic that benefits from a central coordinator.

<br>

## 16. Exercises

Try answering each question before reading the suggested answer.

### Exercise 1

An order service directly calls email, inventory, and analytics services. Explain how an event-driven design could change this.

**Suggested answer:** The order service can publish `OrderPlaced` to a broker. Email, inventory, and analytics services can subscribe and react independently. This reduces direct dependencies between the order service and those consumers.

### Exercise 2

Is `OrderPlaced` an event or a command? Explain.

**Suggested answer:** It is an event because it reports that an order has already been placed.

### Exercise 3

Is `ReserveInventory` an event or a command?

**Suggested answer:** It is a command because it asks the inventory service to perform an action.

### Exercise 4

The order service shows an order as placed, but the inventory service has not yet reserved the stock. Is this necessarily a bug?

**Suggested answer:** Not necessarily. In an eventually consistent system, the inventory update may happen shortly afterward. The application must define what "placed" means and communicate intermediate states clearly.

### Exercise 5

A consumer processes an event, updates its database, and then crashes before acknowledging the message. What could happen?

**Suggested answer:** The broker may deliver the event again. The consumer should use an idempotency strategy, such as recording processed event IDs in a way that is safe with the business update.

### Exercise 6

Explain the difference between choreography and orchestration.

**Suggested answer:** In choreography, services react independently to events. In orchestration, a central coordinator controls the sequence of workflow steps.

### Exercise 7

The order database update succeeds, but publishing `OrderPlaced` fails. What pattern can help?

**Suggested answer:** The transactional outbox pattern. Save the order and an outbox event record in the same database transaction, then publish the event asynchronously.

### Exercise 8

A new field is added to an event. What should the producer team consider?

**Suggested answer:** Whether existing consumers can handle the change, whether the field should be optional, whether the change is backward compatible, and whether schema versioning or coordinated updates are needed.

### Exercise 9

Give one reason event-driven architecture may be a poor fit.

**Suggested answer:** If a caller needs an immediate response before it can continue, a synchronous API call may be simpler and more appropriate.

### Exercise 10

Several services need to react independently to `PaymentCompleted`. What architecture pattern could support this?

**Suggested answer:** Publish the event to a broker or topic, and let each service consume it independently using its own subscription or consumer group.

<br>

## 17. Final summary

Remember these key ideas:

1. Event-driven architecture is based on services publishing and reacting to events.
2. An event describes something that has already happened.
3. A command asks a component to perform an action.
4. Producers publish events, and consumers handle them.
5. A broker transports and may store events.
6. Choreography lets services react independently.
7. Orchestration uses a coordinator to manage a workflow.
8. Eventual consistency means different services may update at different times.
9. Consumers should be idempotent because duplicate delivery can happen.
10. The transactional outbox pattern helps avoid losing events between a database update and broker publishing.
11. Event schemas need careful evolution as systems change.
12. Event-driven architecture improves decoupling but adds operational and debugging complexity.

<br>

## 18. Readiness checklist

You are ready to move on when you can explain these ideas in your own words:

- [ ] What event-driven architecture is.
- [ ] What an event is.
- [ ] The difference between an event and a command.
- [ ] What producers, brokers, and consumers do.
- [ ] How a service publishes and handles an event.
- [ ] The difference between choreography and orchestration.
- [ ] What eventual consistency means.
- [ ] Why consumers need idempotency.
- [ ] What problem the transactional outbox pattern solves.
- [ ] Why event schemas need compatibility planning.
- [ ] When event-driven architecture is useful and when it may be unnecessary.

**Next lesson:** Lesson 18 — Webhooks and Event Delivery. We will learn how one application can notify another application over HTTP when an event occurs, and how to make webhook delivery reliable and secure.
