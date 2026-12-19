# Lesson 16: Kafka Fundamentals

## 1. What is Apache Kafka?

Imagine a large online store. Every second, thousands of things may happen:

- Customers place orders.
- Payments are completed.
- Products are viewed.
- Inventory changes.
- Users sign in.

Different services may need to know about these events. For example, an analytics service may want to record every order, while an inventory service needs to react to orders that affect stock.

**Apache Kafka** is a distributed event-streaming platform. It allows applications to publish, store, and read streams of records called events.

You can think of Kafka as a durable, distributed event log: events are written to it and can be read by one or more consumers.

Kafka is often used for:
- Moving events between services.
- Collecting application logs and activity.
- Building real-time analytics pipelines.
- Streaming data between systems.
- Integrating services that need to react to business events.

Kafka is related to message queues, but it works differently from a traditional queue in important ways. We will compare them later in this lesson.

<br>

## 2. The basic Kafka architecture

Start with the main parts:

- **Producer:** an application that writes events to Kafka.
- **Topic:** a named stream where related events are stored.
- **Partition:** a section of a topic that stores an ordered sequence of records.
- **Broker:** a Kafka server that stores and serves topic partitions.
- **Consumer:** an application that reads events from Kafka.
- **Consumer group:** a group of consumers working together to read a topic.

A simple view:

```text
Producer
   |
   | Publish events
   v
Kafka Cluster
   |
   +---- Topic: orders
   |        |
   |        +---- Partition 0
   |        +---- Partition 1
   |        +---- Partition 2
   |
   +---- Topic: payments
            |
            +---- Partition 0
            +---- Partition 1

Consumers read events from topics
```

A Kafka cluster is made up of multiple brokers. The cluster stores topic partitions across those brokers.

<br>

## 3. What is a Kafka topic?

A **topic** is a named stream of related events.

Think of topics as labeled event streams.

Examples:

| Topic | Example events |
|---|---|
| `orders` | Order placed, order cancelled |
| `payments` | Payment authorized, payment completed |
| `users` | User registered, user updated |
| `product-views` | A customer viewed a product |
| `inventory` | Stock reserved, stock adjusted |

A producer writes events to a topic. Consumers subscribe to a topic and read its events.

For example:

```text
Order Service
     |
     | publishes OrderPlaced
     v
  orders topic
     |
     +------> Inventory Consumer
     |
     +------> Email Consumer
     |
     +------> Analytics Consumer
```

Each consumer application can read the same event stream for its own purpose.

<br>

## 4. What is a Kafka record?

A record is an individual item written to Kafka. It commonly contains:

- A key.
- A value.
- A timestamp.
- Optional headers.

For example, an order event might look like this:

```json
{
  "key": "order-1052",
  "value": {
    "event_type": "OrderPlaced",
    "order_id": "order-1052",
    "customer_id": "customer-204",
    "total": 125.50
  },
  "timestamp": "2026-12-19T10:30:00Z"
}
```

The key and value are often serialized into bytes before being sent to Kafka. Applications agree on a data format, such as JSON, Avro, or Protobuf.

The key is useful for choosing a partition and keeping related records together. We will explore that next.

<br>

## 5. What is a partition?

A topic can be split into multiple **partitions**.

Each partition is an ordered sequence of records. Kafka uses partitions to spread data across brokers and allow consumers to process different parts of a topic in parallel.

Example:

```text
Topic: orders

Partition 0:  [Event A] [Event D] [Event G] [Event J]
Partition 1:  [Event B] [Event E] [Event H] [Event K]
Partition 2:  [Event C] [Event F] [Event I] [Event L]
```

Kafka guarantees record order within a partition, not automatically across all partitions in a topic.

### Why use partitions?

Partitions help with:

1. **Scalability:** different partitions can be stored on different brokers.
2. **Parallel processing:** multiple consumers in a group can read different partitions.
3. **Throughput:** the topic can handle more data than a single partition may comfortably support.

### Important ordering example

Suppose an account has these events:

1. Money deposited.
2. Money withdrawn.
3. Account closed.

If these events must be processed in order, they should be routed to the same partition. A common approach is to use the account ID as the record key.

Kafka can then use the key to consistently choose a partition for records with that key, subject to the partitioning configuration.

<br>

## 6. What is a Kafka key?

A record key is an optional value used by Kafka's partitioning logic.

For example:

```text
Key: customer-100
Value: CustomerAddressChanged

Key: customer-200
Value: CustomerRegistered

Key: customer-100
Value: CustomerEmailChanged
```

If the same key is consistently mapped to the same partition, events for that customer are kept in that partition and retain their write order there.

This is useful when events for one entity must be processed in order.

**Important:** A key does not mean that every event for the entire topic is globally ordered. Ordering is within a partition.

<br>

## 7. What is a Kafka broker?

A **broker** is one Kafka server.

A Kafka cluster usually has multiple brokers. Brokers store topic partitions and handle producer and consumer requests.

For example:

```text
             Kafka Cluster
       +-----------------------+
       |                       |
       |  Broker 1             |
       |  orders: Partition 0  |
       |                       |
       |  Broker 2             |
       |  orders: Partition 1  |
       |                       |
       |  Broker 3             |
       |  orders: Partition 2  |
       |                       |
       +-----------------------+
```

Distributing partitions across brokers helps the cluster handle more data and traffic.

A production cluster also needs replication so that data can remain available if a broker fails.

<br>

## 8. Replication: what if a broker fails?

Kafka can keep copies of partitions on different brokers. This is called **replication**.

For a partition:
- The **leader replica** handles reads and writes for that partition.
- **Follower replicas** copy the leader's data.
- If the leader broker fails, Kafka can elect an eligible replica as the new leader.

Simplified example:

```text
Partition 0

Broker 1: Leader replica
Broker 2: Follower replica
Broker 3: Follower replica
```

If Broker 1 fails, an eligible follower may become the leader.

### Replication factor

The replication factor is the number of copies of a partition.

For example:
- Replication factor 1: one copy.
- Replication factor 2: two copies.
- Replication factor 3: three copies.

More replicas can improve fault tolerance, but they use more storage and network capacity.

Replication does not mean that data loss is impossible. Durability depends on settings and operational choices such as acknowledgements, replica availability, and minimum in-sync replicas.

<br>

## 9. What is an offset?

An **offset** is a record's position within a partition.

Imagine a partition contains these records:

```text
Partition 0

Offset 0: OrderPlaced
Offset 1: OrderPaid
Offset 2: OrderPacked
Offset 3: OrderShipped
Offset 4: OrderDelivered
```

A consumer uses offsets to keep track of where it is in the partition.

Offsets are partition-specific. Offset 3 in Partition 0 is not the same position as Offset 3 in Partition 1.

### Why are offsets important?

Offsets allow consumers to:
- Continue reading after restarting.
- Track progress.
- Re-read older records when needed.
- Control which records they have processed.

Kafka does not normally remove a record just because one consumer has read it. Records are retained according to the topic's retention settings.

<br>

## 10. What is a consumer group?

A **consumer group** is a set of consumers that work together to read a topic.

Kafka assigns partitions to consumers in a group. Within one group, a partition is assigned to at most one consumer at a time.

Example: a topic has three partitions and a consumer group has three consumers.

```text
Topic: orders

Partition 0 --------> Consumer 1
Partition 1 --------> Consumer 2
Partition 2 --------> Consumer 3
```

The consumers share the work.

### What if there are more consumers than partitions?

Suppose there are three partitions but five consumers in the same group.

Only three consumers can receive a partition assignment at that time. The other two will be idle for that topic.

### What if there is only one consumer?

One consumer can be assigned all three partitions, although it may not process them in parallel.

### Key rule

Within a consumer group, the number of active consumers that can read a topic in parallel is limited by the number of partitions.

<br>

## 11. Multiple consumer groups can read the same topic

This is a very useful Kafka feature.

Imagine the `orders` topic is read by three separate applications:

- Inventory service.
- Email service.
- Analytics service.

Each application can use its own consumer group.

```text
                     orders topic
                    /      |      \
                   v       v       v
             Inventory   Email   Analytics
              Group      Group     Group
```

Each group tracks its own offsets. Reading an event in one group does not normally prevent another group from reading it.

This is different from competing consumers within one group, where consumers share the work.

<br>

## 12. How does a consumer read messages?

A consumer subscribes to a topic and polls Kafka for records.

A simplified process:

1. The consumer starts.
2. It joins a consumer group.
3. Kafka assigns partitions to the group members.
4. The consumer fetches records from its assigned partitions.
5. The application processes the records.
6. The consumer commits offsets to record its progress.

```text
Consumer
   |
   | Poll for records
   v
Kafka Broker
   |
   | Return records from assigned partitions
   v
Consumer
   |
   | Process records
   v
Commit offsets
```

Kafka clients manage much of the communication, but application developers still need to choose safe processing and offset-commit behavior.

<br>

## 13. What does committing an offset mean?

Committing an offset means recording the consumer's progress so it can continue from the appropriate position later.

Consider this example:

```text
Offset 0: processed
Offset 1: processed
Offset 2: currently processing
Offset 3: not yet processed
```

If the consumer commits progress too early and crashes before processing Offset 2, it may skip work after restarting.

If it commits only after processing but crashes before the commit is saved, it may process Offset 2 again.

This is why consumer processing must be designed carefully.

A common practical approach is:
- Process the record.
- Safely save the result.
- Commit the offset after successful processing.

This can result in duplicate processing if a crash happens between saving the result and committing the offset. Idempotent processing helps protect against duplicate effects.

<br>

## 14. Kafka retention: why records remain available

In a traditional queue, a successfully acknowledged message is often removed from that queue.

Kafka works differently. Records are retained according to a configured retention policy, even after consumers read them.

For example, a topic may retain records for a certain number of days or until it reaches a configured storage limit.

This allows a consumer to:
- Restart and continue from its committed offset.
- Re-read records.
- Build a new consumer that starts from earlier retained data.
- Replay events to rebuild a derived view or recover a downstream system.

Kafka can also support log compaction for certain topics. Compaction keeps the latest value for each key over time, according to the topic's configuration.

<br>

## 15. Kafka vs a traditional message queue

Kafka and traditional message brokers both help applications exchange data, but their models differ.

| Traditional queue (common pattern) | Kafka (common pattern) |
|---|---|
| A message is often removed after successful acknowledgement | Records are retained according to topic retention settings |
| Often used to distribute tasks to workers | Often used to store and stream event records |
| Consumers commonly compete for messages in a queue | Consumers read partitions and track offsets |
| Redelivery is managed by the broker's queue rules | Consumers can re-read records by changing their offsets |
| Queue-based routing is common | Topics and partitions are central concepts |

These are general patterns, not absolute rules. Products differ, and both types of systems support several messaging use cases.

### When might you choose Kafka?

Kafka is often a good fit when:
- You need to stream large volumes of events.
- Multiple independent applications need to read the same event history.
- Consumers need to replay retained events.
- You need scalable, partitioned event processing.
- You are building data pipelines or real-time analytics.

A traditional queue may be a simpler fit when:
- You mainly need to distribute individual jobs among workers.
- You want a straightforward task queue with broker-managed acknowledgements and routing.
- You do not need a retained, replayable event log.

Choose based on the requirements, not popularity.

<br>

## 16. Kafka delivery and processing guarantees

Kafka has features that support reliable production and consumption, but the whole application still needs careful design.

### Producer acknowledgements

A producer can configure how much confirmation it needs from Kafka when sending a record.

At a high level:
- `acks=0`: the producer does not wait for broker acknowledgement.
- `acks=1`: the leader acknowledges the write.
- `acks=all`: the write is acknowledged after the required in-sync replicas have acknowledged it, subject to the cluster configuration.

Stronger acknowledgement settings can improve durability, but may affect latency and availability.

### Idempotent producer

Kafka supports idempotent producer behavior to help prevent duplicate records caused by certain producer retries within its supported scope.

This does not automatically make every consumer side effect exactly once.

### Transactions

Kafka supports transactions for certain workflows, including atomically writing records across Kafka partitions and coordinating consumed offsets with produced records.

However, a Kafka transaction does not automatically include an external database, email provider, or payment system. Those need their own reliability design.

<br>

## 17. Practical e-commerce example

A customer places an order. The order service publishes an event to Kafka.

```text
                         Order Service
                              |
                              | Publish OrderPlaced
                              v
                         Kafka Cluster
                              |
                         Topic: orders
                              |
                   +----------+----------+
                   |          |          |
                   v          v          v
              Inventory     Email     Analytics
              Consumer     Consumer   Consumer
              Group        Group      Group
                   |          |          |
                   v          v          v
              Reserve      Send       Update
              stock        email      dashboard
```

A possible flow:

1. The order service validates and saves the order.
2. It publishes an `OrderPlaced` event to the `orders` topic.
3. Kafka stores the record in a partition.
4. The inventory consumer group reads the event and reserves stock.
5. The email consumer group reads the same event and sends a confirmation.
6. The analytics consumer group reads the event and updates reporting data.
7. Each consumer group tracks its own offsets.
8. If a consumer restarts, it can continue from its committed progress, subject to retention and offset settings.

The services do not need to call each other directly to receive the event.

<br>

## 18. Important Kafka terms at a glance

| Term | Simple meaning |
|---|---|
| Kafka cluster | A group of Kafka brokers working together |
| Broker | One Kafka server |
| Topic | A named stream of records |
| Record | One event or message stored in Kafka |
| Partition | An ordered part of a topic |
| Key | Optional record value used for partitioning and related grouping |
| Producer | Application that writes records |
| Consumer | Application that reads records |
| Consumer group | Consumers sharing the work of reading a topic |
| Offset | A record's position within a partition |
| Leader replica | Replica that handles reads and writes for a partition |
| Follower replica | Replica that copies the leader |
| Retention | How long or how much data Kafka keeps |

<br>

## 19. Interview questions and answers

### Q1. What is Apache Kafka?

Kafka is a distributed event-streaming platform used to publish, store, and read streams of records.

### Q2. What is a topic?

A topic is a named stream of related records, such as `orders` or `payments`.

### Q3. What is a partition?

A partition is an ordered sequence of records within a topic. Partitions help Kafka scale storage and processing.

### Q4. Does Kafka guarantee ordering across an entire topic?

No. Kafka guarantees order within a partition. There is no automatic global ordering across all partitions.

### Q5. What is a broker?

A broker is one Kafka server that stores and serves topic partitions.

### Q6. What is replication?

Replication means keeping copies of a partition on multiple brokers to improve fault tolerance and availability.

### Q7. What is an offset?

An offset is the position of a record within a particular partition.

### Q8. What is a consumer group?

A group of consumers that share the work of reading a topic. Kafka assigns partitions among the group members.

### Q9. Can two different consumer groups read the same topic?

Yes. Each group tracks its own progress, so multiple applications can independently read the same topic.

### Q10. What happens if a topic has four partitions and a consumer group has six consumers?

At most four consumers can be assigned a partition at one time. The other two consumers will be idle for that topic.

### Q11. Why are Kafka records retained after consumption?

Retention allows consumers to restart, replay records, or let new applications read historical events, as long as the records remain available.

### Q12. What is the difference between Kafka and a traditional message queue?

Kafka commonly stores retained, partitioned event streams that consumers read using offsets. Traditional queues commonly distribute messages to consumers and remove them after acknowledgement. Exact behavior depends on the product.

### Q13. What is a consumer offset commit?

It records a consumer group's progress so that the consumer can resume from the appropriate position after restarting.

### Q14. What happens if a consumer processes a record but crashes before committing its offset?

The record may be processed again after restart. Consumers should be designed to handle duplicate processing safely.

### Q15. How does Kafka scale consumer processing?

A topic can be divided into partitions, and consumers in a group can read different partitions in parallel. The number of partitions limits the group's parallelism for that topic.

<br>

## 20. Exercises

Try answering each question before reading the suggested answer.

### Exercise 1

An online store has order, email, inventory, and analytics services. Why might Kafka be useful?

**Suggested answer:** The order service can publish an order event once. Each independent consumer group can read it and perform its own work without the order service directly calling every service.

### Exercise 2

What is the difference between a topic and a partition?

**Suggested answer:** A topic is a named stream of related records. A partition is one ordered part of that topic. A topic can have multiple partitions.

### Exercise 3

A topic has six partitions. How many consumers in one consumer group can actively receive partitions at the same time?

**Suggested answer:** At most six, because each partition is assigned to at most one consumer in the group at a time. Additional consumers in that group may remain idle.

### Exercise 4

Why might an application use an order ID as the key for order-related records?

**Suggested answer:** Records with the same key can be consistently routed to the same partition. This helps preserve their order within that partition.

### Exercise 5

A consumer commits its offset before saving the result to the database. The consumer then crashes. What could happen?

**Suggested answer:** After restarting, the consumer may continue after that record even though the result was never saved. The work may be lost from the application's point of view. A safer design is to commit progress only after successful processing, while making processing idempotent.

### Exercise 6

An analytics application and an email application both need to read every order event. Should they use the same consumer group or separate groups?

**Suggested answer:** Separate consumer groups. Each application needs its own independent progress and should receive the full stream.

### Exercise 7

A Kafka broker fails. What Kafka feature can help keep its partition data available?

**Suggested answer:** Replication. An eligible follower replica may become the partition leader, depending on the cluster's replica state and configuration.

### Exercise 8

Why is Kafka useful for replaying events?

**Suggested answer:** Kafka retains records according to topic retention settings. A consumer can read retained records again by adjusting or resetting its offsets.

### Exercise 9

A topic has two partitions, but the team starts five consumers in one consumer group. Will all five process records in parallel?

**Suggested answer:** No. At most two consumers can be assigned partitions at a time. The other consumers will be idle for that topic.

### Exercise 10

Does Kafka's idempotent producer guarantee that a payment is never charged twice by an external payment provider?

**Suggested answer:** No. Producer idempotence applies within Kafka's supported production scope. Payment side effects need their own idempotency strategy and payment-provider safeguards.

<br>

## 21. Final summary

Remember these key ideas:

1. Kafka is a distributed event-streaming platform.
2. Producers write records to topics.
3. Topics are divided into partitions.
4. Each partition is an ordered sequence of records.
5. Kafka brokers store and serve partitions.
6. Replication keeps copies of partitions on multiple brokers.
7. Consumers read records and track their progress with offsets.
8. Consumer groups share the work of reading partitions.
9. Separate consumer groups can independently read the same topic.
10. Kafka retains records according to configured retention policies.
11. Ordering is guaranteed within a partition, not across the whole topic.
12. Kafka can support event streaming, replay, and large-scale data pipelines.

<br>

## 22. Readiness checklist

You are ready to move on when you can explain these ideas in your own words:

- [ ] What Kafka is and what problems it helps solve.
- [ ] What a topic is.
- [ ] What a partition is and why topics have partitions.
- [ ] Why record keys can matter for ordering.
- [ ] What brokers do.
- [ ] What replication means.
- [ ] What offsets are.
- [ ] How consumer groups work.
- [ ] Why separate consumer groups can read the same topic.
- [ ] What happens when there are more consumers than partitions.
- [ ] Why Kafka retains records after a consumer reads them.
- [ ] How Kafka differs from a traditional task queue.

**Next lesson:** Lesson 17 — Event-Driven Architecture. We will connect producers, events, consumers, and services into a larger architecture and explore the benefits and trade-offs of designing systems around events.
