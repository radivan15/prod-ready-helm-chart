# Production-Ready Helm Chart

A Helm chart built from scratch, one feature at a time, until it meets the bar a real platform team would accept in production.

> Status: **Phase 1 — Helm as a Consumer** (next) · Phase 0 done

---

## What it will do

Goals for the end of this project (none of these are done yet):

- A sample app (`podinfo`) will be packaged as a Helm chart written by hand, not generated with `helm create`, so every file and every line has a reason to exist
- The same chart will deploy to `dev` and `prod` with different values files, and every release can be upgraded, diffed and rolled back safely (`--wait` + `--rollback-on-failure`)
- Reliability will be built into the chart: resource requests/limits, startup/liveness/readiness probes, PodDisruptionBudget, HPA, topology spread, and automatic rollout when config changes
- Pods will pass the Pod Security Standards `restricted` profile, run with a dedicated ServiceAccount, sit behind a default-deny NetworkPolicy, and no secret value will ever live in `values.yaml`. Rendered manifests will be scanned for misconfigurations and the image for known CVEs (Trivy)
- Bad input will fail before it reaches the cluster: `values.schema.json`, `helm lint`, unit tests (helm-unittest), schema validation of rendered manifests (kubeconform) and a `helm test` smoke test
- The chart will be versioned, packaged and published to an OCI registry (GHCR) by a CI pipeline

---

## Why I'm building it

I have 6 years of SRE/Cloud Engineering background and I'm returning to work after a 5-year break. Helm is new to me: I had never used it before this project. I'm learning it from zero on the current Helm 4, but with an SRE's bar for done: a chart that only installs is not enough. The goal is a chart that enforces a production readiness checklist by itself (probes, disruption budgets, config rollouts, non-root containers, validated input) instead of relying on someone remembering it.

---

## Stack

| Layer | Tool | Notes |
|---|---|---|
| Package manager | Helm 4.3.x | Helm 3 reaches end of life (security fixes until Feb 2027) |
| Chart format | Chart API `v2` | Chart API `v3` is still experimental in Helm 4 |
| Local cluster | k3d v5.9.x + k3s pinned to v1.35.x | k3d's default k3s image is older than the versions Helm 4.3 supports |
| Sample app | `podinfo` (pinned tag) | Has `/healthz`, `/readyz` and `/metrics`, good for probes and HPA |
| Diff before upgrade | helm-diff plugin | Like `terraform plan` for releases. Install with `--verify=false` (no provenance file published) |
| Input validation | `values.schema.json` (JSON Schema draft-07) | Validated on install, upgrade, lint and template |
| Unit tests | helm-unittest plugin | Assertions on rendered templates, no cluster needed |
| Security scan | Trivy (`trivy config` + `trivy image`) | Misconfigurations in the rendered chart, known CVEs in the pinned image. Latest release only: v0.69.4 was a malicious build (CVE-2026-33634) |
| Manifest validation | kubeconform | Checks rendered YAML against the Kubernetes OpenAPI schema |
| Smoke test | `helm test` | Test Pod that runs after deploy |
| Docs | helm-docs | Generates the values table in the chart README |
| Task runner | Just (`Justfile`) | `just check` before every push |
| Registry | GitHub Container Registry (OCI) | `helm push` to `oci://ghcr.io/...` |
| CI | GitHub Actions | Lint + test on PR, package + push on tag |

---

## Folder Structure

not available yet.

---

## Installation

Not available yet.

---

## Roadmap

Detailed execution roadmap is in [ROADMAP.md](ROADMAP.md).


