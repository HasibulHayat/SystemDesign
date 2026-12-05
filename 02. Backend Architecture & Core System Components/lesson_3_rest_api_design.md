# Lesson 3 --- REST API Design

**Phase 2: Backend Architecture & Core System Components**\
**Module 1: API and Application Architecture**\
**Estimated study time:** 2--3 hours\
**Level:** Beginner

`<br>`{=html}

## 1. What you should learn

By the end of this lesson, you should be able to:

-   Explain what REST is and what makes an API RESTful.
-   Design resource-based API URLs.
-   Choose suitable HTTP methods for CRUD operations.
-   Understand statelessness and why it matters.
-   Design filtering, sorting, and pagination.
-   Understand API versioning and backward compatibility.
-   Recognize common REST API design mistakes.
-   Read a simple OpenAPI specification.

The goal is to learn how to design APIs that are predictable,
consistent, and easy for other developers to use.

`<br>`{=html}

## 2. What is REST?

**REST** stands for **Representational State Transfer**. It is an
architectural style for designing networked applications.

REST is not a programming language, framework, or protocol. It is a set
of architectural constraints and principles that guide how clients and
servers should communicate.

A REST-style API commonly uses:

-   HTTP as the communication protocol.
-   Resources such as users, products, and orders.
-   URLs to identify resources.
-   HTTP methods to describe the operation.
-   Representations such as JSON to exchange resource data.
-   Stateless requests, where each request contains the information
    needed to process it.

For example, an online store might expose:

``` http
GET    /products
GET    /products/42
POST   /orders
GET    /orders/9001
PATCH  /users/7
DELETE /addresses/15
```

These URLs represent resources, and the HTTP methods describe what the
client wants to do.

### REST API vs RESTful API

People often use these terms interchangeably.

-   **REST API:** commonly means an API designed using REST principles.
-   **RESTful API:** usually means an API that follows REST's
    architectural constraints more closely.

In everyday backend development, many APIs are called REST APIs even if
they do not implement every REST constraint perfectly. For this lesson,
focus on good resource-oriented HTTP API design.

`<br>`{=html}

## 3. The six REST architectural constraints

REST is based on six main constraints. You do not need to memorize every
detail immediately, but you should understand what each one is trying to
achieve.

### 3.1 Client--server separation

The client and server have separate responsibilities.

-   The client handles the user interface and user interaction.
-   The server handles business logic, data access, and application
    rules.

For example, a mobile shopping app displays products, while the backend
API retrieves product information and checks inventory.

**Why it matters:** The frontend and backend can evolve independently as
long as they continue to follow the API contract.

### 3.2 Statelessness

Each request should contain the information the server needs to
understand and process it. The server should not depend on hidden
conversational state from a previous request.

For example, a request might include an access token:

``` http
GET /orders
Authorization: Bearer <access-token>
```

The server can use the token to identify the user and determine which
orders they are allowed to see.

Statelessness does **not** mean the application cannot store data. The
server can still store users, orders, sessions, and other persistent
information. It means that the server should not need to remember the
previous request in order to understand the current one.

**Why it matters:**

-   Requests can be handled by different application instances.
-   Scaling horizontally becomes easier.
-   A server instance can be replaced without losing the context of an
    in-progress conversation with that particular server.

### 3.3 Cacheability

Responses should indicate whether they can be cached.

For example, a product catalogue may not change every second. A response
could allow caching for a short period.

``` http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=60
```

This says that the response may be cached publicly for up to 60 seconds,
subject to HTTP caching rules.

Not every response should be cached. Personal order information, account
details, and sensitive data need careful cache policies.

**Why it matters:** Caching can reduce repeated work, improve response
time, and reduce load on backend services.

### 3.4 Uniform interface

REST encourages a consistent way to interact with resources.

For example:

``` http
GET    /products/42
PATCH  /products/42
DELETE /products/42
```

The same resource URL is used with different HTTP methods to express
different operations.

**Why it matters:** Developers can understand and use the API more
easily because the design follows consistent conventions.

### 3.5 Layered system

A client does not need to know every component involved in processing a
request.

A request may pass through:

``` text
Client
  |
  v
Load balancer
  |
  v
API gateway / reverse proxy
  |
  v
Backend application
  |
  v
Database or another service
```

The client generally communicates with the API endpoint, not directly
with every internal component.

**Why it matters:** Infrastructure can be added, replaced, or
reorganized without requiring the client to understand every internal
change.

### 3.6 Code on demand (optional)

A server may optionally send executable code to a client, allowing the
client to extend its functionality.

A common web example is a server sending JavaScript to a browser.

This constraint is optional. Many REST APIs do not use it.

`<br>`{=html}

## 4. Think in resources, not actions

One of the most important REST design habits is to model your API around
**resources**.

A resource is something the API exposes, such as:

-   A user.
-   A product.
-   An order.
-   A payment.
-   A shopping cart.
-   A review.

A resource is commonly represented by a noun in the URL.

### Less REST-oriented design

``` http
GET  /getAllProducts
POST /createNewOrder
POST /deleteUser
POST /updateProductPrice
```

These URLs describe actions in their names.

### More resource-oriented design

``` http
GET    /products
POST   /orders
DELETE /users/7
PATCH  /products/42
```

The HTTP method communicates the action, while the URL identifies the
resource.

This is a convention, not a rule that every possible API must follow.
Some operations do not map neatly to CRUD and may need action-oriented
endpoints. Prefer resource-oriented designs where they make the API
clearer.

`<br>`{=html}

## 5. Designing resource URLs

A good REST API uses clear, consistent URLs.

### 5.1 Use nouns

Prefer:

``` http
/products
/orders
/users
/payments
```

Avoid unnecessary action words:

``` http
/getProducts
/createOrder
/deleteUser
```

### 5.2 Use plural collection names consistently

A common convention is to use plural nouns for collections:

``` http
GET /products
GET /users
GET /orders
```

A single resource is identified by adding its ID:

``` http
GET /products/42
GET /users/7
GET /orders/9001
```

Some APIs use singular names or different conventions. Consistency
across your API matters more than the specific choice.

### 5.3 Use nested resources when the relationship is meaningful

Suppose a user has many orders.

You can expose:

``` http
GET /users/7/orders
```

This means: retrieve the orders belonging to user 7.

You can retrieve a particular order using:

``` http
GET /orders/9001
```

Do not nest URLs excessively. For example:

``` http
/users/7/orders/9001/items/42/reviews/5
```

This may be unnecessarily complicated. If a resource has its own
identity, a shorter top-level URL can be easier to maintain.

### 5.4 Use consistent naming

Choose a convention and apply it everywhere.

For example:

``` text
/products
/product-categories
/shipping-addresses
/order-items
```

Avoid mixing styles without a reason:

``` text
/products
/userOrders
/shipping_addresses
```

`<br>`{=html}

## 6. CRUD operations with HTTP methods

CRUD means:

-   **Create**
-   **Read**
-   **Update**
-   **Delete**

A common REST mapping looks like this:

  Operation         HTTP method   Endpoint         Purpose
  ----------------- ------------- ---------------- ------------------------
  Create            `POST`        `/products`      Create a product
  Read collection   `GET`         `/products`      Get products
  Read one          `GET`         `/products/42`   Get product 42
  Replace           `PUT`         `/products/42`   Replace product 42
  Partial update    `PATCH`       `/products/42`   Update selected fields
  Delete            `DELETE`      `/products/42`   Delete product 42

### Example: create a product

Request:

``` http
POST /products
Content-Type: application/json

{
  "name": "Mechanical Keyboard",
  "price": 79.99,
  "stock": 25
}
```

Possible response:

``` http
HTTP/1.1 201 Created
Location: /products/42
Content-Type: application/json

{
  "id": 42,
  "name": "Mechanical Keyboard",
  "price": 79.99,
  "stock": 25
}
```

### Example: retrieve a product

``` http
GET /products/42
```

Possible response:

``` json
{
  "id": 42,
  "name": "Mechanical Keyboard",
  "price": 79.99,
  "stock": 25
}
```

### Example: partially update a product

``` http
PATCH /products/42
Content-Type: application/json

{
  "price": 74.99
}
```

Only the price is being changed in this example.

### Example: delete a product

``` http
DELETE /products/42
```

A successful deletion may return:

``` http
HTTP/1.1 204 No Content
```

The exact behavior should be documented. For example, some systems use
soft deletion, where a record is marked deleted rather than physically
removed.

`<br>`{=html}

## 7. Filtering: retrieve only the data you need

Imagine your store has 100,000 products. A client usually should not
retrieve every product just to display one category.

**Filtering** allows clients to request a subset of a collection.

Example:

``` http
GET /products?category=electronics
```

Filter by price:

``` http
GET /products?minPrice=20&maxPrice=100
```

Filter by availability:

``` http
GET /products?inStock=true
```

Combine filters:

``` http
GET /products?category=electronics&inStock=true&minPrice=20
```

### Good filtering practices

-   Use query parameters for collection filters.
-   Use clear, predictable parameter names.
-   Document accepted values and default behavior.
-   Validate filters and reject unsupported values clearly.
-   Consider indexes in the database for frequently used filters.

Filtering should not expose data a user is not authorized to see.
Authorization must still be enforced by the server.

`<br>`{=html}

## 8. Sorting: control the order of results

Sorting lets clients choose how results should be ordered.

Example: sort products by price:

``` http
GET /products?sort=price
```

Sort from highest price to lowest:

``` http
GET /products?sort=-price
```

Another possible design:

``` http
GET /products?sortBy=price&order=desc
```

Both styles can work. Pick one convention and document it.

You may also support multiple sort fields:

``` http
GET /products?sort=category,-price
```

This example means sort by category first, then by price descending,
assuming that is how your API defines the syntax.

### Important: stable sorting

Suppose many products have the same price. If the server sorts only by
price, products with equal prices may move around between requests.

Add a unique tie-breaker such as `id`:

``` text
price ASC, id ASC
```

This helps produce a stable ordering, which is especially useful for
pagination.

`<br>`{=html}

## 9. Pagination: don't return everything at once

Imagine an API has one million orders.

Returning all one million records in a single response would be
inefficient. It could consume too much memory, take a long time, and
create a very large network response.

**Pagination** splits a large collection into smaller portions called
pages.

Two common approaches are offset pagination and cursor pagination.

### 9.1 Offset pagination

Example:

``` http
GET /products?limit=20&offset=0
```

This asks for the first 20 products.

Next page:

``` http
GET /products?limit=20&offset=20
```

Third page:

``` http
GET /products?limit=20&offset=40
```

-   `limit` means the maximum number of records to return.
-   `offset` means how many records to skip.

Possible response:

``` json
{
  "data": [
    {
      "id": 1,
      "name": "Keyboard"
    },
    {
      "id": 2,
      "name": "Mouse"
    }
  ],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total": 250
  }
}
```

This is a shortened example; the actual `data` array would contain up to
20 records.

**Advantages:**

-   Simple to understand.
-   Easy to jump to a particular page.
-   Works well for smaller or relatively stable collections.

**Disadvantages:**

-   Large offsets can become expensive for databases.
-   If records are inserted or deleted between requests, users may see
    duplicates or miss records.
-   The database may need to scan or skip many rows.

### 9.2 Cursor pagination

Cursor pagination uses a marker that identifies where the next page
should continue.

Example:

``` http
GET /products?limit=20
```

Possible response:

``` json
{
  "data": [
    {
      "id": 101,
      "name": "Keyboard"
    },
    {
      "id": 102,
      "name": "Mouse"
    }
  ],
  "nextCursor": "eyJsYXN0SWQiOjEwMn0"
}
```

The client uses the cursor to request the next page:

``` http
GET /products?limit=20&cursor=eyJsYXN0SWQiOjEwMn0
```

The cursor is an opaque marker. Clients should treat it as a value
supplied by the server, not try to construct or edit it.

**Advantages:**

-   Often performs better for large datasets when backed by a suitable
    index.
-   Handles inserts during pagination more predictably than offset
    pagination in many designs.
-   Works well for feeds and continuously changing collections.

**Disadvantages:**

-   More complicated to implement.
-   Jumping directly to page 50 is usually not straightforward.
-   The API must define a stable ordering and cursor behavior.

### Offset vs cursor pagination

  ------------------------------------------------------------------------
  Feature                 Offset pagination       Cursor pagination
  ----------------------- ----------------------- ------------------------
  Request example         `?limit=20&offset=40`   `?limit=20&cursor=abc`

  Simplicity              Easier                  More complex

  Large collections       Large offsets may be    Often more efficient
                          costly                  with proper indexes

  Data changing between   Can cause duplicates or Often more stable,
  pages                   skipped records         depending on design

  Jump to an arbitrary    Easier                  Usually harder
  page                                            

  Common use              Admin tables, small     Feeds, large or changing
                          collections             collections
  ------------------------------------------------------------------------

### Which should you choose?

-   Use offset pagination when the collection is relatively small, users
    need page numbers, or implementation simplicity matters.
-   Consider cursor pagination for large datasets, feeds, and
    collections that change frequently.

`<br>`{=html}

## 10. API versioning: how do APIs evolve?

Imagine your mobile app uses this response:

``` json
{
  "id": 42,
  "name": "Keyboard",
  "price": 79.99
}
```

Later, you want to change the response format or remove a field.

If existing mobile apps depend on the old format, changing it without
warning may break them.

**API versioning** allows an API to evolve while managing compatibility
for existing clients.

### 10.1 URL versioning

A common approach is to put the version in the URL:

``` http
GET /v1/products
GET /v2/products
```

Advantages:

-   Easy to understand.
-   Easy to test in a browser or API client.
-   Clear distinction between versions.

Disadvantage:

-   Version information becomes part of the URL.

### 10.2 Header-based versioning

Another approach is to specify the version in a header:

``` http
GET /products
Accept: application/vnd.shop.v2+json
```

Advantages:

-   Keeps the resource URL unchanged.
-   Version information is part of request metadata.

Disadvantage:

-   Less visible when looking only at the URL.
-   Requires clients and tooling to handle the header correctly.

### 10.3 Query parameter versioning

Some APIs use a query parameter:

``` http
GET /products?version=2
```

This is straightforward, but it is less common in many API design
conventions.

### Which versioning approach is best?

There is no universal winner. URL versioning is easy to understand and
is a practical default for many beginner projects. Consistency and a
clear migration policy matter more than the particular mechanism.

### Breaking vs non-breaking changes

A **non-breaking change** usually does not require existing clients to
change.

Examples may include:

-   Adding an optional response field.
-   Adding a new endpoint.
-   Adding a new optional query parameter.

A **breaking change** can cause existing clients to stop working.

Examples include:

-   Removing a response field.
-   Renaming a field.
-   Changing a field's data type.
-   Changing the meaning of an existing field.
-   Making an optional request field required.

Be careful: even adding a field can break poorly designed clients that
reject unknown fields. Compatibility depends on how clients are
implemented and what the API contract promises.

### A sensible versioning policy

1.  Avoid breaking changes when possible.
2.  Add new optional fields rather than changing existing fields.
3.  Document changes.
4.  Give clients time to migrate from old versions.
5.  Communicate deprecation and retirement dates clearly.

`<br>`{=html}

## 11. API consistency and common design mistakes

A good API should feel predictable. Once a developer understands one
endpoint, they should be able to guess how similar endpoints work.

### Mistake 1: using action names everywhere

Less consistent:

``` http
GET /getAllOrders
POST /createOrder
```

More resource-oriented:

``` http
GET  /orders
POST /orders
```

### Mistake 2: using the wrong HTTP method

For example, using `GET` to create an order is a bad design because
`GET` is intended to be safe.

### Mistake 3: returning every record

Use pagination for large collections.

### Mistake 4: inconsistent response shapes

One endpoint returns:

``` json
{
  "data": []
}
```

Another returns:

``` json
{
  "results": []
}
```

A third returns a bare array.

Different shapes may sometimes be justified, but consistency makes
clients easier to build.

### Mistake 5: unclear field names

Prefer clear names such as:

``` json
{
  "createdAt": "2026-12-05T10:00:00Z",
  "totalPrice": 159.98
}
```

Avoid unexplained abbreviations such as:

``` json
{
  "crAt": "...",
  "tp": 159.98
}
```

### Mistake 6: exposing internal database structure

An API should expose a deliberate contract, not automatically expose
every database column or internal table name.

### Mistake 7: forgetting authorization

A user changing `/orders/9001` to `/orders/9002` should not gain access
to another customer's order. The server must check ownership or
permissions for every protected resource.

### Mistake 8: ignoring limits

Set reasonable limits for page size, filtering, and sorting. Do not
allow a client to request an unlimited number of records.

`<br>`{=html}

## 12. OpenAPI: documenting your API

When multiple developers or applications use an API, they need to know:

-   Which endpoints exist?
-   Which methods are supported?
-   What parameters are required?
-   What request body should be sent?
-   What responses can be returned?
-   What authentication is needed?

**OpenAPI** is a standard format for describing HTTP APIs. An OpenAPI
document can be written in YAML or JSON. Tools can use it to generate
documentation, client libraries, and test support.

Here is a small simplified OpenAPI example:

``` yaml
openapi: 3.0.3
info:
  title: Shop API
  version: 1.0.0

paths:
  /products/{productId}:
    get:
      summary: Get a product
      parameters:
        - name: productId
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: Product found
        "404":
          description: Product not found
```

Understand the important parts:

-   `openapi`: the OpenAPI specification version.
-   `info`: information about the API.
-   `paths`: the available endpoint paths.
-   `get`: the supported HTTP operation.
-   `parameters`: information the client must provide.
-   `responses`: possible response outcomes.

OpenAPI is especially useful when frontend and backend developers work
independently because both sides can agree on the API contract before
implementation is complete.

`<br>`{=html}

## 13. Complete example: designing an online bookstore API

Let's design a small REST API for an online bookstore.

### Resources

-   Books
-   Customers
-   Orders
-   Reviews

### Endpoint design

  Purpose                    Method     Endpoint
  -------------------------- ---------- -----------------------
  List books                 `GET`      `/books`
  Get one book               `GET`      `/books/15`
  Create a book              `POST`     `/books`
  Replace a book             `PUT`      `/books/15`
  Partially update a book    `PATCH`    `/books/15`
  Delete a book              `DELETE`   `/books/15`
  List a customer's orders   `GET`      `/customers/7/orders`
  Get one order              `GET`      `/orders/9001`
  Create an order            `POST`     `/orders`
  List reviews for a book    `GET`      `/books/15/reviews`
  Add a review               `POST`     `/books/15/reviews`

### Filter and sort books

``` http
GET /books?category=technology&minPrice=10&maxPrice=50&sort=price
```

### Paginate books

``` http
GET /books?limit=20&offset=0
```

Or use a cursor:

``` http
GET /books?limit=20&cursor=abc123
```

### Create an order

Request:

``` http
POST /orders
Content-Type: application/json
Authorization: Bearer <access-token>
Idempotency-Key: order-attempt-123

{
  "items": [
    {
      "bookId": 15,
      "quantity": 2
    }
  ],
  "shippingAddressId": 7
}
```

Possible response:

``` http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/9001

{
  "id": 9001,
  "status": "pending",
  "items": [
    {
      "bookId": 15,
      "quantity": 2
    }
  ]
}
```

Notice that the API uses:

-   Resource-based URLs.
-   HTTP methods with consistent meanings.
-   JSON for request and response data.
-   Query parameters for filtering and pagination.
-   An idempotency key for safer order creation retries.
-   A `Location` header to identify the created resource.

This is a good foundation for an API. A production design would also
define authentication, authorization, validation, error formats, rate
limits, and other operational details.

`<br>`{=html}

## 14. Hands-on practice

You can practice with the public demo API at
`https://jsonplaceholder.typicode.com`. It is a sample service, not a
real production API. It may simulate write operations rather than
permanently saving data.

### Exercise A --- Retrieve a collection

``` bash
curl -i "https://jsonplaceholder.typicode.com/posts"
```

Inspect the response. It returns a collection of sample posts.

### Exercise B --- Retrieve one resource

``` bash
curl -i "https://jsonplaceholder.typicode.com/posts/1"
```

Compare the result with Exercise A.

### Exercise C --- Filter a collection

``` bash
curl -i "https://jsonplaceholder.typicode.com/posts?userId=1"
```

Notice how the query parameter changes the returned collection.

### Exercise D --- Create a resource

``` bash
curl -i -X POST "https://jsonplaceholder.typicode.com/posts" \
  -H "Content-Type: application/json" \
  -d '{"title":"REST practice","body":"Learning resource-based APIs","userId":1}'
```

Inspect the status code and response body.

### Exercise E --- Design your own endpoints

Do not just copy the bookstore examples. Design endpoints for a library
system with these resources:

-   Books
-   Members
-   Loans
-   Authors

Write endpoints for:

1.  Listing all books.
2.  Getting book 25.
3.  Finding books by author.
4.  Listing a member's loans.
5.  Creating a loan.
6.  Returning a loan.
7.  Updating a book's description.
8.  Deleting a book.

For the "return a loan" operation, think carefully about whether it is
best represented as a resource update or a specific action endpoint.
There can be more than one reasonable design.

`<br>`{=html}

## 15. Interview questions

Try answering these aloud before reading the suggested answers.

### Q1. What is REST?

**Suggested answer:** REST is an architectural style for designing
networked applications. It uses constraints such as client--server
separation, statelessness, cacheability, a uniform interface, and a
layered system. REST APIs commonly expose resources through HTTP
endpoints.

### Q2. Is REST a protocol?

**Suggested answer:** No. REST is an architectural style. HTTP is a
protocol commonly used to implement REST-style APIs.

### Q3. What is a resource in REST?

**Suggested answer:** A resource is an entity or concept exposed by an
API, such as a user, product, order, or review. It is commonly
identified by a URL.

### Q4. Why are nouns preferred in REST URLs?

**Suggested answer:** The URL identifies the resource, while the HTTP
method describes the operation. For example, `GET /products` retrieves
products and `POST /products` creates a product.

### Q5. What does statelessness mean in REST?

**Suggested answer:** Each request contains the information needed to
process it. The server should not rely on hidden conversational state
from a previous request. The server can still store persistent
application data such as users and orders.

### Q6. Does statelessness mean the server cannot use a database?

**Suggested answer:** No. Statelessness concerns the context needed to
process requests, not whether the server stores application data. A REST
API can use databases, caches, and other storage systems.

### Q7. What is the difference between filtering and pagination?

**Suggested answer:** Filtering selects which records belong in the
result. Pagination divides the matching results into smaller portions.

### Q8. What is the difference between offset and cursor pagination?

**Suggested answer:** Offset pagination skips a number of records and
returns the next set. Cursor pagination uses a marker that tells the
server where to continue. Cursor pagination is often more suitable for
large or frequently changing collections when supported by suitable
indexes.

### Q9. Why can large offset values be inefficient?

**Suggested answer:** The database may need to scan or skip many records
before returning the requested page. This can become expensive for large
datasets.

### Q10. What is API versioning?

**Suggested answer:** API versioning provides a way to evolve an API
while managing compatibility for existing clients. For example, an API
might expose `/v1/products` and `/v2/products`.

### Q11. What is a breaking API change?

**Suggested answer:** A breaking change is a change that can cause
existing clients to stop working, such as removing a field, changing a
field's type, or changing the meaning of an existing field.

### Q12. What is OpenAPI?

**Suggested answer:** OpenAPI is a standard format for describing HTTP
APIs, including paths, operations, parameters, request bodies,
authentication, and responses. Tools can use it to generate
documentation and client code.

### Q13. Why should an API use consistent response formats?

**Suggested answer:** Consistency makes the API easier to understand and
integrate. Clients can handle similar responses using shared logic
instead of writing special cases for every endpoint.

### Q14. Should every REST endpoint use CRUD operations only?

**Suggested answer:** No. CRUD is a useful foundation, but real
applications also have workflows and domain actions. Those should be
represented in a clear, consistent way, often by modeling the action as
a resource or using a carefully designed action endpoint.

### Q15. How would you design an endpoint to retrieve a user's orders?

**Suggested answer:** One possible design is
`GET /users/{userId}/orders`. The API should authenticate the caller and
verify they are allowed to access that user's orders. It should also
support pagination if the collection can become large.

`<br>`{=html}

## 16. Practice questions

Try these without looking at the answer key.

### Practice 1 --- Improve the URLs

Rewrite these endpoints using a more resource-oriented REST style:

1.  `GET /getAllProducts`
2.  `POST /createUser`
3.  `POST /deleteOrder/9001`
4.  `GET /getProductDetails?id=42`
5.  `POST /updateUserEmail/7`

### Practice 2 --- Choose the method

Choose a suitable HTTP method:

1.  Retrieve all customers.
2.  Retrieve customer 15.
3.  Create a new review.
4.  Replace all editable details of a book.
5.  Change only a book's description.
6.  Delete review 90.

### Practice 3 --- Design filtering and sorting

Design query strings for these requirements:

1.  Get books in the technology category.
2.  Get books priced between 10 and 50.
3.  Get books ordered by newest first.
4.  Get available books under 100, ordered by price from lowest to
    highest.

There can be multiple valid naming conventions. Keep yours consistent.

### Practice 4 --- Choose pagination

For each situation, choose offset or cursor pagination and explain why:

1.  A small admin table with page numbers.
2.  A social media feed that constantly receives new posts.
3.  A very large order history.
4.  A small list of static categories.

### Practice 5 --- Breaking or non-breaking?

Classify each change as generally breaking or generally non-breaking.
Explain that actual compatibility also depends on client behavior.

1.  Add an optional `description` field to a response.
2.  Remove the `price` field.
3.  Change `price` from a number to a string.
4.  Add a new endpoint.
5.  Rename `createdAt` to `creationDate`.
6.  Add an optional query parameter.

### Practice 6 --- Design a REST API

Design a REST API for a simple task-management application.

Resources:

-   Users
-   Tasks
-   Comments

Include endpoints for:

1.  Listing tasks.
2.  Getting one task.
3.  Creating a task.
4.  Updating a task's status.
5.  Deleting a task.
6.  Listing comments for a task.
7.  Adding a comment.

Also include one filtering example and one pagination example.

### Practice 7 --- Explain statelessness

A user sends `GET /orders` to a backend server. The next request is
handled by a different server instance.

Explain why a stateless API can handle this situation. Mention what
information the request might need to contain.

`<br>`{=html}

## 17. Answer key

### Practice 1

One possible redesign:

``` http
GET    /products
POST   /users
DELETE /orders/9001
GET    /products/42
PATCH  /users/7
```

For the last endpoint, the request body could contain the new email
address.

### Practice 2

1.  `GET`
2.  `GET`
3.  `POST`
4.  `PUT`
5.  `PATCH`
6.  `DELETE`

### Practice 3

One possible design:

``` http
GET /books?category=technology
GET /books?minPrice=10&maxPrice=50
GET /books?sort=-publishedAt
GET /books?available=true&maxPrice=100&sort=price
```

The API must document the supported parameters and sorting syntax.

### Practice 4

1.  Offset: page numbers and a small collection make it simple.
2.  Cursor: a feed changes frequently and is commonly traversed
    sequentially.
3.  Cursor: often a good choice for large collections, assuming a
    suitable index and stable ordering.
4.  Either can work; offset is simple for a small, stable list.

### Practice 5

1.  Generally non-breaking.
2.  Breaking.
3.  Breaking.
4.  Generally non-breaking.
5.  Breaking.
6.  Generally non-breaking if existing behavior is preserved.

### Practice 6

One possible design:

``` http
GET    /tasks
GET    /tasks/25
POST   /tasks
PATCH  /tasks/25
DELETE /tasks/25
GET    /tasks/25/comments
POST   /tasks/25/comments
```

Filtering:

``` http
GET /tasks?status=completed
```

Pagination:

``` http
GET /tasks?limit=20&offset=0
```

### Practice 7

A stateless API does not require the second server instance to remember
the first request. The client sends the required context with each
request, such as an access token. The second instance can validate the
token and retrieve the user's orders from shared storage.

`<br>`{=html}

## 18. Lesson summary

You should now understand:

-   REST is an architectural style, not a programming language or
    protocol.
-   REST APIs model information as resources.
-   URLs identify resources; HTTP methods describe operations.
-   Statelessness means each request contains the context needed to
    process it.
-   Responses can be cached when the API's cache policy allows it.
-   Filtering selects records; sorting controls their order; pagination
    limits how many are returned at once.
-   Offset pagination is simple, while cursor pagination is often useful
    for large or changing collections.
-   API versioning helps manage changes without unexpectedly breaking
    clients.
-   OpenAPI documents an API contract.
-   Authorization and consistent response formats are essential parts of
    good API design.

### Before moving to Lesson 4

Make sure you can do these without looking at your notes:

-   Explain REST and its main constraints.
-   Design resource-based URLs for a small application.
-   Map CRUD operations to HTTP methods.
-   Explain statelessness with a practical example.
-   Design filtering, sorting, and pagination parameters.
-   Compare offset and cursor pagination.
-   Identify breaking API changes.
-   Explain what OpenAPI is and why teams use it.

**Next lesson:** GraphQL --- schemas, queries, mutations, resolvers,
subscriptions, over-fetching, under-fetching, and the N+1 problem.
