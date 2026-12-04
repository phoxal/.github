# Phoxal GitHub configuration

This repository owns the public [Phoxal organization profile](profile/README.md) and shared GitHub Actions workflows.
The profile uses a local copy of the wordmark from the [Phoxal website](https://github.com/phoxal/website/tree/main/assets).

## Reusable workflows

| Workflow | Purpose |
| --- | --- |
| [PR title check](.github/workflows/pr-title-check.yml) | Validate Conventional Commit-style pull request titles |
| [Rust CI](.github/workflows/rust-ci.yml) | Run the standard Rust formatting, lint, test, and documentation checks |
| [Release-plz PR](.github/workflows/rust-release-plz-pr.yml) | Prepare version and changelog changes for repositories that opt in |

Each repository owns its release configuration and license.
Check its license file and package manifests before redistributing source or binaries.
For contributions, use a Conventional Commit-style title and sign off each commit using `git commit -s` under the [Developer Certificate of Origin](https://developercertificate.org/).

## Report a security vulnerability

Use **Security → Report a vulnerability** in the affected repository when private reporting is available.
Use [security@phoxal.com](mailto:security@phoxal.com) for cross-repository reports or when private reporting is unavailable.
Include the affected repository and version, observed impact, and reproduction details when you can share them privately.
Report other questions through [info@phoxal.com](mailto:info@phoxal.com).
