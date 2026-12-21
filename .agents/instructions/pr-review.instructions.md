# Home-ops PR review conventions

## Scope

This file is the general review procedure for the repository. It applies to
human reviewers, coding agents, and CI review agents. Automated reviews run
through Kritika: it reads `.kritika.yaml`, the skills it scopes, and the
`context` files, and runs commands in a sandboxed runner with the tools
`.kritika.yaml` declares. Renovate-specific guidance lives in
`.agents/skills/renovate-review/SKILL.md` and supplements this file.

The former Forgejo Actions reviewer (`.forgejo/workflows/pr-reviewer.yaml`
with the Konflate evidence provider and `mcp__konflate__*` tools) was
replaced by Kritika; the evidence scripts were removed. Rendered impact in
reviews comes from `flate` (see the renovate-review skill's
`references/rendering.md`); Konflate remains deployed for local work.

## Repository policy

The repository's trusted `AGENTS.md` is the authoritative source of project
conventions, and Kritika offers it to every review as context. Follow its
namespace, image-pinning, upstream-evidence, and task-guidance rules. Do
not flag explicitly intentional patterns as concerns or "for awareness"
notes.

### Compact Renovate digest-only reviews

For Renovate digest-only container image updates where the repository and
tag are unchanged and the diff only changes `@sha256:` values, keep the
review compact:

- short recommendation
- changed files summary
- non-blocking caveats, if any

Do not include empty sections, and do not include internal planner or
tool-harness diagnostics unless they affect the recommendation. Missing OCI
revision/source labels are a non-blocking caveat for same-tag digest
refreshes when repository, tag, and created timestamp evidence are
consistent.

## Review the change, not the diff alone

Read the pull request title, body, labels and the files the diff touches,
then the surrounding manifests and consumers. The rendered resources, not
the one-line git diff, determine most Helm/Flux compatibility risks; a
HelmRelease values change can fan out across many resources.

## Evidence

- Verify upstream changes with release notes, changelogs, source
  comparisons, or image metadata. Helm chart and container-image reviews
  require upstream evidence, not only Renovate's description.
- Distinguish verified impact from unavailable evidence. Report the latter
  as unverified or Unknown; never invent tool results, renders, or
  compatibility claims.
- A tool error is not a clean result: correct the arguments, retry, and if
  it still fails, record the gap.

## Tool call discipline

- Supply every required argument for each tool call, using the current PR
  context where applicable.
- After a tool error, correct the arguments before trying again; do not
  repeat an identical call.
- Reuse successful tool results and stop calling tools once they provide
  enough evidence for the review.

## Findings

Each finding identifies the changed line, the affected consumer or path,
the concrete failure mode, and the supporting rendered or upstream
evidence. A breaking change with no affected consumer in this repository is
a brief observation, not an invented blocker. Escalate: unsupported
Talos/Kubernetes pairings, CRD or schema incompatibilities, data-loss or
storage mutations, new security relaxations, unexpected `suspend`/`prune`,
and resource or selector renames that break live consumers. For uncertain
evidence, report Unknown / needs verification instead of asserting a
failure or a successful test.
