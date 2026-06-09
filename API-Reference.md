# KapitalBank Class

The `KapitalBank` class is the main entry point of the SDK.

All payment operations, monitoring utilities, webhooks, notifications, and integrations are accessed through this class.

---

## Import

```ts
import { KapitalBank } from "kapital-bank-sdk";
```

---

## Constructor

```ts
const kb = new KapitalBank({
  username: "TerminalSys/kapital",
  password: "kapital123",
  environment: "test"
});
```

---

## Constructor Options

```ts
interface KapitalBankConfig {
  username: string;
  password: string;

  environment?: "test" | "production";

  timeout?: number;

  defaults?: {
    currency?: string;
    language?: string;
    hppRedirectUrl?: string;
    orderType?: string;
    googlePayOrderType?: string;
  };

  webhook?: WebhookConfig;
  telegram?: TelegramConfig;
  discord?: DiscordConfig;
  retry?: RetryConfig;
}
```

---

## Static Methods

### fromEnv()

Create an SDK instance using environment variables.

```ts
const kb = KapitalBank.fromEnv();
```

Equivalent to:

```ts
const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!,
  environment: "test"
});
```

---

## Order Methods

### createOrder()

Create a new order.

```ts
await kb.createOrder({
  amount: "10",
  description: "Order"
});
```

---

### getOrder()

Retrieve order details.

```ts
await kb.getOrder(orderId);
```

With password:

```ts
await kb.getOrder(orderId, {
  password: order.password
});
```

---

### createHostedPayment()

Create an HPP session.

```ts
const payment =
  await kb.createHostedPayment({
    amount: "10",
    description: "Order"
  });
```

Returns:

```ts
{
  orderId: number;
  password: string;
  paymentUrl: string;
  order: Order;
}
```

---

### restoreOrder()

Resume an unfinished payment.

```ts
await kb.restoreOrder(
  orderId,
  password
);
```

---

## Google Pay Methods

### createGooglePayOrder()

```ts
await kb.createGooglePayOrder({
  amount: "10",
  description: "Google Pay"
});
```

---

### setGooglePayToken()

```ts
await kb.setGooglePayToken(
  order.id,
  order.password,
  {
    googlePayBlock
  }
);
```

---

### payWithGooglePay()

```ts
await kb.payWithGooglePay({
  amount: "10",
  description: "Payment",
  googlePayBlock
});
```

---

## Transaction Methods

### executeTransaction()

```ts
await kb.executeTransaction(
  order.id,
  {
    phase: "Single"
  }
);
```

---

### refund()

```ts
await kb.refund(
  order.id,
  {
    amount: "10",
    type: "Refund"
  }
);
```

---

### reverse()

```ts
await kb.reverse(
  order.id,
  {
    voidKind: "Full"
  }
);
```

---

## Token Methods

### setSourceToken()

```ts
await kb.setSourceToken(
  order.id,
  order.password,
  {
    storedId: 5125
  }
);
```

---

### setDestinationToken()

```ts
await kb.setDestinationToken(
  order.id,
  order.password,
  {
    pan: "4169..."
  }
);
```

---

## Monitoring Methods

### waitForPayment()

```ts
await kb.waitForPayment(
  order.id,
  {
    password: order.password
  }
);
```

---

### waitForStatus()

```ts
await kb.waitForStatus(
  order.id,
  "FullyPaid"
);
```

---

### watchOrder()

```ts
await kb.watchOrder(
  order.id
);
```

---

## Webhook Methods

### verifyWebhookSignature()

```ts
kb.verifyWebhookSignature(
  rawBody,
  signature,
  secret
);
```

---

### parseWebhookPayload()

```ts
kb.parseWebhookPayload(
  rawBody
);
```

---

### handleWebhook()

```ts
await kb.handleWebhook(
  payload,
  handlers
);
```

---

## Monitoring & Health

### healthCheck()

```ts
await kb.healthCheck();
```

---

### healthCheckWithTimeout()

```ts
await kb.healthCheckWithTimeout(
  5000
);
```

---

### getMonitoringMetrics()

```ts
kb.getMonitoringMetrics();
```

---

### clearMonitoringMetrics()

```ts
kb.clearMonitoringMetrics();
```

---

## Utility Methods

### request()

Low-level API access.

```ts
await kb.request(
  "GET",
  `/order/${orderId}`
);
```

Useful when Kapital Bank introduces new endpoints before SDK support is added.

---

## Events

The class extends Node.js EventEmitter.

Supported events:

```text
order:created
payment:created
payment:status
payment:paid
payment:declined
payment:expired
payment:refunded
payment:reversed
```

Example:

```ts
kb.on(
  "payment:paid",
  (order) => {
    console.log(order.id);
  }
);
```

---

## Related Pages

* Orders
* Google Pay
* Monitoring Methods
* Events
* Errors
* Utilities
* Types
