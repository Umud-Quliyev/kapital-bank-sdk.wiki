# Security Best Practices

This guide covers security recommendations for production deployments.

Following these practices helps protect payment data, API credentials, and customer information.

---

## Protect API Credentials

Never commit credentials to source control.

❌ Bad:

```ts
const kb = new KapitalBank({
  username: "merchant-user",
  password: "super-secret-password"
});
```

✅ Good:

```ts
const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!
});
```

---

## Use Environment Variables

Store secrets in environment variables.

```env
KAPITALBANK_USERNAME=merchant-user
KAPITALBANK_PASSWORD=secret-password
```

Never store credentials inside:

* Git repositories
* Frontend code
* Public Docker images
* Client-side JavaScript

---

## Always Use HTTPS

Production systems should only use HTTPS.

❌

```text
http://example.com
```

✅

```text
https://example.com
```

Required for:

* Payment pages
* Webhooks
* Google Pay
* Customer data

---

## Verify Webhook Signatures

Always verify webhook signatures.

```ts
const verification =
  kb.verifyWebhookSignature(
    rawBody,
    signature,
    secret
  );

if (!verification.valid) {
  throw new Error(
    "Invalid webhook"
  );
}
```

Never trust incoming requests without verification.

---

## Enable IP Filtering

Restrict webhook access.

```ts
webhook: {
  secret: "...",

  allowedIps: [
    "195.20.100.1",
    "195.20.100.2"
  ]
}
```

This reduces exposure to malicious requests.

---

## Store Order Passwords

Keep the order password alongside the order ID.

```ts
{
  orderId: 123456,
  password: "******"
}
```

Many API operations require both values.

---

## Validate User Input

Never trust incoming data.

Validate:

* Amounts
* Currency codes
* Order IDs
* Tokens

Example:

```ts
if (
  Number(amount) <= 0
) {
  throw new Error(
    "Invalid amount"
  );
}
```

---

## Avoid Logging Sensitive Data

❌ Avoid:

```ts
console.log(order.password);
```

```ts
console.log(apiPassword);
```

```ts
console.log(cardNumber);
```

✅ Log only necessary information:

```ts
console.log(order.id);
```

---

## Protect Webhook Secrets

Store webhook secrets in environment variables.

```env
KAPITALBANK_WEBHOOK_SECRET=...
```

Never expose webhook secrets publicly.

---

## Limit Retry Attempts

Recommended:

```ts
retry: {
  maxAttempts: 3
}
```

Excessive retries can:

* Increase load
* Cause duplicate processing
* Create operational issues

---

## Use Monitoring

Enable monitoring and health checks.

```ts
const health =
  await kb.healthCheck();
```

Detect problems before customers do.

---

## Recommended Production Checklist

Before going live:

* HTTPS enabled
* Environment variables configured
* Webhook signatures verified
* IP filtering enabled
* Monitoring enabled
* Retry configured
* Logging reviewed
* Test payments completed

---

## Common Mistakes

### Committing Secrets

Never commit:

```env
KAPITALBANK_PASSWORD=...
```

to Git repositories.

---

### Exposing Credentials to Frontend

Never use SDK credentials inside browser code.

Keep all payment operations on the server.

---

### Skipping Webhook Verification

Always verify incoming webhook requests.

---

### Logging Sensitive Information

Avoid logging:

* Passwords
* Tokens
* Secrets
* Full card numbers

---

## Related Pages

* Webhooks
* Production Deployment
* Monitoring
* Retry System
