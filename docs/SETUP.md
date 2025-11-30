# OpenShift Monitoring Stack Setup

## Prerequisites
- kubectl access to OpenShift cluster
- helm 3.x+ installed
- Current context and namespace set appropriately
- Read-only access to some cluster resources (no cluster-admin required)

## Architecture
- **VictoriaMetrics**: Time-series database for metric storage
- **Grafana**: Visualization and dashboarding
- **PrometheusRules**: Alert rules (CRD)
- **ServiceMonitors/PodMonitors/ProbeMonitors**: Scrape target definitions (CRD)

## Quick Start

### 1. Validate Configuration
```bash
task validate
```

### 2. Deploy Stack
```bash
task deploy
```

Or deploy individual components:
```bash
task deploy:victoriaMetrics
task deploy:grafana
task deploy:prometheus-rules
task deploy:monitors
```

### 3. Check Status
```bash
task status
task logs
```

### 4. Cleanup
```bash
task clean
```

## Configuration
- Edit `helm/*/values.yaml` for component-specific configuration
- Use `NAMESPACE` variable to deploy to specific namespace:
  ```bash
  task deploy NAMESPACE=custom-namespace
  ```

## Notes
- Limited to current context and namespace only
- No cluster-admin privileges required
- Some monitoring data may require read-only access permissions
