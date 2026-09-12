
# Event-Driven Architecture & Kafka - Simple Guide

## What is Event-Driven Architecture?

Event-Driven Architecture is a way where different services talk to each other by sharing **events** instead of directly calling each other.

### Simple Comparison

**Without Events (Direct Calling):**

```
Service A → Direct Call → Service B → Direct Call → Service C
```

Service A has to know about Service B, and Service B has to know about Service C.

**With Events (Event-Driven):**

```
Service A → Event → Message Broker → Service B consumes
                  ↓                   Service C consumes
                  Event Storage       Service D consumes
```

Service A just announces "Something happened!" and doesn't care who listens.

---

## Key Components

### 1. **Producer**

The service that **creates and sends events**.

**Example:**

- Order Service creates an order → sends "OrderCreated" event
- User Service creates a user → sends "UserCreated" event

### 2. **Consumer**

The service that **listens and processes events**.

**Example:**

- Payment Service listens to "OrderCreated" event → processes payment
- Notification Service listens to events → sends email/SMS
- Inventory Service listens to "OrderCreated" → reduces stock

### 3. **Broker**

A **middleman** that stores and delivers events between producers and consumers.

**Example:**

- Kafka (most popular)
- RabbitMQ (another option)

The broker acts like a **post office**:

- Producer posts a letter (event)
- Broker stores it in the mailbox (message broker)
- Consumers pick up their mail (consume events)

---

## Events & Topics

An **Event** is just a message saying "something happened."

**Example Events:**

- "OrderCreated"
- "PaymentCompleted"
- "UserRegistered"
- "InventoryLow"

### Topics (Categories)

Topics organize events into different categories, like email folders.

**Example Topics in Kafka:**

```
order-events      → Contains all order-related events
payment-events    → Contains all payment-related events
user-events       → Contains all user-related events
shipping-events   → Contains all shipping-related events
notification-events → Contains all notification-related events
```

When Order Service creates an order, it publishes "OrderCreated" event to the `order-events` topic.

---

## Kafka vs RabbitMQ

Both are **message brokers**, but:

| Feature     | Kafka                       | RabbitMQ                  |
| ----------- | --------------------------- | ------------------------- |
| Speed       | Very fast                   | Moderate                  |
| Best For    | Big data, high volume       | Smaller systems           |
| Storage     | Stores events for long time | Deletes after consumption |
| Scalability | Highly scalable             | Good scalability          |

**For this guide:** We'll focus on Kafka.

---

## Real-World Example: E-Commerce Order (Amazon/Flipkart Style)

### The Problem (Without Kafka)

Customer clicks **"Place Order"**

Without Kafka, Order Service would directly call everyone:

```
Order Service
    ├── Call Payment Service
    ├── Call Inventory Service
    ├── Call Notification Service
    ├── Call Shipping Service
    └── Call Analytics Service
```

**Issues:**

1. **Tight Coupling** - Order Service must know every other service's API
2. **Dependency Chain** - If Payment Service is slow, entire order is slow
3. **Scalability Problem** - During sale (flash deal), 1000 orders arrive at once
   - Order Service calls Payment 1000 times
   - Payment Service calls Inventory 1000 times
   - Everything gets overloaded 🔴

---

### The Solution (With Kafka)

Order Service just announces: **"Order has been created!"**

```
Order Service
       |
       | "OrderCreated" event
       |
       ↓
    ┌─────────────────────────────────────────┐
    │         KAFKA BROKER                    │
    │  (Stores events safely)                 │
    └─────────────────────────────────────────┘
       |
       ├──→ Payment Service (consumes event)
       ├──→ Inventory Service (consumes event)
       ├──→ Shipping Service (consumes event)
       ├──→ Notification Service (consumes event)
       └──→ Analytics Service (consumes event)
```

**Benefits:**

1. **Loose Coupling** - Order Service doesn't know about Payment/Inventory/etc.
2. **Independent Processing** - Each service processes at its own speed
3. **Scalability** - Kafka absorbs all 1000 orders and queues them
4. **Asynchronous** - Order Service doesn't wait for responses (super fast!)

---

## Step-by-Step Flow

### When Customer Places an Order:

```
1. Customer clicks "Place Order"
   ↓
2. Order Service saves order to database
   ↓
3. Order Service publishes "OrderCreated" event to Kafka
   ↓
4. Kafka stores the event in "order-events" topic
   ↓
5. Services consume the event:
   - Payment Service: Processes payment
   - Inventory Service: Reduces stock
   - Shipping Service: Prepares shipment
   - Notification Service: Sends email/SMS
   - Analytics Service: Records metrics
```

### All happen **independently and asynchronously**!

---

## Key Advantages

| Advantage             | Explanation                                         |
| --------------------- | --------------------------------------------------- |
| **Decoupling**  | Services don't depend on each other                 |
| **Scalability** | Can handle massive volume of events                 |
| **Flexibility** | Easy to add new consumers without changing producer |
| **Resilience**  | If one service is down, others still process events |
| **Speed**       | Asynchronous = super fast                           |
| **Reliability** | Kafka stores events - no data loss                  |

---

## Communication Comparison

### Synchronous (Direct Calling) - Slow ❌

```
Request → Waits → Response → Waits → Response → Waits
```

### Asynchronous (Event-Driven) - Fast ✅

```
Event Published → Service doesn't wait → Consumers process independently
```

---

## Real-World Timeline

**Order placed at 3:00 PM (Diwali sale, 10,000 orders/minute)**

### Without Kafka:

- 3:00:00 - Order 1 → Payment slow (100 orders in queue)
- 3:02:45 - Order 1 finally completes 😭

### With Kafka:

- 3:00:00 - Order 1 published to Kafka (instant!)
- 3:00:01 - Payment Service processes Order 1
- 3:00:02 - Inventory Service processes Order 1
- 3:00:03 - Notification sent to customer

All 10,000 orders processed smoothly! ✅

---

---

# Testing Strategies for Event-Driven Architecture (SDET Side)

As an SDET, testing event-driven systems is different from regular API/E2E testing. You need to verify the **entire event flow** from producer to consumer.

---

## 1. Producer Testing

### What is Producer Testing?

Verify that when a **business action happens**, the producer service **publishes the event correctly** to Kafka.

### Step-by-Step Approach

#### Step 1: Trigger the Business Action

Perform the action via UI or API that should create an event.

**Example:**

```
Action: Create an order via API
POST /api/orders
Body: {
  "customerId": 101,
  "items": [...],
  "amount": 500
}
```

#### Step 2: Verify Event is Published

Check if the event appeared in Kafka (using Kafka UI, Admin tools, or scripts).

**Example:**

```
Expected Event: OrderCreated
Check: Did it appear in Kafka? ✓ Yes / ✗ No
```

#### Step 3: Verify Correct Topic

Make sure the event went to the **right topic**, not a random one.

**Example:**

```
✓ Correct: OrderCreated event → "order-events" topic
✗ Wrong: OrderCreated event → "payment-events" topic
```

#### Step 4: Verify Event Format & Data

Check that the event **payload contains correct data** in the **expected format**.

**Example:**

```
Expected Format: JSON

Event Payload:
{
  "eventId": "evt-12345",
  "eventType": "OrderCreated",
  "orderId": 12345,
  "customerId": 101,
  "amount": 500,
  "timestamp": "2024-01-15T10:30:00Z"
}

Verify:
✓ Format is JSON
✓ Required fields present (orderId, customerId, amount)
✓ Data types correct (orderId is number, not string)
✓ Values match what we sent
```

#### Step 5: Verify Event Headers & Metadata

Check important details like event key, headers, serialization format.

**Example:**

```
Event Key: orderId-12345 (important for partitioning)
Headers:
  - schema-version: 1.0
  - source: order-service
  - correlation-id: xyz-789

Serialization: Avro/JSON
```

### Interview Answer for Producer Testing

> "I perform the business action via UI or API (e.g., create an order). Then I verify that the producer service published the event correctly by:
>
> 1. Checking if the event appeared in the correct Kafka topic
> 2. Verifying the event payload is in expected format (JSON/Avro)
> 3. Validating all required fields have correct data
> 4. Checking event headers and metadata
>
> For serialization specifically: I verify that the event is correctly converted into the expected message format (JSON/Avro) and that all required fields and values are correct."

---

## 2. Consumer Testing

### What is Consumer Testing?

Verify that when an **event is published**, the consumer service **receives, processes, and handles it correctly**.

### Step-by-Step Approach

#### Step 1: Publish Test Event to Topic

Manually publish an event to Kafka (using test tools, scripts, or Kafka Admin).

**Example:**

```
Publish to: "order-events" topic

Event:
{
  "eventType": "OrderCreated",
  "orderId": 12345,
  "customerId": 101,
  "amount": 500
}
```

#### Step 2: Verify Consumer Receives Event

Check that the consumer service picked up the event from Kafka.

**Example:**

```
Consumer: Payment Service
Verify: Did Payment Service receive the OrderCreated event? ✓ Yes
```

#### Step 3: Verify Expected Business Action

After consuming, verify that the **consumer performed the right action**.

**Example:**

```
Event: OrderCreated (orderId: 12345, amount: 500)
Expected Action: Payment Service should create a payment record

Verify: Did Payment Service create payment record for orderId 12345? ✓ Yes
```

#### Step 4: Verify Database/Downstream Changes

Check that the **database or other systems** were updated correctly.

**Example:**

```
After Payment Service consumes OrderCreated:

Query: SELECT * FROM payments WHERE order_id = 12345

Result:
{
  "payment_id": 501,
  "order_id": 12345,
  "amount": 500,
  "status": "PROCESSING"
}

Verify: ✓ Payment record created correctly
        ✓ Amount matches event
        ✓ Status is correct
```

#### Step 5: Verify Invalid Event Handling

Test what happens when **bad or incomplete events** are published.

**Example - Missing Required Field:**

```
Bad Event:
{
  "eventType": "OrderCreated",
  "orderId": 12345
  // Missing customerId and amount
}

Verify:
✓ Consumer rejects the event (doesn't crash)
✓ Error logged properly
✓ Event moved to Dead Letter Queue (DLQ) if configured
✗ Don't want: Consumer silently ignores it
```

#### Step 6: Verify Duplicate Handling (Idempotency)

Publish the **same event twice** and verify no duplicates are created.

**Example:**

```
Action: Publish OrderCreated (orderId: 12345) twice

First Time: Payment record created
Second Time: Same payment record already exists, no duplicate created

Verify:
SELECT COUNT(*) FROM payments WHERE order_id = 12345
Result: 1 (not 2!)

This is called Idempotency - same action, same result, no duplicates.
```

#### Step 7: Verify Failure & Retry Logic

Test what happens when consumer **fails during processing**.

**Example:**

```
Scenario: Payment Service database is down

Event: OrderCreated published
Consumer tries to process: Database connection fails
Expected behavior:
✓ Event is NOT acknowledged to Kafka
✓ Event stays in queue
✓ Consumer retries automatically
✓ Event eventually gets processed when DB is back up
✗ Don't want: Event lost or consumer crashes permanently
```

### Failure Handling Strategies

```
If Consumer Fails:
  ├─ Retry (3-5 times) → If still fails
  ├─ Move to Dead Letter Queue (DLQ) → Manual review later
  └─ Alert team → So they can fix it
```

### Interview Answer for Consumer Testing

> "I publish a test event to the Kafka topic and verify the consumer processes it correctly by:
>
> 1. Checking if the consumer received the event
> 2. Verifying the expected business action was performed (e.g., payment record created)
> 3. Validating database changes match the event data
> 4. Testing invalid event scenarios and verifying proper error handling
> 5. Testing duplicate events to ensure idempotency (no duplicate records)
> 6. Testing failure scenarios and verifying retry/DLQ handling
>
> This ensures the consumer is robust, reliable, and handles all edge cases properly."

---

## Common Challenges in Event-Driven Testing

| Challenge                        | Problem                                                           | Solution                                            |
| -------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------- |
| **Event Publishing Delay** | Event publishes late → Consumer triggered late → Cascade delays | Monitor event timestamps, set SLAs, test under load |
| **Duplicate Events**       | Same event processed twice → Duplicate records                   | Implement idempotent handlers, use event IDs        |
| **Lost Events**            | Events not reaching consumer → No action taken                   | Verify Kafka retention policy, check consumer lag   |
| **Slow Consumers**         | Consumer can't keep up with events → Queue backs up              | Monitor consumer lag, scale consumers               |
| **Serialization Failures** | Invalid message format → Consumer crashes                        | Test schema validation, use schema registry         |
| **Missing Events**         | Event published but consumer never gets it                        | Check topic configuration, consumer group settings  |
| **Out of Order Events**    | Events processed in wrong sequence → Wrong state                 | Use event ordering/partitioning keys                |

---

## Testing Tools & Commands

### Verify Event in Kafka (using Kafka Admin/UI)

```bash
# List topics
kafka-topics --list

# Check topic content
kafka-console-consumer --topic order-events --from-beginning

# Check consumer lag
kafka-consumer-groups --describe --group payment-service

# Publish test event
kafka-console-producer --topic order-events
```

### Check Consumer Lag (important!)

```
Consumer Lag = Events produced - Events consumed

High Lag = Consumer is slow/behind
Low Lag = Consumer is keeping up ✓
```

---

## Testing Checklist for Event-Driven Systems

### Producer Testing Checklist

- [ ] Event published after business action
- [ ] Event in correct topic
- [ ] Event payload has correct format (JSON/Avro)
- [ ] All required fields present
- [ ] Data types correct
- [ ] Headers and metadata correct
- [ ] Serialization working properly

### Consumer Testing Checklist

- [ ] Consumer receives event from topic
- [ ] Business action performed correctly
- [ ] Database updated as expected
- [ ] Invalid events rejected properly
- [ ] No duplicates created (idempotency)
- [ ] Failures trigger retry logic
- [ ] Dead Letter Queue working for failed events
- [ ] Consumer lag monitored

---

## Summary

**Event-Driven Testing ≠ API Testing**

Instead of just calling endpoints, you must:

1. **Publish events** to Kafka
2. **Verify processing** by consumers
3. **Check database changes**
4. **Test edge cases** (duplicates, failures, invalid data)
5. **Monitor performance** (lag, delays, throughput)

This ensures your entire event pipeline is **reliable, scalable, and resilient**. ✅
