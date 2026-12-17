# Olympus

[![CI](https://github.com/mathif92/olympus/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/mathif92/olympus/actions/workflows/ci.yml)

An on-premise cloud platform, built from a family of small, focused Go
services. Each service is a self-contained microservice exposing a named,
HTTP-based API over the same multi-tenant spine: `accounts → projects →
resources`, with PostgreSQL holding metadata (managed by goose migrations) and
an audit trail. They share one codebase-wide layout, so learning one service
transfers to the rest.

## The platform

Olympus provides the classic building blocks of a cloud, one service at a time:

- **Store objects** — Amphora, an S3-compatible object storage service
  with streaming I/O and SHA-256 ETags.
- **Hold configuration & secrets** — Paramdora, an AWS-SSM-parameter-store-style
  service with versioned parameters and AES-256-GCM encrypted secure strings.
- **Run compute** — Hephaestus, an EC2-equivalent compute control plane with a
  pluggable provisioner, instance lifecycle, volumes, snapshots, key pairs and
  security groups.
- **Manage Kubernetes** — Orpheus, an EKS-equivalent managed-Kubernetes control
  plane with pluggable provisioning: clusters, node groups and kubeconfigs
  (real provisioning via a live Kubernetes API).
- **Host managed databases** — Clio, an RDS-equivalent managed-relational-database
  control plane with engine/size catalogs, instance start/stop, and
  point-in-time snapshots (real provisioning via actual PostgreSQL containers).
- **Cache in memory** — Mneme, an ElastiCache-equivalent managed-cache control
  plane with engine/node-type catalogs and point-in-time snapshots (real
  provisioning via actual Redis containers).
- **Deliver messages** — Iris, an SQS + SNS-equivalent messaging broker with
  queues (visibility + retention), topics, queue fan-out and real webhook HTTP
  delivery; the broker itself, so published messages survive restarts.
- **Control who does what** — Themis, an IAM service: multi-tenant
  users/groups/roles/policies, AWS-style access keys and HS256 JWTs. Every
  service now authorizes requests against Themis (Bearer JWT + `/authorize`),
  so access is enforced per action/resource and fails closed.
- **Run serverless functions** — Prometheus, a Lambda-equivalent service:
  upload a code zip for one of 8 runtimes (Python, Node/JS, TypeScript, Java,
  Go, Rust, C#/.NET, Ruby), deploy it as an immutable version, and invoke it
  with a JSON event in a resource-constrained Docker container.
- **Operate it all** — Console, a web console (React SPA + Go gateway) that
  drives every service from one origin: one panel per service, browsing and
  operating real resources end to end. The SPA sends the selected account as
  `X-Account-Id` and the Themis JWT as `Authorization: Bearer <token>` on each
  request; the gateway forwards both to the backends, which enforce policy.
- **Deploy it anywhere** — install the whole platform into any Kubernetes
  cluster (all services + bundled Postgres/Redis/MinIO) with a single command:
  `deploy/install.sh` on kind/minikube/Docker Desktop, or `--registry` on any
  cloud cluster. The `deploy/helm/olympus` umbrella chart backs it. See
  [deploy/helm/INSTALL.md](deploy/helm/INSTALL.md) — which also sketches the
  no-Kubernetes option of running the plain Go binaries across a small cluster
  of VMs/servers.

Each service is stateless, scales horizontally, and keeps its state in
Postgres. Internal references stay mythological (the Greek gods dwell on
Olympus; they forged, stored, and safeguarded here).

## Maturity & roadmap

This is a working **control-plane skeleton** with one fully real data path
(IAM + object storage). It runs end to end, exercises cleanly through the
console, and deploys with one command — but it is not yet a production cloud.

**What is real today**

- Themis IAM (identities, policies, access keys, JWTs) enforced on every
  service via the shared `authz` module (fail-closed).
- Amphora object storage backed by MinIO (streaming I/O, ETag hashing, atomic
  metadata writes).
- Multi-tenant Postgres-backed CRUD across all services, audit logs, goose
  schema management.
- One-command install into any Kubernetes cluster (`deploy/install.sh`) or the
  documented bare-VM layout.

**What is still stubbed / pending**

- Hephaestus, Orpheus, Clio, Mneme ship **mock provisioners** by default: the
  control planes and console panels are fully usable, but no compute / managed
  DB / managed cache / managed K8s resources actually exist until you enable
  the `docker` / `kube` provisioners (host Docker socket or kubeconfig).
- Single-node Postgres, single-node MinIO, single-node Redis — no HA, no
  failover, no backups/DR for the data plane.
- No TLS by default, no key/secret rotation, no service-to-service auth beyond
  the shared `THEMIS_JWT_SECRET`.
- No real observability stack (metrics/tracing/log aggregation) and no upgrade
  path beyond `helm upgrade`.

**Planned next**

1. Real provisioners: compute (Hephaestus), managed DBs/caches (Clio/Mneme),
   managed K8s (Orpheus) — as first-class resources, not mocks.
2. Data-plane HA: Postgres replication + failover, MinIO distributed mode,
   backups + restore.
3. TLS everywhere, per-service credentials, secret rotation.
4. Observability: metrics, tracing, central logs, dashboards.

This list lives here so the state is explicit: treat the platform as an
exerciseable early-stage system, not a hardened product.

## What this proves

- **Platform breadth in Go**: ten small services on one multi-tenant spine
  (`accounts → projects → resources`), each with migrations, audit logging,
  health probes and a consistent HTTP layout.
- **IAM and authorization design**: AWS-style access keys (only hashes
  stored), groups/roles/policies with wildcards and explicit-deny precedence,
  HS256 JWTs, and a shared `authz` middleware that enforces per-action policy
  on every service and fails closed.
- **Infrastructure packaging**: testcontainers-based integration suites,
  Docker Compose per service, a Helm umbrella chart and a one-command
  installer for kind/minikube/remote clusters; provisioners swap between mock
  and real data planes (MinIO, Dockerized Postgres/Redis, live Kubernetes API,
  Docker function execution).
- **Pragmatic scope control**: the README states plainly what is real and
  what is a mock — useful evidence of honesty about maturity, not a claim of
  production readiness.

**What a client could use it for:** a reference or review baseline for
platform/control-plane design, IAM integration, testcontainers adoption,
Helm/Kubernetes packaging, or Go service layout. It is not a drop-in
replacement for a managed cloud.

## Services

| Service    | Port      | Postgres (host) | What it does                                          | Module                              |
| ---------- | --------- | --------------- | ----------------------------------------------------- | ----------------------------------- |
| **amphora** | `:8080`   | `15432`         | S3-compatible object storage (local/hybrid/minio backends) | `github.com/mathif92/olympus/amphora` |
| **paramdora** | `:8083` | `15433`       | Multi-tenant parameter store with versioning + encryption | `github.com/mathif92/olympus/paramdora` |
| **hephaestus** | `:8084` | `15434`   | EC2-equivalent compute control plane (pluggable provisioner) | `github.com/mathif92/olympus/hephaestus` |
| **orpheus** | `:8086` | `15435`   | EKS-equivalent managed Kubernetes (mock or real `kube` provisioner) | `github.com/mathif92/olympus/orpheus` |
| **clio**    | `:8087` | `15436`   | RDS-equivalent managed relational databases (mock or real `docker` provisioner) | `github.com/mathif92/olympus/clio` |
| **mneme**   | `:8088` | `15437`   | ElastiCache-equivalent managed in-memory caches (mock or real `docker` provisioner) | `github.com/mathif92/olympus/mneme` |
| **iris**    | `:8089` | `15438`   | SQS + SNS-equivalent messaging broker (queues, topics, fan-out, webhooks) | `github.com/mathif92/olympus/iris` |
| **themis**  | `:8091` | `15439`   | IAM: users/groups/roles/policies, access keys, JWTs, policy evaluation | `github.com/mathif92/olympus/themis` |
| **prometheus** | `:8092` | `15440` | Serverless functions (λ): 8 Docker runtimes, zip upload, versioning, JSON-event invoke | `github.com/mathif92/olympus/prometheus` |
| **authz**   | —       | —         | Shared library: verifies Themis JWTs and enforces `/authorize` in every service | `github.com/mathif92/olympus/authz` |
| **console**  | `:8090` | —         | Web console: React SPA served by a Go gateway that reverse-proxies `/api/<service>/*` to every service above | `github.com/mathif92/olympus/console` |

Read the per-service README for the full API and quick-start:

- [amphora/README.md](amphora/README.md)
- [paramdora/README.md](paramdora/README.md)
- [hephaestus/README.md](hephaestus/README.md)
- [orpheus/README.md](orpheus/README.md)
- [clio/README.md](clio/README.md)
- [mneme/README.md](mneme/README.md)
- [iris/README.md](iris/README.md)
- [themis/README.md](themis/README.md)
- [prometheus/README.md](prometheus/README.md)
- [console/README.md](console/README.md)

## Architecture at a glance

- **Control plane, one module per service.** Services are independent Go
  modules that follow the same layout (`cmd/app`, HTTP handlers, `pkg/service`,
  `pkg/database`, goose migrations, `tests/integration`). Each is configured
  by environment variables and keeps metadata in Postgres; no session state is
  held in the process.
- **Request path.** Browser SPA → console gateway (`:8090`) → `/api/<service>/*`
  → service. The console is only a reverse proxy and static file server: it
  forwards the `Authorization` and `X-Account-Id` headers untouched and does
  not make authorization decisions itself.
- **Per-service authorization.** Every service wraps its routes with the
  shared `authz` middleware. Policies are evaluated by Themis, so the policy
  is central while enforcement is local to each service.
- **Data planes are pluggable.** `amphora` (local/hybrid/MinIO),
  `clio` (mock or Dockerized PostgreSQL), `mneme` (mock or Dockerized Redis),
  `orpheus` (mock or live Kubernetes API via kubeconfig), `prometheus` (mock
  or Docker executor), and `iris` (Postgres-backed queues/topics with HTTP
  webhook delivery; no external broker). The bundled platform chart runs one
  Postgres server, Redis and MinIO for the whole stack.

## Authentication & JWT flow

1. In Themis, create an account/project, a user (or role token), access keys
   and policies. The access-key secret is returned once; only its SHA-256 hash
   is stored.
2. Exchange an access key at Themis `POST /tokens` for a short-lived HS256 JWT
   signed with `THEMIS_JWT_SECRET`.
3. Send `Authorization: Bearer <JWT>` (and the account as `X-Account-Id`) to
   any service, directly or through the console gateway.
4. The service's `authz` middleware verifies the JWT locally, derives
   `action = "<service>:<METHOD>"` and `resource = "<request path>"`, and calls
   Themis `POST /authorize` with the account, project and principal.
5. Access is **fail closed**: missing/invalid/expired token → `401`, explicit
   or implicit deny → `403`, Themis unreachable or evaluation error → `503`.
   On allow, the middleware binds `X-Account-Id` from the token's account
   claim so handlers scope every row by account and project.

The dev default `THEMIS_JWT_SECRET` is `dev-secret-change-me` and must be the
same across Themis and every service. Override it (and the database
credentials) for any real deployment; see `authz/README.md` and
`themis/README.md` for the full contracts.

## Build, test & deploy

Each service directory is its own Go module (Go 1.25.7; `console` targets
Go 1.23.3). From a service directory:

```bash
make up          # start that service's local infra (docker-compose)
make run         # run the service against it
make build       # build the binary + go build ./...
make test        # unit tests (where present)
make test-it     # testcontainers integration suite (needs Docker)
make down        # stop local infra
```

For the console: `cd web && npm ci && npm run build` (writes the SPA into
`console/web/console`), then `cd console && make build && make test` and
`make run`. `authz` is a shared library: `cd authz && go test ./...`.

| Service | Directory | `make test` (unit) | `make test-it` (Docker) | Integration infra |
|---------|-----------|--------------------|-------------------------|-------------------|
| authz | `authz/` | yes, via `go test ./...` | — | — |
| amphora | `amphora/` | `cmd/app/test` | yes | Postgres, Redis, MinIO containers |
| paramdora | `paramdora/` | no test files | yes | Postgres container |
| hephaestus | `hephaestus/` | no test files | yes | Postgres container |
| orpheus | `orpheus/` | no test files | yes | Postgres + K3s containers |
| clio | `clio/` | no test files | yes (DB engine tests need `RUN_DOCKER_TESTS=1`) | Postgres container (+ Dockerized PostgreSQL for live test) |
| mneme | `mneme/` | no test files | yes (Redis engine tests need `RUN_DOCKER_TESTS=1`) | Postgres container (+ Dockerized Redis for live test) |
| iris | `iris/` | no test files | yes | Postgres container; webhook receiver is in-process |
| themis | `themis/` | no test files | yes | Postgres container |
| prometheus | `prometheus/` | `pkg` unit tests | yes (Docker executor tests need `RUN_DOCKER_TESTS=1`) | Postgres container (+ Docker daemon for live executor) |
| console | `console/` | no test files | — | — |

`make test-it` for `clio`, `mneme` and `prometheus` runs the default suite;
the live-engine tests are opt-in with `RUN_DOCKER_TESTS=1` as shown in each
service README. `orpheus`'s live K3s test is opt-in with `RUN_K8S_TESTS=1`.

CI (`.github/workflows/ci.yml`) runs `gofmt`, `go vet`, `go build` and unit
tests for every module, the default testcontainers integration suite for each
of the nine services that have one, and the console web build. The opt-in live
Docker-engine and K3s tests stay local because they need a privileged Docker
daemon or external network.

**Deploy:**

```bash
# Whole platform into a local kind/minikube/Docker Desktop cluster
./deploy/install.sh --context <kube-context>

# Any remote cluster: build + push images to a registry you own
./deploy/install.sh --context <kube-context> --registry <registry>/<namespace>

# Or install the Helm umbrella chart manually / use prebuilt images
helm install olympus deploy/helm/olympus -n olympus --create-namespace
./deploy/install.sh --help
```

The installer and chart require `kubectl`, `helm` and `docker`; secrets are
generated once on install. See [deploy/helm/INSTALL.md](deploy/helm/INSTALL.md)
for values, ingress, secret handling and the bare-VM option. There are no
published production images or hosted demo in this repository.

## Shared conventions

Every service follows the same shape:

```
cmd/app/main.go              HTTP server entry point, health probe, backend selection
internal/handler/            HTTP handlers
pkg/
  ├── service.go             Business logic (multi-tenant CRUD + orchestration)
  └── database/              Postgres client + goose migration runner
migrations/                  Numbered goose SQL files (applied automatically at startup)
tests/integration/           testcontainers-backed tests (Postgres, and infrastructure per service)
specs/                       Design notes + a PlantUML architecture diagram (rendered .png in the README)
Makefile                     build / run / fmt / vet / test targets
```

Cross-cutting patterns:

- **Multi-tenancy**: every request carries an `X-Account-Id` header; all rows are
  scoped by `account_id`, and resources live under `projects` ownership.
- **IAM everywhere**: services share the `authz` module. Each backend verifies a
  Themis-issued `Authorization: Bearer <JWT>` locally (shared `THEMIS_JWT_SECRET`),
  then asks Themis `/authorize` for `action`/`resource` before acting — missing
  token → 401, explicit/implicit deny → 403, Themis unreachable → 503 (fail
  closed). Actions are `<service>:<METHOD>` (e.g. `iris:POST`) on `<path>`
  resources (e.g. `/queues`); policies use AWS-style `*` wildcards.
- **Metadata in Postgres**: the database is the source of truth; goose owns the
  schema and applies pending migrations at startup.
- **Audit trails**: a service-level `audit_logs` table records every operation.
- **Stateless gateways**: services hold no session, so they scale out horizontally.
- **Greek-mythology naming**: services are named after figures from Olympus
  (the jar, the box, the forge, the orchestra, the muse of history, the muse
  of memory, the herald of the gods, the goddess of law).

## Repository layout

```
olympus/
  ├── amphora/       Amphora          – object storage (S3-compatible)
  ├── paramdora/     Paramdora        – parameter/secrets store
  ├── hephaestus/    Hephaestus       – compute control plane (EC2-equivalent)
  ├── orpheus/       Orpheus          – managed Kubernetes (EKS-equivalent)
  ├── clio/          Clio             – managed relational databases (RDS-equivalent)
  ├── mneme/         Mneme            – managed in-memory caches (ElastiCache-equivalent)
  ├── iris/          Iris             – messaging broker (SQS + SNS-equivalent)
  ├── themis/        Themis           – IAM: identities, policies, access keys, JWTs
  ├── prometheus/    Prometheus       – serverless functions (Lambda-equivalent)
  ├── authz/         Shared authz     – JWT verification + Themis authorize middleware
  ├── deploy/        K8s umbrella chart – install the whole platform in a cluster (deploy/helm)
  ├── console/       Console          – web console: Go gateway (:8090) + built React SPA
  ├── web/           Console frontend – React + Vite + TypeScript source (builds into console/web/console)
  ├── .gitignore
  └── README.md      (this file)
```

## Getting started

Each service boots its own local infrastructure with `make up` (a
`docker-compose.yml` in the service folder) and serves on its own port — see
the per-service README. From a service directory:

```bash
make up          # start local Postgres (+ Redis/MinIO for storage)
make run         # run the service against the local stack
make test-it     # integration suite via testcontainers (needs Docker)
```

To run the whole platform front to back, boot each service (or just the ones
you want), then the console. Every service's `make run` points at Themis and
shares `THEMIS_JWT_SECRET` (default `dev-secret-change-me`), so start Themis
first — otherwise the other services fail closed on every request:

```bash
(cd themis && make up && make run)     # IAM + policy engine on :8091
(cd iris && make up && make run)       # (any service you want on its port)
(cd web && npm ci && npm run build)    # builds SPA into console/web/console
(cd console && make run)               # serves the web UI on :8090
```

Sign in from the console header with a Themis access key (Themis → users → a
user → "Access keys") to mint a token; every `/api/<service>/*` call then
carries it and is authorized against Themis.

The console first serves the built React app from `console/web/console`
(rebuilt from `web/` with `cd web && npm run build`). Its gateway proxies
`/api/<service>/*` to each backend and mounts an aggregated health check at
`/api/health`.

Looking for design depth? `amphora/specs/` has the storage replication notes,
and each service keeps its own `specs/` folder.