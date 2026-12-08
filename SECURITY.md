# Security Policy

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Use GitHub's private vulnerability reporting instead:

1. Open the repository's **Security** tab or go directly to
   [Report a vulnerability](https://github.com/iamteedoh/nvidiaInstaller/security/advisories/new).
2. Provide the details requested below.

If private reporting is unavailable, contact the maintainer through the
[iamteedoh GitHub profile](https://github.com/iamteedoh).

## Triage expectations

This is a solo-maintained open-source project handled on a **best-effort**
basis. Valid security reports are prioritized as time permits. There is no paid
bug bounty program.

## What to include

- A clear description of the vulnerability and its potential impact
- Reproduction steps or a minimal proof of concept
- The affected release tag, commit SHA, OS/platform, and component
- A suggested remediation, if known

Never include live bearer tokens, passwords, SSH keys, kubeconfigs, private
hostnames, or unredacted personal data in a report.

## Security-sensitive areas

nvidiaInstaller runs as root and modifies system configuration, so the most
sensitive surfaces are:

- The package sources it trusts: the RPM Fusion release RPMs it installs
  (fetched over HTTPS with `--nogpgcheck`), the RPM Fusion driver packages,
  and the driver `ubuntu-drivers` recommends
- Everything executed as root: `dnf`/`apt` installs, `dracut --force`,
  `update-initramfs -u`, and `reboot`
- Any path where untrusted input (`lspci` output, `/etc/os-release`,
  package-manager output) could influence a command
- Boot-critical changes: `/etc/dracut.conf.d/nvidia.conf`, initramfs
  regeneration, and the Secure Boot / MOK enrollment guidance

## Supported versions

Security fixes land on `main` and ship in the next tagged release. Please test
against the latest release or `main` before reporting a vulnerability.
