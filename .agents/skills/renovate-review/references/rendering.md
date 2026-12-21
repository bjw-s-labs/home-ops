# Rendering a HelmRelease with flate

`.kritika.yaml` declares `aqua:home-operations/flate`. Use it to render a
HelmRelease with this repository's values when a chart version or a
HelmRelease's values change. The HelmReleases here resolve their chart
through `spec.chartRef` to the app's `OCIRepository`; flate follows that
reference. Kritika's checkout has no git history, so build the head alone,
from the repository root, with the app's directory as the path:

```
flate build hr <name> --path kubernetes/apps/<namespace>/<app> --no-progress
```

A HelmRelease whose Kustomization depends on one in another namespace is
reported as blocked there; render it from the whole tree instead, which
takes several times the memory:

```
flate build hr <name> -n <namespace> --path kubernetes/apps --no-progress
```

With git history available (local work, not a kritika review), diff against
the base instead; flate renders the base from that revision's git objects:

```
flate diff hr <name> --base origin/main --path kubernetes/apps/<namespace>/<app> --no-progress -o diff
```

A named render selects the HelmRelease and the inputs it needs; flate does
not render the other HelmReleases in the namespace, and the exit status
covers only that selection. A render failure the change caused is a finding
on the changed line: a value the chart's schema rejects, a template that
errors on this repository's values. A failed input the change does not
touch, or a source flate failed to fetch, says nothing about the change.

A render that succeeds is an offline approximation of what the cluster
applies: CRDs and Secret data are left out, patches Flux applies from a
parent Kustomization are not, and templates that branch on Kubernetes
capabilities see flate's bundled version, not the cluster's. Within that,
take the label values, resource names and ports that the search for
dependents needs from the render rather than from a reading of the
template. When the output is too long, narrow a build with
`--only-kinds <kind>` or filter the rendered YAML.
