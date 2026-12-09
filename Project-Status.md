# Project Status

Servitor is an MVP engineering foundation for Linux telemetry collection, authenticated API ingestion, and tenant-scoped fleet and incident workflows. Product goals and roadmap items are not all implemented.

## Implemented

- Go Linux agent collecting CPU and memory from `/proc`, and temperature from supported `hwmon` and thermal-zone sources.
- Bounded offline telemetry spool and per-agent credential storage.
- Telemetry validation, transactional PostgreSQL persistence, and idempotent batch retries.
- Single-use agent enrollment tokens, host-bound revocable/rotatable credentials, user authentication, and tenant RBAC.
- Tenant-scoped host and fleet views, health states, CSV export, and an authenticated SSE fleet stream.
- Versioned alert policies with sustained-duration thresholds, hysteresis, and recovery.
- Asynchronous rule evaluation, incident deduplication, incident workflow, and append-only audit history.
- Notification intents and recorded delivery attempts.
- Local PostgreSQL and Redis configuration via Docker Compose.

## Not yet implemented or not yet demonstrated

- Email or Web Push delivery. Notification attempts are recorded as `skipped`.
- Dashboard UI, PDF reporting, and production-grade deployment configuration.
- Production TLS setup, retention controls, backups, monitoring, and service objectives.
- Hardware-validated sensor coverage and performance benchmarks across representative hosts.
- Predictive thermal anomaly detection and remediation hooks.

The agent is an operational aid, not guaranteed hardware protection. Until a delivery channel is implemented and validated, the project must not be described as providing automatic alerts or protection.

## Validation status

The repository README records passing API typecheck/build and PostgreSQL-backed tests, Go formatting/vet/tests and Linux amd64/arm64 builds, plus integration and smoke-test evidence for the current feature set. Check the [README](https://github.com/romunac/Servitor#ci-and-release-evidence) and [CI workflows](https://github.com/romunac/Servitor/actions) for the latest results.

## Roadmap

The v2 direction includes explainable predictive thermal anomaly detection, customer-approved remediation hooks, and read-only discovery of container and cloud context. These are future capabilities, not current features.

See the [product and architecture blueprint](https://github.com/romunac/Servitor/blob/main/docs/SERVITOR_PRODUCT_ARCHITECTURE_BLUEPRINT.md) for broader product goals.
