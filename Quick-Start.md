# Quick Start

This guide shows the fastest way to create a payment and redirect a customer to Kapital Bank Hosted Payment Page.

---

## Initialize SDK

```ts
import { KapitalBank } from "kapital-bank-sdk";

const kb = new KapitalBank({
  username: "TerminalSys/kapital",
  password: "kapital123",
  environment: "test",
});
```

---

## Create Payment

```ts
const session = await kb.createHostedPayment({
  amount: "10",
  description: "Test Payment",
});

console.log(session.paymentUrl);
```

Example output:

```text
https://txpgtst.kapitalbank.az/paymentpage?... 
```

Redirect your customer to this URL.

---

## Wait For Payment

```ts
const result = await kb.waitForPayment(session.orderId, {
  password: session.password,
});

console.log(result.status);
```

Possible statuses:

```text
FullyPaid
Declined
Expired
```

---

## Full Example

```ts
import { KapitalBank } from "kapital-bank-sdk";

async function main() {
  const kb = new KapitalBank({
    username: "TerminalSys/kapital",
    password: "kapital123",
    environment: "test",
  });

  const payment = await kb.createHostedPayment({
    amount: "10",
    description: "Quick Start Demo",
  });

  console.log("Payment URL:", payment.paymentUrl);

  const result = await kb.waitForPayment(payment.orderId, {
    password: payment.password,
  });

  console.log("Final Status:", result.status);
}

main();
```

---

## Next Steps

* Environment Variables
* Hosted Payment Page
* Payment Monitoring
* Google Pay
