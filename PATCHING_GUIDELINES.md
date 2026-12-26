# Patching guidelines

## Build and test commands

Run from the repository root. Status is for this draft's local baseline, not a claim about CI. No lint or type-check command is defined in `Makefile` or `.github/workflows/`; **not found**. Go and Docker are unavailable in this environment. Do not download dependencies just to establish this baseline.

| Command | Source | Status | Result |
| --- | --- | --- | --- |
| `make test` | `Makefile` (`test`) | run and failed | Invokes `go test -v ./...`; `go` is not installed. |
| `go test -v ./...` | `Makefile` (`test`) | not found | Go executable is unavailable; not run directly. |
| `go build -ldflags "-s" -o run ./cmd` | `Dockerfile` (builder stage) | not found | Go executable is unavailable; not run. |
| `make image` | `Makefile` (`image`) | read from repository (not run) | Requires Docker/build images; not an offline check here. |

The repository does have unit tests in `internal/monitor_test.go` and a Go build in `Dockerfile`. No passing local test or build baseline was established. With a working Go toolchain and dependencies already available, the `Makefile` test target should complete with no failing tests; the Docker build should produce `/app/run` (`Makefile`, `Dockerfile`). Whether either passes here is UNKNOWN.

## Reproduction and control

For a bug in metric handling, authorization, or worker liveness, first show the bad behavior with a focused failing test next to `internal/monitor_test.go`. Use the existing fake Kubernetes and metric clients where possible. For an RBAC bug, show the problematic rule in a rendered or inspected `deployment/helm-chart/templates/rbac.yaml` and the intended rule after the change. For an HTTP bug, show the request to `/up` or `/metrics` and the response from `cmd/main.go`; do not claim a request alone proves worker health. Keep fixtures free of real credentials and production identifiers.

Benign control: a selected HPA for a Deployment with zero current replicas and a nonzero supported metric must still cause a patch to one replica. The existing tests exercise scaling with fake clients (`internal/monitor_test.go`, `internal/monitor.go`). Also check zero metrics when scaling down if the fix touches that branch.

## Fix scope and compatibility

Change the smallest affected component. Follow existing Go style and add tests beside `internal/monitor_test.go` (or beside the component under test). Avoid unrelated refactoring. Preserve CLI flags, `/up` and `/metrics` paths, the exported Prometheus metric names and labels, the strategic merge patch JSON `{"spec":{"replicas":...}}`, and the chart's configurable selector, port, and ServiceAccount settings (`cmd/main.go`, `internal/metrics/metrics.go`, `internal/model.go`, `deployment/helm-chart/values.yaml`). Preserve the controller's Object and External metric support, Deployment-only targets, and zero/one scaling decisions (`Readme.md`, `internal/monitor.go`). Avoid adding per-event blocking or extra API reads without explaining the effect: the informer resyncs each minute and the worker handles its channel sequentially (`internal/monitor.go`).

## Reviewer evidence and approval

A pull request should include a minimal reproduction, the benign control, the exact affected paths, test/build command statuses, and a short explanation of why the change closes the trust boundary without breaking supported scaling. Explain any new RBAC rule or probe behavior. Changes to authentication, authorization, data stores, deployment, or secrets require owning-team review (`.github/CODEOWNERS`). Never include or request a real secret.
