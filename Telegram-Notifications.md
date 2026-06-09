<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Telegram Notifications</h1><p>Receive real-time Telegram notifications whenever payment events occur.</p><p>The SDK can automatically send messages to Telegram when orders are paid, declined, expired, refunded, or reversed.</p><hr><h2>Why Use Telegram Notifications?</h2><p>Typical use cases:</p><ul><li><p>E-commerce orders</p></li><li><p>Admin alerts</p></li><li><p>Payment monitoring</p></li><li><p>Customer support</p></li><li><p>Internal dashboards</p></li></ul><p>Example:</p><pre><code class="language-text">✅ Payment Received

Order: 123456
Amount: 100 AZN
Status: FullyPaid
</code></pre><hr><h2>Create Telegram Bot</h2><ol><li><p>Open Telegram</p></li><li><p>Start a chat with @BotFather</p></li><li><p>Run:</p></li></ol><pre><code class="language-text">/newbot
</code></pre><ol start="4"><li><p>Save the bot token</p></li></ol><p>Example:</p><pre><code class="language-text">123456789:AAABBBBBCCCCCDDDD
</code></pre><hr><h2>Get Chat ID</h2><p>Add your bot to a group or send it a message.</p><p>Then visit:</p><pre><code class="language-text">https://api.telegram.org/bot&lt;TOKEN&gt;/getUpdates
</code></pre><p>Find:</p><pre><code class="language-json">{
  "chat": {
    "id": -100123456789
  }
}
</code></pre><hr><h2>Configure SDK</h2><pre><code class="language-ts">const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!,
  environment: "production",

  telegram: {
    botToken:
      process.env.TELEGRAM_BOT_TOKEN!,

    chatId:
      process.env.TELEGRAM_CHAT_ID!,
  }
});
</code></pre><hr><h2>Environment Variables</h2><pre><code class="language-env">KAPITALBANK_TELEGRAM_BOT_TOKEN=your-token
KAPITALBANK_TELEGRAM_CHAT_ID=your-chat-id
</code></pre><p>Using:</p><pre><code class="language-ts">const kb = KapitalBank.fromEnv();
</code></pre><hr><h2>Custom Messages</h2><pre><code class="language-ts">telegram: {
  botToken: "...",
  chatId: "...",

  customMessages: {
    paid:
      "✅ Order {orderId} paid. Amount: {amount} {currency}",

    declined:
      "❌ Order {orderId} declined."
  }
}
</code></pre><hr><h2>Available Placeholders</h2>
Placeholder | Description
-- | --
{orderId} | Order ID
{amount} | Payment amount
{currency} | Currency
{status} | Payment status

<p>Example:</p><pre><code class="language-text">Payment {orderId} completed.
</code></pre><p>Becomes:</p><pre><code class="language-text">Payment 123456 completed.
</code></pre><hr><h2>Enable Specific Events</h2><pre><code class="language-ts">telegram: {
  enabledEvents: {
    paid: true,
    declined: true,
    expired: true,
    refunded: false,
    reversed: false
  }
}
</code></pre><hr><h2>Payment Example</h2><pre><code class="language-ts">const payment =
  await kb.createHostedPayment({
    amount: "50",
    description: "Order"
  });

await kb.waitForPayment(
  payment.orderId,
  {
    password:
      payment.password
  }
);
</code></pre><p>When payment succeeds:</p><pre><code class="language-text">✅ Payment Received

Order: 123456
Amount: 50 AZN
Status: FullyPaid
</code></pre><hr><h2>Production Recommendations</h2><h3>Notify Only Important Events</h3><p>Recommended:</p><pre><code class="language-ts">enabledEvents: {
  paid: true,
  declined: true,
  expired: true,
  refunded: false,
  reversed: false
}
</code></pre><hr><h3>Use Separate Channels</h3><p>Example:</p><pre><code class="language-text">#payments
#finance
#operations
</code></pre><hr><h3>Protect Bot Tokens</h3><p>Never commit tokens to Git repositories.</p><p>Use:</p><pre><code class="language-env">KAPITALBANK_TELEGRAM_BOT_TOKEN=...
</code></pre><hr><h2>Troubleshooting</h2><h3>Messages Not Arriving</h3><p>Check:</p><ul><li><p>Bot token</p></li><li><p>Chat ID</p></li><li><p>Bot permissions</p></li><li><p>Network access</p></li></ul><hr><h3>Group Messages Not Working</h3><p>Make sure:</p><ul><li><p>Bot is added to group</p></li><li><p>Bot has permission to send messages</p></li></ul><hr><h2>Typical Flow</h2><pre><code class="language-text">Customer Pays
      ↓
Payment Confirmed
      ↓
SDK Event Triggered
      ↓
Telegram Notification
      ↓
Admin Receives Alert
</code></pre><hr><h2>Related Pages</h2><ul><li><p>Discord Notifications</p></li><li><p>Webhooks</p></li><li><p>Monitoring</p></li><li><p>Production Deployment</p></li></ul></body></html><!--EndFragment-->
</body>
</html>