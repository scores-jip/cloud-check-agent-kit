# cloud-check-agent-kit

Automated container check runner for distributed tasks.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`cloud-check-kit`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/ci-images.yml` (CI Images): Builds and publishes `ghcr.io/scores-jip/cloud-check-agent-kit:light` and `:browser`
- `.github/workflows/dispatch-job.yml` (Dispatch Job): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
