# FAQ

Frequently Asked Questions about Kapital Bank SDK.

---

# Installation

## Package installs successfully but TypeScript shows errors

Ensure your project uses:

```text
TypeScript 5+
Node.js 18+
```

Update dependencies:

```bash
npm update
```

---

## ESM or CommonJS?

The SDK supports both.

ESM:

```ts
import { KapitalBank } from "kapital-bank-sdk";
```

CommonJS:

```js
const { KapitalBank } =
  require("kapital-bank-sdk");
```

---

# Orders

## Why do I need both orderId and password?

Kapital Bank APIs often require both values.

Store:

```ts
{
  orderId,
  password
}
```

after creating an order.

---

## Can I restore an unfinished payment?

Yes.

```ts
await kb.restoreOrder(
  orderId,
  password
);
```

Only orders in:

```text
Preparing
```

status can be restored.

---

## Payment URL does not open

Verify:

* Correct environment
* Valid order
* Correct payment URL

Generate URLs using:

```ts
getPaymentUrl(order);
```

---

# Google Pay

## Google Pay returns InvalidToken

Verify token encoding:

```ts
const block =
  encodeGooglePayToken(
    tokenJson
  );
```

Do not send raw Google Pay JSON directly.

---

## Google Pay is not available

Your merchant account must be enabled by Kapital Bank.

Contact your curator or bank representative.

---

## Which order type should I use?

Recommended:

```text
GSMS
```

Use:

```text
GN3D
```

only if 3D Secure is required.

---

# Monitoring

## waitForPayment() never finishes

Possible reasons:

* Customer has not paid yet
* Order expired
* Wrong password

Check:

```ts
await kb.getOrder(
  orderId,
  {
    password
  }
);
```

---

## How do I increase monitoring timeout?

```ts
await kb.waitForPayment(
  orderId,
  {
    timeout: 600000
  }
);
```

---

# Webhooks

## Webhook requests are rejected

Verify:

* Signature
* Secret
* Raw request body

Example:

```ts
kb.verifyWebhookSignature(
  rawBody,
  signature,
  secret
);
```

---

## Webhook does not arrive

Check:

* HTTPS enabled
* Public endpoint
* Firewall rules

---

## Should I use webhooks or polling?

Recommended:

```text
Production → Webhooks
Development → Polling
```

Large applications should prefer webhooks.

---

# Notifications

## Telegram messages are not sent

Verify:

* Bot token
* Chat ID
* Bot permissions

---

## Discord notifications do not work

Verify:

* Webhook URL
* Server permissions

---

# Environment Variables

## fromEnv() throws an error

Verify required variables:

```env
KAPITALBANK_USERNAME=...
KAPITALBANK_PASSWORD=...
```

---

## Production requests still go to sandbox

Verify:

```env
KAPITALBANK_MODE=production
```

---

# Errors

## What does PmoDecline mean?

The payment was declined by the bank.

Common reasons:

* Insufficient funds
* Card restrictions
* Fraud rules

---

## What does InvalidOrderState mean?

The order cannot perform the requested action.

Examples:

* Already paid
* Already refunded
* Already expired

---

## What does OrderNotFound mean?

Possible reasons:

* Invalid order ID
* Wrong environment
* Deleted order

---

## What does WatchOrderTimeoutError mean?

The monitoring timeout was reached.

Increase:

```ts
timeout: 600000
```

or use webhooks.

---

# Production

## What should I monitor?

Recommended:

* Success rate
* Failed requests
* Latency
* Webhook activity
* Retry activity

---

## What should I store in the database?

Minimum:

```ts
{
  orderId,
  password,
  amount,
  status
}
```

---

## Is this SDK production ready?

Yes.

Recommended production features:

* HTTPS
* Monitoring
* Retry System
* Webhooks
* Notifications
* Secure environment variables

---

# Still Need Help?

Open an issue on GitHub:

```text
https://github.com/Umud-Quliyev/kapital-bank-sdk/issues
```

Before creating an issue include:

* SDK version
* Error message
* Reproduction steps
* Environment (test/production)
