<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Discord Notifications</h1><p>Receive real-time Discord notifications for payment events.</p><p>The SDK can automatically send Discord webhook messages when orders are paid, declined, expired, refunded, or reversed.</p><hr><h2>Why Use Discord Notifications?</h2><p>Discord notifications are useful for:</p><ul><li><p>Operations teams</p></li><li><p>Internal payment monitoring</p></li><li><p>Development environments</p></li><li><p>Customer support teams</p></li><li><p>Business dashboards</p></li></ul><p>Example:</p><pre><code class="language-text">✅ Payment Received

Order: 123456
Amount: 100 AZN
Status: FullyPaid
</code></pre><hr><h2>Create Discord Webhook</h2><ol><li><p>Open Discord Server Settings</p></li><li><p>Navigate to:</p></li></ol><pre><code class="language-text">Integrations
    ↓
Webhooks
</code></pre><ol start="3"><li><p>Create a new webhook</p></li><li><p>Copy the webhook URL</p></li></ol><p>Example:</p><pre><code class="language-text">https://discord.com/api/webhooks/...
</code></pre><hr><h2>Configure SDK</h2><pre><code class="language-ts">const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!,
  environment: "production",

  discord: {
    webhookUrl:
      process.env.DISCORD_WEBHOOK_URL!
  }
});
</code></pre><hr><h2>Environment Variables</h2><pre><code class="language-env">KAPITALBANK_DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
</code></pre><p>Then:</p><pre><code class="language-ts">const kb = KapitalBank.fromEnv();
</code></pre><hr><h2>Custom Messages</h2><pre><code class="language-ts">discord: {
  webhookUrl: "...",

  customMessages: {
    paid:
      "✅ Order {orderId} paid ({amount} {currency})",

    declined:
      "❌ Order {orderId} declined"
  }
}
</code></pre><hr><h2>Available Placeholders</h2>
Placeholder | Description
-- | --
{orderId} | Order ID
{amount} | Payment Amount
{currency} | Currency
{status} | Payment Status

<hr><h2>Enable Specific Events</h2><pre><code class="language-ts">discord: {
  enabledEvents: {
    paid: true,
    declined: true,
    expired: true,
    refunded: false,
    reversed: false
  }
}
</code></pre><p>Recommended:</p><pre><code class="language-ts">paid: true
declined: true
expired: true
</code></pre><hr><h2>Example Payment Flow</h2><pre><code class="language-ts">const payment =
  await kb.createHostedPayment({
    amount: "100",
    description: "Order"
  });

await kb.waitForPayment(
  payment.orderId,
  {
    password:
      payment.password
  }
);
</code></pre><p>Discord receives:</p><pre><code class="language-text">✅ Payment Received

Order: 123456
Amount: 100 AZN
Status: FullyPaid
</code></pre><hr><h2>Production Recommendations</h2><h3>Separate Channels</h3><p>Create dedicated channels:</p><pre><code class="language-text">#payments
#finance
#operations
</code></pre><hr><h3>Limit Notification Noise</h3><p>Recommended:</p><pre><code class="language-ts">enabledEvents: {
  paid: true,
  declined: true,
  expired: true,
  refunded: false,
  reversed: false
}
</code></pre><hr><h3>Secure Webhook URLs</h3><p>Treat webhook URLs like passwords.</p><p>Never commit them to Git repositories.</p><p>Use environment variables instead.</p><hr><h2>Troubleshooting</h2><h3>Notifications Not Appearing</h3><p>Verify:</p><ul><li><p>Webhook URL</p></li><li><p>Server permissions</p></li><li><p>Internet connectivity</p></li></ul><hr><h3>Invalid Webhook URL</h3><p>Ensure URL format:</p><pre><code class="language-text">https://discord.com/api/webhooks/...
</code></pre><hr><h2>Typical Flow</h2><pre><code class="language-text">Customer Pays
      ↓
Payment Confirmed
      ↓
SDK Event Triggered
      ↓
Discord Webhook
      ↓
Notification Posted
</code></pre><hr><h2>Related Pages</h2><ul><li><p>Telegram Notifications</p></li><li><p>Webhooks</p></li><li><p>Monitoring</p></li><li><p>Production Deployment</p></li></ul></body></html><!--EndFragment-->
</body>
</html>