# Webhooks

Webhooks allow your application to receive real-time payment updates from Kapital Bank.

Instead of continuously polling order status, your server can react immediately when payment events occur.

---

## Why Use Webhooks?

Polling:

```text
Application
      ↓
Check Status
      ↓
Check Status
      ↓
Check Status
```

Webhook:

```text
Payment Completed
      ↓
Kapital Bank
      ↓
Webhook Request
      ↓
Your Server
```

Benefits:

* Faster updates
* Lower API usage
* Better scalability
* Real-time notifications

---

## Configure SDK

```ts
import { KapitalBank } from "kapital-bank-sdk";

const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!,
  environment: "production",

  webhook: {
    secret: process.env.WEBHOOK_SECRET!,
    allowedIps: [
      "195.20.100.1",
      "195.20.100.2"
    ]
  }
});
```

---

## Verify Signature

Always verify webhook signatures.

```ts
const result =
  kb.verifyWebhookSignature(
    rawBody,
    signature,
    process.env.WEBHOOK_SECRET!
  );

if (!result.valid) {
  throw new Error(
    "Invalid webhook signature"
  );
}
```

---

## Parse Payload

```ts
const payload =
  kb.parseWebhookPayload(
    rawBody
  );

console.log(payload);
```

---

## Handle Events

```ts
await kb.handleWebhook(
  payload,
  {
    onPaymentPaid:
      async (order) => {
        console.log(
          "Payment completed"
        );
      },

    onPaymentDeclined:
      async (order) => {
        console.log(
          "Payment declined"
        );
      },

    onPaymentExpired:
      async (order) => {
        console.log(
          "Payment expired"
        );
      }
  }
);
```

---

## Express Example

```ts
import express from "express";

app.post(
  "/webhook",
  express.raw({
    type: "application/json"
  }),
  async (req, res) => {

    const rawBody =
      req.body.toString();

    const signature =
      req.headers[
        "x-signature"
      ];

    const verification =
      kb.verifyWebhookSignature(
        rawBody,
        signature,
        process.env.WEBHOOK_SECRET!
      );

    if (!verification.valid) {
      return res
        .status(401)
        .send("Invalid signature");
    }

    const payload =
      kb.parseWebhookPayload(
        rawBody
      );

    await kb.handleWebhook(
      payload,
      {
        onPaymentPaid:
          async (order) => {
            console.log(
              order.id
            );
          }
      }
    );

    res.sendStatus(200);
  }
);
```

---

## IP Filtering

Restrict webhook access to trusted IP addresses.

```ts
webhook: {
  secret: "...",

  allowedIps: [
    "195.20.100.1",
    "195.20.100.2"
  ]
}
```

If configured, requests from unknown IPs are rejected automatically.

---

## Security Features

### HMAC-SHA256 Verification

Protects against forged requests.

```text
Incoming Request
      ↓
Verify Signature
      ↓
Accept / Reject
```

---

### Timing-Safe Comparison

Prevents timing attacks during signature validation.

---

### JSON Validation

Malformed payloads are rejected automatically.

---

### Password-Based Verification

Recommended when validating order ownership.

---

## Typical Flow

```text
Customer Pays
      ↓
Kapital Bank
      ↓
Webhook Sent
      ↓
Verify Signature
      ↓
Parse Payload
      ↓
Handle Event
      ↓
Update Database
      ↓
Send Notification
```

---

## Best Practices

* Always verify signatures
* Enable IP filtering
* Store webhook secrets in environment variables
* Return HTTP 200 quickly
* Process heavy work asynchronously
* Log failed verification attempts

---

## Troubleshooting

### Invalid Signature

Check:

* Secret value
* Raw request body
* Signature header

---

### Webhook Not Triggered

Check:

* Public endpoint accessibility
* Firewall rules
* HTTPS configuration

---

## Related Pages

* Telegram Notifications
* Discord Notifications
* Monitoring
* Production Deployment
