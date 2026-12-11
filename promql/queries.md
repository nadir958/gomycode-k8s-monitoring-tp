# PromQL Queries for Kubernetes & Application Analysis

## 1. Cluster Health (CPU, Memory, Pods)
- **CPU Usage per Pod (5m rate)**:
  ```promql
  sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (namespace, pod)
  ```
- **Average Node CPU Utilization (15m)**:
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```
- **Memory Usage per Pod**:
  ```promql
  sum(container_memory_working_set_bytes{container!=""}) by (namespace, pod)
  ```
- **Running vs Failed Pods**:
  ```promql
  sum by (phase) (kube_pod_status_phase)
  ```

## 2. Application Performance (Latency & Errors)
- **95th Percentile Request Latency (Histogram)**:
  ```promql
  histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
  ```
- **5xx Error Rate (%)**:
  ```promql
  (sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) * 100
  ```

## 3. Network & Storage
- **Network Receive / Transmit (bytes/sec)**:
  ```promql
  sum(rate(container_network_receive_bytes_total[5m])) by (pod)
  sum(rate(container_network_transmit_bytes_total[5m])) by (pod)
  ```
- **Average Disk Usage over 1h (`avg_over_time`)**:
  ```promql
  avg_over_time((1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes))[1h:5m]) * 100
  ```

## 4. PromQL vs SQL
- **PromQL** is optimized for time-series vectors (`rate()`, `increase()`, `histogram_quantile()`), automatic label matching, and sliding windows (`[5m]`).
- **SQL** excels at relational joins and tabular aggregations (`GROUP BY`, `JOIN`), whereas PromQL avoids joins in favor of label-set matching (`on()`, `ignoring()`).
