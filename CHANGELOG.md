# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## Unreleased

## [0.8.1] — 2026-12-10

### Changed

- **netbird**: Bump appVersion from 0.82.0 to 0.85.0, covering upstream
  0.82.1–0.85.0. Notable additions: optional post-quantum (ML-KEM) key
  exchange, enabled per account from the dashboard (0.85.0); optional
  signed peer tokens for Signal and Relay via `server.peerAuth` (0.84.0,
  off by default); an opt-in MCP endpoint for AI agents (0.83.0, off by
  default). Refused private-service requests now return 404/403/401
  instead of a generic error (0.84.0). The combined-server config
  contract only gained the optional `server.peerAuth` block; no keys
  the chart renders, ports, flags, or the container entrypoint changed
  (#159, #160, #161, #162, #163, #164, #165).

  **Upgrade note:** 0.83.0 moves peer connection state into new tables
  and 0.84.0 adds a column, both migrated automatically on first start.
  The migrations are one-way — back up the database before upgrading,
  and do not roll back to chart 0.8.x (NetBird 0.82.x) afterwards
  without restoring that backup. Expect a slower first start on large
  PostgreSQL databases.
- **netbird**: Bump dashboard image from v2.96.0 to v2.101.0, the
  dashboard release paired with server 0.85.0 (post-quantum account
  setting, MCP tab, VNC viewer). Env contract unchanged.

### Security

- **netbird**: Upstream 0.83.0–0.85.0 security fixes: Signal rejects
  malformed peer keys (0.85.0); peers with an expired login are no
  longer distributed to other peers (0.84.0); a DROP rule on the
  netbird-ssh protocol no longer authorizes SSH (0.84.0); group
  references are restricted to the owning account (0.83.0).
- **netbird**: Dashboard v2.98.0+ ships nginx 1.30.7, fixing the HTTP/2
  advisories CVE-2026-123007 and CVE-2026-123633.

## [0.8.0] — 2026-10-31

### Removed

- **netbird**: MySQL support (`database.type: mysql`). NetBird removed its
  MySQL store in 0.82.0 — a management server configured with the `mysql`
  engine refuses to start — so the chart now **fails at template time**
  for `database.type: mysql`, printing the migration path, instead of
  deploying a crashlooping server. Unknown `database.type` values are
  rejected the same way; only `sqlite` and `postgresql` are accepted.
  The MySQL e2e scenario, CI job, `make e2e-mysql` target, and
  `examples/seed/mysql-values.yaml` are removed (#155).

  **Migration** — do this _before_ upgrading to this chart version:

  1. Stay on chart 0.7.x (NetBird 0.81.x).
  2. Run the `netbird-mysql-migrate` tool from the
     [v0.81.5 release](https://github.com/netbirdio/netbird/releases/tag/v0.81.5)
     — it is not shipped in 0.82.0. See
     [Migrate from MySQL to PostgreSQL](https://docs.netbird.io/selfhosted/migration/mysql-to-postgresql).
  3. Set `database.type: postgresql` (with `host`, `user`, `name`, and
     `passwordSecret`), `helm upgrade` on chart 0.7.x, and confirm the
     server is healthy.
  4. Upgrade to this chart version.

### Changed

- **netbird**: Bump appVersion from 0.81.3 to 0.82.0. Besides the MySQL
  removal above: reverse proxy access logs now go through their own store
  connection — by default a separate `access_logs.db` in the data
  directory on SQLite, or the main DSN via its own pool on PostgreSQL, so
  nothing needs to change on upgrade (`server.accessLogStore` /
  `NB_ACCESS_LOG_*` can point it elsewhere); latency-aware HA routing on
  clients; Rosenpass deprecated client-side. 0.81.4 distrusts the
  compromised eMudhra CA keys. The combined-server config template and
  dashboard env contract are byte-identical to 0.81.3 upstream.
  See [v0.82.0 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.82.0)
  (#153, #154, #155).
- **netbird**: Bump dashboard image from v2.95.0 to v2.96.0, the current
  dashboard release for the 0.82.x cycle. Env contract unchanged.

## [0.7.2] — 2026-10-20

### Changed

- **netbird**: Bump appVersion from 0.78.2 to 0.81.3, covering upstream
  0.79.x–0.81.x. Notable additions: certificate posture checks (require
  management and clients ≥ 0.81.0), nblink, path-based reverse-proxy
  access control, and management reading `X-Real-IP` for peer connection
  IPs behind reverse proxies. The combined-server config contract gained
  one purely additive optional key (`reverseProxy.trustedPeers`); the
  dashboard env contract is unchanged. No ports, protocols, or `NB_*`
  env vars changed, and no manual database migration is required.
  See [v0.81.3 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.81.3)
  (#144, #146, #148, #149).
- **netbird**: Bump dashboard image from v2.92.0 to v2.95.0, the
  dashboard release paired with the server 0.81.x cycle (certificate
  posture and per-target access-control UI). Env contract unchanged.

### Deprecated

- **netbird**: Upstream deprecated the MySQL store in 0.81.0 and plans
  to remove it (a `netbird-mysql-migrate` tool is provided). The chart's
  `database.type: mysql` continues to work and remains tested, but new
  deployments should prefer `postgresql` or `sqlite`; plan a migration
  before upstream removes MySQL support.

## [0.7.1] — 2026-09-17

### Changed

- **netbird**: Bump appVersion from 0.77.1 to 0.78.2. Upstream 0.78.x is
  almost entirely client-side (rewritten Windows tray, remote debug
  bundles now opt-in per peer); the one server-side item for combined
  deployments is a 0.78.1 fix serving networks with peer-based routers
  from the SQLite network map. The combined-server config template and
  dashboard env contract are byte-identical to 0.77.1 upstream — no
  config keys, env vars, ports, or protocols used by this chart changed,
  and no manual database migration is required.
  See [v0.78.2 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.78.2) (#139).
- **netbird**: Bump dashboard image from v2.91.0 to v2.92.0, the
  dashboard release paired with the server 0.78.x cycle (#139).

### Fixed

- **CI**: The daily upstream version checker silently stopped on
  2026-08-23 — GitHub disables cron-scheduled workflows after 60 days
  without repository activity and never re-enables them, so no update
  issues were filed for almost a month. The workflow is re-enabled, and
  the CI pipeline now re-enables it on every push to main (idempotent,
  `actions: write` scoped to that job), so the schedule revives itself
  as soon as development resumes after a dormant period.

## [0.7.0] — 2026-08-29

### Changed

- **netbird**: `server.ingressGrpc.annotations` is now empty by default
  instead of carrying four `nginx.ingress.kubernetes.io/*` annotations.
  `server.ingressGrpc.className` is configurable, so nginx-specific keys
  were applied to Ingresses managed by HAProxy, Traefik, and other
  controllers where they are meaningless. The nginx annotations remain in
  `values.yaml` as a commented example. Fixes #134.

  **Migration** — if you use ingress-nginx and relied on the defaults, add
  them explicitly:

  ```yaml
  server:
    ingressGrpc:
      annotations:
        nginx.ingress.kubernetes.io/backend-protocol: "GRPC"
        nginx.ingress.kubernetes.io/ssl-redirect: "true"
        nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
        nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
  ```

  You will not silently lose gRPC: the chart now **fails at template time**
  when `ingressGrpc.className` contains `nginx` and the annotations omit
  `nginx.ingress.kubernetes.io/backend-protocol`, since ingress-nginx
  proxies the backend as HTTP/1.1 without it. Non-nginx controllers are
  unaffected and need no annotations.
- **netbird**: Bump appVersion from 0.73.2 to 0.77.1, covering upstream
  0.74.x–0.77.x. Notable additions: Agent Network (a per-account LLM
  gateway built on the existing reverse proxy, self-hosted only), a
  rewritten desktop client, relay `X-Real-Ip` handling restricted to
  configured trusted proxies, and privileged-caller checks for local SSH
  daemon settings. No config keys, env vars, ports, or protocols used by
  this chart changed, and no manual database migration is required.
  See [v0.77.1 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.77.1)
  (#116–#132, #135).
- **netbird**: Bump dashboard image from v2.39.0 to v2.91.0 to stay paired
  with server 0.77.x. The dashboard's environment contract is unchanged —
  every variable the chart sets is still rendered by upstream's own
  `dashboard.env` — so no values changes are required.

## [0.6.0] — 2026-06-23

### Added

- **netbird**: Dedicated gRPC and relay Services with `appProtocol`, so
  Envoy-based Gateway API controllers (Cilium, Envoy Gateway) configure the
  correct upstream protocol. `server.grpcService` renders
  `<release>-server-grpc` with `appProtocol: kubernetes.io/h2c` (HTTP/2) and
  `server.relayService` renders `<release>-server-relay` with
  `appProtocol: kubernetes.io/ws` (WebSocket). `server.grpcRoute` and
  `server.relayHttpRoute` now auto-fill omitted `backendRefs` to these
  Services. Both are enabled by default and only render when their route is
  enabled; set `enabled: false` to fall back to the main Service. Previously
  all routes shared the main Service (no `appProtocol`), which forced an
  HTTP/1.1 upstream and broke gRPC and WebSocket on those controllers.
  Fixes #104.

### Changed

- **netbird**: Bump appVersion from 0.72.3 to 0.73.2. Upstream changes are
  internal (management/signal/relay stability and performance, posture-check
  hardening); no config options, env vars, ports, or protocols changed, and
  no database migration steps are required. Dashboard image stays at v2.39.0.
  See [v0.73.2 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.73.2) (#112).

## [0.5.0] — 2026-06-11

### Changed

- **netbird**: Bump appVersion from 0.68.3 to 0.72.3. Notable upstream
  additions: IPv6 overlay addressing (opt-in, dual-stack), MFA for embedded-IdP
  users, private service expose over tunnel peers, WebSocket relay fallback for
  oversized QUIC datagrams, and a relay fix preserving non-standard ports in
  the WS dialer URL. No config options, env vars, or ports were removed;
  database migrations run automatically.
  See [v0.72.3 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.72.3) (#99).
- **netbird**: Bump dashboard image from v2.32.4 to v2.39.0 — the dashboard
  release paired with server 0.72.x, required for the private-service-expose
  and IPv6/MFA settings UI (#99).

### Added

- **netbird**: Add `server.stunService.nodePort` value to allow specifying a
  fixed NodePort number when `server.stunService.type` is `NodePort`.
- **netbird**: External relay configuration via `server.config.relays`
  (`addresses`, `credentialsTTL`) and a dedicated
  `server.secrets.relaySecret` reference. When `relays.addresses` is
  non-empty the embedded relay is disabled and peers are directed at the
  listed external relay URLs. The relay credential secret is taken from
  `relaySecret` (with `autoGenerate` and `secretName` semantics
  matching `authSecret`). When `relays.addresses` is empty (default) the
  embedded relay continues to run and re-uses `authSecret` exactly as
  before. Helps users whose relay hostname differs from the management
  hostname or who run a separate relay deployment. Refs #83.
- **netbird**: E2E test now verifies relay reachability — runs
  `netbird status --detail` inside a registered peer pod and asserts the
  relay shows `is Available`, catching regressions where peers can
  register but the relay path is broken. Refs #83.

## [0.4.2] — 2026-04-21

### Added

- **netbird**: Fail-fast Helm template validation that rejects
  `server.config.exposedAddress` values without an explicit port (e.g.
  `https://netbird.example.com`). NetBird clients require the port — without
  it the daemon fails with `missing port in address`. Use
  `https://netbird.example.com:443` instead. Fixes #75.
- **netbird**: Gateway API support as a mutually-exclusive alternative to
  Kubernetes Ingress for every traffic class. New values:
  `server.httpRoute` (`HTTPRoute`), `server.grpcRoute` (`GRPCRoute`),
  `server.relayHttpRoute` (`HTTPRoute`), `server.relayTcpRoute`
  (`TCPRoute`, v1alpha2), and `dashboard.httpRoute` (`HTTPRoute`). The
  chart renders routes only; users provide `parentRefs` to a Gateway they
  already manage. Omitted `backendRefs` auto-fill to the netbird
  server / dashboard Service on port 80. Fixes #74 — controllers that
  support plaintext h2c (Envoy Gateway, Traefik Gateway, …) can now expose
  gRPC without TLS via `GRPCRoute`, sidestepping the nginx-ingress h2c
  limitation that made `server.ingressGrpc` fail silently without a cert.
- **netbird**: Fail-fast validation that rejects enabling both an Ingress
  and its Gateway-API counterpart for the same traffic class (and between
  `server.relayHttpRoute` / `server.relayTcpRoute`), or enabling a route
  with an empty `parentRefs` list.
- **netbird**: Fail-fast validation that rejects
  `server.ingressGrpc.enabled=true` with an empty `server.ingressGrpc.tls`
  list. gRPC over Kubernetes Ingress requires TLS (nginx-ingress cannot
  negotiate plaintext h2c, and the default `ssl-redirect: "true"`
  annotation redirects plaintext gRPC to HTTPS) — previously this
  misconfiguration failed silently. Fixes #74. Users who want plaintext
  gRPC should use `server.grpcRoute` with a Gateway API controller that
  supports h2c.

### Changed

- **netbird**: Bump appVersion from 0.68.2 to 0.68.3.
  See [v0.68.3 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.68.3) (#71).
- **netbird**: README and `values.yaml` examples now show
  `exposedAddress` with an explicit `:443` port and document that the
  port is required even when it matches the scheme default.
- **netbird**: README gains a "Gateway API as an alternative to Ingress"
  section with copy-pasteable examples, parameter tables for the new
  route blocks, and an updated architecture diagram.

## [0.4.1] — 2026-04-14

### Added

- **netbird**: Document STUN networking setup in README — explains why STUN
  needs a separate service (UDP), and covers options for LoadBalancer,
  shared static IP, and NodePort configurations (#67).

### Changed

- **netbird**: Bump appVersion from 0.68.1 to 0.68.2.
  See [v0.68.2 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.68.2) (#69).

## [0.4.0] — 2026-04-09

### Changed

- **netbird**: Bump appVersion from 0.67.4 to 0.68.1.
  See [v0.68.1 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.68.1).

## [0.3.4] — 2026-04-09

### Changed

- **netbird**: Bump appVersion from 0.67.1 to 0.67.4.
  See [v0.67.4 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.67.4).

## [0.3.2] — 2026-03-28

### Changed

- **netbird**: Bump appVersion from 0.66.4 to 0.67.0.
  See [v0.67.0 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.67.0).

### Fixed

- **netbird**: Bump Initium from 2.0.0 to 2.1.0 to fix a regression in
  database creation on blank PostgreSQL/MySQL instances.
- **e2e**: PostgreSQL and MySQL e2e tests no longer pre-create the `netbird`
  database, so Initium's `create_if_missing` path is properly exercised.
- **netbird**: Fix seed spec connection strings failing when the database
  password contains URL-special characters (`@`, `%`, `:`, etc.).
  Seed specs now use Initium v2's structured connection config instead of
  URL strings, so passwords with any characters work without encoding.
  E2E tests now use a password containing `%40` to guard against
  regressions. Fixes #32.

### Changed

- **netbird**: Bump appVersion from 0.66.3 to 0.66.4 (chart version 0.2.1).
  Bug fixes and improvements; no breaking changes. See
  [v0.66.4 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.66.4).
- **netbird**: Bump Initium from 1.2.0 to 2.0.0. Uses structured
  database connection config (no more URL-encoded passwords).
- **Upstream version check**: Fix duplicate issue creation caused by GitHub's
  `--search` failing to match titles with special characters (e.g. `→`). The
  deduplication check now filters by the `autorelease` label instead.

## [0.1.2] — 2026-03-10

### Changed

- **netbird**: Bump appVersion from 0.65.3 to 0.66.3 (chart version 0.1.2).
  Bug fixes and improvements; no breaking changes. See
  [v0.66.3 release notes](https://github.com/netbirdio/netbird/releases/tag/v0.66.3).

### Fixed

- **Upstream version check workflow**: The `autorelease` label is now created
  automatically if it does not exist, fixing the scheduled workflow failure
  (`could not add label: 'autorelease' not found`).

### Added

- **Automated upstream version tracking**: New scheduled GitHub Actions workflow
  (`.github/workflows/upstream-check.yaml`) that runs daily to detect new
  releases from upstream repositories and opens a GitHub issue when an update
  is available. Currently tracks NetBird server (`netbirdio/netbird`).
- `.upstream-monitor.yaml` configuration file mapping upstream GitHub
  repositories to Helm chart version fields. Add new charts or sources by
  extending this file.
- `ci/scripts/upstream-check.sh` script that reads the monitor config, queries
  the GitHub API for latest releases, compares with current chart versions,
  and creates GitHub issues for available updates. Supports `DRY_RUN=true`
  for preview mode.
- Workflow supports manual trigger via `workflow_dispatch` with optional
  dry-run input.

## [0.1.1] — 2026-02-26

### Added

- **OIDC/SSO configuration**: New `oidc.*` values for structured OIDC/SSO
  configuration. When `oidc.enabled: true`, the chart renders `http:`,
  `deviceAuthFlow:`, `pkceAuthFlow:`, and `idpConfig:` sections in the
  server config.yaml. Supports all NetBird-supported IdP managers: keycloak,
  auth0, azure, zitadel, okta, authentik, google, jumpcloud, dex, embedded.
- `oidc.audience`, `oidc.userIdClaim`, `oidc.configEndpoint`,
  `oidc.authKeysLocation` for HttpServerConfig fields.
- `oidc.deviceAuthFlow.*` for Device Authorization Flow (RFC 8628) — CLI
  clients.
- `oidc.pkceAuthFlow.*` for PKCE Authorization Flow (RFC 7636) — dashboard
  and web app clients. Supports both plain-text and secret-ref client secrets.
- `oidc.idpManager.*` for IdP Manager configuration (server-side user/group
  sync). Provider-specific credentials rendered under the correct YAML key
  based on `oidc.idpManager.managerType` (e.g. `keycloakClientCredentials`,
  `auth0ClientCredentials`, `azureClientCredentials`).
- OIDC secret values (`IDP_CLIENT_SECRET`, `PKCE_CLIENT_SECRET`) injected
  via Kubernetes Secrets using the existing Initium render pipeline.
- Dashboard `AUTH_AUTHORITY` falls back to `server.config.auth.issuer` when
  `dashboard.config.authAuthority` is empty.
- E2E test with Keycloak deployed in-cluster: verifies OIDC middleware,
  token acquisition via direct grant, and authenticated API access.
- E2E test with Zitadel + PostgreSQL deployed in-cluster: bootstraps
  project/apps/service user via Management API, verifies OIDC middleware,
  OIDC discovery, and client_credentials token acquisition.
- Unit tests for OIDC config rendering, secret injection, provider
  credentials key mapping, and dashboard fallback (190 tests total).

- **PAT seeding**: Optional Personal Access Token seeding via `pat.*` values.
  When `pat.enabled: true`, a service user account and PAT are seeded into
  the database using Initium's `seed` command. The seed waits for the server
  to create its schema (GORM AutoMigrate), then idempotently inserts account,
  user, and PAT records.
- **SQLite**: PAT seed runs as a Kubernetes native sidecar (init container with
  `restartPolicy: Always`, K8s 1.28+) in the server Deployment. The sidecar
  uses Initium's `--sidecar` flag to stay alive after seeding, maintaining
  full pod readiness (`2/2 Running`). This avoids ReadWriteOnce PVC
  multi-attach issues that prevent a separate Job from mounting the PVC.
- **PostgreSQL/MySQL**: PAT seed runs as a post-install/post-upgrade Helm hook
  Job with a `wait-for` init container for server TCP readiness.
- PAT seed spec uses `wait_for` to wait for `accounts`, `users`, and
  `personal_access_tokens` tables before inserting data.
- PAT seed data uses `unique_key` for idempotent inserts (safe on re-installs).
- PAT seed ConfigMap is a regular release resource for SQLite and a Helm hook
  for external databases.
- E2E tests extended to verify PAT authentication with `GET /api/groups`
  across all three database backends (SQLite, PostgreSQL, MySQL).
- Unit tests for PAT seed Job, ConfigMap, and sidecar templates.
- Upgraded Initium init container image to v1.0.4 (adds `--sidecar` flag for
  keeping the process alive after task completion, SHA256/base64 template
  filters, PostgreSQL text primary key fix).

### Changed

- **Breaking:** Removed `pat.secret.hashedTokenKey` from PAT configuration. The
  SHA256 hash is now computed automatically at seed time by Initium v1.0.4 using
  MiniJinja's `sha256` and `base64encode` filters. Users only need to supply the
  plaintext PAT token in their Kubernetes Secret.
  **Migration:** Remove the `hashedToken` key from your PAT Secret and the
  `pat.secret.hashedTokenKey` from your values. Only `pat.secret.tokenKey` (default: `"token"`) is needed.
- **Breaking:** Replaced raw DSN secret (`server.secrets.storeDsn`) with structured
  `database.*` configuration. The chart now constructs the DSN internally from
  `database.type`, `database.host`, `database.port`, `database.user`, `database.name`,
  and `database.passwordSecret`. Users no longer need to build DSN strings.
- **Breaking:** Removed `server.config.store.engine`. Use `database.type` instead
  (`sqlite`, `postgresql`, `mysql`).

### Added

- Structured database configuration via `database.*` values with per-engine defaults
  (port 5432 for postgresql, 3306 for mysql).
- `database.sslMode` for PostgreSQL SSL mode control (default: `disable`).
- Initium `wait-for` init container: waits for external database to be reachable
  before starting the server (TCP probe with 120s timeout and exponential backoff).
- Initium `seed` init container: creates the target database if it does not exist
  via a declarative seed spec (`create_if_missing: true`).
- `DB_PASSWORD` environment variable injected into config-init via `secretKeyRef`
  for DSN construction at render time.
- Seed spec rendered as `seed.yaml` in the server ConfigMap for non-sqlite engines.
- Unit tests for init container ordering, env var injection, and database-specific
  rendering (120 tests, up from 110).
- CHANGELOG.md.
