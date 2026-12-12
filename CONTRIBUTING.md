# Contributing to nvidiaInstaller

Thank you for your interest in nvidiaInstaller. Before opening an issue or pull
request, please read this policy so nobody wastes time.

## Maintenance expectations

This project is solo-maintained in spare time on a **best-effort** basis. There
is no SLA, guaranteed response timeline, or commercial support.

## What we accept: bug fixes only (issue first)

External pull requests are **only accepted for confirmed bug fixes**:

1. Search existing [Issues](https://github.com/iamteedoh/nvidiaInstaller/issues)
   and [Discussions](https://github.com/iamteedoh/nvidiaInstaller/discussions)
   first.
2. Open a [Bug Report](https://github.com/iamteedoh/nvidiaInstaller/issues/new?template=bug_report.yml)
   with clear reproduction steps and redacted environment details.
3. **Wait for the maintainer to confirm the bug** (adds the `confirmed` or
   `accepted` label) before writing code.
4. Reference the confirmed issue in your pull request body using a GitHub closing
   keyword (for example, `Fixes #123`).

**Unsolicited pull requests** — including feature PRs, speculative refactors,
or PRs that do not link an open `confirmed` or `accepted` issue — **are closed
automatically without review**.

## Feature requests (GitHub Discussions only)

Do not open GitHub Issues or pull requests for feature requests.

- Propose new features and enhancements in
  [GitHub Discussions (Ideas)](https://github.com/iamteedoh/nvidiaInstaller/discussions/categories/ideas).
- Ask usage questions in
  [GitHub Discussions (Q&A)](https://github.com/iamteedoh/nvidiaInstaller/discussions/categories/q-a).
- If the maintainer decides to adopt an idea, it will be promoted to a tracked
  issue. External feature PRs are only considered if an issue is explicitly
  labeled `accepted`.

## Forking is welcomed and encouraged

This project is free software under the [GNU Affero General Public License v3.0](LICENSE).
If you need a feature that is out of scope here, **please fork the repository
and customize it for your workflow**.

- **No support for forks:** Bugs, questions, or build issues from modified forks
  cannot be supported in this repository.
- **Distinguish your fork:** In line with AGPLv3 §7(b)/(c) and good open-source
  etiquette, rename or clearly distinguish modified forks so users do not
  confuse them with official releases or report fork bugs upstream.

## AI-assisted contributions

You are 100% responsible for every line of code you submit, regardless of what
tools helped write it.

- **Mandatory disclosure:** Complete the **AI Assistance Disclosure** section in
  the pull request template honestly.
- **Strict quality bar:** You must understand every line changed, keep the diff
  minimal and strictly scoped to the confirmed issue, and locally run and verify
  the full validation suite below before opening a PR.
- **Zero tolerance for unverified AI output:** Speculative, bloated, unverified,
  or hallucinated AI-generated PRs will be closed immediately without review,
  and repeat offenders may be blocked from the repository.
- **Clean git history:** Do not include AI co-author trailers or attribution
  boilerplate in commit messages or PR titles.

## Prerequisites

- Bash 4 or newer
- ShellCheck
- gitleaks 8.30.1 or newer
- A Fedora- or Ubuntu-family VM with an NVIDIA GPU only when exercising the
  actual install paths (do not test installs on a machine you can't rebuild)

Note: Driver selection is GPU-architecture-specific, so bug reports should
always include the output of `lspci -nn | grep -i nvidia` and your distro +
version.

## Set up from a clean clone

```bash
git clone https://github.com/iamteedoh/nvidiaInstaller.git
cd nvidiaInstaller
chmod +x nvidia-installer.sh
```

There is no build step and no environment file. Never commit secrets, tokens,
or machine-specific paths.

## Run the validation suite

Run the same checks that protect `main`:

```bash
git ls-files '*.sh' | xargs shellcheck --severity=error
git ls-files '*.sh' | xargs -n1 bash -n
gitleaks git . --config .gitleaks.toml --redact --no-banner
```

### Coding standards

This is a single Bash script (`nvidia-installer.sh`). Match the existing style:

- **Driver selection** is keyed off the GPU **architecture codename** from
  `lspci -nn` (e.g. `gp107` → Pascal → 580xx), not marketing names. If a
  confirmed bug fix updates a GPU class, state which codenames/PCI IDs you
  matched and confirm you did not pull a newer architecture into a legacy
  stream.

## Project layout

- `nvidia-installer.sh` — the entire tool: TUI helpers, system detection,
  driver-stream selection, and the Fedora/RPM and Ubuntu/DEB install paths
  (interactive and `-y` auto variants)
- `.github/workflows/` — CI validation, PR policy gate, and source-only release automation
- `.github/ISSUE_TEMPLATE/` — structured bug report form and Discussions routing

## Pull request process

1. Confirm there is an open issue labeled `confirmed` or `accepted`.
2. Create a focused branch from `main`.
3. Make the smallest complete fix, add or update focused tests, and update docs
   only where relevant.
4. Run the full validation suite locally and record your verification in the PR.
5. Use a [Conventional Commit](https://www.conventionalcommits.org/) PR title
   (`fix:`, `docs:`, `test:`, `refactor:`, `ci:`, `chore:`). The PR title
   becomes the squash commit subject and drives `release-please`.
6. Complete every section of `.github/pull_request_template.md`, including
   `Fixes #<issue>` and the AI Assistance Disclosure.
7. Include `SPDX-License-Identifier: AGPL-3.0-or-later` within the first 8 lines
   of any newly added source file.
8. Wait for CI checks to pass (external fork CI runs require maintainer
   approval).

## Security vulnerabilities

**Do not open public issues or pull requests for security vulnerabilities.**
Follow [SECURITY.md](SECURITY.md) to report vulnerabilities privately.

## License (inbound = outbound)

By submitting a pull request, patch, or other contribution to this repository,
you confirm that you have the right to contribute the work and agree that your
contributions are licensed under the project's
[GNU Affero General Public License v3.0](LICENSE) (inbound = outbound, no CLA
required).
