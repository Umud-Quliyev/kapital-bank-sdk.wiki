# Production Deployment

This guide explains how to safely deploy Kapital Bank SDK to production.

Before accepting real payments, review all recommendations in this guide.

---

## Production Checklist

Before going live:

* Production merchant credentials received
* HTTPS enabled
* Environment variables configured
* Webhook security enabled
* Monitoring enabled
* Retry system configured
* Test payments completed
* Logging reviewed

---

## Switch To Production

Change:

```env
KAPITALBANK_MODE=test
```

to:

```env
KAPITALBANK_MODE=production
```

Or:

```ts
const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!,
  environment: "production"
});
```

---

## Production API Endpoint

The SDK automatically uses:

```text
https://e-commerce.kapitalbank.az/api
```

No additional configuration is required.

---

## Configure Environment Variables

Example:

```env
KAPITALBANK_MODE=production

KAPITALBANK_USERNAME=merchant-user
KAPITALBANK_PASSWORD=merchant-password

KAPITALBANK_ORDER_TYPE=Order_SMS

KAPITALBANK_CURRENCY=AZN

KAPITALBANK_LANGUAGE=az

KAPITALBANK_REDIRECT_URL=https://your-domain.com/payment/callback
```

---

## Enable Monitoring

Recommended:

```ts
const health =
  await kb.healthCheck();

const metrics =
  kb.getMonitoringMetrics();
```

Monitor:

* Success rate
* Latency
* Failed requests
* Retry activity

---

## Enable Retry

Recommended configuration:

```ts
retry: {
  maxAttempts: 3,
  initialDelay: 1000,
  maxDelay: 30000,
  backoffMultiplier: 2
}
```

This protects against temporary network failures.

---

## Configure Webhooks

Recommended:

```ts
webhook: {
  secret:
    process.env
      .KAPITALBANK_WEBHOOK_SECRET!,

  allowedIps: [
    "195.20.100.1",
    "195.20.100.2"
  ]
}
```

Always:

* Verify signatures
* Use HTTPS
* Restrict IP access

---

## Enable Notifications

Telegram:

```env
KAPITALBANK_TELEGRAM_BOT_TOKEN=...
KAPITALBANK_TELEGRAM_CHAT_ID=...
```

Discord:

```env
KAPITALBANK_DISCORD_WEBHOOK_URL=...
```

Receive immediate alerts when:

* Payments succeed
* Payments fail
* Payments expire

---

## Logging

Recommended:

```ts
logEnabled: true
```

Example:

```text
POST /order

GET /order/123456
```

Useful for:

* Debugging
* Monitoring
* Auditing

Avoid logging:

* Passwords
* Secrets
* Tokens

---

## Database Storage

Recommended fields:

```ts
{
  orderId: number,
  password: string,

  amount: string,

  status: string,

  createdAt: Date
}
```

Store both:

* orderId
* password

Many SDK operations require both values.

---

## Scaling Recommendations

Small Projects:

```text
Single Application Server
```

Medium Projects:

```text
Load Balancer
      ↓
Application Servers
      ↓
Database
```

Large Projects:

```text
Load Balancer
      ↓
Application Cluster
      ↓
Queue System
      ↓
Workers
      ↓
Database
```

---

## Recommended Architecture

Hosted Payment Page:

```text
Customer
      ↓
Frontend
      ↓
Backend
      ↓
Kapital Bank
      ↓
Customer Pays
      ↓
Webhook
      ↓
Database Updated
```

Google Pay:

```text
Customer
      ↓
Google Pay
      ↓
Backend
      ↓
Kapital Bank
      ↓
Transaction
```

---

## Go-Live Testing

Before launch:

### Test Hosted Payments

Verify:

* Payment URL generation
* Successful payments
* Declined payments

---

### Test Webhooks

Verify:

* Signature validation
* Event processing
* Database updates

---

### Test Monitoring

Verify:

* Health checks
* Metrics collection
* Alerts

---

### Test Notifications

Verify:

* Telegram messages
* Discord messages

---

## Common Production Issues

### Webhooks Not Received

Check:

* HTTPS
* Firewall rules
* Public accessibility

---

### High Latency

Check:

* Network connectivity
* API status
* Server resources

---

### Payment Timeouts

Increase:

```ts
timeout: 600000
```

for long-running payment flows.

---

## Production Readiness Checklist

Before accepting real payments:

* Production credentials configured
* HTTPS enabled
* Monitoring enabled
* Retry enabled
* Webhooks secured
* Notifications configured
* Logging reviewed
* Test transactions completed

If all items are complete, your application is ready for production use.

---

## Related Pages

* Security Best Practices
* Webhooks
* Monitoring
* Retry System
* FAQ
