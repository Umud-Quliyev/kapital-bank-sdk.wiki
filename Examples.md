# Examples

This page contains real-world integration examples using the SDK.

Examples are intentionally simplified to demonstrate common usage patterns.

---

# Express.js

Create a payment endpoint.

```ts
import express from "express";
import { KapitalBank } from "kapital-bank-sdk";

const app = express();

const kb = KapitalBank.fromEnv();

app.post("/checkout", async (req, res) => {
  const payment =
    await kb.createHostedPayment({
      amount: "10",
      description: "Order",
    });

  res.json({
    paymentUrl: payment.paymentUrl,
  });
});

app.listen(3000);
```

---

# Express.js Webhook

```ts
app.post(
  "/webhook",
  express.raw({
    type: "application/json",
  }),
  async (req, res) => {

    const rawBody =
      req.body.toString();

    const signature =
      req.headers["x-signature"];

    const verified =
      kb.verifyWebhookSignature(
        rawBody,
        signature,
        process.env.KAPITALBANK_WEBHOOK_SECRET!
      );

    if (!verified.valid) {
      return res.sendStatus(401);
    }

    const payload =
      kb.parseWebhookPayload(rawBody);

    await kb.handleWebhook(payload, {
      onPaymentPaid: async (order) => {
        console.log(order.id);
      },
    });

    res.sendStatus(200);
  }
);
```

---

# Next.js Route Handler

```ts
import { KapitalBank } from "kapital-bank-sdk";

const kb = KapitalBank.fromEnv();

export async function POST() {
  const payment =
    await kb.createHostedPayment({
      amount: "10",
      description: "Next.js Order",
    });

  return Response.json({
    paymentUrl: payment.paymentUrl,
  });
}
```

---

# NestJS Service

```ts
@Injectable()
export class PaymentsService {

  private kb =
    KapitalBank.fromEnv();

  async createPayment() {
    return this.kb.createHostedPayment({
      amount: "10",
      description: "NestJS Order",
    });
  }
}
```

---

# Telegram Bot

```ts
kb.on(
  "payment:paid",
  async (order) => {

    await bot.sendMessage(
      ADMIN_CHAT_ID,
      `Payment ${order.id} paid`
    );

  }
);
```

---

# Discord Bot

```ts
kb.on(
  "payment:paid",
  async (order) => {

    await webhook.send(
      `Payment ${order.id} paid`
    );

  }
);
```

---

# Google Pay

```ts
const googlePayBlock =
  encodeGooglePayToken(
    tokenJson
  );

const result =
  await kb.payWithGooglePay({
    amount: "10",
    description: "Google Pay",
    googlePayBlock,
  });
```

---

# Payment Monitoring

```ts
const result =
  await kb.waitForPayment(
    order.id,
    {
      password:
        order.password,
    }
  );

console.log(
  result.status
);
```

---

# Recurring Payments

```ts
const order =
  await kb.createOrder({
    typeRid: "Order_REC",
    amount: "10",
    description: "Subscription",
  });

await kb.setSourceToken(
  order.id,
  order.password,
  {
    storedId: 5125,
  }
);

await kb.executeTransaction(
  order.id,
  {
    phase: "Single",
    conditions: {
      cofUsage:
        "Recurring",
    },
  }
);
```

---

# Card Transfer (OCT)

```ts
const result =
  await kb.transferToCard({
    amount: "10",
    pan: "4169741330151778",
  });

console.log(result);
```

---

# Health Check

```ts
const health =
  await kb.healthCheck();

if (!health.healthy) {
  console.error(
    "Kapital Bank API unavailable"
  );
}
```

---

# Monitoring Dashboard

```ts
const metrics =
  kb.getMonitoringMetrics();

console.log({
  requests:
    metrics.totalRequests,

  successRate:
    metrics.successRate,

  latency:
    metrics.averageLatency,
});
```

---

# n8n Workflow

Typical flow:

```text
Webhook Trigger
      ↓
Create Order
      ↓
Generate Payment URL
      ↓
Send To Customer
      ↓
Wait For Payment
      ↓
Notify Telegram
```

---

# Recommended Example Order

For most developers:

1. Express.js
2. Hosted Payment Page
3. Payment Monitoring
4. Webhooks
5. Google Pay
6. Production Deployment

---

## Related Pages

* Quick Start
* Hosted Payment Page
* Google Pay
* Webhooks
* Production Deployment
