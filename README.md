# platform-workflows

Central repo of **reusable GitHub Actions workflows**. Service repos do not copy these files. They call them with `uses:` and get every fix when they move to a new tag.

```yaml
jobs:
  ci:
    uses: jkayodeabusi/platform-workflows/.github/workflows/ci.yml@v1
```

## Workflows

| # | Category | File | Trigger in caller | What it does |
|---|---|---|---|---|
| 1 | CI | [`ci.yml`](.github/workflows/ci.yml) | push, pull_request | Lint, unit tests, build, upload build artifact |
| 2 | Security | [`security.yml`](.github/workflows/security.yml) | push, pull_request, schedule | Trivy dependency/misconfig scan, TruffleHog secrets, CodeQL SAST, npm audit, Snyk, container image scan |
| 3 | Observability | [`observability.yml`](.github/workflows/observability.yml) | last job, `if: always()` | Codecov coverage upload, Slack / Teams / email notification |
| 4 | Data services | [`data-services.yml`](.github/workflows/data-services.yml) | workflow_dispatch, schedule | Database migration, seeding, cleanup, ETL in a gated Environment |
| 5 | Maintenance | [`maintenance.yml`](.github/workflows/maintenance.yml) | schedule, pull_request | Stale issue/PR closing, PR labels, Dependabot auto-merge |
| 6 | Release | [`release.yml`](.github/workflows/release.yml) | push to main | Version bump, tag, changelog, GitHub release, publish to npm / PyPI / GHCR / Docker Hub |
| 7 | Infrastructure | [`terraform.yml`](.github/workflows/terraform.yml) | pull_request (plan), push to main (apply) | Terraform fmt, validate, plan, apply, with OIDC cloud login |
| 8 | Environments | [`deploy.yml`](.github/workflows/deploy.yml) | after CI, workflow_dispatch | Deploy to dev / staging / prod behind approval gates, rollback, smoke test |
| 9 | Workflow hygiene | [`workflow-lint.yml`](.github/workflows/workflow-lint.yml) | push, pull_request | actionlint on all workflows, SHA-pinning check |

[`self-check.yml`](.github/workflows/self-check.yml) runs `workflow-lint.yml` on this repo itself.

---

### 1. CI: `ci.yml`
Builds and tests every change. Three jobs: **lint** and **test** run in parallel, then **build** runs and can upload the output as an artifact for `deploy.yml`. Node or Python is chosen with `language`. Each command (`install-command`, `lint-command`, `test-command`, `build-command`) is an input, so any stack fits. It never deploys.

### 2. Security: `security.yml`
Kept apart from CI because it needs `security-events: write` and should also run on a schedule, since new CVEs appear after merge. The jobs:
- **dependency-scan:** Trivy `fs` scan (vulnerabilities, misconfig, licenses), sent to the Security tab as SARIF. It then gates on `severity`.
- **secret-scan:** TruffleHog over full git history (verified and unknown results).
- **codeql:** CodeQL SAST when `codeql-languages` is set.
- **npm-audit:** `npm audit --omit=dev --audit-level=high` when `run-npm-audit: true`.
- **snyk:** runs only if the caller passes `SNYK_TOKEN`. Otherwise it logs "skipped".
- **image-scan:** Trivy image scan when `image-ref` is set.

Caller permissions: `contents: read`, `security-events: write`, `actions: read`.

### 3. Observability and visibility: `observability.yml`
Runs as the last job (`if: always()`) and takes the pipeline result as `status`.
- **coverage:** downloads a coverage artifact and uploads it to Codecov (`CODECOV_TOKEN`).
- **notify:** posts to Slack (`SLACK_WEBHOOK_URL`) and Microsoft Teams (`TEAMS_WEBHOOK_URL`, a Teams Workflows webhook). Sends email through SMTP if `SMTP_*` and `email-to` are set. Each channel is skipped when its secret is missing.
- **Status badges** need no workflow. Add this to the service repo's README:
  `![pipeline](https://github.com/<owner>/<repo>/actions/workflows/pipeline.yml/badge.svg?branch=main)`
- Release notes and the changelog are handled by `release.yml`.

### 4. Data services: `data-services.yml`
Runs your own migration, seed, cleanup or ETL command (Prisma, Flyway, Alembic, dbt, a script) inside a GitHub **Environment**. `prod` can then require approval and keep its own `DATABASE_URL`. `dry-run` prints the command without running it. `concurrency` stops two jobs touching the same database at once.

### 5. Automation and maintenance: `maintenance.yml`
- **stale:** labels and closes inactive issues and PRs on schedule. Items labeled `pinned` or `security` are never closed.
- **labeler:** labels PRs by changed paths, using `.github/labeler.yml` in the caller ([example](examples/labeler.yml)).
- **dependabot-auto-merge:** turns on auto-merge for Dependabot **patch and minor** PRs only. A ruleset that requires checks still makes them wait for CI.
- **Dependabot updates** are not a workflow. They are configured with `.github/dependabot.yml` ([example](examples/dependabot.yml)).

### 6. Release and packaging: `release.yml`
Uses **release-please** with Conventional Commits (`fix:` → patch, `feat:` → minor, `feat!:` → major). On every push to main it updates a release PR that bumps the version and writes `CHANGELOG.md`. Merging that PR tags the version and creates the GitHub release. Then, only if a release was created:
- **npm:** `npm publish --provenance` (`NPM_TOKEN`).
- **pypi:** build and publish (`PYPI_API_TOKEN`). PyPI Trusted Publishing does not support reusable workflows, so this uses a token.
- **container:** Buildx image to **GHCR** and/or **Docker Hub**, tagged by version, `major.minor` and SHA. The image is built with an SBOM and max provenance, plus a GitHub build attestation.

Caller permissions: `contents: write`, `pull-requests: write`, `packages: write`, `id-token: write`, `attestations: write`.

### 7. Infrastructure provisioning: `terraform.yml`
- `mode: plan` (pull_request): `fmt -check`, `init`, `validate`, `plan`. The plan is written to the run's job summary.
- `mode: apply` (push to main): the same steps, then `apply` of that exact plan file, inside the chosen Environment. Add required reviewers to that Environment to make apply wait for approval.
- Cloud login is **OIDC only**, with no stored keys. `cloud: azure` (client/tenant/subscription IDs as secrets), `aws` (`aws-role-arn`) or `gcp` (Workload Identity provider and service account).
- Keep remote state (Azure Storage, S3, GCS) in the backend block of your Terraform code.

Caller permissions: `contents: read`, `id-token: write`.

### 8. Environment management: `deploy.yml`
Deploys one ref to one Environment and runs a smoke test against `smoke-test-url`. Chain three calls for **dev → staging → prod** ([example](examples/workflows/pipeline.yml)). Approval gates, wait timers, allowed branches and per-environment secrets/variables live in **Settings → Environments** of the service repo, so the workflow stays the same for every environment.
**Rollback:** run the same workflow with `ref` set to an older tag or SHA ([example](examples/workflows/rollback.yml)).

### 9. Workflow hygiene: `workflow-lint.yml`
Runs **actionlint** (Docker image pinned by digest) on the caller's workflows. It fails if any `uses:` is not pinned to a full 40-character commit SHA.

---

## Example callers (copy into a service repo)

| File | Copy to |
|---|---|
| [`examples/workflows/pipeline.yml`](examples/workflows/pipeline.yml) | `.github/workflows/pipeline.yml`: CI + security + lint, deploy chain, notify |
| [`examples/workflows/release.yml`](examples/workflows/release.yml) | `.github/workflows/release.yml` |
| [`examples/workflows/infra.yml`](examples/workflows/infra.yml) | `.github/workflows/infra.yml` |
| [`examples/workflows/data.yml`](examples/workflows/data.yml) | `.github/workflows/data.yml` |
| [`examples/workflows/maintenance.yml`](examples/workflows/maintenance.yml) | `.github/workflows/maintenance.yml` |
| [`examples/workflows/rollback.yml`](examples/workflows/rollback.yml) | `.github/workflows/rollback.yml` |
| [`examples/dependabot.yml`](examples/dependabot.yml) | `.github/dependabot.yml` |
| [`examples/labeler.yml`](examples/labeler.yml) | `.github/labeler.yml` |

## Rules every workflow here follows
- Every action is pinned to a **full commit SHA**, with the version in a comment. `.github/dependabot.yml` opens weekly PRs to bump them.
- The default `GITHUB_TOKEN` permission is `contents: read`. Each job asks only for what it needs, and a caller must grant at least that.
- `actions/checkout` runs with `persist-credentials: false`.
- No `pull_request_target`, and no long-lived cloud keys (OIDC only).
- Secrets are passed explicitly. Callers are not told to use `secrets: inherit`.
- Deploy, apply and data jobs use `concurrency` so two runs never touch the same environment at once.

## Setup
1. **Tag a version** once the files are pushed: `git tag v1 && git push origin v1`. Move `v1` forward for non-breaking changes and cut `v2` for breaking ones. Callers that want stricter pinning can pin to the commit SHA instead.
2. **If this repo is private:** Settings → Actions → General → **Access** → "Accessible from repositories owned by the user".
3. **In each service repo:**
   - Settings → Actions → General → set Workflow permissions to **Read repository contents**.
   - Create Environments `dev`, `staging` and `prod`, and add required reviewers on `prod`.
   - Add the secrets the callers use: `SNYK_TOKEN`, `SLACK_WEBHOOK_URL`, `TEAMS_WEBHOOK_URL`, `DATABASE_URL`, `AZURE_*` and so on. Each is optional unless that job is used.
   - Add a ruleset on `main` that requires the pipeline checks to pass.
4. **Service-repo inputs** are not checked until a run. Lint callers locally with `actionlint` to catch typos in input names.
