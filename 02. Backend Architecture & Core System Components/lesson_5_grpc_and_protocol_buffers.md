# Lesson 5 --- gRPC and Protocol Buffers

**Phase 2: Backend Architecture & Core System Components**  
**Module 1: API and Application Architecture**  
**Estimated study time:** 2--3 hours  
**Level:** Beginner

<br>

## 1. What you should learn

By the end of this lesson, you should be able to:

- Explain what gRPC is and what problems it solves.
- Understand Protocol Buffers (Protobuf).
- Read a basic `.proto` file.
- Understand services, RPC methods, messages, and fields.
- Explain the four gRPC communication patterns.
- Understand how gRPC uses HTTP/2.
- Compare gRPC with REST and GraphQL.
- Identify when gRPC is a good choice.
- Recognize common gRPC design and operational considerations.

<br>

## 2. What is gRPC?

**gRPC** is a remote procedure call (RPC) framework. It allows one application to call a function exposed by another application over a network.

Imagine an e-commerce system with separate services:

- Order Service
- Inventory Service
- Payment Service
- User Service

When a customer places an order, the Order Service may need to ask the Inventory Service whether an item is available.

With gRPC, the Order Service can call a method such as:

```text
CheckStock(productId, quantity)
```

The Inventory Service receives the request, performs the operation, and returns a response.

The calling service can write code that feels similar to calling a local method, even though the call happens across a network.

### What does RPC mean?

RPC stands for **Remote Procedure Call**.

- **Procedure or function:** A named operation that performs work.
- **Remote:** The operation runs in another process or on another machine.
- **Call:** One application requests that operation and receives a result.

A remote call is not the same as a local function call. It can fail because of network problems, timeouts, server errors, or unavailable services.

<br>

## 3. What is Protocol Buffers?

**Protocol Buffers**, commonly called **Protobuf**, is a language-neutral, platform-neutral mechanism for serializing structured data.

Serialization means converting structured data into a format that can be transmitted or stored. Deserialization means converting it back into structured data.

For example, an application may have this product data:

```text
id: 42
name: "Mechanical Keyboard"
price: 79.99
```

Protobuf defines the structure in a `.proto` file. Tools can generate code for supported programming languages to encode and decode messages.

### Why use Protobuf?

Protobuf is designed to be:

- Compact: encoded messages are often smaller than equivalent JSON.
- Efficient: generated code handles serialization and deserialization.
- Language-neutral: services written in different languages can share message definitions.
- Schema-based: structure and field types are defined explicitly.
- Evolvable: fields can be added while preserving compatibility when schema rules are followed.

### Protobuf is not gRPC

These technologies are related but different:

- **gRPC** is the RPC framework used for communication.
- **Protobuf** is a common interface definition and serialization format used with gRPC.

gRPC can support other serialization formats, but Protobuf is its most common default.

<br>

## 4. How gRPC works

A simplified gRPC request lifecycle:

```text
Client Service
      |
      | Calls a generated client method
      v
gRPC Client Stub
      |
      | Encodes request message
      v
HTTP/2 Connection
      |
      v
gRPC Server
      |
      | Decodes request message
      v
Server Method / Business Logic
      |
      | Creates response message
      v
HTTP/2 Response
      |
      v
Client receives result
```

1. **Define the contract:** Developers describe messages and service methods in a `.proto` file.
2. **Generate code:** Protobuf and gRPC tooling generate client and server code.
3. **Implement the server:** The server implements the declared methods.
4. **Call the method:** The client uses a generated stub to call a remote method.
5. **Transmit the request:** gRPC serializes the request and sends it over HTTP/2.
6. **Execute the method:** The server decodes the message and runs the implementation.
7. **Return the response:** The server serializes the result and sends it back.

The generated client code is often called a **client stub**. It provides methods that hide much of the low-level network communication.

<br>

## 5. Understanding a `.proto` file

A `.proto` file defines the data messages and service methods shared by the client and server.

Here is a simple example:

```protobuf
syntax = "proto3";

package store;

message ProductRequest {
  int64 product_id = 1;
}

message ProductResponse {
  int64 id = 1;
  string name = 2;
  double price = 3;
  bool in_stock = 4;
}

service ProductService {
  rpc GetProduct(ProductRequest) returns (ProductResponse);
}
```

Let's understand each part.

### 5.1 Syntax and package

```protobuf
syntax = "proto3";
package store;
```

The syntax declares the Protobuf language version. The package organizes definitions and helps avoid naming conflicts.

### 5.2 Messages and fields

```protobuf
message ProductRequest {
  int64 product_id = 1;
}
```

A message is a structured data object. Here:

- `product_id` is the field name.
- `int64` is its data type.
- `1` is its field number.

Every field has a unique number within its message. Field numbers are used in binary encoding and are part of the compatibility contract.

### 5.3 Common Protobuf types

```text
Protobuf type   Meaning
--------------  ----------------------------------
string          Text
bool            true or false
int32           32-bit signed integer
int64           64-bit signed integer
uint32          32-bit unsigned integer
uint64          64-bit unsigned integer
float           32-bit floating-point number
double          64-bit floating-point number
bytes           Raw byte data
```

### 5.4 Repeated fields

Use `repeated` when a field can contain multiple values.

```protobuf
message ProductListResponse {
  repeated ProductResponse products = 1;
}
```

This means `products` is a list of product messages.

### 5.5 Nested messages

Messages can contain other messages.

```protobuf
message Address {
  string city = 1;
  string country = 2;
}

message Customer {
  int64 id = 1;
  string name = 2;
  Address address = 3;
}
```

### 5.6 Field number rules

- Do not change a field number after it has been used in a released schema.
- Do not reuse a field number from a deleted field.
- Reserve deleted field numbers and names when appropriate.
- Add new fields with new field numbers.

Example:

```protobuf
message ProductResponse {
  reserved 4;
  reserved "old_stock_status";

  int64 id = 1;
  string name = 2;
  double price = 3;
}
```

Reserving removed identifiers helps prevent accidental reuse.

<br>

## 6. Define a gRPC service

A gRPC service declares the remote methods a server makes available.

```protobuf
syntax = "proto3";

package inventory;

message CheckStockRequest {
  int64 product_id = 1;
  int32 quantity = 2;
}

message CheckStockResponse {
  bool available = 1;
  int32 available_quantity = 2;
}

service InventoryService {
  rpc CheckStock(CheckStockRequest) returns (CheckStockResponse);
}
```

This declares a service called `InventoryService` with a method called `CheckStock`.

The method accepts a `CheckStockRequest` and returns a `CheckStockResponse`.

The `.proto` file declares the contract. It does not implement the stock-checking business logic. The server developer must implement that method.

### What is a generated client stub?

After compiling the `.proto` file with the appropriate tools, client code can call the method through generated code.

Conceptual example:

```javascript
const response = await inventoryClient.checkStock({
  productId: 42,
  quantity: 2
});
```

The actual generated method names and calling conventions depend on the language and gRPC library. The stub handles network communication, serialization, and response handling.

<br>

## 7. The four gRPC communication patterns

gRPC supports four main communication patterns.

### 7.1 Unary RPC

One request and one response.

```text
Client                  Server
  |                        |
  |------ Request -------->|
  |                        |
  |<----- Response --------|
  |                        |
```

Example: retrieve one product.

```protobuf
rpc GetProduct(ProductRequest) returns (ProductResponse);
```

### 7.2 Server streaming RPC

The client sends one request, and the server returns a stream of responses.

```text
Client                  Server
  |                        |
  |------ Request -------->|
  |                        |
  |<----- Response 1 -------|
  |<----- Response 2 -------|
  |<----- Response 3 -------|
```

Example: request a shipment's tracking history and receive updates as a stream.

```protobuf
rpc TrackShipment(ShipmentRequest) returns (stream TrackingUpdate);
```

### 7.3 Client streaming RPC

The client sends multiple messages, and the server returns one response.

```text
Client                  Server
  |                        |
  |------ Message 1 ------>|
  |------ Message 2 ------>|
  |------ Message 3 ------>|
  |                        |
  |<------ Response -------|
```

Example: send a sequence of measurements and receive one final summary.

```protobuf
rpc UploadMeasurements(stream Measurement) returns (UploadSummary);
```

### 7.4 Bidirectional streaming RPC

Both client and server send multiple messages over the same RPC.

```text
Client                  Server
  |                        |
  |------ Message 1 ------>|
  |<------ Message 1 ------|
  |------ Message 2 ------>|
  |<------ Message 2 ------|
  |------ Message 3 ------>|
  |<------ Message 3 ------|
```

Example: a live collaboration session where both sides exchange updates.

```protobuf
rpc Chat(stream ChatMessage) returns (stream ChatMessage);
```

The two streams operate independently. The client and server can send messages as they become available.

### Summary of the four patterns

```text
Pattern              Client sends        Server sends
-------------------  ------------------  ------------------
Unary                One message         One message
Server streaming     One message         Multiple messages
Client streaming     Multiple messages   One message
Bidirectional        Multiple messages   Multiple messages
```

<br>

## 8. Why does gRPC use HTTP/2?

gRPC commonly uses HTTP/2 as its transport.

### 8.1 Multiplexing

HTTP/2 allows multiple streams to share one connection. Several request and response streams can be active at the same time.

### 8.2 Binary framing

HTTP/2 uses binary framing rather than HTTP/1.1's textual message format. This helps make the transport protocol efficient to parse and manage.

### 8.3 Header compression

HTTP/2 uses HPACK header compression to reduce repeated header data.

### 8.4 Streaming support

HTTP/2 streams provide a foundation for gRPC's client, server, and bidirectional streaming patterns.

### Important distinction

HTTP/2 does not make every gRPC call automatically fast. Performance also depends on:

- Network latency.
- Message size.
- Serialization and deserialization.
- Server implementation.
- Database and downstream service performance.
- Connection management.
- Timeouts and resource limits.

<br>

## 9. gRPC vs REST vs GraphQL

These technologies solve related but different API design problems.

### High-level comparison

```text
Area              REST
----------------  --------------------------------------
Style             Resource-oriented API
Common transport  HTTP
Data format       Often JSON
Contract          Often OpenAPI
Operations        HTTP methods
Typical use       Public and web-facing APIs
```

```text
Area              GraphQL
----------------  --------------------------------------
Style             Query language for APIs
Common transport  HTTP
Data format       Usually JSON
Contract          GraphQL schema
Operations        Queries, mutations, subscriptions
Typical use       Flexible client data requirements
```

```text
Area              gRPC
----------------  --------------------------------------
Style             Remote procedure calls
Common transport  HTTP/2
Data format       Commonly Protobuf binary messages
Contract          .proto service and message definitions
Operations        RPC methods and streaming
Typical use       Internal service-to-service communication
```

### A practical example

Suppose an e-commerce system has a web frontend and several backend services.

```text
Web / Mobile Client
        |
        | REST or GraphQL
        v
API Gateway / Backend for Frontend
        |
        | gRPC
        v
---------------------------------
| Order Service                 |
| Inventory Service             |
| Payment Service               |
| User Service                  |
---------------------------------
```

The public-facing API may use REST or GraphQL, while internal services communicate using gRPC.

This is only one possible architecture. The right choice depends on clients, network environment, tooling, and operational requirements.

<br>

## 10. gRPC error handling and deadlines

Remote calls can fail. A service should handle failures deliberately.

### 10.1 gRPC status codes

```text
Code                  Meaning
--------------------  ------------------------------------------
OK                    Operation completed successfully
CANCELLED             Operation was cancelled
INVALID_ARGUMENT      Client supplied an invalid argument
NOT_FOUND             Requested resource does not exist
ALREADY_EXISTS        Resource already exists
PERMISSION_DENIED     Caller does not have permission
UNAUTHENTICATED       Caller is not authenticated
RESOURCE_EXHAUSTED    Resource or quota limit was exceeded
FAILED_PRECONDITION   System state does not allow the operation
UNAVAILABLE           Service is currently unavailable
DEADLINE_EXCEEDED     Operation exceeded its deadline
INTERNAL              Internal server error
```

Use status codes consistently. Do not return `INTERNAL` for every failure if a more accurate code exists.

### 10.2 Deadlines

A **deadline** is the time by which a client expects an RPC to finish.

For example, a client may allow an inventory check up to 500 milliseconds. If the operation does not finish before the deadline, the call can fail with `DEADLINE_EXCEEDED`.

Deadlines prevent calls from waiting indefinitely.

### 10.3 Timeouts and cancellation

Clients should set realistic deadlines for remote calls. When a request is no longer needed, cancellation can help stop unnecessary work. Servers and downstream operations should propagate cancellation where possible.

### 10.4 Retries

Retries can help with temporary failures, but they must be designed carefully.

Consider a payment request:

1. The client sends a payment operation.
2. The payment service processes it.
3. The response is lost due to a network problem.
4. The client cannot tell whether the payment succeeded.
5. The client retries.

Without duplicate protection, the customer could be charged twice.

For operations that may be repeated, use an idempotency strategy or another form of duplicate protection. Retry only when the operation and failure condition make retrying safe.

<br>

## 11. Authentication and security in gRPC

gRPC services need authentication and authorization just like REST APIs.

### 11.1 TLS

TLS protects data in transit by encrypting the connection and helping authenticate the server. Use secure transport configuration for production communication across networks.

### 11.2 Authentication metadata

gRPC supports metadata, which can carry information associated with a call.

For example, a client may send an access token:

```text
authorization: Bearer <access-token>
```

The server validates the credentials.

### 11.3 Authorization

After identifying the caller, the server must check whether that caller is allowed to perform the requested operation.

For example:

- A user can retrieve their own order.
- An administrator can access administrative operations.
- A service account can call only the internal methods it is permitted to use.

Never assume that an internal service call is automatically trustworthy. Apply appropriate authentication, authorization, and network controls.

<br>

## 12. Protobuf schema evolution

In a distributed system, client and server deployments may not happen at exactly the same time. One service may use a newer `.proto` definition while another still uses an older version.

This is why schema evolution matters.

### 12.1 Adding a field

Original message:

```protobuf
message Product {
  int64 id = 1;
  string name = 2;
}
```

Later version:

```protobuf
message Product {
  int64 id = 1;
  string name = 2;
  double price = 3;
}
```

Adding a new field with a new number is generally a safe evolution when compatibility rules are followed. Older readers can ignore an unknown field. Newer readers may see the field's default value when reading data produced by an older writer.

### 12.2 Do not change field numbers

Do not change:

```protobuf
string name = 2;
```

to:

```protobuf
string name = 5;
```

after the original field number has been used. The field number is part of the binary wire format.

### 12.3 Do not reuse deleted field numbers

If a field is removed, reserve its number and preferably its name:

```protobuf
message Product {
  reserved 2;
  reserved "name";

  int64 id = 1;
  double price = 3;
}
```

### 12.4 Be careful when changing field types

Changing a field's type can break compatibility or change how values are interpreted. Do not assume two types are interchangeable simply because they look similar in application code.

### Compatibility checklist

```text
Change                                      General guidance
------------------------------------------  -----------------------------
Add a new field with a new number           Usually safe
Remove a field and reserve its number       Safer than reusing it
Reuse a deleted field number                Never do this
Change an existing field number             Do not do this
Change an existing field's type              Treat as potentially breaking
Rename a field but keep its number           Often wire-compatible; check generated APIs
```

Compatibility depends on how readers and writers are deployed and how the data is used. Follow official Protobuf compatibility guidance for production schemas.

<br>

## 13. When should you use gRPC?

gRPC is often a strong choice when:

- Multiple backend services communicate frequently.
- Services are written in different programming languages.
- Strongly defined service contracts are important.
- Compact binary messages are useful.
- Streaming communication is required.
- The team can support HTTP/2, generated code, and gRPC tooling.

REST may be simpler when:

- The API is primarily consumed by browsers or third-party developers.
- Human-readable JSON is important for debugging and integration.
- Standard HTTP caching is central to the design.
- The operations are simple resource-based CRUD operations.
- The team wants broad compatibility with ordinary HTTP clients.

GraphQL may fit when:

- Clients need different combinations of related data.
- A screen needs data from multiple resources.
- Client-controlled field selection is valuable.

### Can a system use all three?

Yes. For example:

- REST for a public API.
- GraphQL for a frontend that needs flexible data composition.
- gRPC for internal communication between backend services.

Avoid adding multiple API technologies without a clear reason. Each one adds design, tooling, testing, and operational responsibilities.

<br>

## 14. Hands-on: design an inventory service

Imagine you are building an online store. The Order Service needs to check whether a product is available.

A simple Protobuf contract could be:

```protobuf
syntax = "proto3";

package inventory;

message CheckStockRequest {
  int64 product_id = 1;
  int32 quantity = 2;
}

message CheckStockResponse {
  bool available = 1;
  int32 available_quantity = 2;
}

service InventoryService {
  rpc CheckStock(CheckStockRequest) returns (CheckStockResponse);
}
```

### Example request

```text
product_id: 42
quantity: 2
```

### Example response

```text
available: true
available_quantity: 15
```

### What happens?

1. The Order Service calls `CheckStock`.
2. The gRPC client stub serializes the request.
3. The request travels to the Inventory Service.
4. The Inventory Service checks its data store.
5. The service creates a response.
6. The response travels back to the Order Service.

### Important design question

Should `CheckStock` reserve the stock?

Usually, checking availability and reserving stock should be separate operations because they have different business meanings.

A check answers whether stock appears to be available at that moment. A reservation changes inventory state and should have clear rules for expiry, duplicate requests, and concurrent orders.

<br>

## 15. Interview questions and answers

### Q1. What is gRPC?

gRPC is a remote procedure call framework that lets applications call methods on remote services. It commonly uses HTTP/2 and Protocol Buffers.

### Q2. What does RPC stand for?

Remote Procedure Call. It allows one application to request that another application execute an operation over a network.

### Q3. What is Protocol Buffers?

Protobuf is a language-neutral, platform-neutral format for defining and serializing structured data.

### Q4. What is the difference between gRPC and Protobuf?

gRPC is the communication framework. Protobuf is a common format used to define service messages and serialize data in gRPC systems.

### Q5. What is a `.proto` file?

A `.proto` file defines message structures, field types, field numbers, and often gRPC service methods.

### Q6. What is a field number in Protobuf?

It is a unique numeric identifier for a field within a message. It is used in binary encoding and must be managed carefully for compatibility.

### Q7. Why does gRPC use HTTP/2?

HTTP/2 provides multiplexed streams, binary framing, header compression, and transport support for streaming communication.

### Q8. What is a client stub?

Generated client-side code that exposes service methods and handles much of the serialization and network communication.

### Q9. What are the four gRPC communication patterns?

Unary, server streaming, client streaming, and bidirectional streaming.

### Q10. What is unary RPC?

A communication pattern in which the client sends one request and receives one response.

### Q11. What is bidirectional streaming?

Both client and server can send multiple messages over the same RPC stream.

### Q12. How is gRPC different from REST?

REST is commonly resource-oriented and uses HTTP methods with formats such as JSON. gRPC is method-oriented, uses service definitions, and commonly uses Protobuf over HTTP/2.

### Q13. Is gRPC always faster than REST?

No. Protobuf and HTTP/2 can improve efficiency in some workloads, but actual performance depends on network conditions, message sizes, server implementation, and downstream work.

### Q14. What is a deadline in gRPC?

A deadline specifies the time by which an RPC must complete. It prevents calls from waiting indefinitely.

### Q15. Why should Protobuf field numbers not be reused?

Field numbers are part of the binary wire format. Reusing an old number can cause old and new data to be interpreted incorrectly.

### Q16. How do you secure gRPC communication?

Use TLS, authenticate callers, authorize operations, protect credentials, and apply suitable network and service-level controls.

### Q17. Can gRPC be used between services written in different languages?

Yes. Protobuf definitions and generated gRPC code support multiple programming languages, allowing services in different languages to communicate through a shared contract.

<br>

## 16. Practice exercises

Try to solve these before checking the suggested answers.

### Exercise 1: Explain the concepts

In your own words, explain the difference between:

1. gRPC
2. Protocol Buffers
3. HTTP/2
4. A client stub

### Exercise 2: Read a Protobuf message

Study this definition:

```protobuf
message Customer {
  int64 id = 1;
  string name = 2;
  string email = 3;
  bool active = 4;
}
```

Answer:

1. What is the message name?
2. Which field has number 3?
3. Which field is a Boolean?
4. What is the data type of `id`?

### Exercise 3: Design a message

Create a `Product` message with:

- Product ID as `int64`.
- Name as `string`.
- Price as `double`.
- Stock quantity as `int32`.
- Availability as `bool`.

Give each field a unique number.

### Exercise 4: Choose the communication pattern

Choose unary, server streaming, client streaming, or bidirectional streaming:

1. Retrieve one customer's profile.
2. Receive a continuous stream of sensor readings from a server.
3. Send a sequence of uploaded measurements and receive one summary.
4. Exchange chat messages continuously in both directions.

### Exercise 5: Design an RPC method

Design a `PaymentService` method called `GetPaymentStatus`.

It should accept a payment ID and return:

- Payment ID.
- Payment status.
- Amount.

Write the request message, response message, and service definition.

### Exercise 6: Find the schema evolution problem

A released message contains:

```protobuf
message User {
  int64 id = 1;
  string email = 2;
}
```

A developer removes `email` and later assigns field number `2` to `phone_number`.

What is wrong with this change? How should the schema be updated instead?

### Exercise 7: Choose an API technology

Choose a likely fit and explain why:

1. A public API used by many third-party developers.
2. Internal communication between Order and Inventory services.
3. A mobile application that needs different combinations of related user and order data.
4. A service that continuously streams updates to another backend service.

More than one design can be valid. Explain the trade-offs.

### Exercise 8: Think about failure

The Order Service calls the Payment Service. The payment operation succeeds, but the network connection fails before the Order Service receives the response.

Answer:

1. What does the Order Service know about the payment outcome?
2. Why could an immediate retry be dangerous?
3. Name one mechanism that can help prevent duplicate payments.
4. Why should the RPC have a deadline?

<br>

## 17. Suggested answers

### Exercise 1

1. **gRPC:** The framework that allows applications to call methods on remote services.
2. **Protocol Buffers:** The schema and serialization format commonly used for gRPC messages.
3. **HTTP/2:** The transport protocol commonly used by gRPC.
4. **Client stub:** Generated client code that provides methods for calling the remote service.

### Exercise 2

1. `Customer`
2. `email`
3. `active`
4. `int64`

### Exercise 3

One possible answer:

```protobuf
message Product {
  int64 id = 1;
  string name = 2;
  double price = 3;
  int32 stock_quantity = 4;
  bool available = 5;
}
```

### Exercise 4

1. Unary.
2. Server streaming.
3. Client streaming.
4. Bidirectional streaming.

### Exercise 5

One possible design:

```protobuf
syntax = "proto3";

package payment;

message GetPaymentStatusRequest {
  string payment_id = 1;
}

message GetPaymentStatusResponse {
  string payment_id = 1;
  string status = 2;
  double amount = 3;
}

service PaymentService {
  rpc GetPaymentStatus(GetPaymentStatusRequest)
      returns (GetPaymentStatusResponse);
}
```

For a real payment system, use an appropriate representation for money, such as integer minor units or a carefully designed decimal message, rather than assuming binary floating-point is suitable for exact currency calculations.

### Exercise 6

The developer reused field number `2`, which may cause old data to be interpreted as the new field.

A safer definition reserves the removed field:

```protobuf
message User {
  reserved 2;
  reserved "email";

  int64 id = 1;
  string phone_number = 3;
}
```

### Exercise 7

1. REST is often a practical choice because it is widely understood and easy for third-party developers to consume.
2. gRPC is often a good fit for internal service-to-service communication with strongly defined contracts.
3. GraphQL may fit because the client needs different combinations of related data. REST with tailored endpoints can also work.
4. gRPC server streaming or bidirectional streaming may fit, depending on whether communication is one-way or two-way.

### Exercise 8

1. The Order Service does not know whether the payment succeeded because it did not receive the response.
2. Retrying may cause the payment operation to execute twice.
3. Use an idempotency key or another durable duplicate-detection mechanism.
4. A deadline prevents the call from waiting indefinitely and helps control resource usage.

<br>

## 18. Lesson summary

You should now understand:

- gRPC allows applications to call methods on remote services.
- RPC means Remote Procedure Call.
- Protobuf defines structured messages and serializes them efficiently.
- `.proto` files define message types and service contracts.
- Field numbers are important for binary encoding and compatibility.
- gRPC supports unary, server streaming, client streaming, and bidirectional streaming.
- HTTP/2 provides multiplexing and streaming capabilities.
- Deadlines, cancellation, and careful retries help manage remote failures.
- TLS, authentication, and authorization protect gRPC services.
- gRPC is often useful for internal service communication, while REST and GraphQL may suit other API requirements.
- REST, GraphQL, and gRPC can coexist in one architecture.

<br>

## 19. What you should be able to do before moving on

- [ ] Explain gRPC and RPC in your own words.
- [ ] Explain the role of Protocol Buffers.
- [ ] Read a basic `.proto` file.
- [ ] Define messages and fields with unique field numbers.
- [ ] Explain why field numbers must not be reused.
- [ ] Define a simple gRPC service and method.
- [ ] Explain the four gRPC communication patterns.
- [ ] Explain why gRPC commonly uses HTTP/2.
- [ ] Compare gRPC with REST and GraphQL.
- [ ] Explain deadlines and safe retry behavior.
- [ ] Identify basic gRPC security requirements.

**Next lesson:** Lesson 6 --- Monolithic Architecture.
