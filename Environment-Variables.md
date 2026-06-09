<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Environment Variables</h1><p>The SDK can be configured entirely through environment variables.</p><p>This is the recommended approach for production deployments.</p><hr><h2>Example .env File</h2><pre><code class="language-env">KAPITALBANK_MODE=test

KAPITALBANK_USERNAME=TerminalSys/kapital
KAPITALBANK_PASSWORD=kapital123

KAPITALBANK_ORDER_TYPE=Order_SMS
KAPITALBANK_GOOGLE_PAY_ORDER_TYPE=GSMS

KAPITALBANK_CURRENCY=AZN
KAPITALBANK_LANGUAGE=az

KAPITALBANK_REDIRECT_URL=https://your-site.com/callback

KAPITALBANK_LOG_ENABLED=true
</code></pre><hr><h2>Loading Environment Variables</h2><p>Using dotenv:</p><pre><code class="language-bash">npm install dotenv
</code></pre><pre><code class="language-ts">import "dotenv/config";
import { KapitalBank } from "kapital-bank-sdk";

const kb = KapitalBank.fromEnv();
</code></pre><hr><h2>Available Variables</h2><h3>Authentication</h3>
Variable | Description
-- | --
KAPITALBANK_USERNAME | API username
KAPITALBANK_PASSWORD | API password

<hr><h2>Using Defaults</h2><p>When environment variables are configured, you can create orders without repeating the same values.</p><p>Instead of:</p><pre><code class="language-ts">await kb.createOrder({
  typeRid: "Order_SMS",
  currency: "AZN",
  language: "az",
  amount: "10",
  description: "Order",
});
</code></pre><p>You can simply write:</p><pre><code class="language-ts">await kb.createOrder({
  amount: "10",
  description: "Order",
});
</code></pre><p>The SDK automatically applies configured defaults.</p><hr><h2>Production Example</h2><pre><code class="language-env">KAPITALBANK_MODE=production

KAPITALBANK_USERNAME=your-merchant-username
KAPITALBANK_PASSWORD=your-merchant-password

KAPITALBANK_ORDER_TYPE=Order_SMS
KAPITALBANK_CURRENCY=AZN
KAPITALBANK_LANGUAGE=az

KAPITALBANK_REDIRECT_URL=https://your-domain.com/payment/callback
</code></pre><hr><h2>Next Steps</h2><ul><li><p>Hosted Payment Page</p></li><li><p>Google Pay</p></li><li><p>Payment Monitoring</p></li></ul></body></html><!--EndFragment-->
</body>
</html>