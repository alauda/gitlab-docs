---
created: "2025-2-11"
title: Upgrading the GitLab Version
---

The operator repository only references a chart. A GitLab upgrade therefore spans three places: the chart repository (`gitlab-chart`), the Alauda fork binaries the chart uses, and this repository. The step-by-step procedure for this repository is the `/upgrade` command in `.claude/commands/upgrade.md`; this page describes the prerequisites and the checks that command relies on.

## Prerequisites

1. The chart branch `alauda-<instance version>` exists, its image build (`gitlab-image-build-run-*`) succeeded and it passed the image scan gate.
2. The fork binaries used by the chart follow the upstream versions (see below).
3. The test QA image for the new minor version exists in `gitlab-qa-build`, and `testing/manifest.yaml` references it.

## Chart-side checks

### Image scan gate

The gate (`image-scan-gate-enabled`, on by default) fails the build for any LOW or higher finding, UNKNOWN included, that is not listed in `.trivyignore`. Rescan with a fresh Trivy database before merging. Every `.trivyignore` entry needs a comment that says why it is safe to ignore (for example a false positive or a vulnerable code path that is not used).

### Go modules

- Fix a vulnerable dependency with `go get <module>@<fixed version>` and nothing else.
- Do not run `go mod tidy` in the `gitaly` and `gitlab-shell` chart modules. They are stub source trees (`go.mod`, `go.sum` and a generated import file); tidy prunes modules that the real build still needs.
- The elasticsearch indexer source is fetched when the image is built, so its Go fixes go into its Dockerfile as `go get` lines.

### Ruby gems and version guards

- Vulnerable gems are fixed with `>=` floors in the `Gemfile` plus the lock file.
- The `gitlab-rails` Dockerfile carries `sed` steps that rewrite version guards in upstream initializers (for example graphql, sidekiq-cron and ssrf_filter). Upgrading a gem past such a guard makes Rails refuse to boot, and the image still builds successfully. After every change to gems or Dockerfile patches, re-check every guard against the locked versions.
- Always boot-check the built toolbox image locally against PostgreSQL and Redis before relying on it: run `rake gitlab:db:configure` and then the instance setup. Set `max_locks_per_transaction` high enough on the test PostgreSQL (see the troubleshooting page on `out of shared memory`).
- Dockerfile patches with hard-coded versions (devfile gem path glob, frontend build version ranges, branding skips, removed upstream files such as the `puma` status patch, `Cargo.lock` cleanup) must be reviewed against the new upstream tree; some may now be unnecessary or broken.

### Fork binaries

`modules/dependencies/Containerfile.binary` downloads Alauda forks of cosign, yq, azcopy, gomplate and kubectl.

1. In the fork repository create a new branch `alauda-vX.Y.Z` from the new upstream version. Do not change old branches.
2. Pushing that branch makes `alauda-auto-tag.yaml` create the tag `v<X.Y.Z+1>-alauda-N` (branch version Z, tag version Z+1).
3. Update the matching `ARG` in `Containerfile.binary` to that tag.

Keep cosign on v3 and gomplate on v5.

## Operator repository steps

1. Update the tool version: replace the previous version of the tool with the latest version.
2. Update submodules:

    ```bash
    make update-submodule
    ```

3. Commit your code and build the operator image for testing.
4. Run the validation below on the merge request.

## Validation

Comment on the merge request and wait for all of these to pass:

| Comment | What it checks |
| ------- | -------------- |
| (automatic) | Operator build and image scan |
| `/integration-test` | Deploys the operator built from the branch and runs the e2e and gateway scenarios |
| `/test-upgrade` | Instance upgrade from the previous minor version to the new one, including a data readback |

The `/test-upgrade` pipeline (`.tekton/integration-upgrade-test.yaml`) starts the previous operator image (`PREVIOUS_OPERATOR_IMAGE`, a tag in registry-dev that must keep existing; if it is cleaned up the pipeline fails while deploying the old operator and the image has to be taken again from the published package) with this branch's manifests, creates an instance of the previous version and seeds data, switches to the operator built from the branch, upgrades the instance and reads the data back. It does not test the OLM upgrade of the operator itself, because the new bundle does not exist before release. When you move to a new minor version, update `PREVIOUS_OPERATOR_IMAGE`, the `GITLAB_VERSION` values and the feature tags in that file and in `testing/features/upgrade.feature`.

State this coverage in the merge request description.
