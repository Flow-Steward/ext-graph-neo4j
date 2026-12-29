# Changelog

## 1.0.27

- Update the Go module lock for `github.com/cenkalti/backoff/v7` v7.1.5.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.0.26

- Update the Go module lock for `cloud.google.com/go/cloudsqlconn` v1.27.4.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.0.25

- Update the Go module lock for `cloud.google.com/go/secretmanager` v1.26.0, `github.com/cenkalti/backoff/v7` v7.1.0.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.0.24

- Build from MCP Toolbox v1.21.0 and preserve the reviewed connector patches and approved profiles.
- Update the Go module lock for `github.com/gabriel-vasile/mimetype` v1.4.17, `github.com/grpc-ecosystem/grpc-gateway/v2` v2.35.0, `google.golang.org/genai` v1.85.0.

## 1.0.23

- Update the reviewed Go module lock for `cloud.google.com/go/auth` v0.24.8, `cloud.google.com/go/cloudsqlconn` v1.27.3, `cloud.google.com/go/monitoring` v1.33.0, `cloud.google.com/go/sql` v0.9.0, `cloud.google.com/go/trace` v1.19.0, `golang.org/x/crypto` v0.62.0, `google.golang.org/genai` v1.83.0.
- Rebuild the Linux AMD64 and ARM64 extension archives with the pinned Go toolchain.

## 1.0.22 - 2026-12-15

- Update Toolbox to v1.20.0 and the Go SDK to 1.27.5.
- Refresh the reviewed Google Cloud, OpenTelemetry, and Go dependency versions.
- Update development PyYAML to 6.0.5.

## 1.0.21 - 2026-12-05

- Update OpenTelemetry contrib instrumentation and propagators and `golang.org/x/crypto` to v0.60.0.
- Rebuild the Linux AMD64 and ARM64 native payloads from the reviewed Go module lock.

## 1.0.20 - 2026-12-04

- Update the pinned Toolbox source to v1.19.0 and rebase the connector and approved profile patches.
- Update Cloud SQL Connector to v1.27.2, GAX to v2.27.1, Google Gen AI to v1.80.0, and OpenTelemetry modules to v1.48.0.
- Rebuild the Linux AMD64 and ARM64 native payloads.

## 1.0.19 - 2026-12-02

- Update the reviewed Toolbox Go dependency lock to use `github.com/googleapis/enterprise-certificate-proxy` v0.3.26.
- Rebuild the Linux AMD64 and ARM64 native payloads.

## 1.0.18 - 2026-12-01

- Update the reviewed Toolbox Go dependency lock to use `github.com/golang-jwt/jwt/v5` v5.4.0.
- Rebuild the Linux AMD64 and ARM64 native payloads.

## 1.0.17 - 2026-11-26

- Use the upstream Gorilla WebSocket masking fix for GHSA-w67g-5rqw-f597.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.
- Update Google API to v0.317.0 and Google Cloud Auth to v0.24.5.

## 1.0.16 - 2026-11-24

- Update the pinned Toolbox source to v1.18.0 and refresh the reviewed Linux AMD64 and ARM64 dependency locks.
- Update Cloud SQL Connector, Spanner, LZ4 and the OpenTelemetry Auto SDK in the build graph.
- Update development PyYAML to 6.0.4.

## 1.0.15 - 2026-11-21

- Refresh the reviewed Toolbox Go dependency lock and rebuild both Linux runtime targets.

## 1.0.14 - 2026-11-20

- Package the reviewed Git revision and the verified runtime binary with its declared build provenance. Unexpected workspace files stop packaging.

## 1.0.13

- Rebuild Linux AMD64 and ARM64 native payloads with grpc-gateway v2.34.0 and its required indirect modules on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Preserve the existing connector controls, approved profiles and dependency security fixes.

## 1.0.12 - 2026-11-15

### Added

- Added a Support tab with links for reporting a problem, asking a question or requesting a feature in this extension's GitHub repository, and what to include in a report.

## 1.0.11 - 2026-11-14

- Declare extension host contract 1.5.0 for the artifact-free service descriptor, so current hosts can install the release. Workflow action IDs, inputs, outputs and provider behavior are unchanged.

## 1.0.10

- Rebuild Linux AMD64 and ARM64 native payloads with google.golang.org/api v0.315.0 on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Preserve the other selected dependency versions, connector controls and approved profiles; reject the superseded Google API module during package verification.


## 1.0.9

- Refresh Toolbox to v1.17.0 and the reviewed dependency lock; build both native targets in CI while preserving connector safety and profile restrictions.
