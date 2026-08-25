# Workflow security hardening

Changes applied to `.github/workflows/*.yml` in this fork, relative to
[danny-avila/LibreChat](https://github.com/danny-avila/LibreChat):

1. **Pin all third-party Actions to a full commit SHA** (with the original
   version as a trailing comment), instead of a mutable tag like `@v4`. Tags
   can be moved by the action's maintainer (or an attacker who compromises
   their account/token, as happened with `tj-actions/changed-files` in 2025),
   silently changing what code runs in CI with repo secrets available. SHAs
   are immutable. Applied to every `uses:` reference across all 24 workflow
   files that referenced a mutable ref.

   - As a side effect, this also fixes `dequelabs/axe-linter-action@v2` in
     `a11y.yml`, which pointed at a git ref (`v2`) that does not exist upstream
     (only `v2.0.0` does) and would have failed to resolve at run time. It's
     now pinned to the `v2.0.0` commit.

2. **`persist-credentials: false` on every `actions/checkout` step.** None of
   these workflows `git push`/`git commit` using the checkout's ambient
   credentials (jobs that publish, like `helmcharts.yml` and
   `locize-i18n-sync.yml`, already used explicit tokens/credentials for that).
   Leaving the GitHub token persisted in `.git/config` for the rest of the job
   gives any later step — including third-party actions or `npm install`
   lifecycle scripts — a live credential it doesn't need.

3. **`deploy.yml`: stop passing `PAT_TOKEN` as a plain container env var.**
   `azure/aci-deploy` exposes a dedicated `secure-environment-variables`
   input specifically so secrets aren't embedded in the ACI container group's
   plaintext properties (visible via `az container show` / Azure portal).
   The PAT was going through the plain `environment-variables` input
   alongside non-secret values; moved it to the secure one.

4. **`helmcharts.yml`: explicit top-level `permissions: {}`.** This was the
   one workflow with no workflow-level default — it relied solely on the
   job-level `permissions:` block. Adding an explicit restrictive top-level
   default is defense-in-depth if a job is ever added later without its own
   block.

5. **`timeout-minutes` on jobs that had none** (`a11y`, `build`, `client`,
   `data-provider`, `data-schemas`, `deploy`, `dev-staging-images`,
   `helmcharts`, `locize-i18n-sync`, `main-image-workflow`,
   `retry-docker-builds`, `tag-images`). An unbounded job defaults to a
   360-minute GitHub Actions timeout, so a hung step (or a step deliberately
   stalled by untrusted input) ties up a runner — and, for jobs holding
   secrets, keeps that credential live — far longer than any of these jobs
   should ever legitimately run.

## Reviewed and not changed

- No `pull_request_target` usage anywhere in this workflow set.
- No untrusted `github.event.*` values (PR title/body, head ref, etc.)
  interpolated directly into `run:` shell blocks — the one workflow that
  handles attacker-influenced `workflow_run` context data
  (`retry-docker-builds.yml`) already routes it through `env:` and
  URL-encodes it before use, which is the correct pattern.
- No self-hosted runners are used to build untrusted (fork PR) code.
- Existing job-level `permissions:` blocks were already reasonably
  scoped (mostly `contents: read` plus the one extra scope each job
  needs) and were left as-is.

## Not addressed here (worth a follow-up decision, not applied unilaterally)

- **Egress allow-listing** (e.g. `step-security/harden-runner`) for build/
  publish jobs. Genuinely useful against exfiltration and dependency-confusion
  style attacks, but it requires enumerating every external host each
  workflow talks to (npm registry, Docker Hub/GHCR, PyPI mirrors, etc.), and
  getting that allow-list wrong breaks CI outright. Left for the repo owners
  to opt into with real egress logs in hand rather than guessing.
- `deploy.yml` deploys a **self-hosted Actions runner** to Azure Container
  Instances from a manually-dispatched workflow. That's a legitimate pattern,
  but self-hosted runners for a public repo are a standing risk if ever wired
  up to run on `pull_request` from forks — worth the maintainers explicitly
  confirming that runner is never registered against workflows that build
  fork PRs.
