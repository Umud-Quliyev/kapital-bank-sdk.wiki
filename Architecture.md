# Architecture

This document explains the high-level architecture of Kapital Bank SDK and typical payment flows.

Understanding these flows helps build reliable production integrations.

---

# SDK Overview

```text
Application
      ↓
Kapital Bank SDK
      ↓
Kapital Bank API
      ↓
Payment Processing
```

The SDK acts as a strongly-typed layer on top of the Kapital Bank Payment Gateway.

Responsibilities:

* Authentication
* Order Management
* Payment Processing
* Google Pay Integration
* Monitoring
* Webhooks
* Notifications
* Error Handling

---

# Hosted Payment Page Flow

The most common payment flow.

```text
Customer
      ↓
Frontend
      ↓
Backend
      ↓
createHostedPayment()
      ↓
Kapital Bank
      ↓
Payment URL
      ↓
Customer Pays
      ↓
Payment Completed
      ↓
Webhook / Monitoring
      ↓
Database Updated
```

---

## Sequence Diagram

```text
Customer      App      SDK      Kapital Bank

   │           │         │            │
   │ Pay       │         │            │
   ├──────────►│         │            │
   │           ├────────►│            │
   │           │         ├───────────►│
   │           │         │ Create     │
   │           │         │ Order      │
   │           │         ◄────────────┤
   │           ◄─────────┤
   │◄──────────┤ Payment URL
   │
   │ Complete Payment
   │
```

---

# Google Pay Flow

Google Pay uses a token-based architecture.

```text
Google Pay Button
      ↓
Google Wallet
      ↓
Payment Token
      ↓
Backend
      ↓
encodeGooglePayToken()
      ↓
setGooglePayToken()
      ↓
executeTransaction()
      ↓
Payment Complete
```

---

## Google Pay Sequence

```text
Customer
      ↓
Google Pay
      ↓
Token JSON
      ↓
Backend
      ↓
SDK
      ↓
Kapital Bank
      ↓
Transaction
```

---

# Monitoring Flow

Monitoring continuously checks payment status.

```text
waitForPayment()
      ↓
getOrder()
      ↓
Status Check
      ↓
Paid?
      ↓
No → Repeat
      ↓
Yes → Return Result
```

---

# Webhook Flow

Recommended for production systems.

```text
Customer Pays
      ↓
Kapital Bank
      ↓
Webhook Request
      ↓
Verify Signature
      ↓
Process Event
      ↓
Update Database
      ↓
Send Notifications
```

---

# Notification Flow

Telegram:

```text
Payment Event
      ↓
SDK Event
      ↓
Telegram API
      ↓
Message Delivered
```

Discord:

```text
Payment Event
      ↓
SDK Event
      ↓
Discord Webhook
      ↓
Notification Posted
```

---

# Retry Flow

```text
Request
      ↓
Failure
      ↓
Retry
      ↓
Retry
      ↓
Success
```

Exponential backoff:

```text
1s
2s
4s
8s
```

---

# Production Architecture

Small Project:

```text
Frontend
    ↓
Backend
    ↓
Kapital Bank
```

---

Medium Project:

```text
Frontend
    ↓
Load Balancer
    ↓
Application
    ↓
Database
    ↓
Kapital Bank
```

---

Large Project:

```text
Frontend
    ↓
Load Balancer
    ↓
API Cluster
    ↓
Message Queue
    ↓
Workers
    ↓
Database
    ↓
Kapital Bank
```

---

# Event System

The SDK extends EventEmitter.

```text
Payment Created
      ↓
order:created

Payment Started
      ↓
payment:created

Payment Success
      ↓
payment:paid

Payment Declined
      ↓
payment:declined
```

---

# Security Layers

```text
HTTPS
   ↓
Authentication
   ↓
Webhook Verification
   ↓
IP Filtering
   ↓
Order Validation
```

---

# Recommended Production Stack

```text
Node.js
Express / NestJS
PostgreSQL
Redis
Kapital Bank SDK
Telegram / Discord
```

---

# Design Goals

The SDK is designed around:

* Simplicity
* Type Safety
* Reliability
* Production Readiness
* Developer Experience

---

## Related Pages

* Production Deployment
* Webhooks
* Monitoring
* Security Best Practices
* Examples
