# Roadmap — Production-Ready Helm Chart

My execution plan for this project, broken into phases. I'll check items off as I go.

Starting point: zero Helm experience. Phases 1–4 build the basics (using Helm, writing templates, managing releases). Phases 5–8 turn the chart into something production-ready. Everything runs on a local k3d cluster, free.

## Phase 0 — Setup `[LOCAL]`
> Tools on the right versions + a ready cluster

- [x] Helm 4.3.x, check `helm version`, `k3d version`, `kubectl version` → verify: Helm reports v4.3.x (Helm 4.3 supports Kubernetes 1.34–1.37)
- [x] Reuse an existing local k3d cluster (no cluster config in this repo): 1 server + 2 agents, Traefik disabled, metrics-server kept (HPA in Phase 5 needs it), k3s pinned to `v1.35.x` (k3d's built-in default is older than what Helm 4.3 supports) → verify: `kubectl get nodes` shows 3 nodes `Ready`
- [x] Dedicated namespace `learn-helm` for Phases 0–3, never `default` (the cluster is shared with other workloads). From Phase 4 on, dev and prod get their own: `learn-helm-dev` and `learn-helm-prod` → verify: `kubectl get ns learn-helm` shows `Active`
- [x] Pick a pinned `podinfo` image tag (never `latest`): `ghcr.io/stefanprodan/podinfo:6.17.0` → verify: `kubectl run` a throwaway Pod with that tag and reach it via `kubectl port-forward` on port 9898

## Phase 1 — Helm as a Consumer `[LOCAL]`
> Use someone else's chart before writing your own

- [ ] Vocabulary: chart, values, release, revision, repository (classic) vs OCI registry → verify: able to explain each in one sentence
- [ ] Inspect before installing: `helm show chart` / `helm show values` on the upstream podinfo chart (published as OCI) → verify: can point to which value controls the replica count
- [ ] First install, then override values with `--set` and with `-f my-values.yaml` → verify: `helm get values` shows only my overrides, `kubectl get deploy` reflects them
- [ ] Release lifecycle: `helm list`, `helm status`, `helm get manifest`, `helm upgrade`, `helm history`, `helm rollback`, `helm uninstall` → verify: rollback to revision 1 restores the original replica count
- [ ] Where Helm stores state: release Secrets `sh.helm.release.v1.<name>.v<rev>` in the release namespace → verify: `kubectl get secret -l owner=helm` shows one Secret per revision

## Phase 2 — First Chart From Scratch `[LOCAL]`
> Smallest chart that works, then understand every file

- [ ] Create `charts/podinfo/` by hand: `Chart.yaml` (`apiVersion: v2`), empty `values.yaml`, `templates/deployment.yaml` + `templates/service.yaml` with hardcoded values → verify: `helm install` succeeds, app reachable via `port-forward`
- [ ] `version` vs `appVersion` in `Chart.yaml`, SemVer for the chart → verify: able to explain when to bump each
- [ ] Render without deploying: `helm template` and `helm install --dry-run=server` → verify: rendered YAML matches what's in the cluster (`helm get manifest`)
- [ ] `helm lint` → verify: no errors, warnings understood

## Phase 3 — Templating `[LOCAL]`
> Turn hardcoded YAML into a reusable template

- [ ] Built-in objects: `.Values`, `.Release`, `.Chart`, `.Capabilities` → verify: replicas, image and port come from `values.yaml`
- [ ] Values conventions from the official best practices: camelCase names, flat over nested, quote strings, a comment on every value → verify: `values.yaml` reads like documentation
- [ ] Functions & pipelines: `quote`, `default`, `required`, `toYaml`, `nindent`, plus whitespace control `{{-` / `-}}` → verify: an unset `image.tag` falls back to `.Chart.AppVersion`, and a missing required value fails with a clear message
- [ ] Flow control: `if`, `with`, `range` → verify: optional `env` list renders only when set
- [ ] `_helpers.tpl` with `define` / `include`: fullname + recommended labels (`app.kubernetes.io/name`, `instance`, `version`, `managed-by`, `helm.sh/chart`) → verify: every resource has identical labels, selector labels never change between upgrades
- [ ] `NOTES.txt` → verify: after install, prints the exact `port-forward` command for this release
- [ ] Debugging templates: `helm template --debug`, render a single file with `--show-only` → verify: can find a broken template from the error message alone

## Phase 4 — Multi-Environment & Release Management `[LOCAL]`
> One chart, many environments, safe upgrades

- [ ] `values-dev.yaml` (1 replica, small resources) and `values-prod.yaml` (3 replicas) → verify: dev and prod releases run side by side in `learn-helm-dev` and `learn-helm-prod` (`--create-namespace`)
- [ ] Merge order: chart defaults → `-f` files (left to right) → `--set` → verify: can predict the final value before running `helm get values --all`
- [ ] Idempotent deploys: `helm upgrade --install --wait --timeout 5m --rollback-on-failure` (replaces Helm 3's `--atomic`) → verify: running it twice with no changes is a no-op
- [ ] Simulate a bad deploy (non-existent image tag) → verify: release rolls back automatically, `helm history` shows the failed revision
- [ ] helm-diff plugin: Helm 4 verifies plugin provenance by default, but helm-diff publishes no `.prov` file, so install with `helm plugin install https://github.com/databus23/helm-diff --verify=false` (as its README says) and understand the risk of skipping verification → verify: `helm diff upgrade` shows only the lines I changed
- [ ] Server-side apply (default for new installs in Helm 4) — concept: who owns which field, what happens when someone `kubectl edit`s a live resource → verify: able to explain a field ownership conflict

## Phase 5 — Reliability `[LOCAL]`
> Encode the production readiness checklist into the chart

- [ ] Resource requests & limits from values (`Guaranteed` needs requests == limits for both CPU and memory; know the CPU throttling tradeoff of CPU limits) → verify: `kubectl describe pod` shows QoS class `Burstable` (dev) / `Guaranteed` (prod)
- [ ] Startup, liveness & readiness probes on podinfo's `/healthz` and `/readyz` → verify: break readiness (podinfo has an endpoint to toggle it) and watch the Pod leave the Service endpoints without restarting
- [ ] Graceful shutdown: `terminationGracePeriodSeconds` (+ `preStop` if needed) → verify: no failed requests during a rolling update (simple loop with `curl`)
- [ ] PodDisruptionBudget (`policy/v1`, `minAvailable: 2`), enabled in prod only → verify: draining both agent nodes back to back shows `Cannot evict pod as it would violate the pod's disruption budget`, and available replicas never drop below 2
- [ ] HPA (`autoscaling/v2`, needs k3s's built-in metrics-server), and `replicas` omitted from the Deployment when HPA is on → verify: load test scales Pods up, `helm upgrade` doesn't reset the replica count
- [ ] `topologySpreadConstraints` across nodes → verify: 3 prod replicas land on 3 different nodes
- [ ] ConfigMap from values + `checksum/config` annotation → verify: changing only a config value triggers a rolling update

## Phase 6 — Security `[LOCAL]`
> Secure by default, not by convention

- [ ] Namespace labeled `pod-security.kubernetes.io/enforce: restricted` → verify: the current chart's Pods get rejected (the Deployment is still created, but no Pods start and `--wait` times out). That's the point
- [ ] Pod/container `securityContext` for the `restricted` profile: `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, plus `readOnlyRootFilesystem` (add an `emptyDir` if the app needs a writable dir, e.g. podinfo's data path). podinfo's image uses a non-numeric user (`USER app`), so `runAsNonRoot` alone fails; set numeric `runAsUser` / `runAsGroup` explicitly → verify: Pods admitted, `kubectl exec ... -- id` shows a non-root UID
- [ ] Dedicated ServiceAccount, `automountServiceAccountToken: false` (the app doesn't talk to the Kubernetes API) → verify: no token mounted inside the Pod
- [ ] NetworkPolicy: default-deny + allow ingress only on the app port (k3s ships a built-in network policy controller) → verify: a test Pod in another namespace is blocked, allowed traffic still works
- [ ] Secrets: never in `values.yaml`, chart accepts an `existingSecret` name instead; know the options (External Secrets Operator, Sealed Secrets, helm-secrets + SOPS) → verify: `grep` the repo, no secret values committed
- [ ] Image by digest (`image.digest` value, takes precedence over tag) → verify: rendered manifest shows `@sha256:...`
- [ ] Trivy, latest release (never v0.69.4, the malicious build from the March 2026 supply chain attack, CVE-2026-33634): `trivy config` on the chart with dev and prod values (`--helm-values`), `trivy image` on the pinned podinfo image → verify: no HIGH/CRITICAL findings, or each one has a documented reason

## Phase 7 — Quality Gate `[LOCAL]`
> Bad input fails before it reaches the cluster

- [ ] `values.schema.json` (draft-07): types, required fields, enums, `additionalProperties: false` → verify: a typo like `replicaCount: "three"` fails `helm lint` and `helm install`
- [ ] helm-unittest suites in `charts/podinfo/tests/`: PDB only in prod, no `replicas` with HPA, labels present, securityContext set → verify: `helm unittest charts/podinfo` green
- [ ] `helm test` hook Pod that curls the Service → verify: `helm test <release>` passes after install, fails when the app is down
- [ ] kubeconform on rendered output for dev and prod values → verify: zero schema errors against the cluster's Kubernetes version
- [ ] helm-docs: generate the values table into `charts/podinfo/README.md` → verify: README updates when a value's comment changes
- [ ] `Justfile` (`lint`, `test`, `render`, `security`, `check`) — use `set windows-shell := ["powershell.exe", "-NoLogo", "-Command"]` (Windows only, Linux CI falls back to `sh`) and keep recipes as plain commands → verify: `just check` all green on Windows and Linux

## Phase 8 — Package, Publish & CI `[LOCAL + GitHub]`
> Ship the chart like a real artifact

- [ ] `helm package` + `helm push` to GHCR (`oci://ghcr.io/<user>/charts`) → verify: `helm install` from the OCI registry works on a fresh cluster
- [ ] Install by digest (`oci://...@sha256:...`) — tags can be overwritten, digests can't → verify: install by digest succeeds
- [ ] GitHub Actions: on PR run `just check` (third-party actions pinned to commit SHA, including the one that installs Trivy: in March 2026 attackers force-pushed `trivy-action` tags, SHA pins were not affected) → verify: a PR with a broken template fails CI
- [ ] GitHub Actions: on tag `vX.Y.Z` package and push the chart (auth with `GITHUB_TOKEN` + `permissions: packages: write`, no personal tokens) → verify: new chart version visible in GHCR
- [ ] Compare my chart with `helm create` output and with the upstream podinfo chart → verify: can explain every difference
- [ ] README (install, usage, real output), `LICENSE` (MIT), `.gitignore` → verify: a stranger can install the chart from the README alone

## Backlog — ideas for later

Not committing to these yet.

- Chart dependencies (`dependencies` in `Chart.yaml`, `Chart.lock`, `condition`) — e.g. an optional Redis subchart. First candidate after Phase 8
- Deploy the chart with Argo CD (it only uses `helm template`, so `helm test` hooks are ignored) or Flux `HelmRelease`
- Sign the chart: Helm provenance (`helm package --sign`, `helm verify`) and cosign for OCI artifacts
- ServiceMonitor template (optional, behind a value) for `kube-prometheus-stack`
- Library chart (`type: library`) shared by several app charts
- Helmfile for managing multiple releases declaratively
- kube-linter as a second linter for reliability checks (PDB, anti-affinity, resource requirements) if helm-unittest doesn't cover enough
- Chart API `v3` once it's no longer experimental

## Conventions

- Helm 4 only. Use the new flag names (`--rollback-on-failure`, `--force-replace`), not `--atomic` / `--force`
- Chart `apiVersion: v2`
- Never use the `latest` image tag. Pin a tag, and use a digest in prod
- Values: camelCase, documented with a comment, strings quoted
- No secret values in any values file, ever. Only `existingSecret` references
- Always `helm diff` (or `helm template`) before `helm upgrade`. Never upgrade blind
- Bump the chart `version` on every change to the chart. Bump `appVersion` only when the app image changes
- The cluster is shared: `k3d cluster stop` when done, never `delete`. Everything from this project lives in the `learn-helm*` namespaces, so `kubectl delete namespace learn-helm learn-helm-dev learn-helm-prod` cleans it up completely
