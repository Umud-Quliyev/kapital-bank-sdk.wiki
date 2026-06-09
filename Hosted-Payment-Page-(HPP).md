# Hosted Payment Page (HPP)

Hosted Payment Page (HPP) is the easiest way to accept card payments with Kapital Bank.

The SDK creates an order and generates a payment URL that customers can open to complete payment securely.

---

## Create Hosted Payment

```ts
import { KapitalBank } from "kapital-bank-sdk";

const kb = KapitalBank.fromEnv();

const session = await kb.createHostedPayment({
  amount: "10",
  description: "Order Payment",
});

console.log(session.paymentUrl);
```

Response:

```ts
{
  orderId: 123456,
  password: "******",
  paymentUrl: "https://..."
}
```

---

## Redirect Customer

After creating the session, redirect the customer to the generated URL.

```ts
res.redirect(session.paymentUrl);
```

Or return it to your frontend:

```ts
res.json({
  paymentUrl: session.paymentUrl,
});
```

---

## Monitor Payment Status

```ts
const result = await kb.waitForPayment(session.orderId, {
  password: session.password,
});

console.log(result.status);
```

---

## Build Payment URL Manually

If you create an order manually:

```ts
const order = await kb.createOrder({
  amount: "10",
  description: "Order",
});
```

Generate the URL:

```ts
import { getPaymentUrl } from "kapital-bank-sdk";

const paymentUrl = getPaymentUrl(order);
```

---

## Restore Existing Payment

If the customer closes the page before paying:

```ts
const session = await kb.restoreOrder(
  orderId,
  password
);

console.log(session.paymentUrl);
```

This allows customers to continue the payment process.

---

## Check If Order Can Be Restored

```ts
import { isPreparing } from "kapital-bank-sdk";

const order = await kb.getOrder(orderId, {
  password,
});

if (isPreparing(order)) {
  const session = await kb.restoreOrder(
    orderId,
    password
  );
}
```

Only orders in `Preparing` status can be restored.

---

## Typical HPP Flow

```text
Customer Clicks Pay
        ↓
createHostedPayment()
        ↓
Receive Payment URL
        ↓
Redirect Customer
        ↓
Customer Completes Payment
        ↓
waitForPayment()
        ↓
FullyPaid / Declined / Expired
```

---

## Example Express Route

```ts
app.post("/checkout", async (req, res) => {
  const payment = await kb.createHostedPayment({
    amount: "25",
    description: "Order #123",
  });

  res.json({
    paymentUrl: payment.paymentUrl,
  });
});
```

---

## Best Practices

* Store `orderId`
* Store `password`
* Use `waitForPayment()` or webhooks
* Allow users to resume unfinished payments
* Never expose API credentials to the frontend

---

## Related Pages

* Payment Monitoring
* Restore Order
* Webhooks
* Error Handling
