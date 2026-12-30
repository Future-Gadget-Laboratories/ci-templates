# ci-templates

Shared reusable GitHub Actions workflows for every `Future-Gadget-Laboratories`
repo, run on a private self-hosted runner (`[self-hosted, self-hosted-ci]`).
Extracted from `LabCluster/.github/workflows/ci.yml`'s already-generic
gates rather than designed in the abstract — see
`LabCluster:infra/docs/plan-ci-multi-repo.md` for the original design
doc this repo fulfills.

## Workflows

Call these workflows by the full commit SHA of a semver tag, with a version
comment. Do not use `@main`.

```yaml
uses: Future-Gadget-Laboratories/ci-templates/.github/workflows/gates.yml@<sha> # v1.0.0
```

`gates.yml` checks this repo out again at `ci_templates_ref` to run the shared
scripts. Set `ci_templates_ref` to the same SHA pinned in `uses:`. The input
still defaults to `main`.

### `gates.yml`
Secret scan (generic baseline) + Shellcheck + SonarQube. Call it via:
```yaml
jobs:
  gates:
    uses: Future-Gadget-Laboratories/ci-templates/.github/workflows/gates.yml@<sha> # v1.0.0
    with:
      sonar_project_key: my-repo-name
      ci_templates_ref: <sha>
    secrets: inherit
```
`SONAR_TOKEN` should be an **org-level secret**. The workflow sets
`SONAR_HOST_URL` to the local SonarQube on the runner. Until `SONAR_TOKEN`
is set, the Sonar step is skipped (the job still goes green). This is a
human step: create a SonarQube project-analysis token and add it under the
org Actions secrets — do not commit it.

Optional `sonar_exclusions` matches LabCluster's vendored-zip exclusions.

### `python-engine-build-test.yml`
Installs a Python package (default path: `engine/`) into a clean venv,
runs its `tests/` if present, builds an sdist+wheel, and uploads them as an
Actions artifact.

### `python-engine-build-test-cluster.yml`
Runs the same build and test flow on the self-hosted lab runners, then stores
artifacts only on cluster storage. No GitHub Actions artifact upload is used.
Set the `CLUSTER_ARTIFACT_ROOT` Actions variable or configure the same
environment variable on the self-hosted lab runners. The configured root must
already exist and be writable; the workflow fails closed if it is missing or
unusable. The optional `ci_templates_ref` input defaults to `main`, and
`artifact_name` defaults to `dist-<engine_dir>`.

Consumers must pair the reusable workflow's `uses:` ref with the same
`ci_templates_ref` value so the workflow and its checked-out helper scripts
come from one revision. While the workflow is referenced at `@main`, pass
`ci_templates_ref: main`; once merged, pin both to the same `ci-templates`
commit SHA.

The cluster workflow uses `cancel-in-progress: false` and a concurrency group
per ref. This protects `main` runs and permits only one pending PR run per
group; rapid PR pushes can wait up to 60 minutes for an older run, and calls
from one caller workflow serialize.

Retention follows D46: keep all artifacts on hold until backed up to a backup
storage location. Purge only when every listed cluster disk is above 80% used,
after a 72-hour warning period. Cluster operations run
`scripts/cluster-artifact-purge-gate.sh` with an explicit root, disk list, and
state directory; it defaults to dry-run. Review the candidates, then pass
`--apply` to permit deletion. Only artifacts whose manifest says
`backed_up: true` or which have a `.backed-up` marker are eligible.

Optional `python-version` (string, default `""`), added for the v1.1.0 line:

- Omit it and the job uses `python3` already on `PATH`. It does not run `actions/setup-python`. That is the v1.0.0 behavior. `setup-python` would otherwise read a `.python-version` file when its version input is unset, which these workflows have never done.
- Pass a CPython version such as `3.13`, `3.13.1`, or `3.x`. The workflow checks that shape, then passes it to `actions/setup-python` (pinned by full commit SHA in the workflow) before creating the venv.

```yaml
jobs:
  build-test:
    uses: Future-Gadget-Laboratories/ci-templates/.github/workflows/python-engine-build-test.yml@<sha> # v1.1.0
    with:
      engine_dir: engine
      python-version: "3.13"
```

The workflow grants `contents: read` only. Same-run artifact upload does not use `actions: write`, so a caller that grants only `contents: read` still works. Job timeout and concurrency are unchanged from v1.0.0: no `timeout-minutes` (the 360-minute default) and no concurrency group.

Optional `runs-on` (string, default `'["self-hosted","self-hosted-ci"]'`):

- Pass a JSON array of runner labels, for example `'["ubuntu-latest"]'`. Because `workflow_call` inputs have no array type, the value is a JSON string passed only to the job's `runs-on` via `fromJSON` (never interpolated into a shell script).
- Omit it to keep the current self-hosted labels (`[self-hosted, self-hosted-ci]`).

When `python-version` is empty the artifact name is `dist-<engine_dir>`. When it is set, the name is `dist-<engine_dir>-py<python-version>`.

`gates.yml` does not take `python-version`. It does not run Python.

On every push, `python-engine-self-test.yml` calls the build-test workflow twice against the `python-self-test` fixture: once with `python-version` omitted and once with `3.13`. Both calls pass `runs-on: '["ubuntu-latest"]'` so only the self-test runs on GitHub-hosted `ubuntu-latest`.

### `release-python-engine.yml`
On a `v*` tag, rebuild the engine wheel and attach `dist/*` to a GitHub
Release (`softprops/action-gh-release`). The same optional `python-version` input applies; empty still means `python3` on `PATH`. Call from each tool repo:
```yaml
on:
  push:
    tags: ["v*"]
jobs:
  release:
    uses: Future-Gadget-Laboratories/ci-templates/.github/workflows/release-python-engine.yml@<sha> # v1.1.0
    with:
      engine_dir: engine
      python-version: "3.13"
    permissions:
      contents: write
```
Omit `python-version` to keep the v1.0.0 interpreter path. Callers that already pass only `engine_dir` can stay on that call shape.

## Releases

Releases are semver tags (`vX.Y.Z`) with short notes. After a tag is published,
point each consumer `uses:` line at that tag's commit SHA and set the trailing
comment to the same version.

`v1.0.0` is the published tag. `v1.1.0` (this `python-version` input) is documented in `CHANGELOG.md` and is not tagged yet.

## Consuming repos
- `Future-Gadget-Laboratories/mines-dac`
- `Future-Gadget-Laboratories/xrd-compare`
- `Future-Gadget-Laboratories/metal-solubility`
- `Future-Gadget-Laboratories/LabCluster` (portal-specific pytest/Vite/fake-root stay local; Gate 0 / Shellcheck / Sonar call `gates.yml`)
