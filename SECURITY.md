# Security Policy

This policy covers the Blisspoint StartOS package: the code in this repository, any patches it
carries, and how it configures and runs Blisspoint. A vulnerability in Blisspoint itself belongs
with its upstream project, [heatpunk/blisspoint](https://github.com/heatpunk/blisspoint); the
same maintainer maintains both, so report it to the same address below.

## Reporting a vulnerability

Email your report privately, never in a public issue, pull request or discussion:

- Email: security@heatpunk.dev
- OpenPGP: [public key](#openpgp-public-key), fingerprint `32374ACA139BEF3DA0E1D6FB2EBE4C9C093B9921`

Include:

- The package version exactly as StartOS shows it, such as `1.2.3:0`.
- What an attacker gains, and what access they need to start.
- Steps to reproduce, ideally from a fresh install.
- Whether you want credit in the release notes, and the name to use.

## OpenPGP public key

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEayWqexYJKwYBBAHaRw8BAQdAoSJoc/RHr/R8WRt+zoP6tPKF9PWZuSpDubIa
tYt24EO0FXNlY3VyaXR5QGhlYXRwdW5rLmRldoiZBBMWCgBBFiEEMjdKyhOb7z2g
4db7Lr5MnAk7mSEFAmslqnsCGwMFCQWjmoAFCwkIBwICIgIGFQoJCAsCBBYCAwEC
HgcCF4AACgkQLr5MnAk7mSGSFQEA1lIGZvZ1DsBXuLAtgj9fzmLwlFrnnvCGjMuB
gjc9nJMA/RMAN3kMXRqLaq8JcGFb+ahoiy/yRvmvefrb9+gUYDICuDgEayWqexIK
KwYBBAGXVQEFAQEHQHXsgMjoi+/nHXdKURls/IFnkKv+vSKStuTzUKbamHQWAwEI
B4h4BBgWCgAgFiEEMjdKyhOb7z2g4db7Lr5MnAk7mSEFAmslqnsCGwwACgkQLr5M
nAk7mSHW5gD7Bh4Fsbq9pr7A/kqMI9ua6moXnm5Jwv1LzP6/tuU3EnwBAPe4MVyg
on3HOtWsOmp6E2CEWFrn1B7vijU5jh6xlrQL
=KJgY
-----END PGP PUBLIC KEY BLOCK-----
```
