# Changelog

All notable changes to the Keycloak Helm chart will be documented in this file.

## Unreleased

## [26.8.2] — 2026-12-10

### Security

- Bump Keycloak appVersion from 26.8.1 to 26.8.2 (#158)
  - 26.8.2 fixes ~33 CVEs, notably several unauthenticated denial-of-service
    issues in the SAML endpoints (CVE-2026-107123, CVE-2026-107602,
    CVE-2026-110931, CVE-2026-82965), unauthenticated disk exhaustion via
    the theme gzip cache (CVE-2026-110932), stored XSS on the login page
    (CVE-2026-107889), a SAML redirect-binding signature bypass allowing
    broker login as any user (CVE-2026-117691), and multiple account- and
    realm-takeover paths (CVE-2026-112208, CVE-2026-97847,
    CVE-2026-103112, CVE-2026-97175)
  - Patch release with a Quarkus upgrade to 3.40.1.1; none of the `KC_*`
    options this chart sets, its ports, health endpoints, or the container
    entrypoint changed. See the
    [26.8.2 release notes](https://github.com/keycloak/keycloak/releases/tag/26.8.2)

## [26.8.1] — 2026-10-20

### Security

- Bump Keycloak appVersion from 26.7.4 to 26.8.1 (#145, #147)
  - 26.8.1 fixes ~20 CVEs, notably CVE-2026-94000 (`manage-users` to
    realm-admin privilege escalation), CVE-2026-94218 (2FA bypass),
    CVE-2026-96446 (PAR single-use bypass), CVE-2026-97846
    (token-exchange mTLS binding bypass), and a SAML broker signature
    bypass

### Changed

- Upstream 26.8.0 notes relevant to this chart:
  - Login failures are now persisted in the database by default (the old
    in-memory behavior is the deprecated `login-failures:v1` feature).
    The first startup after the upgrade runs a schema migration and
    creates indexes on large tables in a non-blocking background job —
    expect some extra load on first boot against an existing database.
  - None of the `KC_*` options this chart sets were removed or renamed;
    the `jdbc-ping` cache stack received an upstream bug fix. Ports,
    health endpoints, and the container entrypoint are unchanged.
  - See upstream release notes for
    [26.8.0](https://github.com/keycloak/keycloak/releases/tag/26.8.0) and
    [26.8.1](https://github.com/keycloak/keycloak/releases/tag/26.8.1)

## [26.7.4] — 2026-09-17

### Security

- Bump Keycloak appVersion from 26.7.2 to 26.7.4 (#140)
  - 26.7.3 fixes 20 CVEs, notably CVE-2026-16089 (auth-code
    retargeting), CVE-2026-16093 (signed-JWT policy bypass), and
    CVE-2026-19729 (path traversal, completing an earlier fix), plus
    admin-API performance regressions
  - 26.7.4 fixes 6 more CVEs, notably CVE-2026-17526
    (impersonation-role privilege escalation to realm admin) and
    CVE-2026-79651 (unauthenticated DoS via locale caching)
  - Pure patch releases: no `KC_*` options, ports, health endpoints, or
    container entrypoint changes
  - See upstream release notes for
    [26.7.3](https://github.com/keycloak/keycloak/releases/tag/26.7.3) and
    [26.7.4](https://github.com/keycloak/keycloak/releases/tag/26.7.4)

## [26.7.2] — 2026-08-29

### Changed

- Use `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` for the
  initial admin instead of `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD`,
  which upstream has deprecated and logs a warning for on every start
  (`KC-SERVICES0110`). No values change is required — `admin.username` and
  `admin.password` are unchanged; only the environment variable names the
  chart emits differ. As before, these apply only when bootstrapping a
  fresh database.

### Security

- Bump Keycloak appVersion from 26.6.3 to 26.7.2 (#115, #120, #129, #133)
  - 26.7.2 fixes CVE-2026-59888 / CVE-2026-59889 (jackson-databind) and
    26.7.0 fixes CVE-2026-9796 (admin role rename TOCTOU allowing
    realm-wide privilege escalation from `manage-clients`)
  - 26.7.2 also fixes an upgrade failure where the stateless cluster
    provider captured a null NodeInfo before `postInit` when preview
    features were enabled — this is why the chart moves straight to
    26.7.2 rather than 26.7.0
  - No `KC_*` option used by this chart changed. Options removed upstream
    in 26.7.0 (persistent-session batching, `token-exchange-external-internal:v2`)
    are not used here, and ports, health endpoints, and the container
    entrypoint are unchanged
  - See upstream release notes for
    [26.7.0](https://github.com/keycloak/keycloak/releases/tag/26.7.0) and
    [26.7.2](https://github.com/keycloak/keycloak/releases/tag/26.7.2)

## [26.6.3] — 2026-06-11

### Fixed

- Set `publishNotReadyAddresses: true` on the JGroups headless service.
  Without it, replicas cannot resolve each other via DNS until they are
  Ready, so simultaneously started pods form singleton clusters that merge
  late (split-brain). During the split window cache invalidations are lost
  between replicas — observed as HTTP 403 from one replica for a realm
  created via another. This matches what the upstream Keycloak operator
  does for its discovery service.

### Security

- Bump Keycloak appVersion from 26.6.1 to 26.6.3 (security and bugfix releases) (#96)
  - 26.6.2 and 26.6.3 together fix ~32 CVEs, including session fixation,
    redirect-URI bypass, SSRF, and refresh-token reuse issues
  - 26.6.3 fixes a bug where 26.6.x could exit with code 1 after async realm
    migration, and adds a startup warning for missing database indexes
  - No changes to `KC_*` options, ports, health endpoints, or the container
    entrypoint
  - See upstream release notes for
    [26.6.2](https://github.com/keycloak/keycloak/releases/tag/26.6.2) and
    [26.6.3](https://github.com/keycloak/keycloak/releases/tag/26.6.3)
