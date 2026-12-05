# Lesson 4 --- GraphQL

**Phase 2: Backend Architecture & Core System Components**  
**Module 1: API and Application Architecture**  
**Estimated study time:** 2--3 hours  
**Level:** Beginner

<br>

## 1. What you should learn

By the end of this lesson, you should be able to:

- Explain what GraphQL is and why it was created.
- Understand schemas, types, fields, and resolvers.
- Write basic GraphQL queries and mutations.
- Understand arguments, variables, and input types.
- Explain how GraphQL differs from REST.
- Understand relationships and nested queries.
- Recognize common GraphQL performance and security problems.
- Identify when GraphQL is a good choice and when REST may be simpler.

<br>

## 2. What is GraphQL?

**GraphQL** is a query language for APIs and a runtime that executes those queries using the data and logic defined by a server.

It was developed at Facebook and later released publicly.

The central idea is that the client describes the data it needs, and the server returns the requested fields.

Imagine an online store. A product may have many fields:

- ID
- Name
- Description
- Price
- Image URL
- Stock quantity
- Category
- Reviews

A mobile screen may need only the product's name, price, and image. Another screen may need the description and reviews.

With GraphQL, each client can request the fields it needs.

### A simple GraphQL example

A client sends this query:

```graphql
query {
  product(id: 42) {
    name
    price
  }
}
```

The server may return:

```json
{
  "data": {
    "product": {
      "name": "Mechanical Keyboard",
      "price": 79.99
    }
  }
}
```

Notice that the response contains only the requested product fields.

### Important: GraphQL is not a database

GraphQL does not replace your database.

A typical GraphQL server may retrieve information from:

- A relational database such as PostgreSQL or MySQL.
- A NoSQL database such as MongoDB.
- Other internal services.
- External APIs.
- A combination of these sources.

GraphQL defines how clients ask for data. The server's resolvers decide where and how that data is retrieved.

<br>

## 3. Why was GraphQL introduced?

Consider a mobile application that needs to show a user's profile and their latest orders.

With a REST API, the client might need to call multiple endpoints:

```http
GET /users/15
GET /users/15/orders
GET /products/42
```

Depending on the API design, the client may need several requests to build one screen.

It may also receive fields it does not need.

GraphQL was designed to help clients request related data in a single query and specify exactly which fields they want.

### Problem 1: Over-fetching

**Over-fetching** means receiving more data than the client needs.

For example, a REST endpoint may return:

```json
{
  "id": 42,
  "name": "Mechanical Keyboard",
  "description": "A full-size mechanical keyboard...",
  "price": 79.99,
  "stockQuantity": 120,
  "supplierId": 8,
  "internalCost": 35.00
}
```

But the product card on a mobile screen needs only the name and price.

A GraphQL query can request only those fields:

```graphql
query {
  product(id: 42) {
    name
    price
  }
}
```

### Problem 2: Under-fetching

**Under-fetching** means one request does not provide all the information the client needs, so the client must make additional requests.

For example, a client retrieves an order and then separately retrieves the products in that order.

GraphQL can let the client request related information together:

```graphql
query {
  order(id: 9001) {
    id
    status
    items {
      quantity
      product {
        name
        price
      }
    }
  }
}
```

The server resolves the order, its items, and the related products.

### Does GraphQL always reduce network requests?

No. GraphQL can reduce the number of requests a client needs, but it does not guarantee fewer network requests or better performance in every situation.

A large GraphQL query can be expensive for the server. The server still needs to retrieve the requested data efficiently.

<br>

## 4. How GraphQL works

A simplified GraphQL request lifecycle looks like this:

```text
Client Application
        |
        | GraphQL query
        v
GraphQL API Endpoint
        |
        v
Parse and Validate Query
        |
        v
Execute Resolvers
        |
        v
Database / Other Services
        |
        v
Build GraphQL Response
        |
        v
Client Application
```

Let's understand each step.

1. **Client sends a query:** The client describes the fields it wants.
2. **Server parses the query:** The GraphQL server checks the query's structure.
3. **Server validates the query:** It checks that fields and arguments exist in the schema and that their types are valid.
4. **Resolvers execute:** Resolver functions retrieve the requested data.
5. **Server builds the response:** The result follows the shape of the query, with data or errors.
6. **Client receives the response:** The client uses the returned data.

GraphQL commonly uses a single HTTP endpoint, such as:

```text
/graphql
```

The client sends different queries and mutations to that endpoint.

<br>

## 5. The GraphQL schema

The **schema** is the contract between the GraphQL client and server.

It defines:

- Which types exist.
- Which fields each type has.
- Which operations clients can perform.
- What arguments those operations accept.
- What types are returned.

GraphQL commonly uses the Schema Definition Language (SDL) to describe a schema.

### Example: Product type

```graphql
type Product {
  id: ID!
  name: String!
  description: String
  price: Float!
  inStock: Boolean!
}
```

This defines a `Product` type with five fields.

### Understanding GraphQL scalar types

GraphQL has five built-in scalar types:

```text
Type       Meaning
---------  -----------------------------------------
Int        A signed 32-bit integer
Float      A floating-point number
String     Text
Boolean    true or false
ID         A unique identifier
```

Examples:

```graphql
type Product {
  id: ID!
  name: String!
  price: Float!
  stockQuantity: Int!
  inStock: Boolean!
}
```

### What does the exclamation mark mean?

The `!` means that a field is non-null.

For example:

```graphql
name: String!
```

means the field must return a string and cannot be null.

Without the exclamation mark:

```graphql
description: String
```

the field may return a string or `null`.

### List types

Square brackets represent lists.

```graphql
products: [Product]
```

This means the field returns a list of products, and the list itself may be null. Its items may also be null.

Compare these forms:

```graphql
[Product]    # List may be null; items may be null
[Product!]   # List may be null; items cannot be null
[Product]!   # List cannot be null; items may be null
[Product!]!  # List and items cannot be null
```

These distinctions matter when designing reliable schemas.

<br>

## 6. Queries: reading data

A **query** is used to read data from a GraphQL API.

### Basic query

```graphql
query {
  products {
    id
    name
    price
  }
}
```

The client asks for the `products` field and selects three fields from each returned product.

Possible response:

```json
{
  "data": {
    "products": [
      {
        "id": "42",
        "name": "Mechanical Keyboard",
        "price": 79.99
      },
      {
        "id": "43",
        "name": "Wireless Mouse",
        "price": 29.99
      }
    ]
  }
}
```

### Query one resource

```graphql
query {
  product(id: "42") {
    id
    name
    price
  }
}
```

Possible response:

```json
{
  "data": {
    "product": {
      "id": "42",
      "name": "Mechanical Keyboard",
      "price": 79.99
    }
  }
}
```

### Query names

You can give a query an operation name:

```graphql
query GetProduct {
  product(id: "42") {
    name
    price
  }
}
```

Operation names are useful for debugging, logging, and monitoring.

<br>

## 7. Arguments and variables

Arguments let clients pass values to fields.

For example:

```graphql
query {
  product(id: "42") {
    name
  }
}
```

Here, `"42"` is an argument to the `product` field.

### Why use variables?

Hardcoding values directly into a query is inconvenient when the value changes.

GraphQL variables allow the client to send the query structure separately from the values.

Example:

```graphql
query GetProduct($productId: ID!) {
  product(id: $productId) {
    id
    name
    price
  }
}
```

Variables:

```json
{
  "productId": "42"
}
```

The variable declaration says:

- `$productId` is the variable name.
- `ID!` is its type.
- `!` means a value is required.

### Why variables are useful

- Queries can be reused with different values.
- Values are kept separate from query text.
- They make client code easier to maintain.
- They help avoid constructing query strings by concatenating user input.

<br>

## 8. Mutations: changing data

A **mutation** is used to change data.

Common operations include:

- Creating a product.
- Updating a profile.
- Deleting a comment.
- Creating an order.

### Example: create a product

First, the schema might define:

```graphql
type Mutation {
  createProduct(
    name: String!
    price: Float!
  ): Product!
}
```

The client sends:

```graphql
mutation CreateProduct {
  createProduct(
    name: "Mechanical Keyboard"
    price: 79.99
  ) {
    id
    name
    price
  }
}
```

Possible response:

```json
{
  "data": {
    "createProduct": {
      "id": "42",
      "name": "Mechanical Keyboard",
      "price": 79.99
    }
  }
}
```

### Mutation with variables

A more reusable version:

```graphql
mutation CreateProduct(
  $name: String!
  $price: Float!
) {
  createProduct(
    name: $name
    price: $price
  ) {
    id
    name
    price
  }
}
```

Variables:

```json
{
  "name": "Mechanical Keyboard",
  "price": 79.99
}
```

### Query vs mutation

```text
Operation   Purpose
----------  ----------------------------------------
Query       Read data
Mutation    Change data
Subscription Receive updates over time
```

A useful convention is to use queries for reads and mutations for writes. GraphQL servers define the actual behavior of each field, so the schema and API documentation should make the behavior clear.

<br>

## 9. Input types

When a mutation needs several related values, defining each as a separate argument can become inconvenient.

GraphQL supports input object types.

Example:

```graphql
input CreateProductInput {
  name: String!
  description: String
  price: Float!
  inStock: Boolean!
}
```

The mutation can accept one input object:

```graphql
type Mutation {
  createProduct(input: CreateProductInput!): Product!
}
```

Client mutation:

```graphql
mutation CreateProduct($input: CreateProductInput!) {
  createProduct(input: $input) {
    id
    name
    price
  }
}
```

Variables:

```json
{
  "input": {
    "name": "Mechanical Keyboard",
    "description": "A keyboard with mechanical switches",
    "price": 79.99,
    "inStock": true
  }
}
```

Input types make complex mutations easier to organize and extend.

<br>

## 10. Relationships and nested queries

GraphQL is especially useful when clients need related data.

Imagine these types:

```graphql
type User {
  id: ID!
  name: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  status: String!
  total: Float!
  customer: User!
}
```

A user has many orders. An order belongs to a user.

A client can request a user and their orders:

```graphql
query {
  user(id: "15") {
    name
    orders {
      id
      status
      total
    }
  }
}
```

Possible response:

```json
{
  "data": {
    "user": {
      "name": "Alex",
      "orders": [
        {
          "id": "9001",
          "status": "pending",
          "total": 129.99
        },
        {
          "id": "9002",
          "status": "shipped",
          "total": 59.99
        }
      ]
    }
  }
}
```

The client chooses how deeply it wants to traverse the relationships.

### A warning about nested queries

Nested queries are convenient, but they can become expensive.

For example, asking for users, all their orders, every order item, and every product can trigger many data lookups.

The server needs to control query depth and complexity and retrieve related data efficiently.

<br>

## 11. Resolvers: where the data comes from

A **resolver** is a function that tells the GraphQL server how to obtain the value for a field.

The schema defines what can be requested. Resolvers implement how the requested data is obtained.

For example:

```graphql
type Query {
  product(id: ID!): Product
}
```

A simplified JavaScript resolver might look like:

```javascript
const resolvers = {
  Query: {
    product: async (parent, args, context) => {
      return context.database.products.findById(args.id);
    }
  }
};
```

The resolver receives several arguments. Common resolver arguments are:

```text
Argument   Meaning
---------  ------------------------------------------------
parent     Result returned by the parent resolver
args       Arguments supplied to the field
context    Shared request-level information, such as user or database
info       Information about the current GraphQL query
```

The exact implementation depends on the GraphQL server framework.

### How nested resolvers work

Suppose the schema contains:

```graphql
type Product {
  id: ID!
  name: String!
  category: Category!
}

type Category {
  id: ID!
  name: String!
}
```

A query requests:

```graphql
query {
  product(id: "42") {
    name
    category {
      name
    }
  }
}
```

The server may use:

1. A `Query.product` resolver to find the product.
2. A `Product.category` resolver to find its category.

This is how GraphQL resolves nested fields.

<br>

## 12. GraphQL vs REST

Both REST and GraphQL can be used to build APIs. Neither is automatically better for every application.

### Main differences

```text
Area             REST
---------------- -----------------------------------------
API structure    Often multiple resource-based endpoints
Data selection   Server defines each endpoint's response
Requests         May require multiple endpoint requests
Caching          HTTP caching is widely supported
Operations       Uses HTTP methods such as GET and POST
Contract         Often documented with OpenAPI
```

```text
Area             GraphQL
---------------- -----------------------------------------
API structure    Often one main GraphQL endpoint
Data selection   Client selects the fields it needs
Requests         Can retrieve related data in one query
Caching          Often needs additional caching strategy
Operations       Uses queries, mutations, subscriptions
Contract         Defined by a GraphQL schema
```

### Example: REST

The client may call:

```http
GET /users/15
GET /users/15/orders
```

### Example: GraphQL

The client may send:

```graphql
query {
  user(id: "15") {
    name
    orders {
      id
      total
    }
  }
}
```

### Important differences in caching

REST commonly benefits from standard HTTP caching because resources have distinct URLs and GET responses can be cached by browsers, proxies, and CDNs when configured appropriately.

GraphQL often sends many different queries to the same endpoint, usually using POST requests. This makes ordinary URL-based caching less straightforward.

GraphQL can still be cached using techniques such as:

- Client-side normalized caches.
- Server-side response caching.
- Persisted queries.
- CDN caching for suitable GET-based GraphQL requests.
- Caching data inside resolvers or data-access layers.

<br>

## 13. GraphQL performance: the N+1 problem

One of the most important GraphQL performance problems is the **N+1 query problem**.

Imagine a query that retrieves 10 users and each user's orders.

A naive implementation might do:

1. One database query to retrieve 10 users.
2. One additional query for the orders of each user.

That becomes:

```text
1 query to retrieve users
10 queries to retrieve each user's orders
------------------------------------------
11 total database queries
```

If there are 100 users, the server might make 101 database queries.

This can become a serious performance problem.

### How can it be solved?

One common solution is **DataLoader** or a similar batching and caching mechanism.

Instead of loading each user's orders separately, the server collects the requested user IDs and fetches their orders in a batch.

Conceptually:

```text
Without batching:
User 1 -> Fetch orders
User 2 -> Fetch orders
User 3 -> Fetch orders
User 4 -> Fetch orders

With batching:
Collect user IDs
       |
       v
Fetch orders for all IDs together
```

The exact number of database queries depends on the implementation, but batching can greatly reduce repeated lookups.

<br>

## 14. GraphQL security and query protection

GraphQL gives clients flexibility, but that flexibility needs limits.

### 14.1 Authentication

Authentication verifies who the caller is.

A GraphQL server may receive an access token in an HTTP header:

```http
Authorization: Bearer <access-token>
```

The server validates the token and makes the authenticated user available to resolvers through request context.

### 14.2 Authorization

Authorization determines what the caller is allowed to access.

For example:

- A normal user can read their own orders.
- An administrator can access broader order information.
- A user cannot access another customer's private order just by changing an ID.

Authorization should be enforced by the server, not trusted to the client.

### 14.3 Query depth limits

A deeply nested query can require substantial work.

A server can reject queries that exceed a configured depth.

### 14.4 Query complexity limits

Not all fields have the same cost.

For example, retrieving one user's name is inexpensive. Retrieving thousands of reviews and their authors may be much more expensive.

A server can assign costs to fields and reject queries whose total estimated complexity exceeds a limit.

### 14.5 Rate limiting

Rate limiting restricts how frequently a client can make requests.

For GraphQL, counting HTTP requests alone may not be enough. One request can contain a very expensive query.

A production system may combine request rate limits with query complexity limits.

### 14.6 Avoid exposing sensitive fields

Do not expose private information merely because it exists in the database.

The schema should expose only appropriate fields, and resolvers should enforce authorization for protected data.

<br>

## 15. GraphQL subscriptions

A **subscription** allows a client to receive updates when an event occurs.

For example, a delivery tracking screen may need to receive order status updates.

A simplified subscription might look like:

```graphql
subscription OrderStatusChanged($orderId: ID!) {
  orderStatusChanged(orderId: $orderId) {
    id
    status
  }
}
```

When the order status changes, the server can publish an update to subscribed clients.

Subscriptions are commonly implemented using a persistent connection, often WebSockets, although the exact transport depends on the implementation.

### When are subscriptions useful?

- Live order tracking.
- Chat messages.
- Notifications.
- Live dashboards.
- Collaborative applications.

Subscriptions add infrastructure and operational complexity. Use them when clients genuinely need server-pushed updates.

<br>

## 16. When should you use GraphQL?

GraphQL can be a good choice when:

- Different clients need different combinations of fields.
- A screen needs related data from several resources.
- Mobile clients benefit from controlling response size.
- A product has many client applications with different data needs.
- The team is prepared to manage schema design, resolver performance, and query security.

REST may be simpler when:

- The API has straightforward resource operations.
- Most clients need similar response structures.
- HTTP caching is central to the use case.
- The team wants simple, conventional endpoint behavior.
- The application does not benefit much from client-selected fields.

### Can REST and GraphQL be used together?

Yes.

A system may expose REST endpoints for some use cases and GraphQL for others. A GraphQL server may also call internal REST services.

Choose based on the requirements rather than using GraphQL simply because it is newer.

<br>

## 17. Complete example: a small store GraphQL schema

This example combines the main concepts from the lesson.

```graphql
type Product {
  id: ID!
  name: String!
  description: String
  price: Float!
  inStock: Boolean!
}

type User {
  id: ID!
  name: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  status: String!
  total: Float!
  items: [OrderItem!]!
}

type OrderItem {
  quantity: Int!
  product: Product!
}

input CreateProductInput {
  name: String!
  description: String
  price: Float!
  inStock: Boolean!
}

type Query {
  products: [Product!]!
  product(id: ID!): Product
  user(id: ID!): User
}

type Mutation {
  createProduct(input: CreateProductInput!): Product!
}
```

### Example query: get a product

```graphql
query GetProduct($id: ID!) {
  product(id: $id) {
    id
    name
    price
    inStock
  }
}
```

Variables:

```json
{
  "id": "42"
}
```

### Example query: get a user and their orders

```graphql
query GetUserOrders($userId: ID!) {
  user(id: $userId) {
    name
    orders {
      id
      status
      total
      items {
        quantity
        product {
          name
          price
        }
      }
    }
  }
}
```

### Example mutation: create a product

```graphql
mutation CreateProduct($input: CreateProductInput!) {
  createProduct(input: $input) {
    id
    name
    price
  }
}
```

Variables:

```json
{
  "input": {
    "name": "Wireless Mouse",
    "description": "A wireless ergonomic mouse",
    "price": 29.99,
    "inStock": true
  }
}
```

This schema is a learning example. A production system would need additional details such as pagination, validation rules, authentication, authorization, and consistent error handling.

<br>

## 18. Interview questions and answers

### Q1. What is GraphQL?

GraphQL is a query language for APIs and a runtime for executing queries against a schema. Clients specify the fields they need, and the server returns the requested data.

### Q2. Is GraphQL a database?

No. GraphQL is an API query language and execution runtime. It can retrieve data from databases, services, and other sources.

### Q3. What is a GraphQL schema?

A schema defines the types, fields, arguments, and operations available through the GraphQL API. It acts as a contract between clients and the server.

### Q4. What is the difference between a query and a mutation?

A query is used to read data. A mutation is used to change data.

### Q5. What is a resolver?

A resolver is a function that retrieves or calculates the value of a GraphQL field.

### Q6. What is over-fetching?

Over-fetching occurs when an API returns more data than the client needs.

### Q7. What is under-fetching?

Under-fetching occurs when the client must make additional requests to obtain related information that was not included in the initial response.

### Q8. What does `String!` mean?

It means the field is a non-null String. The field must return a string rather than null.

### Q9. What is the purpose of GraphQL variables?

Variables let clients provide dynamic values separately from the query text. They make queries reusable and easier to maintain.

### Q10. What is the N+1 problem?

It occurs when resolving a list of parent objects triggers an additional data query for each parent. This can create many unnecessary database requests.

### Q11. How can DataLoader help?

DataLoader can batch multiple data requests into fewer operations and cache repeated lookups within its execution scope.

### Q12. How is GraphQL different from REST?

REST commonly exposes resource-based endpoints with server-defined response structures. GraphQL exposes a schema that lets clients select the fields they need, often through one main endpoint.

### Q13. Does GraphQL always perform better than REST?

No. GraphQL can reduce over-fetching and combine related data requests, but complex queries, inefficient resolvers, and N+1 problems can make it slower.

### Q14. How does caching work with GraphQL?

GraphQL can use client-side caches, server-side caches, persisted queries, and suitable HTTP/CDN caching strategies. It may require more deliberate design than conventional REST GET caching.

### Q15. How can you protect a GraphQL API?

Use authentication, authorization, rate limiting, query depth limits, query complexity limits, input validation, and careful control of exposed fields.

### Q16. What are GraphQL subscriptions?

Subscriptions allow clients to receive updates when events occur, often using a persistent connection such as WebSockets.

### Q17. Can GraphQL and REST coexist?

Yes. A system can use both approaches where each is useful. GraphQL can also call REST services internally.

<br>

## 19. Practice exercises

Try to solve these before checking the suggested answers.

### Exercise 1: Write a product query

A GraphQL API has a `product(id: ID!)` field.

Write a query to retrieve product `42`, including:

- ID
- Name
- Price
- Stock status

### Exercise 2: Identify the operation

Choose query, mutation, or subscription:

1. Retrieve a list of products.
2. Create a new order.
3. Receive a live notification when an order is shipped.
4. Update a user's profile.
5. Retrieve a customer's name.

### Exercise 3: Understand nullability

Explain what each type means:

```graphql
name: String
email: String!
products: [Product!]!
description: String
```

### Exercise 4: Use variables

Rewrite this query to use a variable instead of hardcoding the ID:

```graphql
query {
  product(id: "42") {
    name
    price
  }
}
```

Also write the JSON variables object.

### Exercise 5: Design a mutation

Create a GraphQL input type and mutation for registering a user with:

- Name
- Email
- Password

Your mutation should return the user's ID and name. Do not return the password.

### Exercise 6: Find the performance problem

A query retrieves 50 users. The resolver runs one database query to retrieve users and then one separate query for each user's orders.

1. How many queries may be executed?
2. What is this problem called?
3. Name one technique that can reduce it.

### Exercise 7: REST or GraphQL?

Choose a likely fit and explain your reasoning:

1. A simple service that exposes create, read, update, and delete operations for products.
2. A mobile application where each screen needs a different combination of user, order, and product fields.
3. A public image service that serves cacheable image files.
4. A dashboard that needs related information from several backend services.

There may be more than one reasonable answer. Explain the trade-offs.

### Exercise 8: Design a store query

Using the schema from Section 17, write a query that retrieves:

- A user's name.
- Their order IDs and statuses.
- Each order item's quantity.
- Each item's product name.

<br>

## 20. Suggested answers

### Exercise 1

```graphql
query {
  product(id: "42") {
    id
    name
    price
    inStock
  }
}
```

### Exercise 2

1. Query.
2. Mutation.
3. Subscription.
4. Mutation.
5. Query.

### Exercise 3

- `name: String` -- the value may be a String or null.
- `email: String!` -- the value must be a String and cannot be null.
- `products: [Product!]!` -- the list cannot be null, and its items cannot be null.
- `description: String` -- the value may be a String or null.

### Exercise 4

Query:

```graphql
query GetProduct($productId: ID!) {
  product(id: $productId) {
    name
    price
  }
}
```

Variables:

```json
{
  "productId": "42"
}
```

### Exercise 5

One possible schema:

```graphql
input RegisterUserInput {
  name: String!
  email: String!
  password: String!
}

type User {
  id: ID!
  name: String!
}

type Mutation {
  registerUser(input: RegisterUserInput!): User!
}
```

Mutation:

```graphql
mutation RegisterUser($input: RegisterUserInput!) {
  registerUser(input: $input) {
    id
    name
  }
}
```

The password is an input only. It should never be returned in the response. The server must validate the input and securely hash the password before storing it.

### Exercise 6

1. `1 + 50 = 51` database queries may be executed.
2. This is the N+1 query problem.
3. DataLoader-style batching, or another batched database query strategy, can reduce repeated lookups.

### Exercise 7

1. REST is likely simpler for straightforward product CRUD operations.
2. GraphQL may fit well because screens need different combinations of related fields.
3. A conventional HTTP resource/CDN approach is likely simpler and benefits from standard caching.
4. GraphQL may help combine data from multiple services, but REST aggregation or a backend-for-frontend could also work. Consider complexity and performance.

### Exercise 8

One possible query:

```graphql
query GetUserOrders($userId: ID!) {
  user(id: $userId) {
    name
    orders {
      id
      status
      items {
        quantity
        product {
          name
        }
      }
    }
  }
}
```

<br>

## 21. Lesson summary

You should now understand:

- GraphQL lets clients specify the fields they need.
- A GraphQL schema defines the API's types and operations.
- Queries read data, mutations change data, and subscriptions deliver updates.
- Variables make queries reusable.
- Input types organize mutation data.
- Resolvers retrieve values for fields.
- Nested queries can retrieve related data in one operation.
- The N+1 problem can make resolvers inefficient.
- DataLoader-style batching can reduce repeated data lookups.
- GraphQL needs query limits, authentication, authorization, and careful performance design.
- REST and GraphQL can coexist in the same system.

<br>

## 22. What you should be able to do before moving on

- [ ] Explain GraphQL in your own words.
- [ ] Explain why GraphQL was introduced.
- [ ] Read and understand a basic GraphQL schema.
- [ ] Write a query to retrieve fields from a resource.
- [ ] Use variables in a query.
- [ ] Write a basic mutation.
- [ ] Explain input types and resolvers.
- [ ] Explain nested queries and the N+1 problem.
- [ ] Compare GraphQL and REST.
- [ ] Identify basic GraphQL security protections.
- [ ] Explain when GraphQL is useful and when REST may be simpler.

**Next lesson:** Lesson 5 --- gRPC and Protocol Buffers.
