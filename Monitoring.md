<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Monitoring</h1><p>The SDK includes built-in monitoring and performance tracking utilities.</p><p>Use monitoring to track API health, request latency, success rates, and overall payment system performance.</p><hr><h2>Why Monitoring Matters</h2><p>Monitoring helps you:</p><ul><li><p>Detect outages quickly</p></li><li><p>Measure API latency</p></li><li><p>Track success rates</p></li><li><p>Identify performance bottlenecks</p></li><li><p>Improve reliability</p></li></ul><hr><h2>Get Metrics</h2><pre><code class="language-ts">const metrics =
  kb.getMonitoringMetrics();

console.log(metrics);
</code></pre><p>Example:</p><pre><code class="language-ts">{
  totalRequests: 150,
  successfulRequests: 145,
  failedRequests: 5,
  successRate: 96.67,
  averageLatency: 245
}
</code></pre><hr><h2>Available Metrics</h2>
Metric | Description
-- | --
totalRequests | Total API requests
successfulRequests | Successful requests
failedRequests | Failed requests
successRate | Success percentage
averageLatency | Average response time

<hr><h2>Monitor API Usage</h2><pre><code class="language-ts">const metrics =
  kb.getMonitoringMetrics();

console.log(
  "Total Requests:",
  metrics.totalRequests
);

console.log(
  "Success Rate:",
  metrics.successRate
);
</code></pre><hr><h2>Clear Metrics</h2><p>Reset collected metrics:</p><pre><code class="language-ts">kb.clearMonitoringMetrics();
</code></pre><p>Useful when starting a new monitoring period.</p><hr><h2>Health Check</h2><p>Perform a simple API availability test:</p><pre><code class="language-ts">const health =
  await kb.healthCheck();

console.log(
  health.healthy
);
</code></pre><p>Response:</p><pre><code class="language-ts">{
  healthy: true,
  latency: 184
}
</code></pre><hr><h2>Health Check With Timeout</h2><pre><code class="language-ts">const health =
  await kb.healthCheckWithTimeout(
    5000
  );
</code></pre><p>This fails if the API does not respond within 5 seconds.</p><hr><h2>Continuous Monitoring</h2><p>Example:</p><pre><code class="language-ts">setInterval(
  async () =&gt; {
    const health =
      await kb.healthCheck();

    if (!health.healthy) {
      console.error(
        "API is unavailable"
      );
    }
  },
  30000
);
</code></pre><p>Checks API health every 30 seconds.</p><hr><h2>Dashboard Example</h2><pre><code class="language-ts">const metrics =
  kb.getMonitoringMetrics();

console.log({
  requests:
    metrics.totalRequests,

  successRate:
    metrics.successRate,

  latency:
    metrics.averageLatency,
});
</code></pre><p>Example output:</p><pre><code class="language-text">Requests: 245
Success Rate: 98.4%
Average Latency: 231ms
</code></pre><hr><h2>Alerting Example</h2><pre><code class="language-ts">const health =
  await kb.healthCheck();

if (!health.healthy) {
  sendAlert(
    "Kapital Bank API Down"
  );
}
</code></pre><p>Can be integrated with:</p><ul><li><p>Telegram</p></li><li><p>Discord</p></li><li><p>Slack</p></li><li><p>Email</p></li><li><p>PagerDuty</p></li></ul><hr><h2>Typical Monitoring Flow</h2><pre><code class="language-text">API Request
      ↓
Track Metrics
      ↓
Measure Latency
      ↓
Update Statistics
      ↓
Generate Reports
      ↓
Alert If Needed
</code></pre><hr><h2>Production Recommendations</h2><h3>Run Health Checks</h3><p>Recommended interval:</p><pre><code class="language-text">Every 30–60 seconds
</code></pre><hr><h3>Track Success Rate</h3><p>Investigate when:</p><pre><code class="language-text">Success Rate &lt; 95%
</code></pre><hr><h3>Monitor Latency</h3><p>Investigate when:</p><pre><code class="language-text">Average Latency &gt; 2000ms
</code></pre><hr><h3>Store Metrics</h3><p>Send metrics to:</p><ul><li><p>Prometheus</p></li><li><p>Grafana</p></li><li><p>Datadog</p></li><li><p>New Relic</p></li><li><p>Custom Dashboards</p></li></ul><hr><h2>Troubleshooting</h2><h3>High Latency</h3><p>Check:</p><ul><li><p>Network connection</p></li><li><p>Kapital Bank API status</p></li><li><p>Server load</p></li></ul><hr><h3>Low Success Rate</h3><p>Check:</p><ul><li><p>Credentials</p></li><li><p>Connectivity</p></li><li><p>Invalid requests</p></li><li><p>API availability</p></li></ul><hr><h2>Related Pages</h2><ul><li><p>Retry System</p></li><li><p>Webhooks</p></li><li><p>Telegram Notifications</p></li><li><p>Discord Notifications</p></li><li><p>Production Deployment</p></li></ul></body></html><!--EndFragment-->
</body>
</html>