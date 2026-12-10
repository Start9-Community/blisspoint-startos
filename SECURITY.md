# Security Policy

This policy covers the Blisspoint StartOS package: the code in this repository, any patches it
carries, and how it configures and runs Blisspoint. A vulnerability in Blisspoint itself belongs
with its upstream project, [heatpunk/blisspoint](https://github.com/heatpunk/blisspoint); the
same maintainer maintains both, so report it to the same address below.

## Reporting a vulnerability

Email your report privately, never in a public issue, pull request or discussion:

- Email: security@heatpunk.dev
- OpenPGP: fingerprint `32374ACA139BEF3DA0E1D6FB2EBE4C9C093B9921`; public key at [SECURITY-KEY.asc](SECURITY-KEY.asc)

Include:

- The package version exactly as StartOS shows it, such as `1.2.3:0`.
- What an attacker gains, and what access they need to start.
- Steps to reproduce, ideally from a fresh install.
- Whether you want credit in the release notes, and the name to use.