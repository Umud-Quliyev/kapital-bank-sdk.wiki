# Roadmap

This page tracks the long-term development goals of Kapital Bank SDK.

The roadmap is subject to change based on community feedback, SDK adoption, and Kapital Bank platform updates.

---

# Vision

Build the most complete and developer-friendly Kapital Bank SDK for the Node.js ecosystem.

Goals:

* Production-ready by default
* Excellent TypeScript support
* Comprehensive documentation
* Modern payment integrations
* Enterprise-grade tooling

---

# Completed

The following features are already available.

## Core SDK

* Create Order
* Get Order
* Execute Transaction
* Refund
* Reverse
* Source Token
* Destination Token

---

## Hosted Payment Page

* createHostedPayment()
* getPaymentUrl()
* restoreOrder()

---

## Google Pay

* createGooglePayOrder()
* setGooglePayToken()
* payWithGooglePay()

---

## Monitoring

* waitForPayment()
* waitForStatus()
* watchOrder()

---

## Production Features

* Webhooks
* Retry System
* Health Checks
* Monitoring Metrics
* EventEmitter Support

---

## Notifications

* Telegram
* Discord

---

## Developer Experience

* TypeScript Support
* ESM Support
* CommonJS Support
* Typed Errors
* Environment Configuration

---

# In Progress

Currently being explored.

## Documentation Improvements

Status:

```text id="0y2tbm"
In Progress
```

Planned:

* Expanded examples
* Framework-specific guides
* Better troubleshooting

---

## Test Coverage

Status:

```text id="grt7rk"
In Progress
```

Goals:

* More integration tests
* Production scenarios
* Regression testing

---

# Planned Features

## Apple Pay

Status:

```text id="xzsbkz"
Planned
```

Goals:

* Merchant validation support
* Apple Pay token processing
* Native SDK helpers

---

## SMS Notifications

Status:

```text id="7j3sqi"
Planned
```

Potential support:

* Twilio
* Local SMS providers
* Custom adapters

---

## Slack Notifications

Status:

```text id="x4khhz"
Planned
```

Use cases:

* Internal operations
* Finance teams
* Monitoring alerts

---

## OpenTelemetry Integration

Status:

```text id="nq3tyz"
Planned
```

Goals:

* Distributed tracing
* Performance analysis
* Enterprise observability

---

## Prometheus Metrics Export

Status:

```text id="2lhg7o"
Planned
```

Goals:

* Grafana dashboards
* Monitoring integration
* Infrastructure metrics

---

## Dashboard UI

Status:

```text id="hf22cl"
Planned
```

Potential features:

* Payment monitoring
* Order search
* Metrics dashboard
* Webhook logs

---

# Future Ideas

The following items are under consideration.

## Framework Modules

Potential integrations:

* NestJS Module
* Express Middleware
* Fastify Plugin

---

## Additional Notifications

Potential integrations:

* Slack
* Microsoft Teams
* Email
* PagerDuty

---

## Developer Tooling

Potential features:

* CLI
* Project Generator
* Testing Utilities

---

# Community Requests

Features may be prioritized based on:

* GitHub Issues
* Discussions
* Community feedback
* Real-world adoption

---

# How To Request A Feature

Open a GitHub issue with:

* Use case
* Expected behavior
* Example implementation

Helpful requests are easier to prioritize.

---

# Contribution Opportunities

Good first contributions:

* Documentation
* Examples
* Tests
* Bug fixes
* New integrations

---

# Release Philosophy

The project follows semantic versioning.

```text id="y75f4n"
MAJOR.MINOR.PATCH
```

Examples:

```text id="u3sbrm"
1.0.0
1.1.0
1.2.0
2.0.0
```

---

# Long-Term Goal

Become the most complete open-source Kapital Bank SDK for:

* Node.js
* TypeScript
* Modern payment applications

---

## Related Pages

* Contributing
* Architecture
* Examples
* FAQ
