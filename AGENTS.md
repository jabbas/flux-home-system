# AGENTS.md

Talos Kubernetes home lab, GitOps-managed. Ansible bootstraps Proxmox VMs + Talos + Flux once; after that **everything deploys by pushing to `main`** — Flux reconciles from Git. The only CI is `.github/workflows/validate.yaml` (`flux-local test` with Helm rendering, on PRs touching `flux/**`); it does not run yamllint or ansible-lint, so lint locally. `.worktrees/` is gitignored scratch for git worktrees.

## Two-repo layout

- **This repo** (`flux-home-system`): cluster bootstrap + infrastructure. Flux entrypoint is `./flux/cluster` (set in `bootstrap/provision/05_provision_job.yaml`).
- **`jabbas/flux-homeapps`** (GitRepository `home-applications`): end-user apps, wired in via `flux/cluster/{applications,internal-apps,demos}.yaml`. App changes belong there, not here.

## Map

- `flux/cluster/` — top-level Flux Kustomizations. `flux-system/gotk-*.yaml` are Flux-generated: do not edit.
- `flux/cluster/infrastructure.yaml` — the dependency graph (source of truth for ordering). Gist: `sources` → everything; `sealed-secrets` + `snapshot-controller` → `democratic-csi` → `cloudnativepg` → `authentik` → `victoria-metrics` → `grafana`; `traefik` needs `metallb-config`.
- `flux/infrastructure/<component>/` — one dir per component (`kustomization.yaml`, `namespace.yaml`, `release.yaml`).
- `bootstrap/` — Ansible (`site.yaml`) creates VMs 401–403 on `pve.home`, installs Talos, then an in-cluster Job runs `flux bootstrap`. Talos version + schematic pinned in `bootstrap/site.yaml`.
- `docs/plans/` — design/implementation docs named `YYYY-MM-DD-<topic>-{design,implementation}.md`.

## Commands

The live cluster is reachable from this machine (`kubectl`, `flux` work directly).

```bash
yamllint .                            # max line 200 (warning); config in .yamllint
ansible-lint                          # run in bootstrap/; skip list in .ansible-lint
flux build kustomization <name> --path ./flux/infrastructure/<name>  # render locally
flux get kustomizations -A            # cluster state
flux -n flux-system reconcile kustomization flux-system --with-source  # force sync after push
kubectl apply --dry-run=client -f <file>
```

Full bootstrap / teardown: see `README.md`. Short version:

```bash
cd bootstrap
for f in $(find . -name \*.age); do age -d -i ~/.ssh/jabbas ${f} >${f%.*}; done
uv sync && source .venv/bin/activate
ansible-playbook site.yaml
```

## Adding an infrastructure component

Three touchpoints, all required:

1. `flux/infrastructure/<name>/` with `kustomization.yaml` (+ `namespace.yaml`, `release.yaml`)
2. HelmRepository in `flux/infrastructure/sources/<name>.yaml` **and** an entry in `sources/kustomization.yaml`
3. Flux Kustomization block in `flux/cluster/infrastructure.yaml` with correct `dependsOn`

**Step 3 is not optional and fails silently if skipped.** There used to be a catch-all `infrastructure` Kustomization with `path: ./flux/infrastructure` that recursively picked up every subdirectory, so a forgotten block still got deployed. It was removed on 2026-09-09 because that recursion made it a second owner of all 66 objects; the two owners kept overwriting each other's `kustomize.toolkit.fluxcd.io/name` label, and Tekton Triggers propagates that label into the `el-github` pod template — which produced an endless rollout loop (Deployment revision passed 2300).

Since then there is exactly one owner per object, and a component directory without its own Kustomization block is simply never applied. Nothing errors; it just does not exist in the cluster.

Two side effects worth knowing:

- `flux-local test` collects ~37 items, not ~54. The difference was duplicate renderings from the removed Kustomization, not lost coverage.
- Removing a Kustomization that owns live objects requires `prune: false` **and** `deletionPolicy: Orphan` in a **separate, already-reconciled commit** before deleting its block. Otherwise the finalizer prunes its inventory — which here would have meant `helm uninstall` on 13 HelmReleases. Verify with `kubectl -n flux-system get kustomization <name> -o jsonpath='{.spec.prune}{"|"}{.spec.deletionPolicy}'` before removing anything.

## Helm patterns

- **Wrapper chart** when an upstream chart needs extra resources (see `authentik/`, `authentik-blueprints/`): local chart at `flux/infrastructure/<app>/chart/` with upstream as dependency in `Chart.yaml`, custom templates alongside; HelmRelease points at `chart: ./flux/infrastructure/<app>/chart` with GitRepository `flux-system` sourceRef and `reconcileStrategy: Revision`.
- **`Chart.lock` and `charts/*.tgz` are committed.** After changing chart dependencies, run `helm dependency update` in the chart dir and commit the tgz.
- Nontrivial HelmReleases use `interval: 30m`, `timeout: 15m`, install/upgrade `remediation.retries: 3`. Apps with RWO PVCs need `deploymentStrategy: Recreate` / `recreatePods: true` to avoid Multi-Attach deadlocks (see grafana).
- **Chart versions are pinned** (exact `version:` in every HelmRelease). Upgrades arrive as Renovate PRs — review the changelog, check the `validate` workflow, merge. Never remove a pin; to upgrade manually, change the pin in a PR.
- Wrapper chart dependency bumps (authentik) are two-step: Renovate PRs the `Chart.yaml` change; before merging run `helm dependency update` in the chart dir and commit the updated `Chart.lock` + `charts/*.tgz` to the same PR.
- Validate chart rendering locally with **flate** (the successor of the deprecated `flux-local`): `flate test all --path flux/cluster` (~7 s; install from the `home-operations/flate` GitHub Releases or `brew install --cask home-operations/tap/flate`; no `helm`/`kustomize` needed). It follows the `home-applications` GitRepository too, so it also renders the `flux-homeapps` apps. **Expected result: everything passes except `OCIRepository homebudget/homebudget` (private `registry.home` chart + a Reflector-mirrored CA, not renderable offline) and its blocked HelmRelease** — any other failure is real. `[StaleValues]` warnings mean values the chart ignores; fix them.
- CI (`validate.yaml`) still runs `flux-local test --enable-helm --path flux/cluster --sources flux-system`: flate has no way to exclude the homebudget object and the GitHub runner cannot reach `registry.home`. Replace it when flate gains an exclude option; until then `uvx flux-local test --enable-helm --path flux/cluster --sources flux-system` (needs `kustomize`) is the same gate as CI.

## Talos machine config patches

`bootstrap/patch/*.yaml` are **Talos 1.14 multi-document configs**, not the old monolithic
`v1alpha1` machine config. Talos 1.14 split `v1alpha1` into ~30 separate documents, so each
patch now carries its own `apiVersion: v1alpha1` + `kind:` (`KubeNodeConfig`,
`KubeAPIServerConfig`, `KubeAuthenticationConfig`, `ResolverConfig`, `TimeSyncConfig`,
`SysctlConfig`, `RegistryTLSConfig`) and targets that document only. The installer image is
**not** a patch — it is a `--install-image` flag on `talosctl gen config`, because any patch
touching `UnattendedInstallConfig` wipes `provisioning.diskSelector` even when it does not
mention it.

**The `initialize_talos_configuration_patches` list in
`roles/initialize_talos_configuration/tasks/main.yaml` (rendered as `-p @patch/…` in that
order) is the source of truth for what actually gets applied — not the contents of
`bootstrap/patch/`.**

Changes to a live cluster go **node by node** through the same playbook, steered by
extra-vars (documented in `site.yaml`; all unset = historical full run on every node):
`talos_apply_nodes` (subset of nodes), `talos_apply_mode` (`dry-run` prints each node's
diff and changes nothing; `try` = `--mode=try`, auto-rollback after
`talos_apply_try_timeout`, default 5m), `talos_skip_patches` (leave a patch out — the
rollback path) and `talos_skip_iso_upload` (no Proxmox ISO re-upload; existing VMs only).
Any of the first three set makes it a maintenance run that skips the talosconfig copy,
kubeconfig generation and `provision/*.yaml`. Worked example:
`docs/plans/2026-10-22-kubelet-image-gc.md`.
The directory also holds two files that nothing references: `proxy-ipvs-mode.yaml` (still in
the legacy `cluster.proxy` format) and `provision-secret.yaml` (+ `.age`, a manifest that
landed in the wrong directory). They are deliberately left in place; seeing an unmigrated
file next to the nine live ones does not mean the migration is unfinished.

Five traps that are not visible in the files themselves:

- **`Unstructured` fields are replaced wholesale, not merged.**
  `KubeAuthenticationConfig.configuration` is one, so the `anonymous` block with `/livez`,
  `/readyz` and `/healthz` must be repeated in the patch. Drop it and those endpoints simply
  disappear — `talosctl validate` will not notice, because it does not inspect `Unstructured`
  content semantically.
- **Lists append, they do not replace.** Applying `nameservers.yaml` twice yields four
  nameservers and still validates. The playbook regenerates the config with `--force` on every
  run, so bootstrap is safe, but these patches must only ever be applied to a **freshly
  generated** config — never with `talosctl patch` against a live node.
- **`$patch: delete` is not idempotent.** It fails hard when its target is already gone, which
  is the same freshness requirement seen from the other side.
- **Both `KubeNodeConfig` patches are control-plane-only.** `allow-scheduling.yaml` deletes the
  control-plane taint, which a worker never has, so it dies with `lookup failed` on
  `worker.yaml`. This is moot today: the playbook applies `controlplane.yaml` to all three
  nodes and `worker.yaml` is unused. **If workers are ever added, both `KubeNodeConfig`
  patches have to be scoped to control-plane nodes.**
- **`KubeletConfig.config` is `Unstructured` too, and `gen config` must pin Kubernetes.**
  `config` (the raw KubeletConfiguration, image GC thresholds today) is replaced wholesale,
  so `kubelet-image-gc.yaml` is its single source — every future kubelet setting goes into
  that document, never into a second patch. And the playbook's `talosctl gen config` passes
  `--kubernetes-version {{ talos.kubernetes_version }}` (pinned in `site.yaml`): without it a
  newer local `talosctl` would write its own default and a plain re-run of the playbook would
  silently upgrade the control plane. Kubernetes upgrades go through `talosctl upgrade-k8s`
  first, then the pin is bumped.

## Secrets

- Bootstrap secrets: age-encrypted `*.age` files decrypted in place (`age -d -i ~/.ssh/jabbas f.age > f`); encrypt with `age -R ~/.ssh/key.pub`. Decrypted copies sit in the working tree — never commit them (`.gitignore` covers `*secret.yaml`, `talosconfig`, `controlplane.yaml`, `worker.yaml`, `secrets.yaml`).
- `bootstrap/secrets.yaml` (Talos cluster PKI) is the exception: no `.age` counterpart, generated by the playbook (`talosctl gen secrets`) when absent and never overwritten when present. Losing it means the next bootstrap creates a *new* cluster identity.
- `bootstrap/{controlplane.yaml,worker.yaml,talosconfig,secrets.yaml}` and `~/.talos/config` hold cluster keys / admin creds; the `initialize_talos_configuration` role chmods them `0600` on every run (dry-run too), plus `~/.kube/config` on a full run.
- In-cluster: Sealed Secrets. The keypair is restored from `bootstrap/provision/00_sealed_secrets-secret.yaml.age` during bootstrap, so existing SealedSecrets survive cluster rebuilds — never regenerate that key.
- Secrets needed across namespaces (CA cert, OAuth creds): `flux/infrastructure/shared-secrets/` + reflector annotations.

## Authentik blueprints

Adding a service behind Authentik forwardAuth takes three edits, and missing either of the last two fails silently:

1. New blueprint template in `flux/infrastructure/authentik-blueprints/chart/templates/` (copy `blueprint-tekton.yaml`).
2. **Register the ConfigMap** in `blueprints.configMaps` in `flux/infrastructure/authentik/chart/values.yaml` — the worker mounts only blueprints from that explicit list; unregistered ones render into the cluster and are simply never loaded.
3. **Add the proxy provider to `blueprint-outpost.yaml`** — that single shared blueprint owns the embedded outpost's provider list, and `attrs.providers` overwrites rather than appends. A provider missing from it is unknown to the outpost and its host returns errors.

**OAuth2/OIDC providers (not proxy) must set `grant_types` explicitly** (e.g. `[authorization_code, refresh_token]`). Since authentik 2026.8 `/authorize` rejects a grant type missing from the provider's list with `invalid_request`, and a blueprint that omits the field gets the empty default — login fails right after the redirect, with no error in the blueprint status. Proxy providers get their grants automatically.

**Upgrade wrinkle:** while an authentik upgrade rolls out, the old worker can still pick up tasks (e.g. `apply_blueprint`) for the new version and mark default blueprints `error` (missing files, missing columns). After the rollout, re-apply them from the new worker: `kubectl -n authentik exec deploy/authentik-stack-worker -- ak shell -c "from authentik.blueprints.models import BlueprintInstance; from authentik.blueprints.v1.tasks import apply_blueprint; [apply_blueprint.send_with_options(args=(i.pk,), rel_obj=i) for i in BlueprintInstance.objects.exclude(status='successful')]"` — this prints a large startup log, so pipe it or ignore it.

Known wrinkle: on a fresh cluster bootstrap `blueprint-outpost.yaml` may apply before the provider blueprints exist, so it lands in `error` until authentik's next discovery pass. It self-heals; don't hand-fix it in the UI. Diagnose blueprints from the **worker** pod (`kubectl -n authentik exec deploy/authentik-stack-worker -- ls /blueprints/mounted/`) — the server pod has no blueprints mounted.

## Conventions

- Commits: conventional style with component scope — `fix(victoria-metrics): ...`, `feat(bootstrap): ...`, `docs: ...`.
- YAML: 2-space indent, `---` at file start. Files kebab-case (`release-internal.yaml`); Ansible vars snake_case; Helm values camelCase.
- Use Context7 MCP for Helm/Kubernetes/Flux/Ansible docs when generating config.

## Cluster facts

- Endpoint `https://kube.home:6443`, cluster `k8s`, 3 control-plane nodes `talos1-3` (Proxmox VMIDs 401–403 on `pve.home`).
- **Talos VMs are excluded from the nightly Proxmox backup** (vzdump job `backup-feae205d-89fb`, `exclude 202,300,401,402,403,802,1001`) — the snapshot-mode backup stalled etcd every night (`docs/plans/2026-11-04-etcd-niestabilnosc-zgloszenie.md`). **Any new Talos node VMID must be added to that list by hand**: `exclude` is a plain VMID list, ranges are rejected. A node is rebuilt by the playbook, not restored from a VM backup.
- Talos pinned in `bootstrap/site.yaml` (currently 1.14.0; extensions: iscsi-tools, qemu-guest-agent, util-linux-tools). The pin is what a *fresh* bootstrap installs; the live nodes run 1.14.0 too. Kubernetes pinned alongside it (`talos.kubernetes_version`, currently 1.37.0).
- Ingress classes `traefik-internal` / `traefik-external`; services at `*.dev.home`; OIDC via Authentik (`authentik.dev.home`); storage class `zfs-nfs-csi` via democratic-csi (driver config is a SealedSecret).
