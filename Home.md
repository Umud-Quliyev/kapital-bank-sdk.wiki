# Kapital Bank SDK Documentation

Production-ready TypeScript SDK for Kapital Bank Payment Gateway.

## Features

* Hosted Payment Page (HPP)
* Google Pay Integration
* Webhook Verification
* Telegram Notifications
* Discord Notifications
* Payment Monitoring
* Health Checks
* Retry System
* EventEmitter Support
* TypeScript First
* ESM & CommonJS Support
* Environment Configuration
* Production-Ready Architecture

---

## Getting Started

New to the SDK? Start here:

1. Installation
2. Quick Start
3. Environment Variables
4. Hosted Payment Page (HPP)
5. Google Pay

---

## Payment Features

### Hosted Payment Page (HPP)

Generate secure payment URLs and redirect customers to Kapital Bank's hosted checkout page.

### Google Pay

Accept Google Pay payments using native SDK helpers and token processing utilities.

### Payment Monitoring

Track payment status changes using:

* waitForPayment()
* waitForStatus()
* watchOrder()

---

## Production Features

### Webhooks

Receive real-time payment updates and verify webhook signatures securely.

### Notifications

Receive payment alerts through:

* Telegram
* Discord

### Monitoring

Monitor:

* API health
* Request latency
* Success rate
* Retry activity

### Retry System

Automatically recover from temporary failures using exponential backoff.

---

## API Reference

Core documentation:

* KapitalBank Class
* Orders
* Events
* Error Handling

---

## Examples

Ready-to-use examples for:

* Express.js
* NestJS
* Next.js
* Google Pay
* Webhooks
* Telegram Bots
* Discord Bots
* n8n Workflows

---

## Production Deployment

Before going live:

* Configure production credentials
* Enable HTTPS
* Configure webhooks
* Enable monitoring
* Configure retries
* Test payment flows

See the **Production Deployment** guide for details.

---

## Community

* FAQ
* Architecture
* Roadmap
* Contributing

---

## Support

Need help?

* Open a GitHub Issue
* Start a GitHub Discussion
* Review the FAQ page
* Check existing documentation

---

Built and maintained by Umud Guliyev.
