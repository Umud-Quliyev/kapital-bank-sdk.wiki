<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Error Handling</h1><p>The SDK provides strongly typed error classes and helper methods to simplify error handling.</p><p>Proper error handling is essential for production applications.</p><hr><h2>Basic Error Handling</h2><pre><code class="language-ts">import {
  KapitalBankError
} from "kapital-bank-sdk";

try {
  await kb.createOrder({
    amount: "10",
    description: "Order"
  });
} catch (error) {
  console.error(error);
}
</code></pre><hr><h2>Typed Error Handling</h2><pre><code class="language-ts">import {
  KapitalBankError
} from "kapital-bank-sdk";

try {
  await kb.executeTransaction(
    order.id,
    {
      phase: "Single"
    }
  );
} catch (error) {

  if (
    error instanceof
    KapitalBankError
  ) {
    console.log(error.code);
    console.log(error.message);
  }
}
</code></pre><hr><h2>Timeout Errors</h2><p>Monitoring operations may throw:</p><pre><code class="language-ts">import {
  WatchOrderTimeoutError
} from "kapital-bank-sdk";
</code></pre><p>Example:</p><pre><code class="language-ts">try {
  await kb.waitForPayment(
    order.id,
    {
      password:
        order.password,
      timeout: 10000
    }
  );
} catch (error) {

  if (
    error instanceof
    WatchOrderTimeoutError
  ) {
    console.log(
      "Payment monitoring timed out"
    );
  }
}
</code></pre><hr><h2>Error Helper Methods</h2><p>The SDK provides convenient helper methods.</p><p>Example:</p><pre><code class="language-ts">try {
  await kb.executeTransaction(
    order.id,
    {
      phase: "Single"
    }
  );
} catch (error) {

  if (
    error instanceof
    KapitalBankError
  ) {

    if (
      error.isDeclined()
    ) {
      console.log(
        "Payment declined"
      );
    }

    if (
      error.isInvalidToken()
    ) {
      console.log(
        "Invalid token"
      );
    }
  }
}
</code></pre><hr><h2>Available Helpers</h2>
Method | Error Code
-- | --
isDeclined() | PmoDecline
isInvalidToken() | InvalidToken
isInvalidOrderState() | InvalidOrderState
isOrderNotFound() | OrderNotFound
isSystemError() | SystemError

<hr><h2>Common Errors</h2><h3>Payment Declined</h3><pre><code class="language-text">PmoDecline
</code></pre><p>Cause:</p><ul><li><p>Insufficient funds</p></li><li><p>Card restrictions</p></li><li><p>Bank rejection</p></li></ul><p>Handle:</p><pre><code class="language-ts">if (
  error.isDeclined()
) {
  showDeclinedMessage();
}
</code></pre><hr><h3>Invalid Token</h3><pre><code class="language-text">InvalidToken
</code></pre><p>Cause:</p><ul><li><p>Expired token</p></li><li><p>Invalid Google Pay token</p></li><li><p>Incorrect token formatting</p></li></ul><p>Handle:</p><pre><code class="language-ts">if (
  error.isInvalidToken()
) {
  requestNewToken();
}
</code></pre><hr><h3>Invalid Order State</h3><pre><code class="language-text">InvalidOrderState
</code></pre><p>Cause:</p><ul><li><p>Order already completed</p></li><li><p>Order already expired</p></li><li><p>Order cannot be modified</p></li></ul><p>Handle:</p><pre><code class="language-ts">if (
  error.isInvalidOrderState()
) {
  createNewOrder();
}
</code></pre><hr><h3>Order Not Found</h3><pre><code class="language-text">OrderNotFound
</code></pre><p>Cause:</p><ul><li><p>Invalid order ID</p></li><li><p>Deleted order</p></li><li><p>Wrong environment</p></li></ul><p>Handle:</p><pre><code class="language-ts">if (
  error.isOrderNotFound()
) {
  console.log(
    "Order not found"
  );
}
</code></pre><hr><h3>System Error</h3><pre><code class="language-text">SystemError
</code></pre><p>Cause:</p><ul><li><p>Internal API issue</p></li><li><p>Temporary infrastructure problem</p></li></ul><p>Recommended:</p><pre><code class="language-ts">retry: {
  maxAttempts: 3
}
</code></pre><hr><h2>Production Example</h2><pre><code class="language-ts">try {

  const payment =
    await kb.createHostedPayment({
      amount: "100",
      description: "Order"
    });

} catch (error) {

  if (
    error instanceof
    KapitalBankError
  ) {

    if (
      error.isSystemError()
    ) {
      console.log(
        "Temporary issue"
      );
    }

    if (
      error.isDeclined()
    ) {
      console.log(
        "Payment declined"
      );
    }

  } else {

    console.error(
      "Unexpected error",
      error
    );

  }
}
</code></pre><hr><h2>Logging Errors</h2><p>Recommended:</p><pre><code class="language-ts">catch (error) {

  console.error({
    timestamp:
      new Date()
        .toISOString(),

    error:
      error.message,

    stack:
      error.stack
  });

}
</code></pre><hr><h2>Best Practices</h2><ul><li><p>Always use try/catch</p></li><li><p>Handle timeout errors separately</p></li><li><p>Log unexpected failures</p></li><li><p>Use helper methods instead of string comparisons</p></li><li><p>Enable retry for temporary failures</p></li><li><p>Monitor recurring error patterns</p></li></ul><hr><h2>Troubleshooting</h2><h3>Frequent Timeouts</h3><p>Check:</p><ul><li><p>Network latency</p></li><li><p>API availability</p></li><li><p>Timeout configuration</p></li></ul><hr><h3>Frequent Declines</h3><p>Check:</p><ul><li><p>Test cards</p></li><li><p>Merchant settings</p></li><li><p>Card restrictions</p></li></ul><hr><h3>Frequent System Errors</h3><p>Check:</p><ul><li><p>Retry configuration</p></li><li><p>API health</p></li><li><p>Monitoring metrics</p></li></ul><hr><h2>Related Pages</h2><ul><li><p>Monitoring</p></li><li><p>Retry System</p></li><li><p>Webhooks</p></li><li><p>API Reference</p></li></ul></body></html><!--EndFragment-->
</body>
</html>