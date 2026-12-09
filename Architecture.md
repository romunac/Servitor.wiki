# Architecture

Servitor currently has three main parts: a Linux agent, a Node.js/TypeScript API, and PostgreSQL persistence. Docker Compose provides PostgreSQL and Redis for local development.

## Agent

The Go agent samples CPU and memory from `/proc`, and temperature from supported Linux `hwmon` and thermal-zone files. It sends telemetry batches to the API and keeps a bounded local spool for network interruptions. After enrollment, it stores a per-agent credential locally with restrictive file permissions.

Sensor availability depends on the host's hardware and firmware. A missing temperature reading is not evidence that the machine is cool; it means that temperature telemetry is unavailable.

## API and identity

The Express API provides health/readiness endpoints, agent enrollment and credential management, user authentication, and tenant-scoped operations. Agent credentials are bound to a host and tenant. Enrollment tokens are short-lived and single-use; agent credentials can be rotated or revoked.

The shared `AGENT_TOKEN` path is for local development only and requires both `NODE_ENV=development` and `ALLOW_DEV_SHARED_TOKEN=true`. It is restricted to the local-development tenant. It is not an alternative production credential.

## Telemetry and persistence

Authenticated telemetry batches are validated and persisted transactionally in PostgreSQL. Batch IDs make retries idempotent. The schema covers tenants, hosts, samples, batches, incidents, and audit records. Redis is currently used for readiness checks; queue-based alert processing is future work.

## Fleet health and incidents

Tenant-scoped API routes provide fleet and host views, CSV export, an authenticated server-sent events (SSE) fleet stream, versioned alert policies, incident management, and append-only audit history. Rule evaluation supports sustained-duration thresholds, hysteresis, recovery, and incident deduplication.

Notification intents and delivery attempts are recorded, but email/Web Push delivery is not implemented. Current attempts are marked `skipped`.

## References

- [Identity and tenancy design](https://github.com/romunac/Servitor/blob/main/docs/issue-7-identity-design.md)
- [Fleet and incident workflow design](https://github.com/romunac/Servitor/blob/main/docs/issue-8-dashboard-design.md)
- [Product and architecture blueprint](https://github.com/romunac/Servitor/blob/main/docs/SERVITOR_PRODUCT_ARCHITECTURE_BLUEPRINT.md)
