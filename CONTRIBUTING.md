# Contributing

Contributions to public TyZero Security repositories are welcome.

## Before opening a pull request

- Use controlled, synthetic fixtures and authorized test targets only.
- Keep pull requests focused on one clear change.
- Describe the behavior you are changing and add tests that demonstrate it.
- Run the repository's test and static analysis checks before proposing a change (for example, `go test ./...` and `go vet ./...` for Go projects, or `cargo test` and `cargo clippy` for Rust projects).
- Check the repository's own `CONTRIBUTING.md` if present, as it may include project-specific instructions.

## Privacy and safety

- Never include credentials, API tokens, client data, private reports, or unrelated infrastructure details in issues, commits, or test fixtures.
- Do not submit features aimed at automatic exploitation, evasion, or unauthorized access.

## Authorship and licensing

- Keep the real author in Git metadata.
- Contributors retain rights to their contributions; by submitting a change, you agree that it may be distributed as part of the project under that repository's license.
- Dependency licenses and the TyZero Security brand identity remain separate.
- Access to repositories and release control remain under the maintainer's governance.
