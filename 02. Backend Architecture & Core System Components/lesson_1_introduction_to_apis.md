# Lesson 1 --- Introduction to APIs

**Phase 2: Core System Design Components**\
**Module 1: API and Application Architecture**\
**Estimated study time:** 2--3 hours\
**Level:** Beginner

------------------------------------------------------------------------

## 1. What you should learn

By the end of this lesson, you should be able to:

-   Explain what an API is and why applications use APIs.
-   Describe the client--server model.
-   Walk through the life of a request from a client to a server and
    back.
-   Understand endpoints, resources, HTTP methods, status codes,
    headers, parameters, and request bodies.
-   Read a simple JSON request and response.
-   Test a basic API using Postman or `curl`.

The goal is not to memorize terminology. The goal is to understand what
happens when one application asks another application to do something.

------------------------------------------------------------------------

## 2. What is an API?

API stands for **Application Programming Interface**.

An API is a defined way for one piece of software to communicate with
another piece of software. It describes what requests can be made, what
information must be sent, and what response can be expected.

Think about ordering food at a restaurant:

1.  You (the customer) look at the menu.
2.  You tell the waiter what you want.
3.  The waiter takes your order to the kitchen.
4.  The kitchen prepares the food.
5.  The waiter brings the food back to you.

You do not walk into the kitchen and control how the chefs cook. You use
the restaurant's agreed process to make a request.

An API works in a similar way:

-   **Client:** the software making the request.
-   **API:** the agreed interface for making the request.
-   **Server:** the software that receives the request, performs work,
    and returns a response.

For example, when a mobile shopping app displays your orders, it may ask
the store's backend API for your order history. The API is the agreed
communication interface between the app and the backend.

### Important clarification

An API is not necessarily a database, a user interface, or a whole
server. It is the interface through which software components
communicate. The server-side code behind the API may read a database,
call another service, or perform calculations.

------------------------------------------------------------------------

## 3. The client--server model

Many web applications use a client--server architecture.

-   The **client** starts a request. Examples: a web browser, mobile
    app, or another backend service.
-   The **server** receives the request and sends back a response.

Example: opening a product page in an online store.

``` text
You open the shopping app
          |
          v
Mobile app (client)
          |
          | Request: "Give me product 42"
          v
Store API / backend (server)
          |
          | Reads product information
          v
Database
          |
          | Product data
          v
Store API / backend
          |
          | Response: product details
          v
Mobile app displays the product
```

The database is usually not the API. The API is the interface the client
calls; the backend may use the database to answer the request.

### Is the client always a browser?

No. A client can be:

-   A browser-based frontend.
-   An iOS or Android app.
-   A backend service calling another backend service.
-   A command-line tool such as `curl`.
-   A script or automated integration.

A server can also act as a client when it calls another service's API.

------------------------------------------------------------------------

## 4. What happens during an API request?

Let's follow a realistic example. A user opens their shopping cart.

1.  **An action happens on the client.** The user opens the cart screen.
2.  **The client builds a request.** It chooses the API address, HTTP
    method, headers, and any required parameters or body.
3.  **The request travels over the network.** For a typical web API,
    this is commonly done using HTTP or HTTPS.
4.  **The server receives the request.** The request may pass through
    infrastructure such as a load balancer, reverse proxy, or API
    gateway. We will study those components in later lessons.
5.  **The application processes it.** It checks the request, verifies
    the user's identity and permissions when needed, and runs the
    relevant business logic.
6.  **The application may access data.** It might read or update a
    database, cache, or another service.
7.  **The server creates a response.** The response includes a status
    code, headers, and often a body containing data.
8.  **The client handles the response.** It displays the cart, shows an
    error, or takes another action.

``` text
Client
  |
  | 1. HTTP request
  v
Network / API entry point
  |
  v
Backend application
  |
  | 2. Validate and run business logic
  v
Database or another service
  |
  | 3. Return data/result
  v
Backend application
  |
  | 4. HTTP response
  v
Client
```

This is a simplified flow. Real systems may include authentication
services, caches, queues, and multiple backend services.

### A key idea: request and response

An API interaction often follows this pattern:

**Request:** "Here is what I want, and here is the information you
need."

**Response:** "Here is the result," or "Here is why I could not complete
it."

The client and server do not need to be written in the same programming
language. They only need to follow the same API contract.

------------------------------------------------------------------------

## 5. What is an endpoint?

An **endpoint** is a specific address and operation through which an API
makes a capability available.

Imagine an online store API:

  Purpose                     Example endpoint
  --------------------------- -----------------------
  Get all products            `GET /products`
  Get one product             `GET /products/42`
  Create an order             `POST /orders`
  Get one customer's orders   `GET /users/7/orders`

The path identifies the resource or collection involved. The HTTP method
indicates what action is being requested.

An endpoint is often described as the combination of an HTTP method and
a path. For example, `GET /products` and `POST /products` use the same
path but represent different operations.

### What is a resource?

A **resource** is the thing an API exposes or lets clients work with.
Examples include:

-   Users
-   Products
-   Orders
-   Payments
-   Shopping carts

In a REST-style API, resources are commonly represented by nouns in the
URL, such as `/products` or `/orders/42`.

------------------------------------------------------------------------

## 6. HTTP methods: what action are you asking for?

HTTP is a communication protocol commonly used by web APIs. An HTTP
method tells the server the kind of operation the client wants to
perform.

  -----------------------------------------------------------------------
  Method                  Common meaning          Example
  ----------------------- ----------------------- -----------------------
  `GET`                   Read or retrieve data   Get product 42

  `POST`                  Submit data or          Create an order
                          create/process          
                          something               

  `PUT`                   Replace a resource,     Replace a user's
                          often as a whole        profile

  `PATCH`                 Partially update a      Change a user's display
                          resource                name

  `DELETE`                Delete a resource       Delete a saved address
  -----------------------------------------------------------------------

For now, remember the common intent of each method. We will study HTTP
behavior and API design more carefully in Lesson 2.

### Example

``` http
GET /products/42
```

This asks the server to retrieve product 42.

``` http
POST /orders
Content-Type: application/json

{
  "productId": 42,
  "quantity": 2
}
```

This submits information to create an order.

### Two useful terms: safe and idempotent

These concepts are important in API design:

-   **Safe method:** intended to retrieve information without changing
    server state. `GET` is the standard example.
-   **Idempotent operation:** repeating the same request has the same
    intended effect as doing it once. For example, setting an address to
    a particular value with a properly designed `PUT` request can be
    idempotent.

Do not assume that every `POST` is idempotent. Repeating a create-order
request might create two orders unless the API has a mechanism such as
an idempotency key.

------------------------------------------------------------------------

## 7. HTTP status codes: what happened?

The server uses a status code to communicate the broad result of the
request.

  -----------------------------------------------------------------------------
  Code                          Meaning                 Typical example
  ----------------------------- ----------------------- -----------------------
  `200 OK`                      Request succeeded       Product details
                                                        returned

  `201 Created`                 A resource was created  New order created

  `204 No Content`              Request succeeded; no   Resource deleted
                                response body is needed 

  `400 Bad Request`             Request is invalid or   Quantity is missing or
                                malformed               invalid

  `401 Unauthorized`            Authentication is       User has not logged in
                                missing or invalid      

  `403 Forbidden`               User is authenticated   User tries to access
                                but not allowed to do   another user's private
                                this                    order

  `404 Not Found`               Requested resource was  Product ID does not
                                not found               exist

  `409 Conflict`                Request conflicts with  Trying to reserve
                                current state           unavailable stock

  `429 Too Many Requests`       Client has sent         Rate limit reached
                                requests too quickly    

  `500 Internal Server Error`   Unexpected server-side  Unhandled application
                                problem                 error

  `503 Service Unavailable`     Service is temporarily  Service is overloaded
                                unable to handle the    or under maintenance
                                request                 
  -----------------------------------------------------------------------------

A useful way to remember the groups:

-   **2xx:** success.
-   **3xx:** redirection.
-   **4xx:** a problem with the request or the client's access.
-   **5xx:** a server-side failure.

A status code does not usually explain everything. The response body may
contain a useful error message or machine-readable error code.

------------------------------------------------------------------------

## 8. Headers, parameters, and request bodies

An HTTP request has several parts. You do not need to memorize the full
protocol format today, but you should understand these building blocks.

### 8.1 Headers

Headers provide additional information about the request or response.

Examples:

``` http
Content-Type: application/json
Authorization: Bearer <access-token>
Accept: application/json
```

-   `Content-Type` says what format the request body uses.
-   `Authorization` carries authentication credentials or a token.
-   `Accept` tells the server what response format the client can
    accept.

Headers are metadata; they are not usually the main business data being
submitted.

### 8.2 Path parameters

A path parameter identifies a particular resource in the URL.

``` http
GET /products/42
```

Here, `42` is the product identifier in the path.

### 8.3 Query parameters

Query parameters are commonly used to filter, sort, or paginate a
collection.

``` http
GET /products?category=books&page=2&limit=10
```

In this example:

-   `category=books` filters the products.
-   `page=2` asks for the second page.
-   `limit=10` asks for up to ten products.

Query parameters appear after `?` and are separated by `&`.

### 8.4 Request body

The body carries data submitted to the server, commonly with methods
such as `POST`, `PUT`, or `PATCH`.

Example:

``` http
POST /users
Content-Type: application/json

{
  "name": "Amina",
  "email": "amina@example.com"
}
```

The JSON object is the request body.

### Quick comparison

  -----------------------------------------------------------------------------
  Part                    Main purpose            Example
  ----------------------- ----------------------- -----------------------------
  Path                    Identifies the resource `/products/42`

  Query                   Filters or modifies the `?page=2`
                          result selection        

  Headers                 Supplies metadata or    `Authorization: Bearer ...`
                          credentials             

  Body                    Sends the main          `{"quantity": 2}`
                          submitted data          
  -----------------------------------------------------------------------------

Never put passwords or secret tokens in a URL query string. URLs can be
recorded in browser history, server logs, analytics, and other places.
Use appropriate secure headers and HTTPS for sensitive credentials.

------------------------------------------------------------------------

## 9. JSON: a common API data format

JSON stands for **JavaScript Object Notation**. It is a lightweight text
format used to represent structured data. It is popular because it is
readable and supported by many programming languages.

Example response:

``` json
{
  "id": 42,
  "name": "Mechanical Keyboard",
  "price": 79.99,
  "inStock": true,
  "tags": ["electronics", "accessories"]
}
```

Common JSON value types:

-   **String:** `"Mechanical Keyboard"`
-   **Number:** `79.99`
-   **Boolean:** `true` or `false`
-   **Null:** `null`
-   **Object:** a collection of key-value pairs inside `{ }`
-   **Array:** an ordered list inside `[ ]`

JSON keys and string values use double quotes.

### Example API response with nested data

``` json
{
  "orderId": 501,
  "status": "confirmed",
  "customer": {
    "id": 7,
    "name": "Amina"
  },
  "items": [
    {
      "productId": 42,
      "quantity": 2
    }
  ]
}
```

The `customer` value is an object. The `items` value is an array of
objects.

### Serialization and deserialization

-   **Serialization:** converting in-memory application data into a
    format that can be sent, such as JSON text.
-   **Deserialization:** reading received JSON and converting it into
    data the application can use.

For example, a backend may serialize an order object into JSON before
returning it to a mobile app.

------------------------------------------------------------------------

## 10. A complete example: creating an order

Suppose a customer wants to order two units of product 42.

### Request

``` http
POST /orders
Content-Type: application/json
Authorization: Bearer <access-token>

{
  "productId": 42,
  "quantity": 2
}
```

What each part means:

-   `POST`: submit a request that creates/processes something.
-   `/orders`: the orders collection endpoint.
-   `Content-Type`: the body is JSON.
-   `Authorization`: the client includes a token used to authenticate
    the request.
-   `productId`: identifies the product.
-   `quantity`: tells the server how many units were requested.

### Possible successful response

``` http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "orderId": 9001,
  "status": "pending",
  "total": 159.98
}
```

The server has accepted the request and created an order. The order is
`pending` because payment or another step may still need to happen.

### Possible error response

``` http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": {
    "code": "INVALID_QUANTITY",
    "message": "Quantity must be greater than zero."
  }
}
```

The client can use the status code and error code to decide what to show
the user.

------------------------------------------------------------------------

## 11. Try an API yourself

You can test APIs without writing a full application.

### Option A: Postman

Postman is a graphical tool for sending HTTP requests.

1.  Open Postman.
2.  Create a new HTTP request.
3.  Set the method to `GET`.
4.  Enter this URL: `https://jsonplaceholder.typicode.com/posts/1`
5.  Click **Send**.
6.  Inspect the status code, response headers, and JSON response body.

This public demo API returns sample data. Do not send private
credentials or personal information to a demo service.

### Option B: curl

`curl` is a command-line tool for making HTTP requests.

Retrieve a sample post:

``` bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

The `-i` option includes response headers in the output.

Send a sample POST request:

``` bash
curl -i -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Learning APIs","body":"My first API request","userId":1}'
```

The demo service may simulate creation rather than permanently saving
the data.

### What to inspect

For each request, identify:

1.  The HTTP method.
2.  The endpoint URL.
3.  The status code.
4.  The response headers.
5.  The response body.
6.  Whether the request sent path parameters, query parameters, headers,
    or a body.

------------------------------------------------------------------------

## 12. Common beginner misunderstandings

1.  **"An API is the database."**\
    No. An API is an interface. The backend behind it may use a
    database.

2.  **"The client must be a browser."**\
    No. Mobile apps, scripts, and backend services can all be clients.

3.  **"Every successful request returns 200."**\
    No. A successful creation commonly returns `201`, and a successful
    operation with no response body may return `204`.

4.  **"The URL contains all request information."**\
    No. Requests can also contain headers and a body.

5.  **"JSON is an API."**\
    No. JSON is a data format. An API may use JSON to exchange data.

6.  **"The API does the database work by itself."**\
    More accurately, the application logic behind the API may read from
    or write to a database.

7.  **"If the server returns an error, the API is useless."**\
    No. Clear error responses are an important part of a well-designed
    API.

------------------------------------------------------------------------

## 13. Interview questions

Try answering these aloud before reading the suggested answer.
Interviewers often care more about clear reasoning and examples than
memorized definitions.

### Q1. What is an API?

**Suggested answer:** An API is a defined interface that allows software
components to communicate. It specifies how a client can make requests
and what responses it can expect. For example, a mobile shopping app can
use a store's API to retrieve products.

### Q2. What is the difference between a client and a server?

**Suggested answer:** The client initiates a request, while the server
receives and processes it and returns a response. A browser can be a
client, and a backend application can be a server. A backend service can
also act as a client when it calls another service.

### Q3. What happens when a client calls an API?

**Suggested answer:** The client constructs an HTTP request and sends it
over the network. The server receives it, validates it, performs the
required application logic, may access a database or another service,
and returns an HTTP response. The client then handles the result.

### Q4. What is an API endpoint?

**Suggested answer:** An endpoint is an address and operation exposed by
an API. For example, `GET /products/42` retrieves a particular product.

### Q5. What is the difference between a path parameter and a query parameter?

**Suggested answer:** A path parameter identifies a resource, such as
`/products/42`. A query parameter usually filters, sorts, or paginates
results, such as `/products?category=books`.

### Q6. What is the difference between headers and a request body?

**Suggested answer:** Headers carry metadata such as content type and
authentication information. The body carries the main data being
submitted, such as the product and quantity in an order request.

### Q7. What is the difference between `GET` and `POST`?

**Suggested answer:** `GET` is normally used to retrieve data. `POST` is
commonly used to submit data or create/process a resource. A properly
designed `GET` should not change server state.

### Q8. What is the difference between `401` and `403`?

**Suggested answer:** `401` means valid authentication is missing or has
not been provided. `403` means the server understands who the caller is
but the caller is not allowed to perform the requested action.

### Q9. What is JSON, and why is it commonly used?

**Suggested answer:** JSON is a text-based format for representing
structured data using objects, arrays, strings, numbers, booleans, and
null. It is widely supported and relatively easy for people and programs
to read.

### Q10. Is an API the same thing as a backend?

**Suggested answer:** No. The API is the interface exposed to callers.
The backend is the implementation that handles requests and may contain
business logic, database access, and integrations.

### Q11. Can one backend service call another backend service's API?

**Suggested answer:** Yes. A service can act as a client when it calls
another service. For example, an order service may call a payment
service's API.

### Q12. Why should an API return meaningful status codes and error messages?

**Suggested answer:** They help clients understand whether a request
succeeded and what went wrong when it failed. This lets clients respond
appropriately and makes APIs easier to debug and integrate.

------------------------------------------------------------------------

## 14. Practice questions

These are useful because they test whether you can apply the concepts
rather than simply define them.

### Practice 1 --- Identify the request parts

Consider this request:

``` http
GET /products/25?currency=USD
Accept: application/json
Authorization: Bearer abc123
```

Answer:

1.  What is the HTTP method?
2.  What is the endpoint path?
3.  What is the path parameter?
4.  What is the query parameter?
5.  Name the two headers.
6.  Does this request include a body?

### Practice 2 --- Choose the HTTP method

Choose a suitable method for each action:

1.  Retrieve all products.
2.  Retrieve order 500.
3.  Create a new user.
4.  Change only a user's phone number.
5.  Delete a saved address.

### Practice 3 --- Choose a status code

Choose a suitable status code for each situation:

1.  A product was retrieved successfully.
2.  A new order was created successfully.
3.  The requested product ID does not exist.
4.  The user is not logged in and must authenticate.
5.  The user is logged in but is not allowed to view another user's
    order.
6.  The server encountered an unexpected error.

### Practice 4 --- Design a small API

Imagine you are designing the API for an online bookstore. Write
endpoint examples for:

1.  Getting all books.
2.  Getting book 15.
3.  Creating a new book.
4.  Updating the price of book 15.
5.  Deleting book 15.

For each endpoint, choose an HTTP method. You do not need to write code.

### Practice 5 --- Read a JSON response

Study this response:

``` json
{
  "orderId": 700,
  "status": "shipped",
  "total": 45.50,
  "paid": true,
  "items": [
    {
      "productId": 10,
      "quantity": 1
    },
    {
      "productId": 11,
      "quantity": 2
    }
  ]
}
```

Answer:

1.  What is the order ID?
2.  What is the type of `paid`?
3.  How many items are in the `items` array?
4.  What is the quantity of product 11?
5.  Is `items` an object or an array?

### Practice 6 --- Explain the request lifecycle

A customer taps **Place Order** in a mobile app.

Explain, in your own words, what happens from the moment they tap the
button until the app displays the result. Include the client,
API/server, business logic, possible database interaction, and response.

### Practice 7 --- Practical Postman/curl exercise

Call:

`https://jsonplaceholder.typicode.com/posts/1`

Record:

-   Method
-   Status code
-   Response content type
-   At least three fields in the JSON body

Then send the sample POST request from Section 11 and inspect its
response.

------------------------------------------------------------------------

## 15. Answer key for practice questions

Try the questions first. Use this section to check your work.

### Practice 1

1.  `GET`
2.  `/products/25`
3.  `25`
4.  `currency=USD`
5.  `Accept` and `Authorization`
6.  No body is shown.

### Practice 2

1.  `GET`
2.  `GET`
3.  `POST`
4.  `PATCH`
5.  `DELETE`

### Practice 3

1.  `200 OK`
2.  `201 Created`
3.  `404 Not Found`
4.  `401 Unauthorized`
5.  `403 Forbidden`
6.  `500 Internal Server Error`

### Practice 4

Possible design:

``` text
GET    /books
GET    /books/15
POST   /books
PATCH  /books/15
DELETE /books/15
```

Other designs can be valid if the resource and operation are clear.

### Practice 5

1.  `700`
2.  Boolean
3.  Two objects
4.  `2`
5.  An array

### Practice 6

A good answer should explain that the mobile app sends a request to the
backend API. The backend validates the request and the user's access,
runs order logic, may read or write database records, and returns a
status code and response body. The app then displays confirmation or an
error.

### Practice 7

The exact response details can vary over time, but the request should
retrieve a sample post. Inspect the actual status, headers, and JSON
returned by the service rather than guessing them.

------------------------------------------------------------------------

## 16. Lesson summary

You should now understand these core ideas:

-   An API is an interface that lets software communicate.
-   A client sends a request; a server processes it and returns a
    response.
-   An endpoint combines an address/path with an operation.
-   HTTP methods communicate the intended action.
-   Status codes communicate the broad outcome.
-   Headers carry metadata; path and query parameters help identify or
    select resources; the body carries submitted data.
-   JSON is a common format for exchanging structured data.
-   The backend implementation behind an API may use databases and other
    services.

### Before moving to Lesson 2

Make sure you can do these without looking at the lesson:

-   Explain an API using your own example.
-   Draw the client-to-server request/response flow.
-   Identify method, path, query parameters, headers, and body in a
    request.
-   Choose a reasonable method and status code for a simple scenario.
-   Read a small JSON response.
-   Make one GET request using Postman or `curl`.

**Next lesson:** HTTP Fundamentals for API Design --- we will go deeper
into HTTP request/response structure, safe and idempotent methods, `PUT`
vs `PATCH`, error design, timeouts, retries, and idempotency keys.
