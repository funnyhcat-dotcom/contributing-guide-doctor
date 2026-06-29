# contributing-guide-doctor

[![CI](https://github.com/funnyhcat-dotcom/contributing-guide-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/funnyhcat-dotcom/contributing-guide-doctor/actions/workflows/ci.yml)
[![runtime](https://img.shields.io/badge/runtime-node%2018%2B-brightgreen)](https://nodejs.org/)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`contributing-guide-doctor` is a zero-dependency CLI that audits `CONTRIBUTING.md` files for contributor-friendly project instructions.

It checks for:

- setup / development environment guidance
- dependency install commands
- test/check commands
- pull request workflow
- issue workflow
- coding standards / lint / formatting guidance
- security reporting instructions
- code of conduct mention
- Node version guidance when npm/yarn/pnpm is mentioned
- strict-mode commit/changelog, license/CLA/DCO, newcomer labels, and cross-platform notes

## Quick start

```bash
npx contributing-guide-doctor CONTRIBUTING.md --profile strict --fail-on-warning
```

## CLI

```text
contributing-guide-doctor <CONTRIBUTING.md> [options]

Options:
  --profile <basic|strict>       Audit profile (default: basic)
  --format <text|json|markdown>  Output format (default: text)
  --fail-on-error                Exit non-zero when errors are found
  --fail-on-warning              Exit non-zero on warnings or errors
```

## Why people use it

A good contributing guide turns casual visitors into contributors. A weak one leaves people guessing how to install, test, format, report security issues, or open a good PR.

## Exit codes

- `0`: audit completed and passed selected failure mode
- `1`: audit completed but failed `--fail-on-error` or `--fail-on-warning`
- `2`: invalid CLI usage or unreadable file
