# Dependabot Automation

Automated dependency maintenance for Node.js repositories at scale:
grouped weekly updates, a security gate on every pull request, and
auto-merge only for safe (patch/minor) updates.

## The problem

Across many repositories, Dependabot opens a high volume of pull
requests. Reviewing each one manually does not scale, so updates pile
up, get postponed, and known vulnerabilities stay in production
longer than they should. Merging blindly is the opposite risk: an
update can introduce a vulnerability or break the build.

## Design

Three files, each with one job:

1. **`.github/dependabot.yml`** — Weekly schedule, grouped updates.
   Patch and minor updates go into a single PR; major updates go into
   a separate PR. Labels, an open-PR limit (5) and automatic rebase
   keep volume predictable across many repos. Ignore rules are
   documented as examples for fragile packages.
2. **`.github/workflows/dependabot-validation.yml`** — Runs on every
   PR to `main`: checkout of the PR branch, Node.js 20 with npm
   cache, `npm ci` (lockfile-exact install), `npm audit
   --audit-level=low` as a security gate, plus typecheck and tests
   when those scripts exist.
3. **`.github/workflows/dependabot-auto-merge.yml`** — Uses
   `dependabot/fetch-metadata` to read the update type. Patch/minor
   PRs get auto-merge enabled (squash) and merge only after required
   checks pass. Major PRs receive a comment and always wait for
   manual review.

## Why this is safe

- **Audit gate:** an update that introduces a known vulnerability at
  low level or above fails validation and never merges.
- **Tests and typecheck:** audit alone does not prove the code still
  works; the validation workflow runs the repo's own checks.
- **Major isolation:** breaking changes never ride along with safe
  updates and never auto-merge.
- **Branch protection required:** enable "Require status checks to
  pass" with the validation job on `main`, so auto-merge waits for
  green checks. Without branch protection, auto-merge can merge
  before validation finishes.

## Rollout to many repositories

1. Pilot on 2–3 low-risk repositories for two weekly cycles.
2. Measure: PRs opened per week, time to merge, failed validations,
   and any incident linked to an auto-merged update.
3. Fix ignore rules for packages that repeatedly break.
4. Roll out by team or by stack, keeping the same three files as a
   template. Replace the reviewer placeholder with the owning team.
5. Revisit the audit level after a month: `low` is strict; if noise
   is high, consider `moderate` with a documented exception process.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Auto-merge merges a breaking minor | Tests + typecheck gate; semver violations are rare but possible, monitor pilot |
| Grouped PR blocked by one bad package | Ignore rule for that package; split group if recurring |
| Audit noise blocks everything | Tune audit level; use ignore rules with expiry review |
| Token permissions too broad | Workflows declare minimal `permissions`; auto-merge only for `dependabot[bot]` |
| Repos without tests | Validation still runs audit; add a smoke test before enabling auto-merge there |

## Origin

This pattern comes from maintaining internal CLIs across 20+
repositories at Grupo Boticário, where grouped updates and an audit
gate keep dependency maintenance predictable instead of overwhelming.
