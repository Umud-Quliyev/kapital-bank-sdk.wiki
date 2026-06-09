# Installation

## Requirements

* Node.js 18+
* npm, pnpm, or yarn
* Kapital Bank merchant account

---

## Install Package

Using npm:

```bash
npm install kapital-bank-sdk
```

Using pnpm:

```bash
pnpm add kapital-bank-sdk
```

Using yarn:

```bash
yarn add kapital-bank-sdk
```

---

## Import

ESM:

```ts
import { KapitalBank } from "kapital-bank-sdk";
```

CommonJS:

```js
const { KapitalBank } = require("kapital-bank-sdk");
```

---

## Obtain API Credentials

To use the SDK, you need your Kapital Bank merchant credentials.

Sandbox credentials:

```text
Username: TerminalSys/kapital
Password: kapital123
```

Production credentials must be provided by Kapital Bank.

---

## Verify Installation

```ts
import { KapitalBank } from "kapital-bank-sdk";

const kb = new KapitalBank({
  username: "TerminalSys/kapital",
  password: "kapital123",
  environment: "test",
});

console.log("SDK initialized successfully");
```

---

## Next Steps

* Quick Start
* Environment Configuration
* Hosted Payment Page
* Google Pay
