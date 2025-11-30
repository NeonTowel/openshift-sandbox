# AGENTS.md

## Build/Test Commands
- Initialize: `task init` (add Helm repos and pull default values)
- Pull charts: `task pull:victoriaMetrics`, `task pull:grafana`, `task pull:prometheus-community`
- Validate: `task validate` (lints all helm charts)
- Validate manifests: `task validate:manifests` (requires kubeval)
- Deploy: `task deploy` or `task deploy:victoriaMetrics` (individual components)
- Status: `task status` (check pod/service health)
- Logs: `task logs` (tail monitoring pods)
- Cleanup: `task clean` (remove stack)

## Architecture
- **Stack**: VictoriaMetrics (vmsingle) + Grafana + PrometheusRules + Pod/Probe/ServiceMonitors
- **Deployment**: Helm charts only (no custom code)
- **Namespace**: Single current context/namespace only (read-only access to some resources)
- **Structure**: helm/{victoriaMetrics,grafana,prometheus-rules,monitors}, manifests/, dashboards/grafana/, alerts/

## Code Style & Conventions
- YAML: 2-space indentation, clear resource naming
- Helm: Use values.yaml for configuration, templating for flexibility
- Naming: kebab-case for resources, camelCase for helm values
- Limits: Operate only in current context/namespace, no cluster-admin assumptions
- Comments: Document non-standard configurations in manifests

## Dependencies & Tools
- Requires: kubectl, helm (3.x+), go-task
- Optional: kubeval for manifest validation
- Access: Limited to read-only on some resources, single namespace scope
