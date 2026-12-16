<br>

# Lesson 8: Reverse Proxy and Nginx

<br>
<br>

## What You Will Learn

By the end of this lesson, you should be able to:

-   Explain what a proxy and a reverse proxy are.
-   Understand why backend applications are often placed behind a
    reverse proxy.
-   Explain what Nginx does.
-   Understand how Nginx forwards requests to backend services.
-   Recognize common uses such as load balancing, SSL/TLS termination,
    caching, and serving static files.
-   Read a simple Nginx configuration.
-   Explain the difference between a reverse proxy, a load balancer, and
    an API gateway.

<br>

## 1. The Big Picture

Imagine that your application runs on a server. Users send requests to
your application to log in, view products, or place orders.

A simple setup might look like this:

``` text
User
  |
  v
Backend Application
```

This can work for a small project. But in a real system, you may not
want users to connect directly to your backend application.

Instead, you can put a reverse proxy in front of it:

``` text
User
  |
  v
Reverse Proxy
  |
  v
Backend Application
```

The reverse proxy receives the user's request and passes it to the
appropriate backend server. It then sends the backend's response back to
the user.

**In simple words:** a reverse proxy is a front desk for your backend
servers. Users talk to the front desk, and the front desk forwards their
requests to the correct place.

One popular tool used as a reverse proxy is **Nginx**.

`<br>`

## 2. What Is a Proxy?

A proxy is an intermediary: it sits between two parties and passes
communication between them.

There are two common types:

1.  Forward proxy
2.  Reverse proxy

### 2.1 Forward Proxy

A forward proxy acts on behalf of the client (the user or user's
device).

``` text
User / Client
     |
     v
Forward Proxy
     |
     v
Internet / Website
```

The website receives the request from the proxy rather than directly
from the user's device.

Common reasons to use a forward proxy include:

-   An organization wants to control or monitor employees' internet
    access.
-   A company wants to apply browsing rules.
-   A network wants to hide clients' direct network addresses from
    destination websites.

Think of a forward proxy as someone who goes out on your behalf to
collect something.

### 2.2 Reverse Proxy

A reverse proxy acts on behalf of the server side.

``` text
User / Client
     |
     v
Reverse Proxy
     |
     +------> Backend A
     |
     +------> Backend B
     |
     +------> Backend C
```

The user sends a request to the reverse proxy. The proxy decides which
backend should handle it.

Common reasons to use a reverse proxy include:

-   Hiding backend servers from direct public access.
-   Forwarding requests to the correct application.
-   Distributing traffic across multiple backend instances.
-   Handling HTTPS connections.
-   Serving static files.
-   Caching selected responses.

### Forward Proxy vs Reverse Proxy

  -----------------------------------------------------------------------
  Point                   Forward Proxy           Reverse Proxy
  ----------------------- ----------------------- -----------------------
  Represents              Client                  Server

  Sits in front of        Clients                 Backend servers

  Main direction          Client to internet      Internet to backend

  Common purpose          Control client access   Protect and manage
                                                  backend traffic
  -----------------------------------------------------------------------

**Memory tip:** forward proxy = client side; reverse proxy = server
side.

`<br>`

## 3. Why Do We Need a Reverse Proxy?

Let's use an online shopping application as an example.

It may have separate backend services:

-   User service: registration and login.
-   Product service: product details.
-   Order service: placing and tracking orders.
-   Payment service: payment processing.

Without a reverse proxy, a client might need to know the address and
port of each backend service.

``` text
Mobile App ------> User Service
           ------> Product Service
           ------> Order Service
           ------> Payment Service
```

This creates problems:

-   The client must know where each service lives.
-   Backend addresses may change when the system is updated.
-   You may expose internal services directly.
-   It becomes harder to apply shared rules consistently.

With a reverse proxy:

``` text
                    +--> User Service
                    |
Client --> Nginx ---+--> Product Service
                    |
                    +--> Order Service
                    |
                    +--> Payment Service
```

The client communicates with one public entry point. Nginx forwards each
request to the appropriate service.

For example:

-   `/users/123` can go to the User Service.
-   `/products/45` can go to the Product Service.
-   `/orders/900` can go to the Order Service.

This routing is often called **path-based routing**.

`<br>`

## 4. What Is Nginx?

**Nginx** (pronounced "engine-x") is a web server that can also work as
a reverse proxy, load balancer, and HTTP cache.

It is commonly used in front of backend applications.

Nginx can do several jobs:

1.  Receive HTTP and HTTPS requests.
2.  Forward requests to backend applications.
3.  Distribute requests across multiple backend servers.
4.  Serve static files such as images, CSS, and JavaScript.
5.  Handle HTTPS connections and pass requests to backend services.
6.  Cache certain responses when configured to do so.

Important: Nginx does not automatically do every one of these jobs just
because it is installed. You configure the features you need.

`<br>`

## 5. How Does a Reverse Proxy Work?

Let's walk through a request step by step.

Suppose a user opens:

``` text
https://shop.example.com/products/25
```

The flow can look like this:

``` text
1. User sends request
          |
          v
2. Nginx receives request
          |
          v
3. Nginx checks its routing rules
          |
          v
4. Nginx forwards request to Product Service
          |
          v
5. Product Service processes request
          |
          v
6. Product Service returns response to Nginx
          |
          v
7. Nginx returns response to user
```

The user generally sees the public domain, not the private address of
the backend service.

### Example with addresses

Imagine:

-   Public website: `shop.example.com`
-   Nginx server: `203.0.113.10`
-   Product service inside the private network: `10.0.0.5:3000`

The browser sends a request to `shop.example.com`. Nginx receives it and
forwards it internally to `10.0.0.5:3000`.

The private backend address does not need to be exposed as the public
address used by the browser.

`<br>`

## 6. Nginx as a Reverse Proxy

Here is a small Nginx configuration:

``` nginx
server {
    listen 80;
    server_name shop.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

Let's understand it line by line.

  -------------------------------------------------------------------------
  Configuration                         Meaning
  ------------------------------------- -----------------------------------
  `server { ... }`                      Defines a server configuration
                                        block.

  `listen 80;`                          Nginx listens for HTTP traffic on
                                        port 80.

  `server_name shop.example.com;`       Matches requests for this host
                                        name.

  `location / { ... }`                  Applies the rules to paths
                                        beginning with `/`.

  `proxy_pass http://127.0.0.1:3000;`   Forwards matching requests to the
                                        backend at port 3000.
  -------------------------------------------------------------------------

In this example, Nginx and the backend are assumed to be running on the
same machine. In a real deployment, the backend could be on another
machine or container.

### Request example

The user requests:

``` text
http://shop.example.com/products
```

Nginx receives the request and proxies it to the configured backend.

This is the basic idea. Real configurations often include additional
headers, timeouts, HTTPS settings, and other safeguards.

`<br>`

## 7. Important Proxy Headers

When Nginx forwards a request, the backend may need information about
the original request.

For example, the backend may need to know:

-   Which host name the user requested.
-   The original client IP address.
-   Whether the original connection used HTTP or HTTPS.

A common configuration is:

``` nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

  -----------------------------------------------------------------------
  Header                              Why it is useful
  ----------------------------------- -----------------------------------
  `Host`                              Passes the requested host name to
                                      the backend.

  `X-Real-IP`                         Passes the client IP address seen
                                      by Nginx.

  `X-Forwarded-For`                   Carries the chain of client and
                                      proxy IP addresses.

  `X-Forwarded-Proto`                 Indicates the original request
                                      scheme, such as HTTP or HTTPS.
  -----------------------------------------------------------------------

**Security note:** forwarded headers should only be trusted when they
come through proxies you control and have configured correctly.
Otherwise, a client may try to send misleading header values.

`<br>`

## 8. Nginx as a Load Balancer

A reverse proxy can also distribute requests across multiple backend
instances.

Suppose your product application has three running instances:

-   Product Server 1: `10.0.0.11:3000`
-   Product Server 2: `10.0.0.12:3000`
-   Product Server 3: `10.0.0.13:3000`

Nginx can distribute incoming requests among them.

``` text
                   +--> Product Server 1
                   |
Users --> Nginx ---+--> Product Server 2
                   |
                   +--> Product Server 3
```

Example configuration:

``` nginx
upstream product_backend {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}

server {
    listen 80;
    server_name shop.example.com;

    location /products/ {
        proxy_pass http://product_backend;
    }
}
```

### What is `upstream`?

The `upstream` block defines a group of backend servers.

The `proxy_pass` directive tells Nginx to send matching requests to that
group.

### How are requests distributed?

Nginx supports different load-balancing methods. The default method for
an upstream group is generally round robin: requests are distributed
among the listed servers in turn.

For example:

  Request     Selected server (illustrative)
  ----------- --------------------------------
  Request 1   Server 1
  Request 2   Server 2
  Request 3   Server 3
  Request 4   Server 1

This helps spread traffic. It does not guarantee that every server has
exactly the same workload, because requests can take different amounts
of time and traffic can vary.

`<br>`

## 9. Nginx and HTTPS (SSL/TLS Termination)

You have probably noticed that websites use:

``` text
https://
```

HTTPS encrypts communication between the client and the server endpoint.

A common architecture is to let Nginx handle the public HTTPS
connection, then forward the request to the backend over a protected
internal network.

This is often called **TLS termination**.

``` text
Browser
   |
   | HTTPS (encrypted)
   v
Nginx
   |
   | HTTP or HTTPS internally
   v
Backend Application
```

Nginx handles the public TLS connection using a certificate and private
key. The backend receives the proxied request.

Why do this?

-   TLS configuration can be managed at a common entry point.
-   Backend applications can be simpler.
-   Multiple services can share the same public HTTPS entry point.

Important: HTTP between Nginx and the backend is not encrypted. Use
HTTPS internally when your security requirements or network environment
call for it. A private network alone does not automatically make every
connection safe.

`<br>`

## 10. Nginx Can Serve Static Files

Not every request needs to reach a backend application.

Static files include:

-   Images
-   CSS files
-   JavaScript files
-   Fonts
-   Downloadable documents

Nginx can serve these files directly.

For example:

``` nginx
server {
    listen 80;
    server_name shop.example.com;

    location /images/ {
        root /var/www/shop;
    }
}
```

If a request comes for:

``` text
/images/shoe.png
```

Nginx looks for the file under the configured root directory. With this
example, the resulting file path is:

``` text
/var/www/shop/images/shoe.png
```

If the file exists and permissions allow access, Nginx can return it
without asking the backend application.

This can reduce work for your application servers.

`<br>`

## 11. Nginx Caching: A Basic Idea

A reverse proxy can cache selected responses.

Imagine that thousands of users request the same public product
information. If the response is safe to cache, Nginx may keep a copy and
serve later requests from that cache.

``` text
First request:
User --> Nginx --> Backend
                 <-- Response
          (Nginx stores eligible response)

Later request:
User --> Nginx --> Cached response
```

Benefits can include:

-   Fewer requests reaching the backend.
-   Faster responses for cache hits.
-   Reduced backend workload.

But caching must be configured carefully. Personalized information,
account details, shopping carts, and other private responses should not
be shared between users through an incorrectly configured cache.

Caching is a larger topic that we will study in the caching lessons.

`<br>`

## 12. Reverse Proxy vs Load Balancer vs API Gateway

These terms are related, but they do not mean exactly the same thing.

  -----------------------------------------------------------------------
  Component               Main responsibility     Example
  ----------------------- ----------------------- -----------------------
  Reverse proxy           Receives requests and   Nginx forwarding
                          forwards them to        `/products` to a
                          backend servers         product service

  Load balancer           Distributes traffic     Sending requests across
                          across multiple server  three product servers
                          instances               

  API gateway             Provides an API-focused Routing API requests
                          entry point with        and applying
                          policies and routing    authentication or rate
                          for services            limits
  -----------------------------------------------------------------------

A reverse proxy can also perform load balancing. Nginx can do both.

An API gateway may use reverse-proxy behavior internally, but it usually
offers a broader set of API management features.

### Simple way to remember

-   Reverse proxy: **Where should this request go?**
-   Load balancer: **Which healthy or suitable server should receive
    it?**
-   API gateway: **How should API traffic be managed and governed?**

The boundaries can overlap in real systems. The right design depends on
the features your application needs.

`<br>`

## 13. What Happens If a Backend Server Fails?

Suppose Nginx forwards requests to three backend instances, but one
becomes unavailable.

A load balancer can detect some failures and avoid sending traffic to an
unavailable server, depending on the configuration and health-check
approach.

Nginx's open-source upstream behavior includes passive failure handling
through parameters such as `max_fails` and `fail_timeout`. Active health
checks are available in some Nginx products and other load-balancing
solutions.

Example:

``` nginx
upstream product_backend {
    server 10.0.0.11:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.13:3000 max_fails=3 fail_timeout=30s;
}
```

At a high level, these settings help Nginx temporarily treat a server as
unavailable after repeated unsuccessful attempts within the configured
period.

Do not assume that a reverse proxy automatically makes an application
highly available. You still need to think about:

-   Whether there are multiple backend instances.
-   How failures are detected.
-   Whether the remaining instances have enough capacity.
-   What happens when all instances fail.
-   Whether retries are safe for the request being retried.

For example, automatically retrying a payment request can be dangerous
if the first attempt actually succeeded but its response was lost.
Retrying state-changing operations requires careful idempotency design.

`<br>`

## 14. A Practical E-Commerce Architecture

Let's combine the ideas.

Imagine your online store uses:

-   Nginx as the public entry point.
-   A User Service.
-   A Product Service with multiple instances.
-   An Order Service.
-   A Payment Service.

``` text
                         +--> User Service
                         |
Customer --> Nginx ------+--> Product Service 1
                         |        |
                         |        +--> Product Service 2
                         |
                         +--> Order Service
                         |
                         +--> Payment Service
```

Possible routing rules:

  Request path   Destination
  -------------- -----------------------
  `/users/`      User Service
  `/products/`   Product Service group
  `/orders/`     Order Service
  `/payments/`   Payment Service

Nginx can also serve public static files, handle HTTPS, and apply other
configured proxy behavior.

This architecture gives customers one public entry point while allowing
your backend services to run separately.

`<br>`

## 15. Common Beginner Mistakes

1.  **Thinking a reverse proxy and a forward proxy are the same.**\
    A forward proxy represents clients; a reverse proxy represents
    backend servers.

2.  **Thinking Nginx is only a web server.**\
    It can also be used as a reverse proxy, load balancer, and cache.

3.  **Thinking a reverse proxy automatically makes a system scalable.**\
    It can help distribute traffic, but your backend instances,
    database, and other dependencies must also handle the load.

4.  **Exposing backend ports publicly without a reason.**\
    Commonly, only the proxy is exposed publicly and backend services
    are reachable through controlled internal networking.

5.  **Trusting forwarded headers from anyone.**\
    Configure trusted proxy behavior carefully so clients cannot spoof
    their original IP or scheme.

6.  **Caching private responses carelessly.**\
    A cache configuration must protect user-specific data.

7.  **Assuming retries are always safe.**\
    Retrying a request that creates an order or charges a card can cause
    duplicate effects unless the operation is designed to be idempotent.

`<br>`

## 16. Interview Questions and Answers

### Q1. What is a reverse proxy?

A reverse proxy is a server that receives requests from clients and
forwards them to one or more backend servers. It acts on behalf of the
server side.

### Q2. What is the difference between a forward proxy and a reverse proxy?

A forward proxy sits between clients and the internet and acts for
clients. A reverse proxy sits in front of backend servers and acts for
those servers.

### Q3. What is Nginx?

Nginx is a web server that can also work as a reverse proxy, load
balancer, and HTTP cache.

### Q4. Why put Nginx in front of backend services?

It provides one public entry point and can route requests, handle HTTPS,
distribute traffic, serve static files, and apply configured proxy
behavior.

### Q5. Can Nginx work as a load balancer?

Yes. It can distribute requests across multiple backend servers in an
upstream group.

### Q6. What is an upstream block?

It defines a group of backend servers that Nginx can send requests to.

### Q7. What is TLS termination?

It is when a component such as Nginx handles the client's HTTPS/TLS
connection, then forwards the request to the backend.

### Q8. Why are proxy headers useful?

They pass information about the original request, such as the host name,
client IP information, and original protocol.

### Q9. Can Nginx serve images and CSS files?

Yes. It can serve static files directly, without forwarding those
requests to the backend application.

### Q10. Is a reverse proxy the same as an API gateway?

No. A reverse proxy forwards requests to backend servers. An API gateway
is an API-focused entry point that may also provide features such as
authentication, rate limiting, and API policies.

### Q11. Does using Nginx guarantee high availability?

No. High availability requires multiple instances, failure detection,
sufficient capacity, and a plan for failures across the whole system.

### Q12. What is path-based routing?

It means choosing a backend based on the URL path. For example,
`/products/` can be routed to the Product Service and `/orders/` to the
Order Service.

`<br>`

## 17. Exercises

Try answering these before reading the suggested answers.

### Exercise 1

Explain a reverse proxy in your own words. Use a real-world analogy.

### Exercise 2

What is the difference between a forward proxy and a reverse proxy?

### Exercise 3

Your application has three backend services:

-   User Service
-   Product Service
-   Order Service

Design simple path-based routing rules for them.

### Exercise 4

Your Product Service has three instances. Why might you put Nginx in
front of them?

### Exercise 5

A browser connects to Nginx using HTTPS. Nginx then connects to the
backend using HTTP. What is this arrangement commonly called?

### Exercise 6

Why might you configure `X-Forwarded-For`?

### Exercise 7

Your website has many product images. Why might it be useful for Nginx
to serve those images directly?

### Exercise 8

Does adding Nginx guarantee that your application will never go down?
Explain.

`<br>`

## 18. Suggested Answers

### Answer 1

A reverse proxy is an intermediary that receives client requests and
forwards them to backend servers. It is like a receptionist who receives
visitors and directs them to the correct department.

### Answer 2

A forward proxy acts on behalf of clients. A reverse proxy acts on
behalf of backend servers.

### Answer 3

One possible design:

  Path           Backend
  -------------- -----------------
  `/users/`      User Service
  `/products/`   Product Service
  `/orders/`     Order Service

### Answer 4

Nginx can distribute incoming requests across the three instances. This
can improve capacity and help avoid depending on a single application
instance.

### Answer 5

TLS termination at Nginx. The connection from Nginx to the backend is a
separate connection and is not encrypted if it uses plain HTTP.

### Answer 6

It can carry the original client IP information through one or more
proxies so the backend can use it for logging or other appropriate
purposes. The backend must only trust it when supplied by trusted
proxies.

### Answer 7

Nginx can return static files directly. This reduces the number of
requests the application code must process.

### Answer 8

No. Nginx is one component. The proxy itself, backend services,
databases, networks, and other dependencies can still fail. High
availability requires planning for failures across the system.

`<br>`

## 19. Final Summary

Remember these key ideas:

-   A proxy is an intermediary between two parties.
-   A forward proxy acts for clients.
-   A reverse proxy acts for backend servers.
-   Nginx is commonly used as a web server and reverse proxy.
-   Nginx can route requests to different backend services.
-   Nginx can distribute traffic across multiple backend instances.
-   TLS termination allows Nginx to handle the public HTTPS connection.
-   Nginx can serve static files and cache selected responses.
-   A reverse proxy can support a scalable architecture, but it does not
    guarantee scalability or high availability by itself.

`<br>`

## 20. Readiness Checklist

You are ready to move on when you can explain these without looking at
the lesson:

-   [ ] What a proxy is.
-   [ ] Forward proxy vs reverse proxy.
-   [ ] Why a backend system uses a reverse proxy.
-   [ ] What Nginx does.
-   [ ] How `proxy_pass` works at a basic level.
-   [ ] What an `upstream` block represents.
-   [ ] How Nginx can distribute requests across backend instances.
-   [ ] What TLS termination means.
-   [ ] Why proxy headers are useful.
-   [ ] Reverse proxy vs load balancer vs API gateway.

**Study recommendation:** First understand Sections 1--6. Then study the
Nginx configuration in Sections 7--10. Finally, explain the e-commerce
architecture in Section 14 in your own words. You do not need to
memorize every Nginx directive yet; focus on understanding the request
flow.
