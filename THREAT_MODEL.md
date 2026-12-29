# Threat model (draft for the owning team to review)

## Scope and runtime

This Go controller watches selected Kubernetes autoscaling/v2 HPAs across all namespaces. It reads Object and External metrics and patches Deployment replica counts to zero or one. It also serves health and Prometheus metrics over HTTP. It runs locally against a cluster or as a container deployed with the Helm chart. See `Readme.md`, `cmd/main.go`, `internal/monitor.go`, `Dockerfile`, and `deployment/helm-chart/templates/deployment.yaml`.

## Entry points

- CLI `main` reads `--kube-config`, `--development-mode`, `--port`, and `--hpa-selector` in `cmd/main.go`. The Docker entry point is `/app/run` (`Dockerfile`). `Makefile` has `local` and `run` targets; `Readme.md` documents local execution.
- HTTP `GET /up` (and other methods on that path) calls `UpEndpointHandler`; `/metrics` uses the Prometheus handler. Both are registered on the default mux in `cmd/main.go`. The Helm liveness and readiness probes use `/up` (`deployment/helm-chart/templates/deployment.yaml`). There is no application authentication on these handlers (`cmd/main.go`).
- The informer lists/watches selected HPAs, resyncs every minute, and processes Add and Update events through an in-process channel and `actualizeHpaState`. Delete updates a gauge but does not enqueue work (`internal/monitor.go`, `SetupHpaInformer`). The worker reads metric APIs and patches Deployments (`internal/monitor.go`, `actualizeHpaTargetState`). There is no external queue consumer or separate scheduled job in the controller code.
- CI triggers: push and pull request to `main`, plus a cron schedule, run CodeQL (`.github/workflows/codeql.yml`); push to `main` and manual `workflow_dispatch` run the chart release workflow (`.github/workflows/release.yaml`).

## Inputs and trust boundaries

- Operator-provided CLI flags select the Kubernetes config, HPA label selector, HTTP port, and log mode (`cmd/main.go`). The config path is passed to `clientcmd.BuildConfigFromFlags`; the configuration is logged at startup. The Kubernetes client identity comes from that config or the environment used by client-go. Which identity is used in each deployment is UNKNOWN.
- Kubernetes HPA labels decide which objects enter the informer. HPA namespace, name, status, metric types and selectors, scaling behavior, and `scaleTargetRef` feed metric reads and scaling decisions (`internal/monitor.go`). An HPA author who can match the selector can influence the Deployment target in that HPA's namespace. The controller does not check that author's Deployment patch permission (`internal/monitor.go`, `scaleHpaTarget`). Kubernetes API authorization of the controller is governed by its identity and RBAC; the default chart binds a cluster-wide ClusterRole to its ServiceAccount (`deployment/helm-chart/templates/rbac.yaml`). Actual cluster admission policy is UNKNOWN.
- Custom and external metrics are read through Kubernetes metrics APIs. Returned values determine whether to scale from zero or to zero (`internal/monitor.go`, `requestIfObjectMetricValueIsZero`, `requestIfExternalMetricValueIsZero`, `extractMetricValuesFromCurrentMetrics`). Metric producer integrity is UNKNOWN.
- HTTP requests reach `/up` and `/metrics` without handler-level authorization. Metrics expose target namespace and HPA name labels (`cmd/main.go`, `internal/metrics/metrics.go`). Exposure beyond the chart's Service is UNKNOWN (`deployment/helm-chart/templates/deployment.yaml`).
- Chart values control selector, port, image, ServiceAccount/RBAC defaults, pod resources, alert rules, and dashboard (`deployment/helm-chart/values.yaml`, `deployment/helm-chart/templates/`). People allowed to set chart values are UNKNOWN. Push and manual release events cross into a workflow using `GITHUB_TOKEN` by name (`.github/workflows/release.yaml`); repository permission policy is UNKNOWN.

## Assets

Deployment availability and replica counts; HPA specifications and status; custom and external metric values; Kubernetes client credentials (kubeconfig or in-cluster ServiceAccount identity); the chart's `hpa-scale-to-zero` ServiceAccount and cluster-wide Deployment get/patch and HPA list/watch/get and metric get/list roles; target names in logs and metrics; release workflow `GITHUB_TOKEN`. See `cmd/main.go`, `internal/monitor.go`, `internal/metrics/metrics.go`, `deployment/helm-chart/templates/rbac.yaml`, and `.github/workflows/release.yaml`.

## Assessment-reported weaknesses

These items come from an assessment and have not all been confirmed live.

- **Low — Wildcard metric reads across namespaces.** The default ClusterRole grants get on all custom metric resources and get/list on all external metric resources (`deployment/helm-chart/templates/rbac.yaml`).
- **Low — HPA labeler can direct the controller's Deployment patch authority.** A selected HPA can point at a Deployment in its namespace even when the HPA editor lacks direct patch rights (`internal/monitor.go`, `scaleHpaTarget`; `deployment/helm-chart/templates/rbac.yaml`).
- **Low — Constant health response despite a stopped worker.** A recovered panic ends the worker loop while `/up` continues to respond and the informer can block sending to the unbuffered channel (`internal/monitor.go`, `actualizeHpaState`, `SetupHpaInformer`; `cmd/main.go`, `UpEndpointHandler`).

## Out of scope and assumptions

The assessment also reports **Medium** exposure of production identifiers in public pull requests and issues. Those bodies are not files in this repository; remediation of that history is out of scope for a source patch. Do not copy those identifiers into tests or documentation. The permissions of HPA editors, network access to the HTTP Service, actual metric producers, and production RBAC overrides are UNKNOWN. The demo manifests and third-party dependencies are not modeled as controller entry points (`demo/`, `go.mod`).
