# Getting Started

This guide runs Servitor locally for development. It is not a production deployment procedure.

## Requirements

- Node.js 20+
- npm
- Go 1.22+
- Docker Compose v2

## Start the local dependencies

From the repository root:

```sh
docker compose -f deploy/compose.yaml up -d
```

This starts the PostgreSQL and Redis services used by the API.

## Configure and run the API

Copy the example environment file and set a long, random `JWT_SECRET`:

```sh
cp services/api/.env.example services/api/.env
```

Keep `.env` private; it is ignored by Git. The shared `AGENT_TOKEN` is an optional development fallback only. It is accepted only when `NODE_ENV=development` and `ALLOW_DEV_SHARED_TOKEN=true`, and only for the local-development tenant. Prefer per-agent enrollment.

Install dependencies, apply migrations, and start the API:

```sh
cd services/api
npm install
npm run migrate
npm run dev
```

The API listens on port `8080` by default. `GET /health` checks process health; `GET /ready` checks PostgreSQL and Redis.

## Enroll and run an agent

Create a tenant administrator and a one-time enrollment token using the identity endpoints. See the repository's [identity and tenancy guide](https://github.com/romunac/Servitor/blob/main/docs/issue-7-identity-design.md) for request details.

From another terminal, at the repository root:

```sh
cd agent
go build -o servitor-agent ./cmd/servitor-agent
./servitor-agent --api http://localhost:8080 --enroll-token <one-time-enrollment-token> --host-id <host-uuid>
```

Replace `<host-uuid>` with the registered host's UUID. Enrollment is single-use; the agent saves its per-agent credential to `./data/agent-credential` with mode `0600` and reuses it. The bounded offline spool is stored at `./data/spool.jsonl` by default.

For additional agent flags and release installation, see the [agent release guide](https://github.com/romunac/Servitor/blob/main/docs/agent-release.md).

## Local-only network note

The example URL uses plain HTTP on localhost. Before using the API across a network, put it behind TLS. Do not expose the development API directly to the internet or open an inbound firewall port for the agent; the agent sends outbound telemetry.
