# Alert Rules

PrometheusRule definitions for alerting.

Currently managed via Helm chart `helm/prometheus-rules/`.

Example alert patterns:
- Node alerts (not ready, high CPU/memory)
- Pod alerts (crashed, pending, restart loops)
- Service alerts (endpoint availability)
- Custom application alerts
