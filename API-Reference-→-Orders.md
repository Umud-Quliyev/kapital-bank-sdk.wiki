<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Orders</h1><p>Orders are the foundation of all payment operations in Kapital Bank.</p><p>This page documents order creation, retrieval, hosted payment sessions, transaction execution, refunds, and reversals.</p><hr><h1>createOrder()</h1><p>Create a new order.</p><h2>Signature</h2><pre><code class="language-ts">createOrder(
  request: CreateOrderRequest
): Promise&lt;Order&gt;
</code></pre><h2>Example</h2><pre><code class="language-ts">const order =
  await kb.createOrder({
    amount: "10",
    description: "Order"
  });
</code></pre><h2>Parameters</h2>
Field | Type | Required
-- | -- | --
amount | string | Yes
description | string | Yes
typeRid | string | No
currency | string | No
language | string | No
hppRedirectUrl | string | No

<hr><h1>Related Pages</h1><ul><li><p>Google Pay</p></li><li><p>Monitoring Methods</p></li><li><p>Error Handling</p></li><li><p>Types</p></li></ul></body></html><!--EndFragment-->
</body>
</html>