---
name: renovate-review
description: Review a Renovate dependency update, or a change under kubernetes/, in this Flux GitOps home-ops repository. Covers finding the upstream source, breaking changes and implicit image movement, Renovate's automerge rules here, rendered impact with flate, registry reads with crane, the Talos and Kubernetes pairing, and what a check proves. references/registry.md reads images and OCI charts with crane; references/rendering.md renders HelmReleases with flate.
---

# Review a Renovate PR in home-ops

Determine what changes on deployment and whether this repository relies on
the old behavior. Flux reconciles `kubernetes/` from `main`, so a merged
change rolls out within minutes. Secrets are ExternalSecrets from
1Password: judge their key names and mappings from the manifests. Kritika
loads this skill through `.kritika.yaml`; `AGENTS.md` is offered with every
review as context and its standards are authoritative.

The review runner has `read_file`, `load_skill` and `run`, with `curl`,
`find`, `gh`, `grep`, `jq` and the tools `.kritika.yaml` declares (`flate`,
`crane`). It has no MCP client, and its checkout has no git history.

Sections that fit the pull request:

- a Renovate update, or a change under `kubernetes/`: establish the update,
  read the rendered change, verify upstream, and check what breaks;
- a change to `kubernetes/talos/`: check the Talos and Kubernetes pairing;
- what a check proves: write the inference your evidence carries;
- in kritika: how checked lines and listed sources are scored.

## 1. Establish the update and the deployment footprint

Identify every dependency and its old and new version, digest or chart
tag. Applications live under `kubernetes/apps/<namespace>/<app>/`; shared
components live under `kubernetes/components/`. Distinguish:

- an OCI Helm chart tag, through `spec.chartRef` to the app's
  `ocirepository.yaml`. An OCI chart is pinned by `ref.tag`, not a
  container-style `@sha256:` digest; do not flag that as missing image
  pinning.
- a container image tag or digest;
- a HelmRelease's values, which can change rendering without any version
  change;
- a Talos or Kubernetes version, under `kubernetes/talos/`;
- a GitHub Action, a Renovate preset, an OpenTofu provider or module, a
  Docker Compose image, or an ansible collection.

A grouped PR carries several independent upgrades; cover each one. Do not
assume a dependency's generic deployment layout exists here. The rendered
resources, not the one-line git diff, determine most Helm/Flux
compatibility risks. A change that only rewrites a digest still moves the
image: find what the new image contains.

## 2. Read the rendered change

When a chart version or a HelmRelease's values change, render the
HelmRelease with this repository's values. Kritika's checkout has no git
history, so build the head alone; `references/rendering.md` carries the
commands, the whole-tree fallback for a HelmRelease whose dependencies
cross namespaces, and what a successful render does and does not prove.

A render failure the change caused is a finding on the changed line. A
failure in an input the change does not touch, or a source the render could
not fetch, says nothing about the change: record it as unverified evidence.
One unrelated render failure is not proof that the upgraded chart fails.

For a digest-only refresh with an unchanged repository and tag, a rendered
digest change plus consistent upstream metadata is usually enough: do not
invent Kubernetes breaking changes.

## 3. Verify what changed upstream

Begin with the PR's Release Notes: Renovate embeds the upstream's own text
in a collapsed section. Inspect upstream when the notes are absent,
truncated, or ambiguous, or for a major or 0.x-minor bump, a jump across
multiple versions, or a chart or image with material runtime changes; read
every intermediate release. For Helm charts and images, `AGENTS.md`
requires real upstream evidence, not only Renovate's description.

- **OCI chart:** find its source in the app's `ocirepository.yaml`, follow
  the publisher's chart releases and templates, and compare versions. For
  mirrored `ghcr.io/home-operations/charts-mirror/<chart>`,
  `apps/<chart>/metadata.yaml` in `home-operations/charts-mirror` names the
  upstream chart repository; read that project's releases, not the mirror's.
  When the chart's `appVersion` changes, inspect the underlying
  application's release notes too. `crane config <chart>:<version>` prints
  the chart's metadata; the layer-extraction fallback is in
  `references/registry.md`.
- **Container image:** resolve upstream from the image owner or the
  `org.opencontainers.image.source` label. For `ghcr.io/home-operations/*`,
  also inspect `home-operations/containers` build definitions and history
  for digest-only changes. For a digest-only update, read the image
  metadata (`created`, `revision`, source) with `crane`; a rebuild whose
  provenance shows no source change is usually a base-image or build
  change: name it.
- **A PR that says "see #123":** read the issue and the merged pull request
  that closed it; that pull request carries the change the issue asked for.
  Do not infer changed defaults or a migration solely from a release-note
  headline. `gh issue view`, `gh pr view` and
  `gh pr list --search "#123" --state merged` reach GitHub-hosted
  upstreams; use the forge's API through `curl` for the rest.
- **Talos / Kubernetes:** check `kubernetes/talos/version.yaml`, the
  installer template in `kubernetes/talos/cluster.yaml.j2`, node overrides
  under `kubernetes/talos/nodes/`, and the upgrade recipes in
  `kubernetes/talos/mod.just`. Verify the specific Talos release supports
  the target Kubernetes version against the published Sidero/Talos
  compatibility matrix; cite the matrix release. A patch bump alone is not
  proof.
- **CI action / Renovate preset / IaC:** read the upstream release or
  compare view, then verify this repository's `.forgejo/workflows/` inputs
  and outputs, `.renovate/` rules, `ansible/` automation, or `docker/`
  runtime configuration as applicable.

Check raised minimum versions, removed APIs or fields, changed
auth/storage/network defaults, one-way migrations, and security advisories
relevant to the deployed configuration. If an upstream source cannot be
verified, label the evidence gap honestly.

## 4. Check for breaking changes

Look for `BREAKING CHANGE`, `⚠`, or `!:` markers; removed or renamed
values, CRD fields, environment variables, or flags; new required
Kubernetes, Flux, Talos, or kernel versions; one-way migrations; changed
defaults; deprecations that become errors; newly required authentication
or storage; renamed label values as well as keys; and resource renames that
drop or add a prefix. A minor or patch update can still carry a breaking
change, and a major bump can be internally compatible: check the entries,
not just the version jump.

An update also moves images that appear nowhere in the diff: a chart or
operator that changes or stops setting a default image. Name each image
that moves implicitly, with the old and new version read from the chart's
source at both tags. The review is the only place they show; the diff does
not list them.

## 5. Check Renovate's rules here

`.renovaterc.json5` extends `.renovate/autoMerge.json5` and
`.renovate/groups.json5`. When a package carries `automerge: true`, this
review is the last look before the update merges. A group rule names the
PRs that move several packages at once. Check that the PR's labels and type
match its title and diff, and note the drift.

## 6. Search for repository-specific exposure

Search the actual consumers of anything removed or renamed, not just
whether the new value is explicitly set. Under `kubernetes/`, inspect
selectors and labels in Prometheus/ServiceMonitors, alerts and dashboards,
NetworkPolicies, HTTPRoutes/Gateway policies, PDBs, Flux `dependsOn` and
`healthChecks`, `values`/`valuesFrom`/`postRenderers`, service DNS, and CRD
instances. Trace application Kustomizations and shared-component usage from
`kubernetes/flux/cluster/`. Cilium, Envoy Gateway, external-secrets,
Rook/Ceph, PostgreSQL and storage-provider updates merit close inspection
for compatibility and data safety where affected.

For `app-template` or shared chart changes, look for multiple affected
HelmReleases; chart defaults can change even when values in this repo do
not. In `ansible/`, `docker/`, `.forgejo/` and `.renovate/`, search the
corresponding consumers rather than assuming everything is a Kubernetes
release. Apps configured through their own UI keep that configuration on
their volume: a repository search proves nothing about them; say so when it
matters.

A documented home-ops convention is not a finding. Apply the namespace and
image-pinning policies in `AGENTS.md`; do not substitute generic linting
heuristics for this repository's deployment conventions. Confirm a
replacement name or value from the upstream manifest at the new tag before
prescribing it.

## 7. What a check proves

Write one inference the evidence carries. A successful render proves the
tag exists and the values fit the chart's schema; it does not prove the
cluster accepts the result. A version requirement checked against the
pinned target is checked against that target only. Put the evidence in the
claim. What this repository cannot show is not a check: say what to verify
after the merge. Label a gap you did not verify, such as "Unknown:
upstream release notes were unreachable"; never fabricate a check.

## 8. In kritika

Kritika's confidence scorer judges the review by its checked lines and the
sources they list. It has the pull request description and diff, but it
never sees the commands the review ran. Give every breaking-change or
upgrade-note entry a checked line of its own, including the ones that touch
nothing: name the entry, then say why it does not apply or what it changes.

## 9. Verdict and evidence

- Respect `AGENTS.md`. Do not replace or weaken review gates. A breaking
  change with no affected consumer in this repository is a brief
  observation, not an invented blocker.
- Recommend merge, merge with caution, or hold; a hold names the exact
  unresolved evidence and the check that would resolve it. For an ordinary
  same-tag digest refresh, keep the review compact: recommendation, what
  changed, and any meaningful caveat; skip empty sections and internal
  planner diagnostics.
- A finding must identify the changed line, the affected consumer or path,
  the concrete failure mode, and supporting rendered or upstream evidence.
- Escalate documented risks: unsupported Talos/Kubernetes pairings,
  CRD/schema incompatibilities, data-loss/storage mutations, new security
  relaxations (dropped root requirements, added `hostPID`, privileged,
  `latest`, removed digest pinning, added `PRIVILEGED`), unexpected
  suspend/prune, and resource/selector renames that break live consumers.
  For uncertain evidence, report Unknown / needs verification instead of
  asserting a failure or successful test.
- No fabricated render results, upstream comparisons, tool calls, or
  post-merge checks. A SKILL.md does not grant shell or Kubernetes
  execution rights: only the tools configured for the review may be used.
