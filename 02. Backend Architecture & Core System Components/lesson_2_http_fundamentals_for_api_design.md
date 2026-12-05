# Lesson 2 --- HTTP Fundamentals for API Design

**Phase 2: Backend Architecture & Core System Components**\
**Module 1: API and Application Architecture**\
**Estimated study time:** 2--3 hours\
**Level:** Beginner

`<br>`{=html}

## 1. What you should learn

By the end of this lesson, you should be able to:

-   Explain how HTTP requests and responses are structured.
-   Understand the difference between HTTP and HTTPS.
-   Explain safe and idempotent HTTP methods.
-   Choose between `POST`, `PUT`, and `PATCH` for common situations.
-   Understand important request and response headers.
-   Design basic validation and error responses.
-   Explain why APIs need timeouts, retries, and idempotency keys.
-   Recognize when retrying a request is safe and when it can cause
    problems.

The main goal is to understand how to make API communication predictable
and reliable.

`<br>`{=html}

## 2. What is HTTP?

**HTTP** stands for **Hypertext Transfer Protocol**. It is a set of
rules that allows clients and servers to communicate.

When your browser loads a website or a mobile app requests product
information, the client and server commonly communicate using HTTP.

Think of HTTP as an agreed language:

-   The client sends a request in a format the server understands.
-   The server processes the request.
-   The server sends a response in a format the client understands.

HTTP is an application-layer protocol. It defines the structure and
meaning of requests and responses. It does not define the business logic
of your application.

For example, HTTP knows that `GET /products/42` is a request to retrieve
something. Your application decides how to find product 42 and what
information to return.

### HTTP vs HTTPS

**HTTPS** is HTTP protected by TLS (Transport Layer Security).

TLS helps provide:

-   **Encryption:** other parties on the network should not be able to
    read the protected traffic.
-   **Integrity:** data should not be silently modified in transit.
-   **Authentication of the server:** the client can verify the server's
    identity using its certificate.

Use HTTPS for APIs, especially when sending login credentials, tokens,
personal information, or payment-related data. HTTPS protects data while
it travels between endpoints; it does not automatically make the
application secure or protect data after it reaches the server.

`<br>`{=html}

## 3. Anatomy of an HTTP request

An HTTP request contains a method, a target (such as a path), headers,
and sometimes a body.

Example:

``` http
POST /orders HTTP/1.1
Host: api.shop.example
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access-token>

{
  "productId": 42,
  "quantity": 2
}
```

Let's understand each part.

  -----------------------------------------------------------------------
  Part                                Meaning
  ----------------------------------- -----------------------------------
  `POST`                              The HTTP method; it describes the
                                      intended operation

  `/orders`                           The request target/path

  `HTTP/1.1`                          The HTTP version in this example

  `Host`                              The host the request is intended
                                      for

  `Content-Type`                      The format of the request body

  `Accept`                            The response format the client can
                                      accept

  `Authorization`                     Credentials or a token used to
                                      authenticate the request

  JSON body                           The data being submitted
  -----------------------------------------------------------------------

The blank line separates the headers from the body.

### Does every request have a body?

No.

A `GET` request commonly has no body:

``` http
GET /products/42 HTTP/1.1
Host: api.shop.example
Accept: application/json
```

A `POST`, `PUT`, or `PATCH` request often includes a body when the
client needs to submit data.

`<br>`{=html}

## 4. Anatomy of an HTTP response

After processing a request, the server sends a response.

Example:

``` http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/9001

{
  "orderId": 9001,
  "status": "pending"
}
```

  Part             Meaning
  ---------------- ---------------------------------------
  `HTTP/1.1`       HTTP version
  `201 Created`    Status code and reason phrase
  `Content-Type`   Format of the response body
  `Location`       Identifies the newly created resource
  JSON body        The result returned to the client

A response can have a body, but it does not always need one. For
example, `204 No Content` means the request succeeded and the response
has no body.

`<br>`{=html}

## 5. HTTP methods: safe and idempotent behavior

In Lesson 1, you learned the common purpose of HTTP methods. Now we will
look at two important properties: **safe** and **idempotent**.

### 5.1 What does safe mean?

A method is called **safe** when it is intended to retrieve information
without asking the server to change application state.

The most important example is `GET`.

For example:

``` http
GET /products/42
```

This should retrieve product 42. It should not place an order, charge a
card, or change the product's price.

A safe request may still create ordinary technical side effects, such as
access logs or metrics. "Safe" means the requested application operation
is read-only; it does not mean absolutely nothing changes anywhere.

### 5.2 What does idempotent mean?

An operation is **idempotent** if repeating the same request has the
same intended effect on the server as making it once.

Imagine setting a user's display name to `"Sam"`:

``` http
PUT /users/7
Content-Type: application/json

{
  "name": "Sam"
}
```

Sending this request once sets the name to Sam. Sending the same request
five times should still leave the name as Sam. The intended final state
is the same.

Now imagine creating an order:

``` http
POST /orders
Content-Type: application/json

{
  "productId": 42,
  "quantity": 2
}
```

If the client sends this request five times, the server might create
five orders. That is usually not what the customer intended. A typical
`POST` operation is not automatically idempotent.

### 5.3 Safe vs idempotent

  Method      Safe?   Idempotent?                Typical use
  ----------- ------- -------------------------- --------------------------------------------
  `GET`       Yes     Yes                        Retrieve a product
  `HEAD`      Yes     Yes                        Retrieve headers without the response body
  `OPTIONS`   Yes     Yes                        Ask about communication options
  `PUT`       No      Yes                        Replace or set a resource representation
  `DELETE`    No      Yes                        Delete a resource
  `POST`      No      Not guaranteed             Create an order
  `PATCH`     No      Depends on the operation   Partially update a profile

Important points:

-   A method can be idempotent without being safe. `DELETE` is an
    example.
-   Idempotent does not mean the server returns the exact same response
    every time. A repeated `DELETE` might return `204` first and `404`
    later, while the intended final state remains "the resource is
    absent."
-   `PATCH` is not automatically idempotent or non-idempotent. It
    depends on the patch operation. Setting a field to a fixed value can
    be idempotent; incrementing a value is not.

`<br>`{=html}

## 6. PUT vs PATCH: what is the difference?

This is a very common API design and interview question.

Both methods update a resource, but they express different intentions.

### PUT --- replace or set the resource

`PUT` is commonly used when the client sends the desired full
representation of a resource, or otherwise asks the server to set the
resource at that URL to a known state.

Example current profile:

``` json
{
  "name": "Sam",
  "email": "sam@example.com",
  "city": "Dhaka"
}
```

Request:

``` http
PUT /users/7
Content-Type: application/json

{
  "name": "Sam",
  "email": "sam@example.com",
  "city": "Chattogram"
}
```

The client sends the complete representation expected by this API. The
city is now Chattogram.

If a field is omitted from a full-replacement `PUT`, the API may treat
it as absent or reset it according to its documented rules. Clients
should not assume omitted fields will be preserved.

### PATCH --- update part of the resource

`PATCH` is used when the client wants to change only part of a resource.

Example:

``` http
PATCH /users/7
Content-Type: application/json

{
  "city": "Chattogram"
}
```

Only the city is being changed. The name and email remain as they were.

### Comparison

  -----------------------------------------------------------------------
  Question                PUT                     PATCH
  ----------------------- ----------------------- -----------------------
  Main intention          Replace or set the      Apply a partial
                          resource representation modification

  Does the client usually Usually, for            No, only the changes
  send all fields?        full-replacement        
                          designs                 

  Is it idempotent?       Intended to be          Depends on the patch
                                                  operation

  Example                 Replace a user's        Change only the user's
                          profile                 city
  -----------------------------------------------------------------------

**Design rule:** document what omitted fields mean. The exact behavior
of `PUT` and the patch format should be clear to API consumers.

`<br>`{=html}

## 7. Important HTTP headers

Headers carry metadata about a request or response.

### Request headers

  -----------------------------------------------------------------------
  Header                  Purpose                 Example
  ----------------------- ----------------------- -----------------------
  `Host`                  Identifies the host for `api.shop.example`
                          the request             

  `Content-Type`          Describes the request   `application/json`
                          body's format           

  `Accept`                Lists response media    `application/json`
                          types the client can    
                          accept                  

  `Authorization`         Carries authentication  `Bearer <token>`
                          credentials             

  `User-Agent`            Identifies the client   Browser or app
                          software                identifier

  `If-Match`              Makes a request         Used to help prevent
                          conditional on a        overwriting a newer
                          matching entity tag     version
  -----------------------------------------------------------------------

### Response headers

  -----------------------------------------------------------------------
  Header                  Purpose                 Example
  ----------------------- ----------------------- -----------------------
  `Content-Type`          Describes the response  `application/json`
                          body's format           

  `Cache-Control`         Gives caching           `max-age=60`
                          instructions            

  `Location`              Identifies a resource,  `/orders/9001`
                          often after creation or 
                          redirection             

  `ETag`                  Provides a version      `"v12"`
                          identifier for a        
                          representation          

  `Retry-After`           Indicates how long to   `30`
                          wait before retrying in 
                          supported situations    
  -----------------------------------------------------------------------

### Content-Type vs Accept

These two are easy to mix up:

-   `Content-Type`: "This is the format I am sending."
-   `Accept`: "This is the format I would like to receive."

Example:

``` http
POST /orders
Content-Type: application/json
Accept: application/json

{
  "productId": 42,
  "quantity": 2
}
```

The request body is JSON, and the client is asking for a JSON response.

`<br>`{=html}

## 8. API validation: check requests before processing

Clients can send incorrect, incomplete, or unexpected data. The server
must validate incoming requests instead of blindly trusting them.

Suppose an API receives:

``` json
{
  "productId": 42,
  "quantity": -5
}
```

A quantity of negative five does not make sense for an order. The server
should reject it.

Common validation checks include:

1.  **Required fields:** Is `productId` present?
2.  **Data types:** Is `quantity` a number?
3.  **Allowed values:** Is quantity greater than zero?
4.  **Length limits:** Is a name within the allowed length?
5.  **Format:** Is the email address in an acceptable format?
6.  **Business rules:** Is the product available for sale?
7.  **Authorization:** Is this user allowed to order or access this
    resource?

### Validation vs business rules

These ideas are related but not identical.

-   **Input validation** checks whether the submitted data has an
    acceptable shape and value. For example, quantity must be a positive
    integer.
-   **Business-rule validation** checks whether the requested action is
    allowed in the current business situation. For example, there must
    be enough stock to fulfill the order.

The server must perform important checks even if the frontend already
checks them. A user can bypass the frontend and call the API directly.

`<br>`{=html}

## 9. Designing useful error responses

An API should return errors that are consistent and useful to both
people and software.

A poor error response:

``` json
{
  "message": "Something went wrong"
}
```

This does not tell the client what happened or how to respond.

A more useful response:

``` http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": {
    "code": "INVALID_QUANTITY",
    "message": "Quantity must be greater than zero.",
    "field": "quantity"
  }
}
```

This gives the client:

-   An HTTP status code.
-   A stable machine-readable error code.
-   A human-readable message.
-   The field associated with the problem.

### Example error response structure

A simple API might use this consistent shape:

``` json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "A clear explanation",
    "details": []
  }
}
```

Not every error needs a `details` array. The important thing is to
document a consistent format.

### Error design guidelines

-   Use suitable HTTP status codes.
-   Keep machine-readable error codes stable.
-   Write messages that explain the problem without exposing secrets.
-   Do not return stack traces, database credentials, internal file
    paths, or sensitive implementation details.
-   For validation errors, identify which field needs attention when
    appropriate.
-   Keep the format consistent across endpoints.

`<br>`{=html}

## 10. Timeouts: don't wait forever

Imagine your mobile app sends a request to retrieve a product, but the
server becomes unresponsive.

Should the app wait forever?

No. A **timeout** is a limit on how long a client or service is willing
to wait for an operation.

Common timeout categories include:

-   **Connection timeout:** how long to wait while establishing a
    connection.
-   **Request or response timeout:** how long to wait for the operation
    or response.
-   **Read timeout:** how long to wait for data to be read after a
    connection is established.

Exact names and behavior vary by HTTP client and infrastructure.

### Why timeouts matter

Without sensible timeouts:

-   Users may wait too long.
-   Requests can occupy server resources.
-   A slow dependency can cause other services to become overloaded.
-   A problem in one service can spread through a system.

A timeout does not necessarily mean the server did nothing. The server
may have completed the operation even though the client never received
the response.

That distinction becomes very important when creating orders or making
payments.

`<br>`{=html}

## 11. Retries: should the client try again?

A **retry** means sending a request again after a failure or timeout.

Example:

1.  The mobile app requests a product.
2.  The network temporarily fails.
3.  The app waits briefly.
4.  The app sends the request again.

Retries can help recover from temporary problems. But careless retries
can create duplicate operations or increase traffic during an outage.

### Which requests are safer to retry?

Generally:

-   A `GET` request is usually safe to retry because it is safe and
    idempotent.
-   A properly designed `PUT` request is usually safe to retry because
    it is idempotent.
-   A `DELETE` request is intended to be idempotent, although the
    response may differ on a later attempt.
-   A `POST` request should not be blindly retried if it might create
    duplicate records or trigger a payment.
-   A `PATCH` request should be evaluated based on the exact operation.

### Exponential backoff

Instead of retrying immediately over and over, a client can wait longer
between attempts. This is called **exponential backoff**.

For example:

  Attempt          Example wait
  -------------- --------------
  First retry          1 second
  Second retry        2 seconds
  Third retry         4 seconds
  Fourth retry        8 seconds

These are illustrative values, not universal settings.

### Add jitter

If thousands of clients retry at exactly the same times, they may
overload a recovering service. **Jitter** adds a random variation to
retry delays so clients do not all retry together.

A practical retry policy should:

-   Retry only errors that may be temporary.
-   Set a maximum number of attempts.
-   Use a delay such as exponential backoff with jitter.
-   Respect `Retry-After` when appropriate.
-   Avoid retrying non-idempotent operations unless they are protected
    against duplicates.

`<br>`{=html}

## 12. Idempotency keys: preventing duplicate actions

Consider this situation:

A customer taps **Pay**. The app sends a payment request. The payment
service processes the payment, but the network connection fails before
the response reaches the app.

The customer sees no confirmation and taps **Pay** again.

Without protection, the customer might be charged twice.

An **idempotency key** helps the server recognize that two requests
represent the same intended operation.

### Example

The client creates a unique key for one payment attempt and sends it
with the request:

``` http
POST /payments
Content-Type: application/json
Idempotency-Key: payment-attempt-8f31a

{
  "orderId": 9001,
  "amount": 159.98,
  "currency": "USD"
}
```

If the client does not receive a response and retries the same
operation, it sends the same idempotency key:

``` http
POST /payments
Content-Type: application/json
Idempotency-Key: payment-attempt-8f31a

{
  "orderId": 9001,
  "amount": 159.98,
  "currency": "USD"
}
```

The server can recognize the key and return the result associated with
the first request rather than processing a second payment.

### How does the server use the key?

A simplified design:

1.  The client sends a request with an idempotency key.
2.  The server checks whether it has already processed that key.
3.  If the key is new, the server records it and processes the
    operation.
4.  The server stores the result associated with the key.
5.  If the same key is received again, the server returns the stored
    result rather than repeating the operation.

In a real implementation, the key record and the business operation must
be coordinated safely. The server should also define how long keys are
retained and what happens if the same key is reused with a different
request body.

### Important rules

-   Generate a new key for a new intended operation.
-   Reuse the same key when retrying that same operation.
-   Do not use one key for unrelated payments or orders.
-   The server must implement the behavior; simply sending a header does
    not create idempotency automatically.
-   The server should detect or reject reuse of a key with a different
    payload.

`<br>`{=html}

## 13. Putting it together: a reliable payment request

Let's combine the ideas.

A customer wants to pay for order 9001.

``` http
POST /payments HTTP/1.1
Host: api.shop.example
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access-token>
Idempotency-Key: payment-attempt-8f31a

{
  "orderId": 9001,
  "amount": 159.98,
  "currency": "USD"
}
```

A reliable design should consider:

1.  **HTTPS:** protect the request while it travels over the network.
2.  **Authentication:** verify who is making the request.
3.  **Authorization:** verify that the user can pay for this order.
4.  **Validation:** check the order, amount, and currency.
5.  **Business rules:** ensure the order is eligible for payment.
6.  **Idempotency:** prevent the same intended payment from being
    processed twice.
7.  **Timeouts:** do not wait forever for a response.
8.  **Retries:** retry only under a controlled policy.
9.  **Error handling:** return a clear status and error response when
    something fails.

This is why HTTP fundamentals matter in system design. They are not just
syntax; they help make distributed applications safer and more reliable.

`<br>`{=html}

## 14. Hands-on practice with Postman or curl

You can use the public demo API at
`https://jsonplaceholder.typicode.com`. It is useful for practicing
requests, but it is not a real shopping or payment system.

### Exercise A --- GET a resource

``` bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

Inspect:

-   The status code.
-   The response headers.
-   The response body.
-   The `Content-Type` response header.

### Exercise B --- POST some data

``` bash
curl -i -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"title":"HTTP practice","body":"Learning request bodies","userId":1}'
```

Inspect the response. The demo service may simulate creation rather than
permanently saving the new post.

### Exercise C --- Send a query parameter

``` bash
curl -i "https://jsonplaceholder.typicode.com/posts?userId=1"
```

Compare the response with the request for `/posts/1`. What is different?

### Exercise D --- Experiment with headers

``` bash
curl -i https://jsonplaceholder.typicode.com/posts/1 \
  -H "Accept: application/json"
```

Observe the response. Then try changing the `Accept` header and inspect
what happens. The server's behavior depends on what formats it supports.

### Exercise E --- Design, don't just send

Write down how you would design a payment endpoint:

-   Method and path.
-   Required headers.
-   Request body.
-   Success status and response.
-   At least two possible error responses.
-   How the client should retry safely.

Do not send real payment information to a demo API.

`<br>`{=html}

## 15. Interview questions

Try answering these aloud before reading the suggested answers.

### Q1. What is HTTP?

**Suggested answer:** HTTP is an application-layer protocol that defines
how clients and servers exchange requests and responses. Web APIs
commonly use it to communicate.

### Q2. What is the difference between HTTP and HTTPS?

**Suggested answer:** HTTPS is HTTP protected by TLS. TLS helps encrypt
traffic, protect its integrity, and authenticate the server. HTTPS does
not automatically make the application itself secure.

### Q3. What is the difference between a safe method and an idempotent method?

**Suggested answer:** A safe method is intended to retrieve information
without changing application state. An idempotent method has the same
intended effect when the same request is repeated. `GET` is both safe
and idempotent; `DELETE` is idempotent but not safe.

### Q4. Is POST idempotent?

**Suggested answer:** Not by default. Repeating a `POST` request may
create multiple resources or repeat an operation. An API can implement
idempotency using a mechanism such as an idempotency key.

### Q5. What is the difference between PUT and PATCH?

**Suggested answer:** `PUT` is commonly used to replace or set a
resource representation. `PATCH` applies a partial modification. The API
should document how omitted fields and patch operations behave.

### Q6. Is PATCH idempotent?

**Suggested answer:** It depends on the operation. Setting a field to a
fixed value can be idempotent, while incrementing a value is not
necessarily idempotent.

### Q7. What is the difference between Content-Type and Accept?

**Suggested answer:** `Content-Type` describes the format of the data
being sent in the message body. `Accept` tells the server which response
formats the client can accept.

### Q8. Why should a server validate requests if the frontend already validates them?

**Suggested answer:** The frontend cannot be trusted as the only
protection. Clients can be modified or bypassed, and requests can be
sent directly to the API. The server must enforce validation and
business rules.

### Q9. What is a timeout?

**Suggested answer:** A timeout is a limit on how long a client or
service waits for an operation. It prevents requests from waiting
indefinitely and helps limit resource usage.

### Q10. Why can retries be dangerous?

**Suggested answer:** A request may have succeeded on the server even if
the client did not receive the response. Retrying a non-idempotent
operation could create duplicates, such as two orders or two payments.

### Q11. What is exponential backoff?

**Suggested answer:** It is a retry strategy where the delay between
attempts increases, often doubling each time. Jitter is commonly added
to spread retries out and reduce synchronized traffic spikes.

### Q12. What is an idempotency key?

**Suggested answer:** It is a unique identifier attached to an operation
so the server can recognize retries of the same intended action and
avoid processing it more than once.

### Q13. What should a good API error response contain?

**Suggested answer:** It should use an appropriate HTTP status code and
provide a consistent, machine-readable error code and a clear message.
It should not expose secrets or internal implementation details.

### Q14. What is the difference between input validation and business-rule validation?

**Suggested answer:** Input validation checks the shape and acceptable
values of the request, such as requiring a positive integer.
Business-rule validation checks whether the action is allowed in the
current situation, such as whether enough inventory exists.

### Q15. If a client times out while creating an order, can it safely send the same POST request again?

**Suggested answer:** Not necessarily. The server may already have
created the order. The client should use a documented idempotency
mechanism or otherwise check the operation's result before repeating it.

`<br>`{=html}

## 16. Practice questions

Try these without looking at the answer key.

### Practice 1 --- Safe or idempotent?

For each statement, identify whether the method is safe, idempotent,
both, or neither by default.

1.  `GET /products/42`
2.  `PUT /users/7` with the same complete profile each time
3.  `DELETE /addresses/8`
4.  `POST /orders` without an idempotency mechanism
5.  `PATCH /counters/1` with an operation that increments the counter by
    one

### Practice 2 --- PUT or PATCH?

Choose the more suitable method for each situation:

1.  Replace all editable details of a user's profile.
2.  Change only the user's phone number.
3.  Set a product's description to a new fixed description.
4.  Update only the delivery instructions on an order.

Explain your choices. Remember that exact API semantics should be
documented.

### Practice 3 --- Understand the headers

Consider:

``` http
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer xyz

{
  "name": "Sam",
  "email": "sam@example.com"
}
```

Answer:

1.  What is the method?
2.  What is the path?
3.  Which header describes the request body format?
4.  Which header describes the response format the client accepts?
5.  Which header carries authentication information?
6.  What is the body?

### Practice 4 --- Design an error response

A user tries to create an account but submits an invalid email address.

Write a response that includes:

-   A suitable HTTP status code.
-   A JSON error code.
-   A readable message.
-   The field that caused the problem.

### Practice 5 --- Diagnose a retry problem

A payment request reaches the server. The server successfully charges
the customer, but the response is lost because the network connection
drops. The client times out and sends the same `POST /payments` request
again.

Answer:

1.  Why might the customer be charged twice?
2.  Why does the timeout not prove that the first request failed?
3.  How could an idempotency key help?
4.  Should the retry use the same key or a new key?

### Practice 6 --- Choose a retry strategy

For each situation, say whether retrying is generally reasonable,
whether it needs extra protection, or whether it should not be retried
automatically.

1.  A `GET` request fails because of a temporary network issue.
2.  A payment `POST` request times out and has no idempotency mechanism.
3.  A `PUT` request sets a user's display name to a fixed value.
4.  A service returns `429 Too Many Requests` with a `Retry-After`
    header.
5.  A request returns `400 Bad Request` because a required field is
    missing.

### Practice 7 --- Design a reliable order endpoint

Design an endpoint to create an order. Write:

1.  The method and path.
2.  Two or more request headers.
3.  A sample JSON request body.
4.  A successful status code and response body.
5.  Two possible error cases and their status codes.
6.  Whether an idempotency key would be useful and why.
7.  What the client should do if it times out.

`<br>`{=html}

## 17. Answer key

### Practice 1

1.  `GET`: safe and idempotent.
2.  `PUT`: not safe, but idempotent when designed as described.
3.  `DELETE`: not safe, but intended to be idempotent.
4.  `POST`: neither safe nor guaranteed to be idempotent.
5.  `PATCH`: not safe; this increment operation is not idempotent.

### Practice 2

1.  `PUT`
2.  `PATCH`
3.  `PUT` if sending the full product representation; `PATCH` if sending
    only the description change.
4.  `PATCH`

The API contract must define exactly what each operation changes.

### Practice 3

1.  `POST`
2.  `/users`
3.  `Content-Type`
4.  `Accept`
5.  `Authorization`
6.  The JSON object containing the name and email.

### Practice 4

One possible response:

``` http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": {
    "code": "INVALID_EMAIL",
    "message": "Enter a valid email address.",
    "field": "email"
  }
}
```

### Practice 5

1.  The first payment may have succeeded, and the retry may be processed
    as a second payment.
2.  The response can be lost after the server has completed the
    operation.
3.  The server can associate the key with the first result and return
    that result for a repeated request using the same key.
4.  Use the same key for a retry of the same intended payment.

### Practice 6

1.  Generally reasonable, with a sensible retry limit and backoff.
2.  Do not blindly retry. First add an idempotency mechanism or safely
    determine the first operation's result.
3.  Generally reasonable because the operation is idempotent as
    designed.
4.  Usually reasonable to retry after the indicated wait, subject to a
    retry limit.
5.  Do not retry unchanged. Fix the invalid request first.

### Practice 7

One possible design:

``` http
POST /orders
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access-token>
Idempotency-Key: order-attempt-123

{
  "items": [
    {
      "productId": 42,
      "quantity": 2
    }
  ],
  "shippingAddressId": 15
}
```

Possible success response:

``` http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/9001

{
  "orderId": 9001,
  "status": "pending"
}
```

Possible errors:

-   `400 Bad Request` for an invalid quantity or missing required field.
-   `401 Unauthorized` when authentication is missing or invalid.
-   `409 Conflict` when the requested stock is no longer available.

An idempotency key is useful because the client may retry after a
timeout. The server should recognize the repeated operation and avoid
creating a duplicate order. If the request times out, the client should
retry using the same key according to the API's documented retry policy,
not generate a new key for the same intended order.

`<br>`{=html}

## 18. Lesson summary

You should now understand:

-   HTTP defines how clients and servers exchange requests and
    responses.
-   HTTPS uses TLS to protect HTTP communication in transit.
-   HTTP requests contain a method, target, headers, and sometimes a
    body.
-   HTTP responses contain a status code, headers, and sometimes a body.
-   Safe methods are intended to retrieve information without changing
    application state.
-   Idempotent operations have the same intended effect when repeated.
-   `PUT` commonly replaces or sets a resource; `PATCH` partially
    modifies it.
-   Headers such as `Content-Type`, `Accept`, `Authorization`, and
    `Retry-After` have different purposes.
-   The server must validate requests and enforce business rules.
-   Timeouts stop clients from waiting forever.
-   Retries can help with temporary failures but can also create
    duplicate operations.
-   Exponential backoff and jitter help control retry traffic.
-   Idempotency keys help protect operations such as order creation and
    payments from duplicate processing.

### Before moving to Lesson 3

Make sure you can do these without looking at your notes:

-   Explain safe vs idempotent.
-   Explain why `DELETE` can be idempotent but not safe.
-   Choose between `PUT` and `PATCH`.
-   Explain `Content-Type` vs `Accept`.
-   Design a consistent validation error response.
-   Explain why a timeout does not prove an operation failed.
-   Describe how exponential backoff and idempotency keys work.
-   Design a basic order or payment request that can be retried safely.

**Next lesson:** REST API Design --- resource-based URLs, REST
constraints, filtering, sorting, pagination, versioning, and OpenAPI.
