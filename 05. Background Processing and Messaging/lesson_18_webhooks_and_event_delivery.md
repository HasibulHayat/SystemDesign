# Lesson 18: Webhooks and Event Delivery

## 1. What is a webhook?

Imagine your online store uses an external payment provider.

A customer pays for an order. Your application needs to know whether the payment succeeded. One option is to repeatedly ask the payment provider:

"Has the payment completed yet?"

That is called polling.

Another option is for the payment provider to send a message to your application automatically when the payment status changes.

That is a **webhook**.

A webhook is an HTTP request that one application sends to another application when a particular event occurs.

For example:

```text
Customer pays
      |
      v
Payment Provider
      |
      | Sends HTTP POST webhook
      v
Your Application
      |
      | Updates payment status
      v
Order Database
```

The important idea: instead of constantly asking for updates, your application receives a notification when something happens.

<br>

## 2. Polling vs webhooks

These are two common ways for applications to learn about changes.

### Polling

Your application repeatedly asks another system for an update.

```text
Your Application ---> Payment Provider
       "Payment done?"

Your Application ---> Payment Provider
       "Payment done?"

Your Application ---> Payment Provider
       "Payment done?"
```

Advantages:
- Simple to understand.
- Your application controls when it checks.
- Useful when updates are not frequent or immediate.

Disadvantages:
- Many requests may be unnecessary.
- Updates may not be discovered immediately.
- Frequent polling can waste resources and create extra load.

### Webhooks

The external system sends a request when an event happens.

```text
Payment Provider
       |
       | PaymentCompleted
       v
Your Webhook Endpoint
```

Advantages:
- Updates can arrive without repeated polling.
- Less unnecessary checking.
- Useful for event notifications from external services.

Disadvantages:
- Your endpoint must be publicly reachable or reachable through an appropriate network setup.
- You must verify that the request is genuine.
- Delivery can fail and require retries.
- Your application must handle duplicate notifications.

| Polling | Webhooks |
|---|---|
| Your application asks for updates | Another application sends updates |
| Repeated requests may be needed | Request is sent when an event occurs |
| Can be easy to implement | Requires a secure receiving endpoint |
| Update timing depends on polling interval | Often delivered soon after the event |
| Useful when no webhook is available | Useful when the provider supports event notifications |

<br>

## 3. How a webhook works

Let's use a payment provider example.

1. Your application creates a payment request with the payment provider.
2. The provider processes the payment.
3. The payment succeeds.
4. The provider creates a webhook event.
5. The provider sends an HTTP `POST` request to your webhook URL.
6. Your server verifies the request.
7. Your server checks whether the event has already been processed.
8. Your server records the payment result.
9. Your server returns a successful HTTP response.

Example webhook URL:

```text
https://api.example.com/webhooks/payments
```

Example HTTP request:

```http
POST /webhooks/payments HTTP/1.1
Host: api.example.com
Content-Type: application/json
```

Example body:

```json
{
  "event_id": "evt-9001",
  "event_type": "PaymentCompleted",
  "payment_id": "pay-501",
  "order_id": "ORD-1052",
  "amount": 125.50,
  "currency": "USD"
}
```

The webhook body contains information about the event. Your application uses it to update its own state.

<br>

## 4. What is a webhook endpoint?

A **webhook endpoint** is an HTTP endpoint in your application that receives webhook requests.

For example:

```text
POST /webhooks/payments
POST /webhooks/shipping
POST /webhooks/subscriptions
```

You may have different endpoints for different providers or event categories.

A webhook endpoint should:
- Accept only the expected HTTP methods.
- Validate the request format.
- Verify the sender's signature or authentication mechanism.
- Check that the event is relevant to your application.
- Handle duplicate event delivery safely.
- Record the event and its processing status.
- Return an appropriate HTTP response.

Do not treat a webhook as trustworthy simply because it arrived at your URL. Anyone may be able to send an HTTP request to a public endpoint.

<br>

## 5. Webhook delivery: why can it fail?

Webhook delivery happens over a network. Many things can go wrong.

Examples:
- Your server is temporarily unavailable.
- The network connection times out.
- Your endpoint returns an error.
- A deployment temporarily interrupts service.
- Your server receives the event but cannot save it.

A provider commonly retries delivery when it does not receive the expected successful response.

The exact retry schedule and conditions depend on the provider.

### Example retry sequence

```text
Provider sends webhook
        |
        v
Your endpoint
        |
        +---- Success response ----> Delivery accepted
        |
        +---- Timeout / error -----> Provider retries
                                        |
                                        v
                                  Your endpoint again
```

Your application should be prepared to receive the same event more than once.

<br>

## 6. Duplicate webhooks and idempotency

This is one of the most important webhook concepts.

Imagine a payment provider sends `PaymentCompleted`.

Your server:
1. Receives the webhook.
2. Updates the order as paid.
3. Sends a response, but the network connection drops before the provider receives it.

The provider cannot know whether your application processed the event. It may send the webhook again.

If your application handles the event twice, it might:
- Send two confirmation emails.
- Create two shipments.
- Apply the same account credit twice.
- Trigger duplicate business operations.

**Idempotency** means that processing the same event more than once does not create duplicate business effects.

### A simple deduplication approach

Give each event a unique ID. Store processed event IDs in a database with a uniqueness constraint.

```text
Webhook received
       |
       v
Read event_id
       |
       v
Check processed-events table
       |
       +---- Event already processed?
       |              |
       |              v
       |         Do not repeat
       |         business effect
       |
       +---- New event
                      |
                      v
               Process event
                      |
                      v
               Record event ID
                      |
                      v
              Return success
```

The event record and business update should be saved safely together where possible. Otherwise, a crash between those steps can still cause duplicate effects.

<br>

## 7. Webhook security

Webhook security is critical because a webhook endpoint may be exposed to the public internet.

A malicious person might try to send a fake payment-completed event to your application.

Your application must verify that the webhook really came from the expected provider.

### 7.1 Signature verification

Many providers sign webhook requests using a secret key.

The provider:
1. Creates the request body.
2. Calculates a cryptographic signature using a shared secret.
3. Sends the request and signature to your endpoint.

Your application:
1. Receives the raw request body and signature header.
2. Uses the shared secret to calculate the expected signature.
3. Compares the expected signature with the supplied signature using a secure comparison method.
4. Accepts the request only if verification succeeds.

Simplified illustration:

```text
Payment Provider
       |
       | Request body + signature
       v
Webhook Endpoint
       |
       | Calculate expected signature
       v
Compare signatures
       |
       +---- Match ----> Continue processing
       |
       +---- No match -> Reject request
```

The actual signing algorithm and header format depend on the provider. Follow its official webhook documentation.

**Important:** Do not invent your own signature format when the provider already defines one.

### 7.2 Use HTTPS

Use HTTPS so webhook requests are encrypted while traveling over the network.

### 7.3 Protect secrets

- Store webhook secrets in a secure secret manager or protected configuration.
- Do not commit secrets to source control.
- Rotate secrets according to the provider's supported process.
- Do not print secret values in logs.

### 7.4 Validate the event

Even if the signature is valid, validate:
- The event type.
- The expected account or merchant.
- The payment ID.
- The order ID.
- The currency and amount, where relevant.
- Whether the event is valid for the order's current state.

Do not mark an order as paid merely because the request body contains `"event_type": "PaymentCompleted"`.

<br>

## 8. A safe webhook processing design

A webhook endpoint should usually do a small amount of work before responding.

A common design is:

1. Receive the HTTP request.
2. Verify the signature.
3. Validate the basic event structure.
4. Store the event safely, or enqueue it for processing.
5. Return a successful response once the event has been durably accepted.
6. Process the business logic asynchronously.
7. Record success or failure.
8. Retry temporary failures safely.

```text
External Provider
       |
       | Webhook POST
       v
Webhook Endpoint
       |
       +---- Verify signature
       |
       +---- Validate event
       |
       +---- Store / enqueue event
       |
       +---- Return success
                    |
                    v
              Background Worker
                    |
                    +---- Update payment
                    |
                    +---- Update order
                    |
                    +---- Trigger next action
```

Why not do everything before returning?

Some business logic may take a long time. If the endpoint waits too long, the provider may time out and send the same webhook again.

However, do not return success before the event is safely accepted. Otherwise, a server crash could lose the event after the provider believes delivery succeeded.

<br>

## 9. Webhook response status codes

The exact response rules depend on the provider, but common HTTP responses include:

| HTTP status | General meaning | Typical webhook interpretation |
|---|---|---|
| `200 OK` | Request succeeded | Event accepted or processed |
| `202 Accepted` | Request accepted for later processing | Event durably queued for processing |
| `400 Bad Request` | Request is invalid | Payload may be malformed |
| `401 Unauthorized` | Authentication is missing or invalid | Signature or authentication failed |
| `403 Forbidden` | Request is not permitted | Sender or event is not allowed |
| `500 Internal Server Error` | Server failed | Provider may retry, depending on its policy |

A successful response should mean your application has safely accepted responsibility for the event. Follow the provider's documented response requirements.

<br>

## 10. Webhook event ordering

Sometimes events arrive in a different order from the order in which they happened.

Example:

1. `PaymentAuthorized`
2. `PaymentCaptured`
3. `PaymentRefunded`

Your system might receive `PaymentRefunded` before it receives an older delayed event.

If the application blindly applies every event, it could move the payment into an incorrect state.

Possible safeguards:
- Use event creation timestamps, while recognizing that timestamps alone may not establish perfect ordering.
- Use provider sequence numbers or version information if available.
- Retrieve the latest payment state from the provider when necessary.
- Validate state transitions.
- Make handlers safe when old events arrive late.

Do not assume webhook delivery order unless the provider explicitly guarantees it.

<br>

## 11. Webhooks vs message queues

They are related, but they are not the same thing.

A **webhook** is an HTTP-based notification sent from one application to another.

A **message queue** is a mechanism for storing and delivering messages to consumers.

A webhook can be received by an application and then placed into an internal message queue for reliable processing.

```text
External Service
       |
       | HTTP Webhook
       v
Your Webhook Endpoint
       |
       | Store / enqueue
       v
Internal Message Queue
       |
       v
Background Worker
       |
       v
Business Logic
```

| Webhook | Message queue |
|---|---|
| Usually communicates over HTTP | Uses a broker's messaging protocol or API |
| Often connects separate organizations or applications | Often connects internal services and components |
| Sender calls a receiver URL | Producer publishes to a broker |
| Receiver manages endpoint availability | Broker manages message storage and delivery according to its configuration |

<br>

## 12. Webhooks vs polling vs WebSockets

These three technologies solve different communication problems.

| Technology | Communication style | Common use |
|---|---|---|
| Polling | Client repeatedly asks server for updates | Checking whether a report is ready |
| Webhook | One server sends an HTTP request to another server when an event occurs | Payment provider notifying your backend |
| WebSocket | Persistent two-way connection between client and server | Live chat or real-time dashboard updates |

Examples:

- Use polling when you control the client and occasional checks are acceptable.
- Use webhooks when an external application needs to notify your backend.
- Use WebSockets when a browser or app needs an ongoing real-time connection with your server.

<br>

## 13. Practical example: payment webhook

Let's connect everything.

A customer places an order and pays through an external payment provider.

```text
Customer
   |
   v
Your Checkout API
   |
   | Create payment
   v
Payment Provider
   |
   | Customer completes payment
   v
Payment Provider
   |
   | POST PaymentCompleted
   v
Your Webhook Endpoint
   |
   +---- Verify signature
   |
   +---- Check event ID
   |
   +---- Store event
   |
   +---- Return success
              |
              v
        Background Worker
              |
              +---- Verify payment/order state
              |
              +---- Mark order paid
              |
              +---- Trigger confirmation
              |
              v
          Order Database
```

A safe simplified flow:

1. Your checkout API creates a payment with the provider.
2. The customer completes payment.
3. The provider sends `PaymentCompleted` to your webhook endpoint.
4. Your endpoint verifies the signature.
5. Your endpoint checks the event ID for duplicates.
6. Your application durably stores or queues the event.
7. The endpoint returns the response expected by the provider.
8. A worker processes the event.
9. The worker validates the payment details and updates the order.
10. The system triggers the next business action, such as sending a confirmation.

**Important:** The webhook is evidence that the provider reports a payment event. Your application must still validate the provider, payment ID, amount, currency, merchant account, and allowed order-state transition. Use the provider's recommended verification flow.

<br>

## 14. Common webhook mistakes

| Mistake | Why it is dangerous | Better approach |
|---|---|---|
| Trusting the request without signature verification | Attackers may send fake events | Verify signatures |
| Processing the same event repeatedly | Duplicate business effects | Deduplicate using event IDs |
| Doing lengthy work before responding | Provider may time out and retry | Durably accept, then process asynchronously |
| Returning success before storing the event | Event may be lost after acknowledgement | Store or enqueue before success |
| Assuming events arrive in order | State may move backward incorrectly | Validate state transitions and ordering |
| Logging secrets or full sensitive payloads | Sensitive information may leak | Redact logs and protect secrets |
| Ignoring failed deliveries | Business updates may never happen | Monitor failures and provide safe replay |

<br>

## 15. Interview questions and answers

### Q1. What is a webhook?

A webhook is an HTTP request sent by one application to another when a specified event occurs.

### Q2. What is the difference between polling and webhooks?

With polling, your application repeatedly asks for updates. With webhooks, another application sends an update when an event occurs.

### Q3. What is a webhook endpoint?

An HTTP endpoint in your application that receives webhook requests.

### Q4. Why do webhook providers retry requests?

The receiver may be unavailable, time out, or return an unsuccessful response. Retrying gives the receiver another opportunity to accept the event.

### Q5. Why must webhook handlers be idempotent?

The same event may be delivered more than once. Idempotency prevents duplicate business effects.

### Q6. How can you verify a webhook is genuine?

Use the provider's documented signature-verification or authentication mechanism, and validate the event's expected context.

### Q7. Why should webhook endpoints use HTTPS?

HTTPS encrypts the request while it travels over the network and helps protect the integrity and confidentiality of the connection.

### Q8. Why should a webhook endpoint avoid lengthy processing?

Long processing can cause provider timeouts and duplicate delivery. It is often better to durably store or enqueue the event and process it asynchronously.

### Q9. Is it safe to return success before saving the event?

No. If the event is not durably accepted and the application crashes, the provider may believe delivery succeeded while your system has lost the event.

### Q10. What is a webhook replay?

It is sending or processing an event again, often to recover from a delivery or processing failure. Replays must be safe against duplicate effects.

### Q11. What if webhook events arrive out of order?

Validate state transitions, use provider sequence or version information when available, and retrieve the latest state when necessary.

### Q12. What is the difference between a webhook and a message queue?

A webhook is an HTTP notification between applications. A message queue stores and delivers messages through a broker. A webhook receiver can enqueue incoming events for internal processing.

### Q13. When might polling be better than webhooks?

When the provider does not support webhooks, updates are infrequent, or the client needs to control when it checks.

### Q14. What is the difference between webhooks and WebSockets?

Webhooks are usually server-to-server HTTP notifications. WebSockets provide a persistent, two-way connection, often between a client and server.

### Q15. What should you monitor in a webhook system?

Delivery success and failure rates, endpoint latency, retry counts, duplicate events, processing backlog, dead-letter events, and the age of the oldest unprocessed event.

<br>

## 16. Exercises

Try answering each question before reading the suggested answer.

### Exercise 1

A payment provider supports webhooks. Explain how your application can learn that a payment succeeded without repeatedly asking the provider.

**Suggested answer:** Register a webhook URL with the provider. When payment succeeds, the provider sends an HTTP request to that endpoint. The application verifies and safely processes the event.

### Exercise 2

Why is it dangerous to trust a request just because it contains `"event_type": "PaymentCompleted"`?

**Suggested answer:** Anyone may be able to send a request to a public endpoint. The application must verify the provider's signature and validate payment details and order state.

### Exercise 3

Your endpoint processes a payment webhook, but the response is lost. The provider sends the same event again. What should your application do?

**Suggested answer:** Recognize the event ID as already processed and avoid repeating the business effect. Return the appropriate successful response according to the provider's rules.

### Exercise 4

A webhook handler takes 40 seconds to generate a report. Why could this be a problem?

**Suggested answer:** The provider may time out and retry the event. The endpoint should durably enqueue the work and return promptly, while a worker generates the report.

### Exercise 5

Your endpoint returns HTTP 200 before saving the webhook event. The application crashes immediately afterward. What could happen?

**Suggested answer:** The provider may consider the event delivered, but your application may have lost it. Store or enqueue the event durably before returning success.

### Exercise 6

A provider sends `PaymentRefunded` before a delayed `PaymentCaptured` event arrives. What should your application consider?

**Suggested answer:** It should not blindly apply events in arrival order. Validate the payment state transition, use provider ordering information if available, and retrieve current payment state when necessary.

### Exercise 7

Explain the difference between a webhook and a message queue.

**Suggested answer:** A webhook is an HTTP request sent to a receiver when an event occurs. A message queue is a broker-based mechanism for storing and delivering messages. A webhook endpoint can put incoming events into an internal queue.

### Exercise 8

List four things you would monitor in a production webhook system.

**Suggested answer:** Delivery failures, endpoint latency, retry counts, duplicate events, processing backlog, and dead-letter events are all useful signals.

<br>

## 17. Final summary

Remember these key ideas:

1. A webhook is an HTTP request sent when an event occurs.
2. Polling asks repeatedly; a webhook sends an update when something happens.
3. A webhook endpoint receives the request.
4. Delivery can fail, so providers may retry.
5. Duplicate delivery is normal enough that handlers must be idempotent.
6. Verify webhook signatures using the provider's documented method.
7. Use HTTPS and protect webhook secrets.
8. Durably store or enqueue an event before returning success.
9. Process lengthy business logic asynchronously.
10. Do not assume webhook events arrive in order.
11. Validate payment details and allowed state transitions.
12. A webhook can feed an internal message queue for reliable processing.

<br>

## 18. Readiness checklist

You are ready to move on when you can explain these ideas in your own words:

- [ ] What a webhook is.
- [ ] The difference between polling and webhooks.
- [ ] What a webhook endpoint does.
- [ ] How a provider sends a webhook.
- [ ] Why webhook delivery may be retried.
- [ ] Why duplicate events require idempotency.
- [ ] How signature verification protects an endpoint.
- [ ] Why HTTPS and secret management matter.
- [ ] Why events should be durably stored before returning success.
- [ ] Why long processing is often moved to a worker.
- [ ] How to handle out-of-order events.
- [ ] The difference between webhooks, message queues, and WebSockets.

**Next lesson:** Module 5 — API Protection and Security. Lesson 19: Rate Limiting and Throttling. We will learn how to protect APIs from excessive traffic and keep services responsive under load.
