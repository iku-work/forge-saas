# Upkeep runbook

Since 2026-12-17 the template is in support-only mode: no deployment, no
staging, no new features. What changes it now is dependency updates and
security advisories, and this runbook keeps `main` green between products.
Starting a product is `first-product.md`, not this.

## What runs by itself

| When (UTC) | What | Where it lands |
|---|---|---|
| Every PR and push to `main` | CI: lint, test, security, build, e2e. No deploy: `DEPLOY_TARGET` is unset | the PR's checks |
| Monday 04:00 | CI's `module-matrix`, the three module configurations | a red run on `main` |
| Monday 05:00 | `npm-update.yml`: one PR moving the lockfile within the ranges already allowed | a PR |
| Weekly | Dependabot: GitHub Actions, Docker images, Compose images. Python is not in it (the locks are uv exports); pip-audit in CI catches Python advisories | PRs |
| Sunday | `zap-full.yml` and `load-test.yml` skip themselves: `STAGING_URL` is unset | nothing |

## Calendar

Accepted advisories carry an expiry, so `security` goes red on these dates
unless the fix lands first. Unless its row says otherwise, a fix is mobile
work and needs a Maestro run on a Mac. If it cannot happen in time, move the date with a written reason:
that is a decision, not a chore.

| Date | Entry | The fix |
|---|---|---|
| 2027-01-24 | `.trivyignore.yaml` CVE-2023-54404 (zod 3) | the zod 4 migration; branch `zod-4-migration` has a start |
| 2027-01-30 | `.trivyignore.yaml` CVE-2026-118664 (decode-uri-component) | `@react-navigation/native` 7.5.1+, then drop the entry, the patch, its test and the two audit ignores |
| 2027-03-31 | `.trivyignore.yaml` CVE-2026-145164/145165 (domutils) | svgo and html-to-text releases on domutils 4, then drop the entries and the two audit ignores. Not mobile work |
| 2027-03-31 | the pip-audit step in `ci.yml`, CVE-2026-137940 (pillow) | the first pillow release after 13.0.0 that fixes it, then drop the ignore. Not mobile work |
| 2027-03-31 | `.trivyignore.rego` (tar 6.2.1); `.trivyignore.yaml` CVE-2025-71329/71330 (image-size via metro) | the Expo SDK upgrade. It also lets the tar entries in `pnpm-workspace.yaml`'s `auditConfig.ignoreGhsas` go |

## Trigger

- `security`, `test` or `module-matrix` is red on `main` or on a bot's PR.
- A date in the calendar above is two weeks away.

Not this runbook: an incident on a deployment (there is none; a product's
own runbooks apply), or building something new (`first-product.md`).

## Pre-checks

- The red run's id: `gh run list --branch main -L 3`.
- For lockfile work: `uv` for `backend/`, `pnpm` at the root. Never edit the
  `requirements*.lock` files by hand; they are exports of `backend/uv.lock`.
- Backend and JS suites not running at the same time on one machine.

## Steps

### 1. Find the failing step

```bash
gh run view <run id> --log-failed | tail -50
```

**Expected:** one step's error. `security` is a chain (trufflehog, gitleaks,
trivy, bandit, semgrep, pip-audit, pnpm audit) and stops at the first
failure, so after a fix, re-run: the next step may have its own.

### 2. An npm advisory (trivy or pnpm audit)

Add an override to `pnpm-workspace.yaml`, staying on the major the consumer
asks for and with an upper bound (`"ws@8": ">=8.23.1 <9"`), and a dated
comment saying why. Then `pnpm install`. CI installs with a one-week
minimum release age, so a version younger than seven days will not resolve
there even if it does locally.

**Expected:** `pnpm audit --audit-level=high` exits 0.

No fix on that major? Accept it: `auditConfig.ignoreGhsas` for pnpm audit,
an entry in `.trivyignore.yaml` with `expired_at` for trivy, each with the
reason it cannot reach anyone. Add the date to the calendar above.

### 3. A Python advisory (pip-audit)

```bash
cd backend
uv lock --python 3.12 --upgrade-package <package>==<fixed version>
uv export --frozen --no-emit-project --format requirements-txt -o requirements.lock
uv export --frozen --extra dev --no-emit-project --format requirements-txt -o requirements-dev.lock
```

**Expected:** only the package and its hashes change in the three files
(`requirements.lock` stays as it is for a dev-only package).

### 4. `module-matrix` red

Reproduce one leg locally by swapping the product config, and put it back
afterwards:

```bash
cp backend/product/config.py /tmp/config.py.keep
cp backend/tests/fixtures/module_configs/minimal.py backend/product/config.py
cd backend && pytest <the failing test>
cp /tmp/config.py.keep backend/product/config.py
```

**Expected:** the same failure as CI. The usual cause is code that touches
an optional module's tables without checking `is_enabled(...)` first.

### 5. Bot PRs

Merge Actions and patch/minor bumps once green. Leave majors that change a
runtime (for example the Python 3.12 → 3.13 base image) for product time:
close them with a comment saying so, and Dependabot stops asking for that
version.

## Verification

```bash
gh run list --workflow CI --branch main -L 1 --json conclusion,headSha
```

The latest run on `main` concludes `success`, and so does the next Monday's
`module-matrix`. A release tag goes only on a commit whose run says so.

## Rollback

Revert the PR. Overrides, ignores and lockfile moves are configuration;
nothing here migrates data.

## Escalation

- A critical advisory in something the backend runs, with no fix and no way
  to cut it off: record it in `CHANGELOG.md`'s `[Unreleased]`, because every
  product built from the template inherits it.
- Hosting again (a staging box for the template itself): `new-server.md` and
  `staging.md`. Its GitHub variables, environment secrets and deploy keys
  were removed on 2026-12-17; `deploy-pipeline.md` lists what to set.
- Waiting for product time: the Shannon AI pentest and a capacity run on the
  product's own deployment (`first-product.md` §6), live Stripe, the backup
  timers on the first product box, and the fresh-history repository that
  drops the test keys still in this one's history.
