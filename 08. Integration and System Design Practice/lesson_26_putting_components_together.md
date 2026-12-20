# Lesson 26: Putting System Design Components Together

## 1. What You Will Learn

So far, you have studied many individual system design components:

- APIs and HTTP
- Monolithic applications
- Load balancers and reverse proxies
- API gateways
- Caching and Redis
- Background jobs and message queues
- Kafka and event-driven architecture
- Authentication and authorization
- Rate limiting and API security
- WebSockets
- Object storage and media delivery

In this lesson, we will connect these components into one application architecture.

The goal is not to use every technology in every system. The goal is to understand:

1. What problem the application has.
2. Which components help solve those problems.
3. How requests and data move through the system.
4. Why each component is placed where it is.
5. What happens when something fails.

We will use an e-commerce application as our main example.

<br>

## 2. Start With the Product Requirements

Imagine that we need to design an online shopping application.

Customers should be able to:

- Register and log in.
- Browse products.
- Search for products.
- View product details and images.
- Add products to a cart.
- Place orders.
- Pay for orders through a payment provider.
- Receive order notifications.

Sellers or administrators should be able to:

- Create and update products.
- Upload product images.
- Manage inventory.
- View orders.

These are functional requirements: things the application must do.

We also need non-functional requirements. These describe how well the application should work.

| Requirement | Example expectation |
|---|---|
| Availability | Users should usually be able to browse and shop |
| Performance | Product pages should load quickly |
| Scalability | The system should handle growing traffic |
| Security | Users must not access other users' accounts or orders |
| Reliability | A payment or order should not be accidentally processed twice |
| Durability | Confirmed orders should not disappear |
| Maintainability | Developers should be able to change features safely |

In a real design interview, clarify the requirements before selecting components. The examples above are illustrative requirements, not fixed universal targets.

<br>

## 3. A High-Level Architecture

Here is one possible architecture for the application.

```text
                         Customers / Sellers
                                  |
                                  v
                         +----------------+
                         | CDN            |
                         | Static assets  |
                         +----------------+
                                  |
                                  v
                         +----------------+
                         | Load Balancer  |
                         +----------------+
                                  |
                                  v
                         +----------------+
                         | API Gateway    |
                         | Routing, auth, |
                         | rate limits    |
                         +----------------+
                                  |
               +----------------+----------------+
               |                |                |
               v                v                v
        +-------------+  +-------------+  +-------------+
        | User        |  | Product     |  | Order       |
        | Service     |  | Service     |  | Service     |
        +-------------+  +-------------+  +-------------+
               |                |                |
               v                v                v
        +-------------+  +-------------+  +-------------+
        | User DB     |  | Product DB  |  | Order DB    |
        +-------------+  +-------------+  +-------------+
                                |
                                v
                         +-------------+
                         | Redis Cache |
                         +-------------+

                         Order Service
                                |
                                v
                         +-------------+
                         | Message     |
                         | Broker      |
                         +-------------+
                           |         |
                           v         v
                     +---------+ +-------------+
                     | Email   | | Inventory   |
                     | Worker  | | Worker      |
                     +---------+ +-------------+

       Product image upload:
       Browser -> API -> Object Storage -> Processing Worker -> CDN
```

This is a conceptual architecture. A smaller application might begin as one monolith with one database. The diagram shows logical responsibilities, not a requirement to deploy every service separately.

<br>

## 4. Understand the Main Layers

A useful way to understand the architecture is to group components by responsibility.

| Layer | Components | Main responsibility |
|---|---|---|
| Client and delivery | Browser, mobile app, CDN | User interface and delivery of static/media content |
| Traffic entry | Load balancer, API gateway | Receive, route, and control incoming requests |
| Application | User, Product, Order modules/services | Implement business rules |
| Data | Databases, Redis, object storage | Store records, cached values, and files |
| Async processing | Message broker, workers | Handle work outside the immediate request |
| Operations | Logs, metrics, traces, alerts | Help operate and troubleshoot the system |

Do not confuse these responsibilities:

- A load balancer distributes traffic across available application instances.
- An API gateway provides a controlled entry point for API requests.
- An application service implements business rules.
- A database stores durable application records.
- Redis can store temporary or cached data.
- A message broker transports asynchronous messages.
- A worker performs background tasks.
- A CDN delivers cached content closer to users.

<br>

## 5. Request Flow 1: Viewing a Product

A customer opens a product page.

The flow might look like this:

1. The browser requests product details.
2. The request reaches the load balancer.
3. The load balancer forwards it to an available API gateway instance.
4. The gateway routes the request to the Product Service.
5. The Product Service checks Redis for the product.
6. If the product is cached, Redis returns it.
7. If it is not cached, the service reads it from the product database.
8. The service may place the result in Redis for later requests.
9. The service returns product details to the browser.
10. The browser loads the product image from the CDN.

```text
Browser
   |
   v
Load Balancer
   |
   v
API Gateway
   |
   v
Product Service
   |
   +------> Redis cache (cache hit) ------> Return product
   |
   +------> Product Database (cache miss)
                    |
                    v
               Store in Redis
                    |
                    v
               Return product

Browser -------------------------------> CDN -> Product image
```

### Why use Redis here?

Popular products may be requested many times. Caching can reduce repeated database reads and improve response time.

But the database remains the durable source of product information. Redis is an optimization and should be treated according to the application's cache consistency needs.

### What if Redis is unavailable?

The Product Service may fall back to the database, provided the database can handle the extra load. The service should use timeouts and sensible limits rather than waiting indefinitely for Redis.

A cache failure should not automatically make product browsing impossible if the database path is healthy.

<br>

## 6. Request Flow 2: Logging In

A customer submits their email and password.

1. The browser sends the login request over HTTPS.
2. The request reaches the API gateway.
3. The gateway applies general request controls, such as rate limits.
4. The User Service retrieves the user's account record.
5. The service verifies the password using the stored password hash.
6. If the credentials are valid, the service creates or issues the application's chosen authentication credentials.
7. The browser receives the appropriate session cookie or token response.
8. Later requests include the required credential.
9. The application authenticates the user and checks permissions for each protected operation.

```text
Browser
   |
   | Login request over HTTPS
   v
API Gateway
   |
   v
User Service
   |
   v
User Database
   |
   v
Verify password hash
   |
   +---- invalid ----> Return safe login error
   |
   v
Create session / issue tokens
   |
   v
Browser
```

Important points:

- Passwords should never be stored as plain text.
- Passwords should be stored using an appropriate password-hashing algorithm.
- Login endpoints should have abuse protection.
- Authentication proves who the user is; authorization determines what the user can do.
- Sensitive credentials should be protected in transit and handled carefully by the client.

<br>

## 7. Request Flow 3: Adding an Item to the Cart

A customer adds a product to their cart.

There are several possible cart designs. For this example, assume the application stores active cart data in Redis and may persist or reconstruct it according to business requirements.

1. The browser sends an add-to-cart request.
2. The gateway routes it to the Cart functionality.
3. The application authenticates the customer.
4. The application checks that the product exists and is available for sale.
5. The cart is updated in Redis or another chosen cart store.
6. The application returns the updated cart.

Example:

```http
POST /api/cart/items
Authorization: Bearer <access-token>
Content-Type: application/json
```

```json
{
  "productId": "product_123",
  "quantity": 2
}
```

The server must not trust a price sent by the browser. It should obtain the authoritative price from its own product or pricing data.

### Important design question: Is a cart a reservation?

Usually, adding an item to a cart does not reserve inventory. If the business wants carts to reserve stock, it needs explicit reservation rules, expiration, and concurrency handling.

A cart and an inventory reservation are different concepts.

<br>

## 8. Request Flow 4: Placing an Order

Placing an order is more complicated than viewing a product because it changes important business data.

A simplified flow:

1. Customer submits the checkout request.
2. Order Service authenticates the customer.
3. It reads the cart and validates the items.
4. It obtains current prices and checks inventory.
5. It calculates the order total on the server.
6. It creates an order record with a state such as `PENDING_PAYMENT`.
7. It starts the payment process with the payment provider.
8. The payment result is confirmed through a trusted response or verified webhook.
9. The order state is updated.
10. A message or event is published for follow-up work, such as sending an email.

A simplified state flow:

```text
CART
  |
  v
PENDING_PAYMENT
  |
  +------ payment failed ------> PAYMENT_FAILED
  |
  v
PAID
  |
  v
PROCESSING
  |
  v
SHIPPED
  |
  v
DELIVERED
```

Real systems often need additional states, such as cancellation, refund, payment pending, fulfillment failure, or return.

### Why not trust the browser's payment result?

A browser redirect or client message is not sufficient proof that payment succeeded. The backend should verify the payment through the provider's trusted server-to-server mechanism, such as a verified webhook or an authenticated provider API lookup.

### Why use an idempotency key?

A customer may click the checkout button twice, or the browser may retry after a timeout.

An idempotency key lets the server recognize repeated attempts that represent the same logical operation. This helps prevent accidental duplicate orders or payment requests.

The server must store and enforce idempotency according to a well-defined scope and retention policy.

<br>

## 9. Request Flow 5: Background Notifications

After an order is confirmed, the customer should receive an email.

Sending email inside the checkout request can make checkout slower and less reliable. The email provider may be temporarily unavailable.

Instead, use asynchronous processing.

```text
Order Service
     |
     | OrderConfirmed event
     v
Message Broker
     |
     v
Email Worker
     |
     v
Email Provider
     |
     v
Customer
```

The Order Service completes the critical order operation and publishes an event for the notification workflow.

The Email Worker consumes the event and sends the email.

### Why is this useful?

- Checkout does not need to wait for email delivery.
- Email workers can scale independently.
- Temporary provider failures can be retried.
- Other consumers can react to the same event.

For example, an `OrderConfirmed` event could be consumed by:

- Email notification worker.
- Analytics consumer.
- Customer activity service.
- Fulfillment workflow.

### Important: event publication reliability

Imagine the order database update succeeds, but the application crashes before publishing the event. The order is confirmed, but no notification job is created.

A transactional outbox is one common solution. The application writes the business update and an outbox event in the same database transaction. A separate publisher reads the outbox and sends events to the broker.

Consumers should also be idempotent because messages can be delivered more than once.

<br>

## 10. Request Flow 6: Uploading a Product Image

A seller uploads an image for a product.

1. Seller requests upload permission from the backend.
2. Backend authenticates the seller and checks permission.
3. Backend creates an upload record and a unique storage key.
4. Backend returns a short-lived pre-signed upload URL.
5. Browser uploads directly to staging object storage.
6. Backend verifies that the expected object exists and checks its properties.
7. A processing job is placed on a queue.
8. A worker validates and scans the image.
9. The worker creates image variants.
10. Approved images are stored in object storage.
11. Product metadata is updated.
12. Customers receive image URLs that are delivered through the CDN.

```text
Seller Browser
     |
     | Request upload permission
     v
Backend API
     |
     +----> Database: create upload record
     |
     v
Pre-signed upload URL
     |
     v
Staging Object Storage
     |
     v
Backend verifies upload
     |
     v
Message Queue
     |
     v
Image Processing Worker
     |
     +----> Validate / scan
     +----> Resize / create variants
     |
     v
Approved Object Storage
     |
     v
CDN
     |
     v
Customer Browser
```

The application should not publish an image before it passes the required validation and processing steps.

For more detail, review Lesson 25.

<br>

## 11. Where Does the Database Fit?

A system can use one database or several databases, depending on its architecture and scale.

For a conceptual service-based design:

| Data | Possible owner |
|---|---|
| User accounts and credentials | User data store |
| Product details | Product data store |
| Orders and payment state | Order data store |
| Cart data | Redis or a durable cart store |
| Uploaded file metadata | Application database |
| Actual image and video bytes | Object storage |

### One database versus separate databases

A smaller application may use one relational database with separate tables or schemas for users, products, orders, and other features.

As the system grows, teams may separate data ownership by service. This can improve independent deployment and scaling, but it introduces complexity:

- Cross-service queries become harder.
- Data may be duplicated.
- A single ACID transaction across services is usually unavailable.
- Events and eventual consistency become more important.
- Operations and backups become more complex.

Do not split databases just because the application has multiple modules. Choose based on real requirements and operational capability.

<br>

## 12. How the Main Components Work Together

This table summarizes why each component appears in the example.

| Component | Why it is used |
|---|---|
| CDN | Delivers static assets and approved media efficiently |
| Load balancer | Distributes incoming traffic across application instances |
| API gateway | Provides API routing and shared controls |
| Application services/modules | Apply business rules |
| Relational database | Stores durable business records |
| Redis | Caches frequently accessed data or stores suitable short-lived data |
| Object storage | Stores uploaded file bytes |
| Message broker | Carries asynchronous events or jobs |
| Background workers | Perform slow or retryable tasks |
| Authentication | Establishes the user's identity |
| Authorization | Checks what the user may access or change |
| Rate limiting | Controls excessive request traffic |
| Observability tools | Help detect and investigate problems |

A component should be included because it solves a real problem, not because it is popular.

<br>

## 13. Failure Scenarios: What Happens When Something Breaks?

A good architecture explains not only the successful path but also failure behavior.

| Failure | Possible design response |
|---|---|
| One application instance crashes | Load balancer stops sending it new traffic; other instances continue |
| API gateway is unavailable | Run multiple gateway instances and monitor health |
| Redis is unavailable | Use a controlled database fallback if capacity allows |
| Database is unavailable | Return a controlled error for operations that require it; recover from backups and replicas according to the plan |
| Message broker is unavailable | Persist events in an outbox or durable mechanism and publish later |
| Worker crashes | Retry the job, with idempotent processing |
| Email provider is unavailable | Retry asynchronously and eventually use a dead-letter process |
| Payment provider times out | Treat the result as uncertain; verify status before retrying a charge |
| CDN has stale content | Use versioned URLs or controlled invalidation |
| Object upload is incomplete | Keep it unapproved and expire or resume it safely |

### A critical idea: uncertain outcomes

A timeout does not always mean an operation failed.

For example, the payment provider may have processed a charge, but the response may have been lost. If the application immediately sends a new charge request, the customer could be charged twice.

Use provider-supported idempotency, store operation identifiers, and verify the payment's status before retrying uncertain operations.

<br>

## 14. Scaling the Architecture

As traffic increases, identify which part is under pressure.

### Application scaling

Run multiple application instances behind a load balancer. Keep instances stateless where practical so requests can be handled by any healthy instance.

If a user session is stored only in one server's local memory, requests routed to another server may not find it. Use shared session storage or an appropriate token-based design.

### Database scaling

Possible techniques include:

- Indexing frequently queried columns.
- Improving slow queries.
- Connection pooling.
- Read replicas for suitable read-heavy workloads.
- Partitioning or sharding when justified.
- Separating workloads that compete for database resources.

A read replica may lag behind the primary database. Do not assume every read can safely use a replica, especially immediately after a write where read-after-write consistency matters.

### Cache scaling

Use Redis carefully:

- Set appropriate TTLs.
- Avoid caching sensitive data without a clear access model.
- Plan invalidation when source data changes.
- Monitor memory and eviction.
- Prevent cache stampedes for popular keys.

### Worker scaling

Add workers when processing demand grows, but monitor queue depth and job age. More workers are not always better if they overwhelm a database, external API, or storage system.

### CDN and object storage

Use CDN caching for suitable media and static content. Keep object storage as the origin for file bytes. Apply quotas and lifecycle policies to control storage usage.

<br>

## 15. Monolith or Microservices?

The architecture above uses logical services to explain responsibilities. It does not mean that every responsibility must run as a separate deployed service.

### Monolithic starting point

A monolith can contain modules such as:

- User module.
- Product module.
- Cart module.
- Order module.
- Payment module.
- Notification module.

They may run in one application deployment and use one database.

Advantages:

- Easier to build and deploy initially.
- Local function calls are simple.
- Fewer network and operational failure modes.
- Easier to use one database transaction across modules.

Disadvantages:

- The application may become difficult to maintain if boundaries are poor.
- All modules may need to be deployed together.
- Different parts cannot always scale independently.
- A failure or resource problem can affect the whole application.

### Microservices

Each service is independently deployed and owns a clear business capability and data boundary.

Advantages:

- Independent deployment and scaling.
- Clearer ownership across teams.
- Different services can use technologies suited to their needs.

Disadvantages:

- Network failures and timeouts become normal concerns.
- Distributed data consistency is harder.
- Observability and deployment become more complex.
- Service-to-service security and versioning require care.

### Practical recommendation

Start with a modular monolith when the team and product are small and there is no strong reason to distribute the application. Keep module boundaries clear. Extract a service when independent scaling, ownership, deployment, or reliability requirements justify the added complexity.

<br>

## 16. A Practical Design Method

When you receive a system design problem, use this sequence.

### Step 1: Clarify requirements

Ask what users need to do and what quality attributes matter.

### Step 2: Estimate scale

Estimate users, requests per second, data size, file sizes, and traffic patterns if the problem requires it.

### Step 3: Define APIs and main data

Identify the important operations and entities.

### Step 4: Draw the simplest high-level architecture

Start with clients, application, database, and any clearly necessary storage or external systems.

### Step 5: Walk through important request flows

Explain how a read, write, upload, payment, or notification moves through the system.

### Step 6: Identify bottlenecks

Consider database load, application CPU, network bandwidth, external providers, and background processing.

### Step 7: Add components only when justified

Examples:

- Add Redis if repeated reads create a performance problem.
- Add a queue if work should happen asynchronously.
- Add a CDN if static or media delivery needs geographic caching.
- Add a load balancer when multiple application instances are needed.
- Add service boundaries when independent ownership or scaling justifies them.

### Step 8: Explain failure handling and trade-offs

Discuss retries, timeouts, idempotency, backups, consistency, and what the system does when dependencies fail.

<br>

## 17. Interview Questions and Answers

### Q1. How would you design a basic e-commerce backend?

Start with requirements and core entities such as users, products, carts, orders, payments, and inventory. Define APIs and a durable database. Add authentication and authorization. Then consider caching, asynchronous processing, object storage, and CDN delivery where requirements justify them.

### Q2. What is the difference between a load balancer and an API gateway?

A load balancer distributes traffic across healthy instances. An API gateway is an API entry point that can route requests and apply shared API policies such as authentication, rate limiting, and request transformation. Some products combine capabilities, but the responsibilities are conceptually different.

### Q3. Why use Redis for product data?

It can cache frequently requested product information and reduce repeated database reads. The database remains the durable source of truth, and the system needs a strategy for expiration and invalidation.

### Q4. Why use a message broker after an order is confirmed?

It lets notifications and other follow-up tasks happen asynchronously. The checkout flow does not need to wait for every consumer to finish.

### Q5. Why should payment processing be idempotent?

Requests may be retried after timeouts or duplicate clicks. Idempotency helps ensure that repeating the same logical payment operation does not create multiple charges.

### Q6. Why should an uploaded product image not be immediately public?

The file may be malformed, unsafe, or disallowed. It should be validated and processed before publication.

### Q7. What is eventual consistency?

It means different parts of the system may temporarily show different versions of data, but are expected to converge when updates propagate successfully. It is common in event-driven, distributed systems.

### Q8. Would you use microservices for a small startup?

Not automatically. A modular monolith may be simpler and faster to operate. Microservices are useful when their independent deployment, scaling, or ownership benefits outweigh the distributed-system complexity.

### Q9. What happens if Redis goes down?

The application can fall back to the database if designed to do so and if the database has enough capacity. It should use timeouts, avoid uncontrolled retries, and monitor the increased database load.

### Q10. What happens if a worker processes the same event twice?

The consumer should be idempotent. It can record processed event IDs or use stable business identifiers and safe state transitions to avoid duplicate side effects.

### Q11. Why use a CDN for product images?

A CDN can cache images near customers, reduce latency, and reduce repeated origin requests.

### Q12. How do you prevent one user's cart or order from being accessed by another user?

Authenticate the request and enforce authorization using the identity and ownership of the requested resource. Do not rely only on a user ID supplied by the client.

### Q13. Why might a database read replica return old data?

Replication is often asynchronous, so updates may take time to reach the replica. Use the primary or another consistency-aware approach for reads that must immediately reflect a recent write.

### Q14. What is a transactional outbox?

It is a pattern where the application stores a business change and an event record in the same database transaction. A separate publisher sends the event to the message broker, reducing the chance that a committed business change is never published.

### Q15. How do you decide whether to add a new infrastructure component?

Identify the problem first, evaluate simpler alternatives, and consider the operational cost and failure modes the component introduces. Add it when the benefits justify the complexity.

<br>

## 18. Exercises

Try these before reading the suggested answers.

### Exercise 1: Draw the architecture

Draw a high-level architecture for the e-commerce application. Include the browser, load balancer, API gateway, application, database, Redis, message broker, worker, object storage, and CDN.

Label the responsibility of each component.

### Exercise 2: Trace a product read

Explain every step from the moment a customer opens a product page until the product details and image appear.

Include what happens on a Redis cache hit and cache miss.

### Exercise 3: Trace an order

Explain the flow from checkout to confirmed order and email notification.

Identify where idempotency is important and why a verified payment result is needed.

### Exercise 4: Handle a Redis outage

Redis becomes unavailable during a large sale. What could happen to the database? Describe a safe fallback strategy.

### Exercise 5: Handle an uncertain payment

The payment request times out. You do not know whether the provider charged the customer. What should the application do before attempting another charge?

### Exercise 6: Choose monolith or microservices

A small team is building its first version of the shopping application. Would you start with a monolith or microservices? Explain your reasoning and what might cause you to change later.

### Exercise 7: Identify unnecessary components

A small internal application has 20 users, low traffic, no file uploads, and one application server. Someone proposes adding Kafka, Redis, a CDN, an API gateway, and ten microservices.

Which components would you add now, if any? Explain why.

### Exercise 8: Find the consistency problem

The Order Service saves an order as confirmed. The application crashes before publishing `OrderConfirmed` to the message broker. What could happen, and how could a transactional outbox help?

<br>

## 19. Suggested Exercise Answers

### Answer 1: Architecture

A good diagram shows the browser sending API requests through the load balancer and gateway to the application. The application reads and writes the database, uses Redis for suitable cached data, and publishes asynchronous work to a broker. Workers consume jobs and may use object storage. The CDN delivers approved media to users.

### Answer 2: Product read

The browser requests the product. The load balancer selects a healthy application entry point. The gateway routes the request to product functionality. The service checks Redis. On a hit, it returns the cached data. On a miss, it reads the database, may populate Redis, and returns the data. The browser separately loads the image from the CDN.

### Answer 3: Order

The application validates the cart, recalculates prices, checks inventory, creates a pending order, and initiates payment. It verifies the provider's result before marking the order paid or confirmed. It then publishes an event for notification work. Idempotency is important for checkout, payment requests, webhook handling, and event consumers.

### Answer 4: Redis outage

If every request falls back to the database, the database may receive a sudden traffic spike. Use short timeouts, controlled fallback, request limits, and possibly temporary degradation for nonessential features. Restore Redis and monitor database load. The right behavior depends on database capacity and which data is cached.

### Answer 5: Uncertain payment

Do not blindly create a new charge. Check the provider's status using the original payment or idempotency reference. Retry only according to the provider's documented idempotency and recovery behavior.

### Answer 6: Monolith or microservices

A modular monolith is usually a sensible starting point for a small team. It reduces deployment and network complexity. Clear module boundaries make later extraction possible if independent scaling, deployment, or team ownership becomes necessary.

### Answer 7: Unnecessary components

Start with a simple application and database, plus basic monitoring, backups, HTTPS, and authentication as required. Add infrastructure only when a real need appears. Kafka, multiple services, Redis, and a CDN may add operational work without meaningful benefit at this scale.

### Answer 8: Consistency problem

The order is saved, but consumers never receive the event, so the customer may not get a notification and other workflows may not run. With a transactional outbox, the order update and outbox event are saved in the same database transaction. A publisher can later retry sending the event.

<br>

## 20. Final Summary

A complete application is not just a collection of technologies. It is a set of responsibilities and data flows.

In our e-commerce example:

- The **browser** sends requests and displays results.
- The **load balancer** distributes incoming traffic.
- The **API gateway** routes and controls API requests.
- The **application** implements business rules.
- The **database** stores durable business information.
- **Redis** accelerates suitable reads and stores suitable short-lived data.
- The **message broker** carries asynchronous work and events.
- **Workers** handle slow tasks such as notifications and image processing.
- **Object storage** stores file bytes.
- The **CDN** delivers approved media efficiently.
- **Authentication and authorization** protect user accounts and resources.
- **Observability** helps teams understand system behavior and failures.

The most important lesson is this:

**Do not add components because they are fashionable. Add them because a requirement or a measured problem justifies them.**

<br>

## 21. Readiness Checklist

You are ready to move on when you can:

- [ ] Explain the purpose of every major component in the architecture.
- [ ] Trace a product-read request from browser to database and back.
- [ ] Explain how Redis helps and what happens when it fails.
- [ ] Trace login and explain authentication versus authorization.
- [ ] Trace checkout and explain payment verification and idempotency.
- [ ] Explain why notifications should often be asynchronous.
- [ ] Explain how uploaded images are validated, processed, and delivered.
- [ ] Describe how the system handles duplicate messages and worker failures.
- [ ] Explain the difference between a modular monolith and microservices.
- [ ] Justify why a component belongs in the design.

**Study recommendation:** Draw the complete e-commerce architecture without looking at the lesson. Then choose three flows—product browsing, checkout, and image upload—and explain every request, data store, and failure point aloud.
