# Dependabot Automation

Automated dependency maintenance for Node.js projects: grouped weekly updates with a security gate on every pull request.

## How it works

- **Dependabot** opens one grouped pull request per week with all npm updates, instead of one PR per package.
- **GitHub Actions** validates every PR targeting `main`: checks out the PR branch, sets up Node.js 20, installs dependencies and runs `npm audit --audit-level=low`.
- If the audit finds a vulnerability at low level or above, the check fails and the update does not merge.

## Why

Dependency updates are easy to postpone and risky to merge blindly. Grouping them into a single weekly PR keeps the review small, and the audit gate makes sure an update never introduces a known vulnerability.

## Stack

GitHub Actions · Dependabot · Node.js 20 · npm audit

## Origin

This pattern comes from maintaining internal CLIs across 20+ repositories at Grupo Boticário, where the same grouped-update and audit-gate setup keeps dependency maintenance predictable.
