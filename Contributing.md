# Contributing

Thank you for your interest in contributing to Kapital Bank SDK.

Contributions of all sizes are welcome, including:

* Bug fixes
* Documentation improvements
* Examples
* Tests
* New features
* Performance improvements

---

# Getting Started

## Fork The Repository

Create your own fork:

```text
https://github.com/Umud-Quliyev/kapital-bank-sdk
```

---

## Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/kapital-bank-sdk.git

cd kapital-bank-sdk
```

---

## Install Dependencies

```bash
npm install
```

---

## Build The Project

```bash
npm run build
```

---

## Run Tests

```bash
npm test
```

If tests are not yet available for your change, include manual verification steps in your pull request.

---

# Development Workflow

Create a new branch:

```bash
git checkout -b feature/my-feature
```

Examples:

```bash
git checkout -b feature/apple-pay

git checkout -b fix/google-pay-token

git checkout -b docs/webhook-guide
```

---

# Commit Messages

Use clear commit messages.

Good:

```text
feat: add Apple Pay helpers

fix: resolve webhook signature validation

docs: improve Google Pay documentation
```

Avoid:

```text
update

fix stuff

changes
```

---

# Pull Requests

Before opening a pull request:

* Build succeeds
* Tests pass
* Documentation updated
* No unrelated changes included

---

## Pull Request Template

Recommended format:

```text
Summary

Changes

Testing

Screenshots (if applicable)

Additional Notes
```

---

# Coding Standards

## TypeScript

Prefer strict typing.

Good:

```ts
interface Payment {
  id: number;
  amount: string;
}
```

Avoid:

```ts
const payment: any = {};
```

---

## Error Handling

Always provide meaningful errors.

Good:

```ts
throw new KapitalBankError(
  "Invalid token"
);
```

Avoid:

```ts
throw new Error();
```

---

## Documentation

New features should include:

* Examples
* API documentation
* Production notes (if applicable)

---

# Areas Where Help Is Needed

Contributors are especially welcome in:

## Documentation

* Tutorials
* Guides
* Framework examples

---

## Testing

* Unit tests
* Integration tests
* Edge cases

---

## Examples

Potential additions:

* NestJS
* Fastify
* Next.js
* n8n
* Serverless

---

## Monitoring

Potential additions:

* OpenTelemetry
* Prometheus
* Grafana examples

---

# Reporting Bugs

Please include:

* SDK version
* Node.js version
* Environment (test/production)
* Error message
* Reproduction steps

Example:

```text
SDK Version: 1.4.0

Node.js: 22.x

Environment: Test

Steps:
1. Create order
2. Execute transaction
3. Receive InvalidToken
```

---

# Feature Requests

Feature requests are welcome.

Helpful requests include:

* Clear use case
* Expected behavior
* Example workflow

---

# Code of Conduct

Be respectful and constructive.

We aim to maintain a welcoming environment for all contributors.

---

# Recognition

All contributors help improve the ecosystem and are greatly appreciated.

Thank you for contributing to Kapital Bank SDK.

---

# Related Pages

* Roadmap
* Architecture
* Examples
* FAQ
