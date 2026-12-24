# Contributing to Saturn

Thank you for helping improve **Saturn**!

## Getting Started

1. Read our [Code of Conduct](CODE_OF_CONDUCT.md) and the [Contributing docs](https://saturn-vpn.github.io/contributing/).
2. Fork the target repository and create a focused branch from `main` (or `dev` for `saturn-panel`).
3. Make clean, well-scoped changes matching the repository conventions.

## Local Checks

- **`saturn` (Rust):** `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace --locked`
- **`saturn-panel` (Python / Go):** `python3 -m unittest discover -s tests`, `gofmt -l .`, `go vet ./...`, `go test -race ./...`
- **`.NET 10` clients & shared core:** `python3 shared/scripts/check-ui-contract.py --repo .`, `dotnet build -c Release`, `dotnet test -c Release --no-build`
- **Docs (`saturn-vpn.github.io`):** `npm install && npm run docs:build`

## Submitting a Pull Request

- Keep LF line endings on scripts, YAML, Java, Swift, XML, plist, and Go files (`git diff --check`).
- Never commit private keys, keystores, tokens, or real user profiles.
- Update relevant documentation when adding or changing user-facing flags or behavior.
- Ensure CI passes cleanly before requesting review.
