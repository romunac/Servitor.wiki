# Servitor

Servitor is an early-stage Linux telemetry and infrastructure observability project for small and medium-sized businesses. A local agent collects host signals and sends them to an API for fleet health and incident management.

This wiki documents the implementation currently in the repository. It distinguishes working capabilities from product goals and planned work.

## Start here

- [[Getting Started]] — run the API, local dependencies, and agent in a development environment.
- [[Architecture]] — how the agent, API, database, and incident workflow fit together.
- [[API Overview]] — available API routes and authentication model.
- [[Operations]] — health checks, host support, security, backups, and releases.
- [[Project Status]] — implemented capabilities, limitations, and roadmap.

## Important limitations

Servitor is an MVP engineering foundation, not a production-ready monitoring service. Email and Web Push delivery are not implemented; notification attempts are recorded as skipped. Performance figures such as under 1% CPU, under 50 MB RAM, and alerts within five seconds are targets, not measured guarantees. The system is an operational aid, not automatic hardware protection.

## Source documentation

The [repository README](https://github.com/romunac/Servitor#servitor) and [docs directory](https://github.com/romunac/Servitor/tree/main/docs) are the canonical sources for implementation and operational detail.
