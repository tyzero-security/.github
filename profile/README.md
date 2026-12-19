# TyZero Security

Practical open-source cybersecurity tools built with a focus on clear results, verifiable releases, and responsible use.

Created and maintained by [TyZero](https://github.com/TyronZero).

[Leer en español](https://github.com/tyzero-security/.github/blob/main/profile/README.es.md)

## Projects

| Tool | Language | Purpose | Status |
|---|---|---|---|
| [tyrecon](https://github.com/tyzero-security/tyrecon) | Go | Subdomain reconnaissance, asset inventory, and PDF/HTML reporting for authorized domains | Active (v0.x) |

Additional open-source tools (including Go and Rust CLI utilities) are published here as they reach a stable, documented release state.

## Engineering principles

- **Clear output:** Focus on practical findings, structured data, and readable reports instead of raw noise.
- **Authorized use only:** Tools are built for defensive assessment, inventory, and security research on systems you own or have explicit written permission to test. Automatic exploitation and evasion are out of scope.
- **Verifiable distribution:** Official release packages are built in GitHub Actions and published with [GitHub Artifact Attestations](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations) so users can verify provenance before running a binary.
- **Transparent scope and testing:** Each repository documents what has been tested, what has not, and known limitations.
- **Bilingual documentation:** Primary documentation in English with Spanish translations (`README.es.md`).

## Verifying official releases

Before extracting or running a release archive downloaded from a TyZero Security repository, verify its origin with [GitHub CLI](https://cli.github.com/) (`gh`):

```sh
gh attestation verify ARCHIVE_FILE \
  --repo tyzero-security/REPO \
  --signer-workflow tyzero-security/REPO/.github/workflows/release.yml \
  --source-ref refs/tags/vVERSION
```

Check each repository's `README.md` for exact package names and verification instructions.

## Policies and community

- [Responsible use and disclaimer](https://github.com/tyzero-security/.github/blob/main/DISCLAIMER.md)
- [Security policy](https://github.com/tyzero-security/.github/blob/main/SECURITY.md)
- [Contributing guidelines](https://github.com/tyzero-security/.github/blob/main/CONTRIBUTING.md)
- [Code of conduct](https://github.com/tyzero-security/.github/blob/main/CODE_OF_CONDUCT.md)
