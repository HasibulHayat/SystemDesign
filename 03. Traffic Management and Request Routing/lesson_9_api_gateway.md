# Lesson 9: API Gateway

## What You Will Learn

By the end of this lesson, you should be able to:

- Explain what an API Gateway is.
- Understand why applications use an API Gateway.
- Follow how a request travels through a gateway to a backend service.
- Understand common gateway responsibilities such as routing, authentication checks, rate limiting, and request/response transformation.
- Distinguish an API Gateway from a reverse proxy and a load balancer.
- Understand the main design considerations when introducing a gateway.

<br>

## 1. The Big Picture

Imagine that your online shopping application has several backend services:

- User Service
- Product Service
- Order Service
- Payment Service
- Review Service

A mobile app needs to communicate with these services.

Without an API Gateway, the client may need to know the address of each service:

```text
Mobile App ------> User Service
           ------> Product Service
           ------> Order Service
           ------> Payment Service
           ------> Review Service
```

This can make the client complicated. It may need to manage multiple service addresses, understand different service behaviors, and handle repeated concerns such as authentication.

An API Gateway provides one main entry point:

```text
                 +--> User Service
                 |
Mobile App --> API Gateway --> Product Service
                 |
                 +--> Order Service
                 |
                 +--> Payment Service
                 |
                 +--> Review Service
```

The client sends API requests to the gateway. The gateway applies the configured rules and forwards each request to the appropriate backend service.

**In simple words:** an API Gateway is like the main reception desk for your application's APIs. It receives requests, applies shared rules, and directs them to the right service.

<br>

## 2. What Is an API Gateway?

An **API Gateway** is a component that sits between API clients and backend services. It acts as a central entry point for API traffic.

Depending on the product and configuration, it can handle responsibilities such as:

1. Routing requests to backend services.
2. Checking authentication credentials.
3. Applying rate limits.
4. Transforming requests and responses.
5. Logging and monitoring API traffic.
6. Combining information from multiple services.
7. Applying API versioning or other API policies.

Not every gateway provides every feature. The exact capabilities depend on the gateway software and how it is configured.

### A simple request example

A customer requests:

```http
GET /products/25
```

The gateway receives the request and routes it to the Product Service. The Product Service finds the product and returns a response. The gateway then returns that response to the client.

<br>

## 3. Why Do We Need an API Gateway?

Let's say your application is growing. At first, it has only a User Service and a Product Service. Later, you add Orders, Payments, Reviews, Notifications, and Recommendations.

Without a gateway, the client may need to know:

- Where every service is running.
- Which service handles each operation.
- How to authenticate with each service.
- How to handle different response formats.
- How to deal with service address changes.

This creates tight coupling between the client and the backend architecture.

With a gateway, the client can use one public API entry point. The gateway hides many internal routing details.

### Benefits

| Benefit | What it means |
|---|---|
| Single entry point | Clients use one main API address. |
| Centralized policies | Shared rules can be applied at the gateway. |
| Routing | Requests are sent to the correct backend. |
| Security boundary | Internal services can be kept off the public network. |
| Client simplicity | Clients do not need to know every internal service address. |
| Observability | Gateway-level request logs and metrics can provide a useful overview. |

A gateway does not remove the need for security inside backend services. Each service should still enforce the permissions and business rules relevant to it.

<br>

## 4. How Does an API Gateway Work?

Follow this example: a customer wants to view an order.

```text
1. Client sends GET /orders/900
             |
             v
2. API Gateway receives request
             |
             v
3. Gateway applies configured checks
   (for example, authentication and rate limits)
             |
             v
4. Gateway routes request to Order Service
             |
             v
5. Order Service processes the request
             |
             v
6. Service returns its response to gateway
             |
             v
7. Gateway returns response to client
```

The gateway is in the request path. If it is unavailable, clients may be unable to reach the backend APIs through that entry point. This is why gateway reliability and capacity matter.

<br>

## 5. Request Routing

One of the most important gateway responsibilities is routing.

The gateway examines information such as the URL path, HTTP method, host name, or configured route rules and selects a backend destination.

Example:

| Incoming request | Destination |
|---|---|
| `GET /users/15` | User Service |
| `GET /products/25` | Product Service |
| `POST /orders` | Order Service |
| `POST /payments` | Payment Service |
| `GET /reviews/25` | Review Service |

A simplified routing picture:

```text
                    +--> /users/* -----> User Service
                    |
Client --> Gateway -+--> /products/* --> Product Service
                    |
                    +--> /orders/* ----> Order Service
                    |
                    +--> /payments/* --> Payment Service
```

The gateway can route requests to services without exposing each service's private network address to the client.

<br>

## 6. Authentication at the Gateway

Authentication answers the question:

**Who is making this request?**

A gateway can be configured to check credentials, such as an access token, before forwarding a request.

Example:

```text
Client sends request with access token
                |
                v
          API Gateway
                |
       Is the token valid?
          /         \
        No           Yes
        |             |
        v             v
   Reject request   Forward request
                    to backend
```

For example, a client sends:

```http
GET /orders/900
Authorization: Bearer <access-token>
```

The gateway may validate the token's signature and relevant claims, depending on the authentication design.

Important: authentication at the gateway does not mean every security decision should happen there. The Order Service must still check whether the authenticated user is allowed to view order 900. This is authorization and often depends on business data owned by the service.

**Remember:**
- Authentication: Who are you?
- Authorization: What are you allowed to do?

<br>

## 7. Rate Limiting

Rate limiting controls how many requests a client can make within a period.

For example, you may allow a client to make up to 100 requests per minute to a particular API.

If the client exceeds the limit, the gateway can reject additional requests, commonly with HTTP status `429 Too Many Requests`.

```text
Client sends requests
          |
          v
     API Gateway
          |
          v
Check request count
          |
    +-----+-----+
    |           |
 Within limit  Limit exceeded
    |           |
    v           v
Forward       Reject with
request       HTTP 429
```

Why use rate limiting?

- Reduce abusive or excessive traffic.
- Protect backend services from sudden request bursts.
- Help enforce usage plans.
- Reduce the impact of some denial-of-service patterns.

Rate limiting is not a complete defense against every attack. It should be combined with other security and infrastructure protections.

<br>

## 8. Request and Response Transformation

Different clients or backend services may use different data formats or API shapes.

A gateway may be able to transform requests or responses.

For example, a client sends:

```json
{
  "productId": 25
}
```

A gateway could be configured to map that value into a backend request format expected by a service.

A response transformation might rename or restructure fields before returning data to a client.

This can be useful when integrating older systems or supporting different client requirements.

However, putting too much transformation logic in the gateway can make it difficult to understand and maintain. Important business rules should usually remain in the services that own those rules.

<br>

## 9. Combining Responses from Multiple Services

Sometimes one screen needs information from several backend services.

Imagine an order details screen needs:

- Order information from Order Service.
- Product names from Product Service.
- Delivery information from Shipping Service.

One possible design is for the client to call all three services separately.

Another design is for the gateway, or a dedicated backend-for-frontend component, to call the required services and combine the results.

```text
                 +--> Order Service -----+
                 |                       |
Client --> Gateway                       +--> Combined response
                 |                       |
                 +--> Product Service ---+
                 |
                 +--> Shipping Service -+
```

This can reduce the number of calls the client makes.

But it introduces extra work at the gateway layer. It may also make the gateway dependent on several backend services. If one service is slow, the combined response may be delayed.

For complex aggregation, a dedicated composition service or Backend for Frontend (BFF) may be a better choice than putting all the logic into a general-purpose gateway.

<br>

## 10. API Gateway vs Reverse Proxy vs Load Balancer

These components are related, and some products can perform overlapping functions.

| Component | Main job | Example |
|---|---|---|
| Reverse proxy | Receives traffic and forwards it to backend servers | Nginx forwards `/products` to Product Service |
| Load balancer | Distributes traffic across multiple server instances | Sends requests across three Product Service instances |
| API Gateway | Manages API traffic and applies API-focused policies | Routes API calls and applies authentication checks or rate limits |

### A useful way to remember

- Reverse proxy: forwards requests to backend destinations.
- Load balancer: distributes requests among server instances.
- API Gateway: manages the API entry point and API policies.

An API Gateway commonly behaves as a reverse proxy. It may also include load-balancing features. The labels describe responsibilities, not necessarily separate physical machines.

<br>

## 11. API Gateway vs Backend for Frontend (BFF)

A **Backend for Frontend**, or BFF, is a backend layer designed for the needs of a particular client type.

For example, a shopping application may have:

- Mobile BFF for the mobile app.
- Web BFF for the website.
- Admin BFF for the administration dashboard.

Why might this help?

The mobile app may need a compact response to reduce data usage. The website may need a different combination of information. The admin dashboard may need additional fields.

A BFF can shape data and coordinate calls for its specific client.

| API Gateway | Backend for Frontend |
|---|---|
| Usually a shared API entry point | Usually tailored to a client type |
| Focuses on routing and common API policies | Focuses on client-specific needs |
| Can serve many types of clients | Often one BFF per client type or experience |
| May provide authentication and rate limiting | May aggregate and reshape service data |

They can be used together:

```text
Mobile App --> API Gateway --> Mobile BFF --> Backend Services
Web App ----> API Gateway --> Web BFF -----> Backend Services
```

A BFF is not mandatory. It is useful when different clients have meaningfully different data or interaction needs.

<br>

## 12. Where Should Business Logic Live?

A common design mistake is putting too much application logic into the gateway.

A useful separation is:

| Responsibility | Typical place |
|---|---|
| Match URL path to backend | API Gateway |
| Apply shared rate limits | API Gateway or edge infrastructure |
| Validate an access token | Gateway and/or backend, depending on design |
| Check whether a user owns an order | Order Service |
| Calculate an order total | Order Service |
| Decide whether a payment can be captured | Payment Service |
| Save product information | Product Service |

The gateway can enforce common entry-point policies, but services should own their domain rules and data.

For example, the gateway may know that a request has a valid user token. Only the Order Service may have the data needed to decide whether that user owns a particular order.

<br>

## 13. Gateway Reliability and Performance

Because API traffic passes through the gateway, it becomes an important infrastructure component.

Think about these concerns:

### 13.1 Avoid a single point of failure

If you run only one gateway instance and it fails, API traffic may stop.

Production systems commonly run multiple gateway instances or use a managed gateway service with appropriate availability guarantees.

### 13.2 Monitor latency

The gateway adds work to each request. Measure how much time it contributes.

### 13.3 Set timeouts

A gateway should not wait forever for a backend service. Configure sensible connection and response timeouts.

### 13.4 Be careful with retries

Retries can help with temporary failures, but retrying a state-changing request can create duplicate effects if the original request succeeded but its response was lost.

Use idempotency mechanisms where appropriate, especially for operations such as creating payments or orders.

### 13.5 Plan for overload

The gateway itself needs enough capacity for expected traffic. Rate limits, sensible timeouts, and load testing can help protect the system.

<br>

## 14. A Practical E-Commerce Architecture

Let's bring the ideas together.

A possible architecture:

```text
                         +--> User Service
                         |
Mobile App / Website --> API Gateway --> Product Service
                         |                  |
                         |                  +--> Product DB
                         |
                         +--> Order Service
                         |       |
                         |       +--> Order DB
                         |
                         +--> Payment Service
                         |
                         +--> Review Service
```

A typical request might work like this:

1. A customer signs in and receives an access token.
2. The client requests `GET /products/25`.
3. The API Gateway checks configured request policies and routes the request.
4. Product Service reads product data and returns a response.
5. The gateway returns the response to the client.

When the customer places an order:

1. The client sends `POST /orders` with the access token.
2. The gateway applies its configured checks and routes the request to Order Service.
3. Order Service validates the order and applies business rules.
4. Order Service coordinates with other services as required.
5. The response is returned through the gateway.

The gateway is not the place to calculate every business decision. It is the entry point that helps manage API traffic.

<br>

## 15. Common Beginner Mistakes

1. **Thinking the gateway is the whole backend.**  
   It is an entry point, not a replacement for backend services.

2. **Putting all business logic in the gateway.**  
   Services should own their domain rules and data.

3. **Assuming gateway authentication replaces authorization.**  
   A valid identity does not automatically mean the user can access every resource.

4. **Assuming the gateway automatically makes the system secure.**  
   Security also requires protected internal communication, service-level checks, safe configuration, and careful secret handling.

5. **Ignoring gateway availability.**  
   If every client request depends on one gateway instance, its failure can affect the whole API.

6. **Adding unnecessary complexity.**  
   A small application with one backend may not need a separate API Gateway at all.

7. **Retrying every failed request.**  
   Retries must account for duplicate operations and idempotency.

<br>

## 16. Interview Questions and Answers

### Q1. What is an API Gateway?

An API Gateway is a component that provides an entry point between API clients and backend services. It routes requests and can apply shared API policies.

### Q2. Why do we use an API Gateway?

It simplifies client communication, hides internal service addresses, centralizes common API policies, and provides a place to observe API traffic.

### Q3. Is an API Gateway a reverse proxy?

An API Gateway commonly performs reverse-proxy behavior, but it often provides additional API-focused features such as authentication integration, rate limiting, and request transformation.

### Q4. What is routing in an API Gateway?

Routing means selecting the backend service that should receive a request based on configured rules, such as the URL path or HTTP method.

### Q5. What is rate limiting?

Rate limiting restricts how many requests a client can make within a defined period. It can help protect services from excessive traffic.

### Q6. What is the difference between authentication and authorization?

Authentication verifies who the caller is. Authorization determines what that caller is allowed to do.

### Q7. Should all business logic be placed in the API Gateway?

No. The gateway should focus on API entry-point responsibilities. Business rules should generally live in the services that own the relevant domain and data.

### Q8. What is a Backend for Frontend?

A BFF is a backend layer tailored to the needs of a particular client, such as a mobile app or website.

### Q9. Can an API Gateway combine data from multiple services?

Some gateways can, but complex aggregation may be better handled by a dedicated composition service or BFF.

### Q10. Can an API Gateway become a single point of failure?

Yes, if it is deployed as a single instance without adequate redundancy. Production designs should consider gateway availability and capacity.

### Q11. What happens when a backend service is slow?

The gateway may wait until a configured timeout, then return an error. Timeouts and failure behavior should be designed carefully.

### Q12. Does every application need an API Gateway?

No. A small application with a single backend may not need one. A gateway becomes more useful as the number of services, clients, and shared API policies grows.

<br>

## 17. Exercises

Try to answer these before reading the suggested answers.

### Exercise 1

Explain an API Gateway using a real-world analogy.

### Exercise 2

Your application has User, Product, and Order services. Create a simple routing table for these paths:

- `/users/`
- `/products/`
- `/orders/`

### Exercise 3

What problems might occur if a mobile app has to communicate directly with ten different backend services?

### Exercise 4

A user has a valid access token but tries to view another customer's order. Which concept is involved: authentication or authorization? Which service should enforce the order ownership rule?

### Exercise 5

Your API receives 1,000 requests per second from one client, but your usage policy allows only 100 requests per second. Which gateway capability could help?

### Exercise 6

Why can placing all business logic inside the API Gateway become a problem?

### Exercise 7

A mobile app and a website need different response shapes. What architecture pattern might help tailor responses to each client?

### Exercise 8

Does an API Gateway automatically guarantee high availability? Explain why or why not.

<br>

## 18. Suggested Answers

### Answer 1

An API Gateway is like the main reception desk of a building. Visitors go to one place, and the receptionist directs them to the correct department while applying the building's entry rules.

### Answer 2

| Path | Destination |
|---|---|
| `/users/` | User Service |
| `/products/` | Product Service |
| `/orders/` | Order Service |

### Answer 3

The client must manage many service addresses and service-specific behavior. Backend changes can force client changes, and shared policies may become inconsistent.

### Answer 4

This is authorization. The Order Service should enforce the ownership rule because it owns the order data and business rules.

### Answer 5

Rate limiting can restrict the number of requests accepted from that client.

### Answer 6

The gateway becomes harder to maintain and can become tightly coupled to business domains. Services should own their own business rules.

### Answer 7

A Backend for Frontend (BFF) can provide responses tailored to the mobile app and website.

### Answer 8

No. The gateway itself can fail or become overloaded. High availability requires appropriate redundancy, capacity, monitoring, and failure planning.

<br>

## 19. Final Summary

Remember these key ideas:

- An API Gateway is a central entry point for API clients.
- It routes requests to the correct backend services.
- It can apply shared policies such as authentication checks and rate limiting.
- It can transform requests and responses.
- It may combine data from multiple services, although complex aggregation may belong in a BFF or composition service.
- It commonly performs reverse-proxy behavior.
- It does not replace service-level authorization or business logic.
- It must be designed for reliability and sufficient capacity.
- Not every application needs a separate API Gateway.

<br>

## 20. Readiness Checklist

You are ready to move on when you can explain these without looking at the lesson:

- [ ] What an API Gateway is.
- [ ] Why a system might need one.
- [ ] How a request travels through a gateway.
- [ ] How path-based routing works.
- [ ] What authentication checks at the gateway can do.
- [ ] What rate limiting means.
- [ ] Why business logic should usually stay in backend services.
- [ ] API Gateway vs reverse proxy vs load balancer.
- [ ] API Gateway vs Backend for Frontend.
- [ ] Why gateway availability and performance matter.

**Study recommendation:** First understand Sections 1–5 and draw the request flow yourself. Then study authentication and rate limiting in Sections 6–7. Finally, compare the API Gateway, reverse proxy, and BFF concepts. You do not need to memorize product-specific gateway settings yet; focus on understanding the responsibilities and boundaries.
