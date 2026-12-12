> **Policy:** External pull requests are only accepted for **confirmed** bug
> reports (an open GitHub Issue labeled `confirmed` or `accepted`). Unsolicited
> feature PRs or PRs without a linked confirmed issue are closed automatically
> without review. Please read [CONTRIBUTING.md](https://github.com/iamteedoh/nvidiaInstaller/blob/main/CONTRIBUTING.md) first.

## Linked Issue

<!-- Required for external contributors: link the open confirmed/accepted issue, e.g. Fixes #123 -->
Fixes #

## Summary of Fix

<!-- Briefly explain what was broken and how this change fixes it. Keep the diff minimal and focused. -->

## Local Verification

<!-- List the exact validation commands and manual checks you ran locally and their observed results. -->

## AI Assistance Disclosure

<!-- Required: check ONE box below. You are 100% responsible for every line submitted. -->
- [ ] No AI tools were used to write or generate this pull request.
- [ ] AI tools assisted with this pull request — I personally reviewed, understand, and locally verified every line changed.

## Checklist

- [ ] This PR fixes a single open issue labeled `confirmed` or `accepted` (not an unsolicited feature)
- [ ] The repository's full local validation suite passes (see `CONTRIBUTING.md`)
- [ ] `gitleaks` reports no secrets in Git history
- [ ] Newly added source files include `SPDX-License-Identifier: AGPL-3.0-or-later` within the first 8 lines
- [ ] No secrets, tokens, credentials, or private infrastructure details are committed
- [ ] The PR title follows [Conventional Commits](https://www.conventionalcommits.org/) (e.g. `fix: ...`)
- [ ] I agree that my contributions are licensed under the project's GNU Affero General Public License v3.0 (inbound = outbound)
