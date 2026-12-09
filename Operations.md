# Operations

This page summarizes operational guidance for the current MVP. Production use requires additional hardening and validation.

## Health checks

- `GET /health` indicates whether the API process is responding.
- `GET /ready` checks PostgreSQL and Redis availability.
- Fleet health states are `healthy`, `stale`, `offline`, and `sensor_missing`. A host can lack temperature telemetry because sensor exposure varies by hardware and firmware.

## Host and network preparation

The initial deployment target is Ubuntu Server with outbound HTTPS/TLS access from the agent to the API. The agent does not need an inbound firewall port. Do not expose the development HTTP API directly to the internet.

The [Linux host preparation guide](https://github.com/romunac/Servitor/blob/main/Servitor_Linux_Host_Guide.md) covers OS updates, SSH, UFW, Fail2Ban, and basic checks. Those steps prepare the OS; they do not install or activate Servitor.

See the [supported host and sensor matrix](https://github.com/romunac/Servitor/blob/main/docs/supported-hosts.md) for support status and evidence requirements.

## Credentials and access

- Keep `.env` files and all real credentials out of Git.
- Use a long, random `JWT_SECRET`.
- Use per-agent enrollment credentials. The shared `AGENT_TOKEN` is restricted to local development with explicit configuration.
- Revoke compromised agent credentials and rotate credentials when required.
- Configure TLS before any non-local use.

## Backups and recovery

PostgreSQL backup, separate-database restore, and restore verification steps are documented in the [backup and restore procedure](https://github.com/romunac/Servitor/blob/main/docs/postgres-backup-restore.md). Production backup schedules, retention, recovery objectives, and tested restore evidence still need to be established for each deployment.

## Agent installation and rollback

The [agent release guide](https://github.com/romunac/Servitor/blob/main/docs/agent-release.md) covers release artifacts, installation, updates, and rollback. Releases target Linux amd64 and arm64; CI build output does not replace validation on representative physical hosts.

## Troubleshooting

| Symptom | Checks |
|---|---|
| API is unreachable | Confirm the API is listening on the expected port and check `GET /health`. |
| API is not ready | Check PostgreSQL and Redis connectivity with `GET /ready`. |
| Agent reports auth errors | Confirm the host ID, enrollment state, credential file, and tenant enrollment. Do not use the development shared token outside its permitted local configuration. |
| No temperature appears | Check whether the host exposes readings under `/sys/class/hwmon` or `/sys/class/thermal`; support varies by hardware. |
| Telemetry stops during a network outage | The agent has a bounded offline spool; restore outbound connectivity and inspect agent logs and spool behavior. |

## Performance and alerting

The under-1% CPU, under-50 MB memory, and under-five-second alert figures are targets. See the [benchmark procedure](https://github.com/romunac/Servitor/blob/main/docs/agent-benchmark-baseline.md) for measurement conditions. Email/Web Push delivery is not implemented, so current notification attempts remain skipped.
