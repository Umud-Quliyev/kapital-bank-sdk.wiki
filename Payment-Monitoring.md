<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Payment Monitoring</h1><p>The SDK provides built-in payment monitoring utilities.</p><p>Instead of manually polling Kapital Bank APIs, you can wait for payment status changes using simple helper methods.</p><hr><h2>Available Methods</h2>
Method | Description
-- | --
waitForPayment() | Wait until payment reaches a final state
waitForStatus() | Wait for a specific status
watchOrder() | Watch order until terminal status

<hr><h2>waitForPayment()</h2><p>Wait until the payment becomes:</p><ul><li><p>FullyPaid</p></li><li><p>Declined</p></li><li><p>Expired</p></li></ul><pre><code class="language-ts">const result = await kb.waitForPayment(
  order.id,
  {
    password: order.password,
  }
);

console.log(result.status);
</code></pre><p>Possible results:</p><pre><code class="language-text">FullyPaid
Declined
Expired
</code></pre><hr><h2>waitForStatus()</h2><p>Wait for a specific order status.</p><pre><code class="language-ts">await kb.waitForStatus(
  order.id,
  "FullyPaid",
  {
    password: order.password,
  }
);
</code></pre><p>Another example:</p><pre><code class="language-ts">await kb.waitForStatus(
  order.id,
  "Preparing",
  {
    password: order.password,
  }
);
</code></pre><hr><h2>watchOrder()</h2><p>Watch an order until a terminal status is reached.</p><pre><code class="language-ts">const result =
  await kb.watchOrder(
    order.id,
    {
      password: order.password,
    }
  );

console.log(result.status);
</code></pre><p>Terminal statuses:</p><pre><code class="language-text">FullyPaid
Declined
Expired
Refunded
Reversed
</code></pre><hr><h2>Polling Configuration</h2><p>Default values:</p><pre><code class="language-ts">{
  interval: 5000,
  timeout: 300000
}
</code></pre><p>Customize them:</p><pre><code class="language-ts">await kb.waitForPayment(
  order.id,
  {
    password: order.password,
    interval: 3000,
    timeout: 600000,
  }
);
</code></pre><hr><h2>Timeout Handling</h2><p>When timeout is exceeded:</p><pre><code class="language-ts">import {
  WatchOrderTimeoutError
} from "kapital-bank-sdk";

try {
  await kb.waitForPayment(
    order.id,
    {
      password: order.password,
      timeout: 10000,
    }
  );
} catch (error) {
  if (
    error instanceof
    WatchOrderTimeoutError
  ) {
    console.log(
      "Payment timed out"
    );
  }
}
</code></pre><hr><h2>Production Example</h2><pre><code class="language-ts">const payment =
  await kb.createHostedPayment({
    amount: "50",
    description: "Order",
  });

console.log(
  payment.paymentUrl
);

const result =
  await kb.waitForPayment(
    payment.orderId,
    {
      password:
        payment.password,
    }
  );

if (
  result.status ===
  "FullyPaid"
) {
  console.log(
    "Order paid"
  );
}
</code></pre><hr><h2>Event Integration</h2><p>Monitoring methods automatically trigger events.</p><pre><code class="language-ts">kb.on(
  "payment:paid",
  (order) =&gt; {
    console.log(
      "Paid:",
      order.id
    );
  }
);

kb.on(
  "payment:declined",
  (order) =&gt; {
    console.log(
      "Declined:",
      order.id
    );
  }
);
</code></pre><hr><h2>When To Use What?</h2><h3>waitForPayment()</h3><p>Use when:</p><ul><li><p>HPP payments</p></li><li><p>Checkout pages</p></li><li><p>Simple integrations</p></li></ul><hr><h3>waitForStatus()</h3><p>Use when:</p><ul><li><p>Waiting for a specific state</p></li><li><p>Workflow automation</p></li><li><p>Custom business logic</p></li></ul><hr><h3>watchOrder()</h3><p>Use when:</p><ul><li><p>Monitoring the entire lifecycle</p></li><li><p>Background jobs</p></li><li><p>Payment processors</p></li></ul><hr><h2>Best Practices</h2><ul><li><p>Always pass order password</p></li><li><p>Increase timeout for slow payments</p></li><li><p>Handle timeout exceptions</p></li><li><p>Use webhooks for large-scale production systems</p></li><li><p>Use events for real-time notifications</p></li></ul><hr><h2>Related Pages</h2><ul><li><p>Hosted Payment Page</p></li><li><p>Events</p></li><li><p>Webhooks</p></li><li><p>Error Handling</p></li></ul></body></html><!--EndFragment-->
</body>
</html>