# Lesson 6 --- Monolithic Architecture

**Phase 2: Backend Architecture & Core System Components**  
**Module 1: API and Application Architecture**  
**Estimated study time:** 2--3 hours  
**Level:** Beginner

<br>

## 1. What you should learn

By the end of this lesson, you should be able to:

- Explain what a monolithic application is.
- Understand how the main parts of a monolith fit together.
- Distinguish a monolith from a modular monolith and microservices.
- Understand the advantages and disadvantages of monolithic architecture.
- Explain how a monolith is developed, deployed, and scaled.
- Identify common problems caused by poor module boundaries.
- Understand when a monolith is a good architectural choice.
- Recognize when an application may need to evolve beyond a monolith.

<br>

## 2. What is a monolithic architecture?

A **monolithic architecture** is an application architecture in which the main application components are built and deployed as one unit.

For example, imagine an online store. Its backend may contain modules for:

- User accounts
- Product catalog
- Shopping cart
- Orders
- Payments
- Notifications

In a traditional monolithic application, these modules are part of one application and are commonly packaged and deployed together.

A simplified view:

```text
             Client Applications
                     |
                     v
              Monolithic Backend
        +-----------------------------+
        | User Management             |
        | Product Catalog             |
        | Shopping Cart               |
        | Order Management            |
        | Payment Logic               |
        | Notifications               |
        +-----------------------------+
                     |
                     v
                  Database
```

The modules may be logically separated in the code, but they run as part of the same application deployment.

### Does monolithic mean one giant file?

No.

A monolith can have thousands of files, classes, packages, and modules. The defining characteristic is not the number of files. It is that the application is built and deployed as one unit.

A well-organized monolith can have clear internal boundaries.

<br>

## 3. How a monolithic application works

Consider a customer placing an order in an online store.

A simplified request flow:

```text
Customer
   |
   | Places an order
   v
API / Controller
   |
   v
Order Module
   |
   +------> Product / Inventory Module
   |
   +------> Payment Module
   |
   +------> User Module
   |
   v
Database
   |
   v
Response returned to customer
```

The modules can call one another through function calls or internal application interfaces.

For example:

1. The client sends a request to create an order.
2. The API layer validates the request and identifies the user.
3. The Order module checks the cart and order rules.
4. The Inventory module checks product availability.
5. The Payment module handles the payment operation.
6. The application stores the order and related data.
7. The API returns a response to the client.

The exact sequence depends on the application's business rules. The important point is that these modules are part of one deployed application.

<br>

## 4. Common layers inside a monolith

A monolithic application can still use a layered architecture.

A common design has the following layers:

```text
+----------------------------------+
| Presentation Layer               |
| Controllers / API Endpoints      |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Application Layer                |
| Use Cases / Application Services |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Domain / Business Layer           |
| Business Rules and Entities      |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Data Access Layer                 |
| Repositories / Database Queries  |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Database                         |
+----------------------------------+
```

### 4.1 Presentation layer

This layer receives requests and returns responses.

Examples:

- REST controllers.
- GraphQL resolvers.
- Input validation at the API boundary.
- Mapping application results into response formats.

### 4.2 Application layer

This layer coordinates application use cases.

Examples:

- Place an order.
- Register a customer.
- Cancel an order.
- Update a product.

It coordinates the work required to complete an operation.

### 4.3 Domain or business layer

This layer contains business rules and important domain concepts.

Examples:

- An order cannot be shipped before it is paid, if that is the business rule.
- A discount cannot exceed a defined limit.
- A cancelled order cannot be shipped.

### 4.4 Data access layer

This layer handles communication with databases or other storage systems.

Examples:

- Loading an order.
- Saving a customer.
- Updating inventory.
- Retrieving products.

### Why use layers?

Layers help separate responsibilities. This makes code easier to understand, test, and change.

A monolith does not have to use exactly these layers, but a clear separation of responsibilities is valuable.

<br>

## 5. Advantages of monolithic architecture

Monolithic architecture has several important advantages, especially for small and medium-sized applications.

### 5.1 Simple to start

You can build the initial application without first designing a distributed system.

You may need:

- One codebase.
- One main application deployment.
- One database.
- A straightforward development environment.

This can reduce the amount of infrastructure and coordination needed at the beginning.

### 5.2 Easier local development

Developers can often run the application locally without starting many independent services.

They can debug a request through the application using one debugger and one codebase.

### 5.3 Easier transactions

When related data is stored in one relational database, a business operation may be completed using a database transaction.

For example, creating an order and reserving inventory may involve multiple database updates that should succeed or fail together.

A database transaction can help preserve consistency when those changes are within the same database and transaction boundary.

### 5.4 Straightforward deployment

A traditional monolith is packaged and deployed as one application.

The deployment process may be simpler than coordinating multiple independently deployed services.

### 5.5 Lower operational complexity

A monolith may require fewer operational components than a microservices system.

For example, you may not initially need:

- A service discovery platform.
- A distributed tracing system across many services.
- A message broker for every internal interaction.
- Multiple independent deployment pipelines.
- Complex inter-service authentication.

These tools can still be useful in a monolith, but they are not automatically required just because the application has multiple modules.

<br>

## 6. Disadvantages of monolithic architecture

A monolith can become difficult to maintain as the application grows, especially when its internal structure is poorly designed.

### 6.1 The codebase can become difficult to understand

As features accumulate, developers may struggle to understand how one change affects other parts of the application.

This is more likely when modules depend heavily on one another.

### 6.2 Tight coupling

**Coupling** describes how strongly one component depends on another.

For example, if the Order module directly accesses internal database tables and implementation details belonging to the Payment module, the two modules are tightly coupled.

Changes in one module can unexpectedly break another.

### 6.3 Entire application deployment

In a traditional monolith, a change to one module commonly results in building and deploying the whole application.

Even if only the notification feature changed, the application may need a complete deployment.

### 6.4 Scaling limitations

If one part of the application needs more resources, the simplest monolithic scaling approach is often to add more instances of the entire application.

For example, if product search consumes most of the CPU, you may still need to run additional copies of the whole backend rather than scaling only the search component.

This can use more resources than necessary.

### 6.5 Technology flexibility is limited

A monolith commonly uses one primary technology stack and runtime.

Using a different programming language or runtime for one module may be possible, but it can add integration and deployment complexity.

### 6.6 A failure can affect the whole application

A serious bug, memory leak, or resource exhaustion in one part of the application can affect the entire process.

For example, a badly behaved report-generation operation may consume too much memory and make other application features unavailable.

This is not inevitable, but it is an important risk to manage.

<br>

## 7. Monolith vs modular monolith vs microservices

These terms are related, but they describe different architectural approaches.

### 7.1 Traditional monolith

A traditional monolith is one deployable application. Its internal modules may be poorly separated or strongly coupled.

```text
+----------------------------------+
|          One Application        |
|                                  |
| Users <--> Orders <--> Payments  |
|   ^          ^           ^       |
|   +----------+-----------+       |
|                                  |
+----------------------------------+
                 |
                 v
              Database
```

The main concern is not that it is one deployment. The concern is that internal responsibilities may become tangled.

### 7.2 Modular monolith

A **modular monolith** is still deployed as one application, but its internal modules have clear responsibilities and controlled dependencies.

```text
+---------------------------------------------+
|              One Application                |
|                                             |
|  +-----------+  +-----------+  +----------+ |
|  | Users     |  | Products  |  | Orders   | |
|  +-----------+  +-----------+  +----------+ |
|        |              |             |       |
|        +--------------+-------------+       |
|             Defined Interfaces              |
|                                             |
+---------------------------------------------+
                      |
                      v
                   Database
```

For example:

- The Order module owns order-related business rules.
- The Product module owns product-related business rules.
- The User module owns user-related business rules.
- Modules interact through defined interfaces rather than reaching into one another's internals.

A modular monolith can be a strong long-term architecture. It does not have to be a temporary step before microservices.

### 7.3 Microservices

A microservices architecture splits an application into multiple independently deployable services.

```text
             API Gateway
                  |
        +---------+---------+
        |         |         |
        v         v         v
     User      Product    Order
    Service    Service   Service
        |         |         |
        v         v         v
      User DB  Product DB  Order DB
```

Each service owns a specific business capability and can often be developed, deployed, and scaled independently.

Microservices communicate through network protocols such as HTTP, gRPC, or messaging systems.

### Comparison

```text
Area                Monolith
------------------  ---------------------------------------
Deployment          One application unit
Code organization   May be tightly coupled or modular
Communication      Usually in-process calls between modules
Scaling             Commonly scales the whole application
Operations          Often simpler initially
Data                Often one shared database
```

```text
Area                Modular Monolith
------------------  ---------------------------------------
Deployment          One application unit
Code organization   Clear internal modules and boundaries
Communication      Calls through defined module interfaces
Scaling             Commonly scales the whole application
Operations          Often simpler than distributed services
Data                May share a database with clear ownership
```

```text
Area                Microservices
------------------  ---------------------------------------
Deployment          Multiple independent services
Code organization   Separate service codebases or units
Communication      Network calls and/or messaging
Scaling             Services can scale independently
Operations          More distributed-system complexity
Data                Often separate data ownership per service
```

### The key distinction

A modular monolith and microservices can both have good module boundaries.

The main difference is the deployment and runtime boundary:

- Modular monolith: modules run together as one application.
- Microservices: services run as independently deployable units and communicate over a network.

<br>

## 8. What is a modular monolith in practice?

Let's design a modular monolith for an online store.

Possible modules:

```text
store-backend/
|
+-- users/
|   +-- api/
|   +-- application/
|   +-- domain/
|   +-- infrastructure/
|
+-- products/
|   +-- api/
|   +-- application/
|   +-- domain/
|   +-- infrastructure/
|
+-- orders/
|   +-- api/
|   +-- application/
|   +-- domain/
|   +-- infrastructure/
|
+-- payments/
|   +-- api/
|   +-- application/
|   +-- domain/
|   +-- infrastructure/
|
+-- notifications/
    +-- application/
    +-- infrastructure/
```

The exact folder structure depends on the programming language and framework. The important idea is that each module has a clear purpose.

### Example: order module

The Order module might expose an application-level interface:

```text
OrderModule
  - createOrder()
  - getOrder()
  - cancelOrder()
```

Other modules should use this interface instead of directly changing the Order module's internal data structures.

### Module ownership

A useful rule is:

**A module should own its business rules and control how other modules interact with it.**

For example, the Payment module should control payment state transitions. The Order module should not directly modify internal payment records.

This reduces coupling and makes future changes safer.

<br>

## 9. Database design in a monolith

A monolithic application commonly uses one database.

For example:

```text
                  Store Application
                         |
                         v
                  Relational Database
          +--------------------------------+
          | users                          |
          | products                       |
          | carts                          |
          | orders                         |
          | order_items                    |
          | payments                       |
          +--------------------------------+
```

Using one database can make some operations easier because related changes may be handled in a single transaction.

### Shared database does not mean no boundaries

Even if modules use the same database, they should have clear ownership of their data.

For example:

- The User module owns user profile rules.
- The Product module owns product catalog rules.
- The Order module owns order state and order-item rules.
- The Payment module owns payment state and payment records.

Other modules should not bypass these rules by directly updating another module's tables.

### Transactions

Imagine creating an order with several related database operations:

1. Create the order record.
2. Create order-item records.
3. Reserve inventory.
4. Record the initial order state.

If all relevant changes are handled within one database transaction, the database can commit them together or roll them back if the transaction fails.

However, not every operation belongs in one database transaction. External payment providers, email systems, and other remote services cannot simply be rolled back by your local database transaction.

<br>

## 10. Scaling a monolithic application

Scaling means increasing an application's ability to handle more traffic or work.

There are two common approaches.

### 10.1 Vertical scaling

Vertical scaling means giving one server more resources.

For example:

- More CPU.
- More memory.
- Faster storage.

```text
Before:

+------------------+
| App Server       |
| 2 CPU / 4 GB RAM |
+------------------+

After:

+----------------------+
| App Server           |
| 8 CPU / 32 GB RAM    |
+----------------------+
```

Advantages:

- Simple to understand.
- May require few application changes.
- Can be useful for early growth.

Disadvantages:

- Hardware has practical limits.
- Larger machines can become expensive.
- A single server may remain a single point of failure.

### 10.2 Horizontal scaling

Horizontal scaling means running multiple application instances.

```text
                 Clients
                    |
                    v
              Load Balancer
              /     |     \
             v      v      v
          App 1   App 2   App 3
             \      |      /
              \     |     /
                    v
                 Database
```

A load balancer distributes incoming requests across application instances.

Advantages:

- Can handle more concurrent traffic.
- Can improve availability when instances fail.
- Allows capacity to grow by adding instances.

Important considerations:

- Application instances should avoid relying on local in-memory state that must be shared across requests.
- Shared data may need a database, cache, or another shared service.
- Background jobs should be coordinated so work is not accidentally processed multiple times.
- The database may become the next bottleneck.

### Can a monolith scale horizontally?

Yes.

A monolith can run multiple identical instances behind a load balancer. Monolithic architecture does not mean that the application must run on only one server.

The main limitation is that the whole application is usually scaled together rather than scaling individual modules independently.

<br>

## 11. Common signs that a monolith is becoming difficult to manage

A growing monolith is not automatically a problem. Look for concrete symptoms.

### 11.1 Frequent merge conflicts

Many developers change the same tightly connected areas of the codebase, causing integration conflicts.

### 11.2 Changes have unexpected side effects

A small change in one feature repeatedly breaks unrelated features because module boundaries are unclear.

### 11.3 Deployment risk is increasing

A minor feature change requires extensive regression testing because the application is tightly coupled.

### 11.4 One workload dominates resource usage

For example, image processing or reporting consumes most of the application's CPU, affecting unrelated API requests.

### 11.5 Different parts need different scaling patterns

The search functionality may need far more capacity than the account-management functionality.

### 11.6 Teams block one another

Several teams need to coordinate every change and release because ownership boundaries are unclear.

These are signals to investigate the architecture. They do not automatically mean that microservices are the answer.

<br>

## 12. Should you move from a monolith to microservices?

Not necessarily.

Microservices introduce their own complexity:

- Network communication can fail.
- Data consistency becomes harder across services.
- Distributed tracing and monitoring become more important.
- Deployments and configuration become more complex.
- Service-to-service authentication is required.
- Testing across service boundaries can be harder.
- Operational work increases.

A well-structured monolith can support a large application and a sizable development team.

### Consider extracting a service when there is a clear reason

Examples:

- A component needs to scale independently.
- A business capability has a stable, clear boundary.
- A team needs independent ownership and release cycles.
- A workload has unusual resource or runtime requirements.
- A component needs a different technology for a justified reason.

### A gradual extraction approach

If you decide to split a module into a service:

1. Identify a module with a clear business responsibility.
2. Define the interface other modules will use.
3. Make sure the module's data ownership is understood.
4. Replace direct internal calls with a defined boundary.
5. Move the module behind a network API or messaging interface.
6. Handle timeouts, failures, authentication, and observability.
7. Deploy and monitor the new service.
8. Remove the old implementation only after the new path is working reliably.

Avoid splitting the application into services just to make the architecture look modern.

<br>

## 13. Example: choosing an architecture for a new online store

Imagine a small team is building a new e-commerce application.

The first version needs:

- User registration and login.
- Product browsing.
- Shopping cart.
- Order creation.
- Payment integration.
- Email notifications.

A modular monolith is a reasonable starting point.

Why?

1. The team can build and test one application.
2. The modules can still have clear responsibilities.
3. One deployment pipeline is easier to operate initially.
4. A shared relational database can support many transactional workflows.
5. The team can learn where the real scaling and ownership problems are before introducing distributed services.

A possible architecture:

```text
                 Web / Mobile App
                         |
                         v
                    REST API
                         |
                         v
              Modular Monolithic App
        +--------------------------------+
        | User Module                    |
        | Product Module                 |
        | Cart Module                    |
        | Order Module                   |
        | Payment Module                 |
        | Notification Module            |
        +--------------------------------+
                  |             |
                  v             v
              Database     Background Jobs
                                |
                                v
                           Email Provider
```

As the system grows, the team may decide that a particular capability should become an independent service. That decision should be based on real requirements and measured constraints.

<br>

## 14. Interview questions and answers

### Q1. What is monolithic architecture?

It is an architecture in which the main application components are packaged and deployed as one application unit.

### Q2. Does a monolith mean all code is in one file?

No. A monolith can contain many files and modules. The important characteristic is that it is deployed as one application unit.

### Q3. What are the advantages of a monolith?

It can be simpler to develop, test, deploy, and operate, especially for a small team or an early-stage product.

### Q4. What are the disadvantages of a monolith?

A poorly structured monolith can become tightly coupled, difficult to maintain, harder to scale selectively, and risky to change or deploy.

### Q5. What is a modular monolith?

It is a single deployable application organized into well-defined modules with controlled dependencies and clear responsibilities.

### Q6. What is the difference between a modular monolith and microservices?

A modular monolith runs its modules together as one application. Microservices are independently deployable services that communicate across process or network boundaries.

### Q7. Can a monolith use a load balancer?

Yes. Multiple instances of the monolithic application can run behind a load balancer.

### Q8. Can a monolith scale horizontally?

Yes. You can run multiple copies of the application. The whole application is generally scaled together.

### Q9. Why can a monolith become tightly coupled?

Modules may access one another's internal data and implementation details directly, creating dependencies that make changes risky.

### Q10. What is vertical scaling?

Increasing the resources of one machine, such as CPU, memory, or storage capacity.

### Q11. What is horizontal scaling?

Adding more application instances or machines to handle additional traffic or work.

### Q12. Why are database transactions often easier in a monolith?

Related modules may use the same database, allowing multiple changes to be committed or rolled back in one transaction when they share a transaction boundary.

### Q13. Should every monolith eventually become microservices?

No. A well-designed monolith may remain an appropriate architecture for the application's lifetime.

### Q14. What are signs that a module may need to become a separate service?

It may need independent scaling, deployment, team ownership, or a distinct runtime, and it should have a clear business boundary.

### Q15. What is the biggest mistake when adopting microservices?

Splitting an application without a clear need or boundaries. This adds distributed-system complexity without necessarily solving a real problem.

<br>

## 15. Practice exercises

Try these before checking the suggested answers.

### Exercise 1: Identify the architecture

An application has User, Product, Order, and Payment modules. All modules are part of one codebase and are deployed together as one application.

1. Is this a monolith or microservices?
2. Does the number of modules change the answer?
3. What would make it a modular monolith?

### Exercise 2: Find the coupling problem

The Order module directly updates the Payment module's database tables to mark a payment as complete.

1. What is the design problem?
2. Why is it risky?
3. Suggest a better module interaction.

### Exercise 3: Choose a scaling approach

A monolithic application is receiving more traffic.

For each situation, suggest vertical or horizontal scaling:

1. One server has unused capacity but needs more memory.
2. One application instance is reaching its CPU limit and the application can run multiple instances.
3. The database is the bottleneck.
4. Traffic increases unpredictably throughout the day.

Explain why adding application instances may not solve a database bottleneck.

### Exercise 4: Monolith or microservices?

Choose a likely starting architecture and explain your reasoning:

1. A small team is building its first online store.
2. A large organization has independently managed services with different scaling needs.
3. A simple internal inventory tool has a few users.
4. A mature system has a reporting workload that consumes much more CPU than the rest of the application.

There can be more than one reasonable answer.

### Exercise 5: Design module boundaries

Divide an online store into modules.

At minimum, include:

- Users
- Products
- Cart
- Orders
- Payments
- Notifications

For each module, write:

1. Its main responsibility.
2. One operation it should expose.
3. One kind of data or business rule it should own.

### Exercise 6: Understand deployment

A monolithic application has six modules. A developer changes only the Product module.

1. In a traditional monolith, what is commonly deployed?
2. Why can this increase deployment risk?
3. Name two practices that can reduce the risk.

### Exercise 7: Evaluate a proposed microservices migration

A team wants to split every module into a separate service because microservices are considered more modern.

List at least four questions the team should answer before proceeding.

### Exercise 8: Design a modular monolith

Sketch a high-level architecture for an online store using one application deployment.

Show:

- The API layer.
- At least four internal modules.
- The database.
- A background job component.
- How modules should interact.

<br>

## 16. Suggested answers

### Exercise 1

1. It is a monolith because the modules are deployed together as one application.
2. No. Having multiple modules does not automatically make an application microservices.
3. It becomes a modular monolith when the modules have clear responsibilities, controlled dependencies, and defined interfaces.

### Exercise 2

1. The Order module is reaching into another module's internal data.
2. It bypasses Payment's business rules and makes both modules depend on the same implementation details.
3. The Order module should call a defined Payment module interface, such as `getPaymentStatus()` or `requestPayment()`. The Payment module should control its own state changes.

### Exercise 3

1. Vertical scaling: increase the server's memory.
2. Horizontal scaling: add application instances, assuming the application supports it.
3. Investigate the database bottleneck directly. Possible actions include query optimization, indexing, caching, or database capacity changes.
4. Horizontal scaling may help handle variable application traffic. Automatic scaling can add and remove instances based on measured demand.

Adding application instances may increase the number of requests reaching the database. If the database is already overloaded, more application instances can make the bottleneck worse.

### Exercise 4

1. A modular monolith is a reasonable starting point: it is simpler to build and operate.
2. Microservices may fit because services have independent ownership and scaling needs.
3. A monolith is likely simpler and sufficient.
4. First measure and optimize the reporting workload. If it has a clear boundary and needs independent resources, extracting it may be reasonable. A background worker may also help.

### Exercise 5

One possible design:

```text
Module          Responsibility                 Example operation
--------------  -----------------------------  -------------------------
Users           Accounts and profiles          getUser()
Products        Product catalog                getProduct()
Cart            Shopping cart                   addItem()
Orders          Order lifecycle                 createOrder()
Payments        Payment processing and state    requestPayment()
Notifications   Email and other notifications   sendOrderConfirmation()
```

Each module should own its business rules and expose controlled interfaces to other modules.

### Exercise 6

1. The whole application is commonly built and deployed.
2. A change in one module can affect other modules, and the release may include more code than the feature change itself.
3. Automated tests and a staged deployment process can reduce risk. Code review, feature flags, health checks, and rollback procedures are also useful.

### Exercise 7

Possible questions:

- What specific problem are we trying to solve?
- Which modules have clear and stable business boundaries?
- Do any components genuinely need independent scaling?
- Do teams need independent deployment and ownership?
- How will services communicate?
- How will distributed failures and timeouts be handled?
- How will data ownership and consistency work?
- Do we have monitoring, logging, tracing, and deployment capabilities?

### Exercise 8

One possible architecture:

```text
                   Client
                     |
                     v
                  API Layer
                     |
        +------------+------------+
        |            |            |
        v            v            v
      Users       Products      Cart
        |            |            |
        +------------+------------+
                     |
                     v
                   Orders
                     |
                     v
                  Payments
                     |
                     v
                  Database

              Orders / Payments
                     |
                     v
               Background Jobs
                     |
                     v
                Notifications
```

In a real design, modules should communicate through defined interfaces. The diagram is a conceptual example, not a requirement that every module call every other module directly.

<br>

## 17. Lesson summary

You should now understand:

- A monolith is deployed as one application unit.
- A monolith can contain many well-organized modules.
- Layering separates presentation, application, business, and data-access responsibilities.
- Monoliths can be easier to develop, deploy, and operate initially.
- Poor internal boundaries can create tight coupling and make change difficult.
- A modular monolith has clear internal boundaries while remaining one deployment.
- Microservices are independently deployable services that communicate across boundaries.
- A monolith can scale vertically or horizontally.
- A shared database can simplify some transactions, but modules should still own their business rules.
- Moving to microservices should solve a real problem, not be done just because it is fashionable.

<br>

## 18. What you should be able to do before moving on

- [ ] Explain monolithic architecture in your own words.
- [ ] Explain why a monolith is not necessarily one giant code file.
- [ ] Describe the layers inside a typical monolithic application.
- [ ] Explain the advantages and disadvantages of a monolith.
- [ ] Distinguish a traditional monolith from a modular monolith.
- [ ] Explain the difference between a modular monolith and microservices.
- [ ] Explain vertical and horizontal scaling.
- [ ] Describe how database transactions can work inside a monolith.
- [ ] Identify signs that a monolith is becoming difficult to maintain.
- [ ] Explain why microservices should be adopted only when there is a clear reason.

**Next lesson:** Lesson 7 --- Load Balancers.
