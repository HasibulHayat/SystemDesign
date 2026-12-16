# Lesson 5 --- gRPC and Protocol Buffers (Easy Version)

**Phase 2: Backend Architecture & Core System Components**\
**Module 1: API and Application Architecture**\
**Estimated study time:** 2--3 hours\
**Level:** Beginner --- step-by-step explanations

<br>

## Before we start: the big picture

Imagine an online store. It has different backend services:

-   **Order Service:** handles orders.
-   **Inventory Service:** knows how many products are in stock.
-   **Payment Service:** handles payments.
-   **User Service:** handles customer accounts.

These services sometimes need to talk to each other. When someone places
an order, the Order Service might ask the Inventory Service:

**"Do you have 2 keyboards available?"**

One way for services to communicate is **gRPC**.

Remember these three things:

  -----------------------------------------------------------------------
  Name                                Simple meaning
  ----------------------------------- -----------------------------------
  gRPC                                A way for one service to ask
                                      another service to do something

  Protocol Buffers (Protobuf)         A way to define and package the
                                      information they exchange

  HTTP/2                              The network protocol gRPC commonly
                                      uses to carry the communication
  -----------------------------------------------------------------------

That's the whole lesson in one table. Now let's understand each part
slowly.

<br>

## 1. What is gRPC?

**gRPC lets one application or service call an operation (a function)
that belongs to another application or service.**

For example, the Order Service needs to check stock. The Inventory
Service has the stock information.

The Order Service asks:

``` text
CheckStock(product_id = 42, quantity = 2)
```

The Inventory Service checks its data and replies:

``` text
available = true
available_quantity = 15
```

The Order Service can then continue creating the order.

### Think of it like calling a restaurant

1.  You call a restaurant.
2.  You ask, "Do you have a table for two?"
3.  The restaurant checks.
4.  The restaurant replies, "Yes."

gRPC is similar, except software services are talking instead of people.

### What does RPC mean?

RPC stands for **Remote Procedure Call**.

-   **Procedure:** A function or action, such as `CheckStock`.
-   **Remote:** Somewhere else --- another computer or application.
-   **Call:** Ask that function to run.

So RPC means:

**"Ask a function running somewhere else to do something and send me the
result."**

A local function runs inside your application:

``` javascript
const total = calculateTotal(100, 20);
```

A remote call goes to another service:

``` text
Order Service
     |
     | "Please check stock"
     v
Inventory Service
     |
     | "15 are available"
     v
Order Service
```

Because the Inventory Service may be on another server, the call travels
through a network. It can take time or fail.

**Remember:** gRPC lets services call each other's operations over a
network.

<br>

## 2. What is Protocol Buffers (Protobuf)?

The Order Service wants to send this information:

``` text
product_id = 42
quantity = 2
```

Both services need to agree on what these fields mean and what type of
information they contain.

**Protocol Buffers (Protobuf) helps define the structure of the
information being exchanged.**

Think of it as a standard form that both services agree to use.

A school form might look like this:

``` text
Student ID:
Name:
Age:
Class:
```

Everyone knows what each box means. Protobuf does something similar for
software services: it defines the fields and their data types.

### What is serialization?

Serialization is simply **converting data into a format that can be sent
or stored**.

Deserialization is converting it back into usable data.

``` text
Data in an application
        |
        | Serialization (pack it)
        v
Data ready to send
        |
        | Travels through network
        v
Data arrives
        |
        | Deserialization (unpack it)
        v
Usable data in the other application
```

Think of sending a parcel:

-   Packing = serialization.
-   Sending = network communication.
-   Unpacking = deserialization.

### Why use Protobuf?

-   **Compact:** Encoded data is often smaller than equivalent JSON.
-   **Structured:** Both services agree on the fields and types.
-   **Works across languages:** One service can use Java and another
    Python.
-   **Code can be generated:** Tools create code that helps services
    read and write the messages.

### gRPC and Protobuf are not the same thing

  Technology   Its job
  ------------ -----------------------------------
  gRPC         Handles the remote communication
  Protobuf     Defines and packages the messages

Think of gRPC as the delivery service and Protobuf as the standard form
or package being delivered.

They are commonly used together, but they do different jobs.

<br>

## 3. How does gRPC work? Step by step

Let's follow one example. A customer orders 2 keyboards. The Order
Service checks stock with the Inventory Service.

``` text
       ORDER SERVICE
             |
             | 1. "Check stock for 2 keyboards"
             v
        gRPC CLIENT
             |
             | 2. Prepares the request
             v
          NETWORK
             |
             v
      INVENTORY SERVICE
             |
             | 3. Checks stock
             v
          DATABASE
             |
             | 4. Finds 15 available
             v
      INVENTORY SERVICE
             |
             | 5. Sends the answer
             v
        ORDER SERVICE
```

The steps:

1.  The Order Service decides it needs to check stock.
2.  It calls a generated gRPC client method.
3.  The request is converted into a format that can be sent.
4.  The request travels over the network.
5.  The Inventory Service receives the request.
6.  It checks the stock information.
7.  It sends a response back.
8.  The Order Service receives the answer and continues.

### What is a client stub?

A **client stub** is generated helper code that makes it easier to call
a remote gRPC method.

Without it, the developer would have to handle many low-level
communication details.

With a client stub, code can look like this:

``` javascript
const result = await inventoryClient.checkStock({
  productId: 42,
  quantity: 2
});
```

Think of the stub as a helper that handles much of the communication
work behind the scenes.

**Remember:** The client stub is the helper the client uses to call the
remote service.

<br>

## 4. What is a `.proto` file?

A `.proto` file is where we write the rules for the messages and service
methods.

It tells both sides:

-   What information can be sent.
-   What type each field should be.
-   What methods the service provides.
-   What each method accepts and returns.

Here is an example:

``` protobuf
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

It may look strange at first. Let's break it down.

### 4.1 `syntax = "proto3"`

``` protobuf
syntax = "proto3";
```

This tells the Protobuf tools which version of the language rules the
file uses. For now, just recognize it as a setup line.

### 4.2 `package store`

``` protobuf
package store;
```

This gives the definitions a package name. It helps organize them and
avoid naming conflicts. Think of it as a category or folder name.

### 4.3 What is a message?

``` protobuf
message ProductRequest {
  int64 product_id = 1;
}
```

A **message** is a group of related fields, similar to an object or a
form.

`ProductRequest` is the message name. It contains one field:
`product_id`.

### 4.4 Understand this line carefully

``` protobuf
int64 product_id = 1;
```

  Part           Meaning
  -------------- ---------------------------------------
  `int64`        The data type --- a whole-number type
  `product_id`   The field's name
  `1`            The field number

Read it like this:

**"This message has a field called product_id. It stores a whole number,
and its field number is 1."**

The `1` is not the product ID. It is the field's identifier in the
Protobuf message format.

### 4.5 Common data types

  Type       Simple meaning             Example
  ---------- -------------------------- ------------------------
  `string`   Text                       `"Keyboard"`
  `bool`     True or false              `true`
  `int32`    Whole number               `25`
  `int64`    Larger whole-number type   `900000`
  `double`   Decimal number             `79.99`
  `float`    Decimal number             `3.5`
  `bytes`    Raw binary data            File or binary content

You don't need to memorize all of them today. Start with `string`,
`bool`, `int32`, `int64`, and `double`.

### 4.6 Understand the response message

``` protobuf
message ProductResponse {
  int64 id = 1;
  string name = 2;
  double price = 3;
  bool in_stock = 4;
}
```

The response can contain a product ID, name, price, and whether it is in
stock.

For example:

``` text
id = 42
name = "Mechanical Keyboard"
price = 79.99
in_stock = true
```

The `.proto` file describes the shape of the response. It does not
contain the actual product data.

### 4.7 What is a service and an RPC method?

``` protobuf
service ProductService {
  rpc GetProduct(ProductRequest) returns (ProductResponse);
}
```

A **service** is a group of remote operations that a server makes
available.

This line means:

-   `ProductService` is the service name.
-   `GetProduct` is the method name.
-   `ProductRequest` is what the method receives.
-   `ProductResponse` is what it returns.

Read the whole line in plain English:

**"ProductService provides a method called GetProduct. It accepts a
ProductRequest and returns a ProductResponse."**

### 4.8 What does `repeated` mean?

Sometimes a response needs many products, not just one.

``` protobuf
message ProductListResponse {
  repeated ProductResponse products = 1;
}
```

`repeated` means the field can contain multiple values --- in other
words, a list.

``` text
products:
  - Keyboard
  - Mouse
  - Monitor
```

### 4.9 What is a nested message?

A message can contain another message.

``` protobuf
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

A customer has an address, and the address has a city and country. This
is similar to an object containing another object in normal programming.

<br>

## 5. Why are Protobuf field numbers important?

Look at this:

``` protobuf
message Product {
  int64 id = 1;
  string name = 2;
  double price = 3;
}
```

The numbers `1`, `2`, and `3` are **field numbers**. Protobuf uses them
when it encodes the message. They are not just decorative labels.

Imagine your old application understands:

``` text
1 = id
2 = name
3 = price
```

Later, someone changes the number for `name` from `2` to `5`. Old and
new versions may no longer interpret the data consistently.

### Simple rules

-   Once a field number has been used, do not change it.
-   If you remove a field, do not give its old number to a different
    field.
-   Give new fields new numbers.
-   Reserve numbers and names of removed fields when appropriate.

Example:

``` protobuf
message Product {
  reserved 2;
  reserved "name";

  int64 id = 1;
  double price = 3;
  string product_name = 4;
}
```

Here, number `2` is reserved because it was previously used by `name`.

**Remember:** Field numbers are permanent identifiers. Don't casually
change or reuse them.

<br>

## 6. The four gRPC communication patterns

This topic can feel confusing. The easiest way to understand it is to
ask two questions:

1.  How many messages does the client send?
2.  How many messages does the server send?

There are four patterns.

### 6.1 Unary RPC --- one request, one response

The client sends one request. The server sends one response.

``` text
CLIENT                  SERVER
   |                       |
   |------ Request ------->|
   |                       |
   |<----- Response -------|
```

Example:

``` text
Client: "Give me product 42."
Server: "Here is product 42."
```

This is like a normal question-and-answer conversation.

### 6.2 Server streaming --- one request, many responses

The client sends one request. The server sends multiple responses over
time.

``` text
CLIENT                  SERVER
   |                       |
   |------ Request ------->|
   |                       |
   |<----- Response 1 -----|
   |<----- Response 2 -----|
   |<----- Response 3 -----|
```

Example: shipment tracking.

``` text
Client: "Give me updates about shipment 123."

Server: "Package picked up."
Server: "Package reached the sorting center."
Server: "Package is out for delivery."
```

The client asks once, but the server sends updates as they become
available.

### 6.3 Client streaming --- many requests, one response

The client sends multiple messages. The server sends one final response.

``` text
CLIENT                  SERVER
   |                       |
   |------ Message 1 ----->|
   |------ Message 2 ----->|
   |------ Message 3 ----->|
   |                       |
   |<------ Response ------|
```

Example: upload measurements.

``` text
Client: "Measurement 1."
Client: "Measurement 2."
Client: "Measurement 3."

Server: "I received all measurements. Here is the summary."
```

### 6.4 Bidirectional streaming --- many messages in both directions

Both the client and server can send multiple messages.

``` text
CLIENT                  SERVER
   |                       |
   |------ Message 1 ----->|
   |<------ Message 1 -----|
   |------ Message 2 ----->|
   |<------ Message 2 -----|
   |------ Message 3 ----->|
   |<------ Message 3 -----|
```

Example: a live chat or collaboration session. Both sides can send
messages as they become available.

### The easiest way to remember all four

  Pattern                     Client sends   Server sends
  ------------------------- -------------- --------------
  Unary                                  1              1
  Server streaming                       1           Many
  Client streaming                    Many              1
  Bidirectional streaming             Many           Many

**Memory trick:**

-   Unary = one and one.
-   Server streaming = server sends many.
-   Client streaming = client sends many.
-   Bidirectional = both send many.

<br>

## 7. What is HTTP/2, and why does gRPC use it?

gRPC messages need a way to travel through the network. That is where
HTTP/2 comes in.

**HTTP/2 is a network protocol that gRPC commonly uses to carry its
calls and messages.**

Think of it like a road:

-   gRPC decides what operation to call.
-   Protobuf prepares the information.
-   HTTP/2 provides the transport for sending it.

### 7.1 Multiplexing --- many conversations on one connection

HTTP/2 allows multiple independent streams to share one connection.

Think of several conversations happening over the same phone connection
instead of needing a separate connection for each one.

``` text
             One HTTP/2 Connection
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Stream 1     Stream 2     Stream 3
       Request A    Request B    Request C
```

### 7.2 Binary framing

HTTP/2 organizes communication into binary frames. You don't need to
understand the frame format now. Just remember that HTTP/2 uses a
structured binary transport format.

### 7.3 Header compression

Requests often contain repeated header information. HTTP/2 can compress
headers to reduce repeated data.

### 7.4 Streaming support

HTTP/2 streams help gRPC support the four communication patterns you
just learned.

### Does HTTP/2 automatically make every gRPC call faster?

No. Performance also depends on network speed, data size, server
performance, database performance, and how the application is written.

**Remember:** HTTP/2 gives gRPC useful transport features, but it does
not magically make every application fast.

<br>

## 8. gRPC vs REST vs GraphQL

Imagine your online store has a website and several backend services.

### REST

REST commonly organizes an API around resources.

``` http
GET /products/42
```

This means: "Give me the product with ID 42."

REST commonly uses JSON, which is easy for humans to read.

### GraphQL

GraphQL allows a client to ask for the specific fields it needs. It is
useful when different clients need different combinations of data.

### gRPC

gRPC organizes communication around methods or operations.

``` text
GetProduct(product_id = 42)
```

It commonly uses Protobuf messages and HTTP/2.

### Comparison

  -----------------------------------------------------------------------
  Area              REST              GraphQL           gRPC
  ----------------- ----------------- ----------------- -----------------
  Main idea         Work with         Ask for specific  Call remote
                    resources         data              methods

  Common transport  HTTP              HTTP              HTTP/2

  Common data       JSON              JSON              Protobuf
  format                                                

  Contract          Often OpenAPI     GraphQL schema    `.proto` file

  Common use        Public APIs       Flexible frontend Backend service
                                      data              communication
  -----------------------------------------------------------------------

### Can they work together?

Yes. A system can use different technologies for different needs.

``` text
             Website / Mobile App
                       |
                       | REST or GraphQL
                       v
               API Gateway / BFF
                       |
                       | gRPC
                       v
              Backend Services
          +------------+------------+
          |            |            |
          v            v            v
        Orders      Inventory    Payments
```

For example, the website may use REST while internal backend services
use gRPC. This is one possible design, not a rule.

<br>

## 9. What happens when a gRPC call fails?

A remote call can fail because:

-   The Inventory Service is down.
-   The network connection breaks.
-   The server takes too long.
-   The client sends invalid information.

gRPC uses status codes to describe what happened.

  Status                Simple meaning
  --------------------- ---------------------------------------------------
  `OK`                  Everything worked
  `INVALID_ARGUMENT`    The request contains invalid information
  `NOT_FOUND`           The requested item does not exist
  `UNAUTHENTICATED`     The caller has not proved who they are
  `PERMISSION_DENIED`   The caller is not allowed to do this
  `UNAVAILABLE`         The service is currently unavailable
  `DEADLINE_EXCEEDED`   The call took too long
  `INTERNAL`            Something unexpected went wrong inside the server

You don't need to memorize every code today. Understand what the common
ones mean.

### What is a deadline?

A deadline is the maximum time the client is willing to wait.

Imagine the Order Service asks the Inventory Service for stock
information and says:

"I will wait for at most 500 milliseconds."

If the Inventory Service does not respond in time, the call can fail
with `DEADLINE_EXCEEDED`.

Deadlines stop services from waiting indefinitely and wasting resources.

### What is cancellation?

Sometimes the client no longer needs the result. For example, the user
closes the page before a long operation finishes.

Cancellation tells the remote operation that the caller no longer needs
it. The server should stop the work when possible.

### What about retries?

A retry means trying an operation again after a failure.

Retries can help with temporary problems, but consider this payment
example:

1.  The Order Service asks the Payment Service to charge a customer.
2.  The Payment Service successfully charges the customer.
3.  The response gets lost because of a network problem.
4.  The Order Service does not know whether the payment worked.
5.  The Order Service sends the payment request again.

The customer might be charged twice!

Systems use **idempotency keys** or other duplicate-protection methods
to reduce this risk.

An idempotency key is a unique identifier for an operation. If the same
operation arrives again with the same key, the payment system can
recognize it as a repeat instead of treating it as a new payment.

**Remember:** A timeout does not always mean the operation failed. It
may have succeeded while the response was lost.

<br>

## 10. How is gRPC secured?

Internal communication still needs security. Don't assume a service is
safe just because it is inside your backend.

### 10.1 TLS

TLS encrypts information while it travels across the network. Think of
it as putting the conversation inside a locked envelope.

### 10.2 Authentication

Authentication asks:

**"Who are you?"**

A service may send an access token with a request:

``` text
authorization: Bearer <access-token>
```

The receiving service checks whether the token is valid.

### 10.3 Authorization

Authorization asks:

**"Are you allowed to do this?"**

For example:

-   A normal user can view their own order.
-   An administrator can access administrative operations.
-   The Order Service may be allowed to check stock.
-   An unrelated service may not be allowed to access payment
    operations.

  Term             Question
  ---------------- -----------------------------
  Authentication   Who are you?
  Authorization    What are you allowed to do?

<br>

## 11. What is schema evolution?

Schema evolution means **changing a `.proto` file over time without
unnecessarily breaking services that still use an older version**.

Imagine your first Product message is:

``` protobuf
message Product {
  int64 id = 1;
  string name = 2;
}
```

Later, you want to include the product price. You add a new field:

``` protobuf
message Product {
  int64 id = 1;
  string name = 2;
  double price = 3;
}
```

This is generally a safe kind of change when compatibility rules are
followed. The new field gets a new number: `3`.

Why does this matter? In a real system, you may not update every service
at exactly the same time. One service may use the old definition while
another uses the new one.

### The important rules

1.  Add new fields using new field numbers.
2.  Do not change existing field numbers.
3.  Do not reuse numbers from removed fields.
4.  Be careful when changing the type of an existing field.

### Example: removing a field

Old message:

``` protobuf
message User {
  int64 id = 1;
  string email = 2;
}
```

Later, you remove `email`. Do not give number `2` to a new
`phone_number` field.

Instead:

``` protobuf
message User {
  reserved 2;
  reserved "email";

  int64 id = 1;
  string phone_number = 3;
}
```

The old number is reserved, and the new field gets number `3`.

**Remember:** Think of field numbers like permanent ID numbers. Once
used, don't give that number a different meaning.

<br>

## 12. When should you use gRPC?

gRPC can be a good choice when:

-   Backend services communicate frequently.
-   Different services use different programming languages.
-   You want clearly defined request and response structures.
-   You need streaming communication.
-   Compact messages are useful.

REST may be a better fit when:

-   You are building a public API for many external developers.
-   You want easy-to-read JSON.
-   You want a straightforward resource-based API.
-   You need broad compatibility with ordinary HTTP clients.

GraphQL may fit when:

-   Different screens need different combinations of data.
-   Clients need to choose which fields they receive.
-   One screen needs data from several related resources.

### Can one application use all three?

Yes. For example:

``` text
Website
   |
   | REST
   v
Backend API
   |
   | gRPC
   v
Internal Services
```

You don't need to choose only one technology for the entire system. But
don't add technologies without a real reason.

<br>

## 13. Full practical example --- checking product stock

Let's put the important pieces together.

Your online store has:

-   Order Service.
-   Inventory Service.
-   Inventory database.

The Order Service needs to check whether 2 units of product 42 are
available.

### Step 1: Define the request and response

The `.proto` file:

``` protobuf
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

In plain English:

-   There is a service called `InventoryService`.
-   It provides a method called `CheckStock`.
-   The method receives a product ID and a quantity.
-   It returns whether the product is available and how many units are
    available.

### Step 2: The Order Service calls the method

Conceptual client code:

``` javascript
const result = await inventoryClient.checkStock({
  productId: 42,
  quantity: 2
});
```

It is asking: "Is product 42 available in a quantity of 2?"

### Step 3: The Inventory Service checks its data

Imagine the database says there are 15 units available.

### Step 4: The Inventory Service returns the result

``` text
available = true
available_quantity = 15
```

### Step 5: The Order Service uses the result

The Order Service can continue its order process.

**Important:** Checking stock does not automatically reserve stock.
Another customer might buy the product at nearly the same time. A real
system needs a separate reservation or stock-update operation with
appropriate protection against concurrent orders.

<br>

## 14. Interview questions and easy answers

### Q1. What is gRPC?

gRPC lets one application call an operation provided by another
application over a network.

### Q2. What does RPC mean?

Remote Procedure Call. It means asking a function running somewhere else
to perform an operation and return a result.

### Q3. What is Protobuf?

Protobuf is a way to define the structure of information and convert
that information into a format that can be sent between services.

### Q4. What is the difference between gRPC and Protobuf?

gRPC handles remote communication. Protobuf defines and packages the
messages commonly exchanged through that communication.

### Q5. What is a `.proto` file?

A file that describes the messages and service methods used by the
client and server.

### Q6. What is a message?

A structured group of fields, similar to an object or a form.

### Q7. What is a field number?

The numeric identifier Protobuf uses for a field when encoding messages.

### Q8. What is a client stub?

Generated helper code that makes it easier for a client to call a remote
gRPC method.

### Q9. What are the four gRPC communication patterns?

Unary, server streaming, client streaming, and bidirectional streaming.

### Q10. What is unary communication?

One request from the client and one response from the server.

### Q11. What is server streaming?

The client sends one request, and the server sends multiple responses.

### Q12. What is client streaming?

The client sends multiple messages, and the server sends one final
response.

### Q13. What is bidirectional streaming?

Both the client and server can send multiple messages.

### Q14. Why does gRPC use HTTP/2?

HTTP/2 provides features such as multiplexing and streaming that are
useful for gRPC communication.

### Q15. Is gRPC always faster than REST?

No. It can be more efficient for some workloads, but actual performance
depends on the whole system.

### Q16. What is a deadline?

The maximum time the client is willing to wait for an operation to
finish.

### Q17. Why can retrying a payment be dangerous?

The first payment might have succeeded even if the response was lost.
Retrying without duplicate protection could charge the customer again.

### Q18. What is schema evolution?

Changing a message definition over time while keeping older and newer
versions compatible where possible.

### Q19. Why should you not reuse a Protobuf field number?

Old and new versions may interpret the same number differently, causing
data to be read incorrectly.

### Q20. Can gRPC work between different programming languages?

Yes. Different languages can use generated code based on the same
`.proto` definitions.

<br>

## 15. Practice exercises

Try these yourself before looking at the answers.

### Exercise 1: Explain it simply

Explain these three things in your own words:

1.  gRPC.
2.  Protobuf.
3.  HTTP/2.

Try to explain each in one or two sentences.

### Exercise 2: Understand the message

Read this:

``` protobuf
message Customer {
  int64 id = 1;
  string name = 2;
  string email = 3;
  bool active = 4;
}
```

Answer:

1.  What is the message called?
2.  Which field stores the customer's name?
3.  Which field stores true or false?
4.  What is the field number for email?
5.  Is `id` text or a whole number?

### Exercise 3: Create a Product message

Create a `Product` message containing:

-   Product ID.
-   Product name.
-   Price.
-   Stock quantity.
-   Whether it is available.

Choose the correct data types and give each field a unique number.

### Exercise 4: Choose the communication pattern

Choose the correct pattern:

1.  Ask for one product and receive one answer.
2.  Ask for shipment tracking and receive updates over time.
3.  Send 100 measurements and receive one final summary.
4.  Have a live conversation where both sides send messages.

Choose from Unary, Server streaming, Client streaming, and Bidirectional
streaming.

### Exercise 5: Read this service

``` protobuf
service PaymentService {
  rpc GetPaymentStatus(
    PaymentRequest
  ) returns (PaymentResponse);
}
```

Answer:

1.  What is the service called?
2.  What is the method called?
3.  What does the method receive?
4.  What does it return?

### Exercise 6: Understand field numbers

A developer has this message:

``` protobuf
message User {
  int64 id = 1;
  string email = 2;
}
```

The developer removes `email` and gives number `2` to `phone_number`.

Why is that a problem? What should the developer do instead?

### Exercise 7: Choose the technology

Choose REST, GraphQL, or gRPC for each situation. Explain your answer.

1.  A public API used by many external developers.
2.  Communication between two backend services.
3.  A mobile screen that needs selected fields from several related
    resources.

### Exercise 8: Think about payment failure

The Payment Service successfully charges a customer, but the response
never reaches the Order Service.

Answer:

1.  Does the Order Service know whether the payment succeeded?
2.  What could happen if it sends the payment request again?
3.  How can an idempotency key help?

<br>

## 16. Suggested answers

### Exercise 1

1.  **gRPC:** A way for one service to call an operation in another
    service.
2.  **Protobuf:** A way to define and package the information exchanged
    between services.
3.  **HTTP/2:** A protocol commonly used to carry gRPC communication
    over the network.

### Exercise 2

1.  `Customer`.
2.  `name`.
3.  `active`.
4.  `3`.
5.  A whole number (`int64`).

### Exercise 3

One possible answer:

``` protobuf
message Product {
  int64 id = 1;
  string name = 2;
  double price = 3;
  int32 stock_quantity = 4;
  bool available = 5;
}
```

### Exercise 4

1.  Unary.
2.  Server streaming.
3.  Client streaming.
4.  Bidirectional streaming.

### Exercise 5

1.  `PaymentService`.
2.  `GetPaymentStatus`.
3.  `PaymentRequest`.
4.  `PaymentResponse`.

### Exercise 6

Number `2` was already used by `email`. It should not be reused for a
different field.

A safer version is:

``` protobuf
message User {
  reserved 2;
  reserved "email";

  int64 id = 1;
  string phone_number = 3;
}
```

### Exercise 7

1.  REST is often a good fit because it is widely supported and easy for
    external developers to use.
2.  gRPC is often a good fit for internal service communication with
    clearly defined methods.
3.  GraphQL may fit because the mobile screen needs selected fields from
    related resources. REST can also work with suitable endpoints.

### Exercise 8

1.  No. It did not receive the response, so it cannot be certain of the
    outcome.
2.  The customer might be charged twice.
3.  The same idempotency key lets the Payment Service recognize that the
    request is a repeat and avoid processing it as a new payment.

<br>

## 17. Final summary --- the five things to remember

If you forget most of the technical details, remember these five ideas:

1.  **gRPC:** One service can ask another service to perform an
    operation.
2.  **Protobuf:** Both services agree on the structure of the
    information they exchange.
3.  **`.proto` file:** This is where we define messages, fields, and
    service methods.
4.  **Four communication patterns:** One-to-one, one-to-many,
    many-to-one, and many-to-many.
5.  **HTTP/2:** The transport gRPC commonly uses to carry communication.

Also remember:

-   A client stub is helper code for making gRPC calls.
-   Deadlines stop calls from waiting forever.
-   Retries need care, especially for payments.
-   TLS, authentication, and authorization help secure communication.
-   Field numbers must not be changed or reused casually.

<br>

## 18. Check whether you are ready to move on

You do not need to memorize every Protobuf type or status code. First,
make sure you can explain these ideas simply.

-   [ ] I can explain gRPC without reading the definition.
-   [ ] I understand the difference between gRPC and Protobuf.
-   [ ] I know what a `.proto` file is used for.
-   [ ] I can read a simple message and identify its fields.
-   [ ] I understand what a service and RPC method are.
-   [ ] I can explain the four communication patterns with examples.
-   [ ] I understand why gRPC commonly uses HTTP/2.
-   [ ] I can explain why a timeout does not always mean an operation
    failed.
-   [ ] I understand why payment retries need duplicate protection.
-   [ ] I know why Protobuf field numbers should not be reused.

**Next lesson:** Lesson 6 --- Monolithic Architecture.

**Study tip:** Don't try to memorize the code. Read the stock-checking
example again and explain the flow out loud: the Order Service asks,
gRPC carries the call, Protobuf defines the message, the Inventory
Service checks stock, and the answer comes back.
