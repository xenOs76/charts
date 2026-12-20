# Changelog

All notable changes to the Helm charts in this repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## https-wrench

### [0.3.0] - 2026-12-20

#### Changed

- **Upstream `https-wrench` `0.18.0`**: Bumped `appVersion` to `0.18.0` (and default `image.tag` to `0.18.0`).
  - Adds binary-safe `responseBodySHA256` probe validation and `https_wrench_body_sha256_match` gauge (validated via upstream `https-wrench.schema.json`).
  - Adds `https_wrench_ssl_cert_info` gauge exposing certificate `public_key_algorithm` and `signature_algorithm` labels.
  - Updates TLS key exchange handling to defer to Go stdlib curve preferences (including post-quantum key exchanges).
  - Built with Go `1.27.5` and updated `golang.org/x/net` (`v0.65.0`) and `golang.org/x/crypto` (`v0.62.0`) dependencies.
- **Pod Security Hardening**:
  - Set `automountServiceAccountToken: false` by default (`serviceAccount.automount: false`).
  - Set `podSecurityContext.seccompProfile.type: RuntimeDefault` by default.
  - Added configurable `hostUsers` (defaults to `null`; set to `false` on clusters with user-namespace and idmapped-mount support).

### [0.2.0] - 2026-09-26

#### Added

- **Kubernetes NetworkPolicy (`networking.k8s.io/v1`)**:
  - Optional templated NetworkPolicy managed via `.Values.networkPolicy.enabled` (default: `false`).
  - Configurable ingress isolation on `.Values.service.port` (`9090`) with flexible source pod/namespace selectors.
  - Egress rules for DNS resolution (UDP/TCP `53`), outbound synthetic HTTP/HTTPS probing (ports `80`, `443`), and optional telemetry push.
  - Default HTTPS egress rule excludes cloud Instance Metadata Service (IMDS `169.254.169.254/32`) when NetworkPolicy is enabled.
  - Dynamic named egress rule support and escape hatches (`extraIngress`, `extraEgress`).
- **Schema Validation**: Updated `values.schema.json` with comprehensive schema rules for `networkPolicy`.

### [0.1.0] - 2026-09-25

#### Added

- **Initial Public OCI Release**: Published `https-wrench` chart version `0.1.0` (packaging `https-wrench` `0.17.0`) to GitHub Container Registry (`ghcr.io/xenos76/charts/https-wrench`).
- **Scratch Container Compatibility**: Configured absolute binary invocation (`/https-wrench requests --config ... --observe`) to run upstream images built `FROM scratch`.
- **Zero-Downtime Configuration Reloading**:
  - Atomic directory projection on `/etc/https-wrench` without `subPath` to preserve Kubernetes symlink rotation for the Inotify watcher.
  - Optional HTTP `POST /-/reload` endpoint support with Bearer token authentication.
  - Optional rolling-update restart via SHA256 checksum annotation (`reload.triggerChecksumAnnotation`).
- **Schema Validation**: Dual-layer validation enforcing local chart parameters via `values.schema.json` and delegating probe configuration directly to upstream `https-wrench.schema.json`.
- **Prometheus Operator Integration**:
  - Prometheus `ServiceMonitor` (`monitoring.coreos.com/v1`) scraping port `9090` (`metrics`) at configurable intervals.
  - Automatic injection of `config.observability.metrics.customLabels.job` aligned with the `ServiceMonitor` release name via the `https-wrench.config` template helper.
  - Production-ready `PrometheusRule` alerting rules:
    - `HttpsWrenchProbeFailed`: Synthetic probe assertion or HTTP status code failures.
    - `HttpsWrenchCertExpiringSoonWarning`: TLS certificate expiry warning (< 30 days).
    - `HttpsWrenchCertExpiringSoonCritical`: TLS certificate expiry critical (< 7 days).
    - `HttpsWrenchCertInvalid`: Expired or invalid TLS certificates.
    - `HttpsWrenchPushTelemetryErrors`: Remote push telemetry failure tracking.
- **Routing & Ingress**:
  - Optional Gateway API (`gateway.networking.k8s.io/v1`).
  - Optional Istio `VirtualService` (`networking.istio.io/v1beta1`) with mesh gateway routing.
- **Hardened Security Context**:
  - Runs as unprivileged non-root user (`65534:65534`).
  - `readOnlyRootFilesystem: true`.
  - `allowPrivilegeEscalation: false`.
  - Dropped all Linux capabilities (`ALL`).
- **Automation & Tooling**:
  - Root `Makefile` for automated linting, dry-run template testing, packaging, and git release tagging.
  - Split GitHub Actions workflows:
    - `.github/workflows/lint.yml`: Automatic CI lint and template test for all charts on every push and PR.
    - `.github/workflows/release-https-wrench.yml`: Dedicated OCI publishing to GHCR restricted strictly to release tag pushes (`https-wrench-v*`) or manual dispatch.
