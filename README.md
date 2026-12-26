# ops-probe-relay

Containerized health probe and remote task executor.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`probe-relay`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/publish-runtime.yml` (Publish Runtime): Builds and publishes `ghcr.io/waviest-netizen/ops-probe-relay:light` and `:browser`
- `.github/workflows/sandbox-run.yml` (Sandbox Run): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
