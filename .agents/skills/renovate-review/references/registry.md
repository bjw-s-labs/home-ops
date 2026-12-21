# Reading a registry with crane

`.kritika.yaml` declares `aqua:google/go-containerregistry`, which provides
`crane`. Use it rather than `curl` for a container image or an OCI chart:
it reads registries anonymously and prints JSON.

- `crane ls <registry>/<repo>` lists tags. `sha256-…` tags are signatures
  and attestations, not versions.
- `crane digest <image>:<tag>` resolves a tag to its digest.
- `crane manifest <image>:<tag>` shows a multi-platform image's platforms.
  The cluster's nodes are all `linux/amd64`; a new tag without it is a
  finding.
- `crane config --platform linux/amd64 <image>@<digest>` shows when the
  image was built (`created`) and its labels:
  `org.opencontainers.image.source` names the upstream project, and
  `org.opencontainers.image.revision` the commit the image was built from.
  On `ghcr.io/home-operations/*` images that is a
  `home-operations/containers` commit, not the app's: its diff says why a
  digest-only update was rebuilt.
- `crane config <chart>:<version>` on an OCI chart prints the chart
  metadata as JSON: `version`, `appVersion`, `sources`, `kubeVersion` and
  the other `Chart.yaml` fields, at the old and the new tag. Helm-pushed
  charts store it as the artifact config
  (`application/vnd.cncf.helm.config.v1+json`).
- If an artifact's config is not the chart metadata, read `Chart.yaml`
  from the chart layer instead:

      crane export <chart>:<version> | tar -xO '<chart-name>/Chart.yaml'

  The layer (`application/vnd.cncf.helm.chart.content.v1.tar+gzip`) holds
  the chart tree under a `<chart-name>/` prefix; list it with
  `crane export <chart>:<version> | tar -t` when the prefix differs.
