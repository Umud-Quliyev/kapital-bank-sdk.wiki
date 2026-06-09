<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Google Pay</h1><p>The SDK provides native Google Pay support for Kapital Bank.</p><p>Google Pay payments use dedicated order types and a token-based payment flow.</p><hr><h2>Supported Order Types</h2>
Type | Description
-- | --
GSMS | Standard Google Pay Purchase
GN3D | Google Pay with 3D Secure

<blockquote><p>Your merchant account must have Google Pay enabled by Kapital Bank.</p></blockquote><hr><h2>Google Pay Flow</h2><pre><code class="language-text">Google Pay Button
        ↓
Create Order
        ↓
Receive Google Pay Token
        ↓
Encode Token
        ↓
Attach Token To Order
        ↓
Execute Transaction
        ↓
Payment Completed
</code></pre><hr><h2>One-Call Payment</h2><p>The easiest way to process Google Pay.</p><pre><code class="language-ts">import {
  KapitalBank,
  encodeGooglePayToken
} from "kapital-bank-sdk";

const kb = KapitalBank.fromEnv();

const googlePayBlock =
  encodeGooglePayToken(googlePayTokenJson);

const result = await kb.payWithGooglePay({
  amount: "10",
  description: "Google Pay Purchase",
  googlePayBlock,
});

console.log(result.orderId);
console.log(result.transaction.approvalCode);
</code></pre><hr><h2>Create Google Pay Order</h2><p>If you need more control:</p><pre><code class="language-ts">const order = await kb.createGooglePayOrder({
  amount: "10",
  description: "Google Pay Test",
});
</code></pre><p>Response:</p><pre><code class="language-ts">{
  id: 123456,
  password: "******"
}
</code></pre><hr><h2>Encode Google Pay Token</h2><p>Google Pay returns JSON.</p><p>Convert it before sending to Kapital Bank:</p><pre><code class="language-ts">import {
  encodeGooglePayToken
} from "kapital-bank-sdk";

const googlePayBlock =
  encodeGooglePayToken(tokenJson);
</code></pre><hr><h2>Attach Token To Order</h2><pre><code class="language-ts">await kb.setGooglePayToken(
  order.id,
  order.password,
  {
    googlePayBlock,
  }
);
</code></pre><hr><h2>Execute Payment</h2><pre><code class="language-ts">const transaction =
  await kb.executeTransaction(
    order.id,
    {
      phase: "Single",
    }
  );
</code></pre><hr><h2>Monitor Result</h2><pre><code class="language-ts">const result =
  await kb.waitForPayment(
    order.id,
    {
      password: order.password,
    }
  );
</code></pre><hr><h2>Complete Example</h2><pre><code class="language-ts">const order =
  await kb.createGooglePayOrder({
    amount: "10",
    description: "Google Pay Test",
  });

const googlePayBlock =
  encodeGooglePayToken(tokenJson);

await kb.setGooglePayToken(
  order.id,
  order.password,
  {
    googlePayBlock,
  }
);

await kb.executeTransaction(
  order.id,
  {
    phase: "Single",
  }
);

const result =
  await kb.waitForPayment(
    order.id,
    {
      password: order.password,
    }
  );

console.log(result.status);
</code></pre><hr><h2>Environment Configuration</h2><pre><code class="language-env">KAPITALBANK_GOOGLE_PAY_ORDER_TYPE=GSMS
</code></pre><p>Or:</p><pre><code class="language-env">KAPITALBANK_GOOGLE_PAY_ORDER_TYPE=GN3D
</code></pre><hr><h2>Common Errors</h2><h3>Google Pay Not Enabled</h3><pre><code class="language-text">Merchant account is not configured
for Google Pay.
</code></pre><p>Contact Kapital Bank support.</p><hr><h3>Invalid Token</h3><pre><code class="language-text">InvalidToken
</code></pre><p>Verify that the token is correctly encoded using:</p><pre><code class="language-ts">encodeGooglePayToken(...)
</code></pre><hr><h2>Best Practices</h2><ul><li><p>Use GSMS unless 3D Secure is required</p></li><li><p>Store orderId and password</p></li><li><p>Validate Google Pay tokens</p></li><li><p>Monitor final payment status</p></li><li><p>Use production credentials only after testing</p></li></ul><hr><h2>Related Pages</h2><ul><li><p>Hosted Payment Page</p></li><li><p>Payment Monitoring</p></li><li><p>Error Handling</p></li><li><p>Production Deployment</p></li></ul></body></html><!--EndFragment-->
</body>
</html>