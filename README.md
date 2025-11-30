# OpenShift Monitoring Stack

Helm-based deployment for VictoriaMetrics, Grafana, PrometheusRules, and monitoring targets (ServiceMonitors, PodMonitors, ProbeMonitors).

## Quick Start

```bash
# Validate Helm charts
task validate

# Deploy to current namespace
task deploy

# Check status
task status

# Tail logs
task logs

# Cleanup
task clean
```

## Structure

```
helm/
├── victoriaMetrics/     # Time-series database
├── grafana/            # Visualization & dashboards
├── prometheus-rules/   # Alert rules (PrometheusRule CRD)
└── monitors/           # ServiceMonitor/PodMonitor/ProbeMonitor definitions

dashboards/grafana/     # Grafana JSON dashboards
alerts/                 # Alert rule references
manifests/              # Raw YAML manifests (reference only)
scripts/                # Helper scripts
docs/                   # Documentation
```

## Requirements

- kubectl access to OpenShift cluster
- helm 3.x+
- go-task
- Current context/namespace configured

## Key Tasks

| Task | Purpose |
|------|---------|
| `task validate` | Lint all Helm charts |
| `task deploy` | Deploy entire stack |
| `task deploy:COMPONENT` | Deploy single component |
| `task status` | Check pod/service health |
| `task logs` | Tail monitoring pod logs |
| `task clean` | Remove all deployments |

See `docs/SETUP.md` for detailed setup instructions.
