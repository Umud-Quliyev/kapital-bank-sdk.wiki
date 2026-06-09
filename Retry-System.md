<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Retry System</h1><p>The SDK includes an automatic retry mechanism with exponential backoff.</p><p>This helps recover from temporary network failures and intermittent API issues without manual intervention.</p><hr><h2>Why Retries Matter</h2><p>Without retries:</p><pre><code class="language-text">Request
    ↓
Network Error
    ↓
Payment Fails
</code></pre><p>With retries:</p><pre><code class="language-text">Request
    ↓
Network Error
    ↓
Retry
    ↓
Retry
    ↓
Success
</code></pre><p>Benefits:</p><ul><li><p>Improved reliability</p></li><li><p>Better user experience</p></li><li><p>Fewer failed payments</p></li><li><p>Protection against temporary outages</p></li></ul><hr><h2>Configure Retry</h2><pre><code class="language-ts">const kb = new KapitalBank({
  username: process.env.KAPITALBANK_USERNAME!,
  password: process.env.KAPITALBANK_PASSWORD!,
  environment: "production",

  retry: {
    maxAttempts: 3,
    initialDelay: 1000,
    maxDelay: 30000,
    backoffMultiplier: 2
  }
});
</code></pre><hr><h2>Configuration Options</h2>
Option | Description
-- | --
maxAttempts | Maximum retry attempts
initialDelay | First retry delay (ms)
maxDelay | Maximum delay between retries
backoffMultiplier | Delay growth factor

<hr><h2>Example</h2><pre><code class="language-ts">retry: {
  maxAttempts: 5,
  initialDelay: 1000,
  maxDelay: 30000,
  backoffMultiplier: 2
}
</code></pre><p>Produces:</p><pre><code class="language-text">Attempt 1 → Immediate

Attempt 2 → 1 second

Attempt 3 → 2 seconds

Attempt 4 → 4 seconds

Attempt 5 → 8 seconds
</code></pre><hr><h2>Retryable Errors</h2><p>Specify which errors should trigger retries:</p><pre><code class="language-ts">retry: {
  retryableErrors: [
    "ECONNRESET",
    "ETIMEDOUT",
    "ECONNREFUSED"
  ]
}
</code></pre><hr><h2>Retry Callback</h2><p>Track retry attempts:</p><pre><code class="language-ts">retry: {
  onRetry: (
    attempt,
    error
  ) =&gt; {
    console.log(
      `Retry ${attempt}`,
      error.message
    );
  }
}
</code></pre><p>Example output:</p><pre><code class="language-text">Retry 1: ETIMEDOUT
Retry 2: ETIMEDOUT
Retry 3: Success
</code></pre><hr><h2>Environment Variables</h2><pre><code class="language-env">KAPITALBANK_RETRY_MAX_ATTEMPTS=3

KAPITALBANK_RETRY_INITIAL_DELAY=1000

KAPITALBANK_RETRY_MAX_DELAY=30000

KAPITALBANK_RETRY_BACKOFF_MULTIPLIER=2

KAPITALBANK_RETRY_RETRYABLE_ERRORS=ECONNRESET,ETIMEDOUT
</code></pre><p>Then:</p><pre><code class="language-ts">const kb = KapitalBank.fromEnv();
</code></pre><hr><h2>Typical Flow</h2><pre><code class="language-text">Request Sent
      ↓
Temporary Failure
      ↓
Retry #1
      ↓
Retry #2
      ↓
Retry #3
      ↓
Success
</code></pre><hr><h2>Best Practices</h2><h3>Keep Retry Count Reasonable</h3><p>Recommended:</p><pre><code class="language-ts">maxAttempts: 3
</code></pre><p>Avoid excessive retries.</p><hr><h3>Retry Only Temporary Failures</h3><p>Good:</p><pre><code class="language-text">ETIMEDOUT
ECONNRESET
ECONNREFUSED
</code></pre><p>Bad:</p><pre><code class="language-text">InvalidCredentials
InvalidToken
InvalidOrderState
</code></pre><p>These errors require user action.</p><hr><h3>Monitor Retry Activity</h3><p>Use Monitoring Metrics:</p><pre><code class="language-ts">const metrics =
  kb.getMonitoringMetrics();
</code></pre><p>High retry counts may indicate API or network issues.</p><hr><h2>Production Recommendations</h2><p>Recommended configuration:</p><pre><code class="language-ts">retry: {
  maxAttempts: 3,
  initialDelay: 1000,
  maxDelay: 30000,
  backoffMultiplier: 2
}
</code></pre><p>Suitable for most production workloads.</p><hr><h2>Troubleshooting</h2><h3>Too Many Retries</h3><p>Check:</p><ul><li><p>Network stability</p></li><li><p>API availability</p></li><li><p>Firewall configuration</p></li></ul><hr><h3>Retries Not Triggering</h3><p>Verify:</p><ul><li><p>retryableErrors configuration</p></li><li><p>Retry feature enabled</p></li><li><p>Error type matches configuration</p></li></ul><hr><h2>Related Pages</h2><ul><li><p>Monitoring</p></li><li><p>Webhooks</p></li><li><p>Error Handling</p></li><li><p>Production Deployment</p></li></ul></body></html><!--EndFragment-->
</body>
</html>