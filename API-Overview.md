# API Overview

The API is an Express service. It listens on port `8080` by default. `GET /health` reports process health; `GET /ready` checks PostgreSQL and Redis connectivity.

## Authentication

- User routes use short-lived JWT access tokens and rotating refresh tokens.
- Agent telemetry uses a per-agent credential issued through enrollment and bound to a host and tenant.
- Enrollment tokens are single-use and expire after 15 minutes. Credentials can be rotated or revoked.
- The shared `AGENT_TOKEN` is accepted only in development when both `NODE_ENV=development` and `ALLOW_DEV_SHARED_TOKEN=true`; it is restricted to the local-development tenant.
- Tenant operations require tenant membership and role authorization.

## Route groups

`<tenantId>`, `<hostId>`, `<policyId>`, and `<incidentId>` are path parameters.

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/v1/auth/register` | Register a tenant administrator |
| `POST` | `/v1/auth/login` | Authenticate a user |
| `POST` | `/v1/auth/refresh` | Rotate/refresh user tokens |
| `POST` | `/v1/auth/logout` | Revoke a refresh session |
| `POST` | `/v1/admin/users` | Manage tenant users |
| `POST` | `/v1/admin/enrollments` | Create an agent enrollment token |
| `POST` | `/v1/agents/enroll` | Enroll an agent using its one-time token |
| `POST` | `/v1/admin/agents/:hostId/rotate` | Rotate an agent credential |
| `POST` | `/v1/admin/agents/:hostId/revoke` | Revoke an agent credential |
| `POST` | `/v1/telemetry` | Submit an authenticated telemetry batch |
| `GET` | `/v1/tenants/:tenantId/hosts` | List tenant hosts |
| `GET` | `/v1/tenants/:tenantId/fleet` | Read fleet health |
| `GET` | `/v1/tenants/:tenantId/fleet/export` | Export fleet data as CSV |
| `GET` | `/v1/tenants/:tenantId/fleet/stream` | Subscribe to fleet events using SSE |
| `GET` | `/v1/tenants/:tenantId/hosts/:hostId` | Read a host view |
| `GET` / `POST` | `/v1/tenants/:tenantId/policies` | List or create alert policies |
| `PATCH` | `/v1/tenants/:tenantId/policies/:policyId` | Update a policy |
| `POST` | `/v1/tenants/:tenantId/evaluate` | Trigger tenant rule evaluation |
| `GET` | `/v1/tenants/:tenantId/incidents` | List incidents |
| `GET` | `/v1/tenants/:tenantId/incidents/:incidentId` | Read an incident |
| `POST` | `/v1/tenants/:tenantId/incidents/:incidentId/acknowledge` | Acknowledge an incident |
| `POST` | `/v1/tenants/:tenantId/incidents/:incidentId/assign` | Assign an incident |
| `POST` | `/v1/tenants/:tenantId/incidents/:incidentId/notes` | Add an incident note |
| `POST` | `/v1/tenants/:tenantId/incidents/:incidentId/severity` | Change incident severity |
| `POST` | `/v1/tenants/:tenantId/incidents/:incidentId/resolve` | Resolve an incident |
| `GET` | `/v1/tenants/:tenantId/audit` | Read tenant audit history |

Routes that access tenant data require tenant membership; administrative and write routes have role checks. Consult the current [API implementation](https://github.com/romunac/Servitor/blob/main/services/api/src/server.ts) and [identity guide](https://github.com/romunac/Servitor/blob/main/docs/issue-7-identity-design.md) for request and response schemas.

## Alert delivery caveat

Policies can be evaluated and incidents opened or updated, but email/Web Push delivery is not implemented. Notification delivery attempts are recorded as skipped; do not treat the current API as a guaranteed alerting service.
