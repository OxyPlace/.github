# Contributing to Oxyplace

Thanks for your interest! Oxyplace is in an early design phase, so discussion is as valuable as code.

## How to help
- **Discuss the design:** open an issue in [oxyplace-docs](https://github.com/oxyplace/oxyplace-docs). Larger changes are proposed as a new ADR (Architecture Decision Record) by pull request.
- **Report bugs or request features:** open an issue in the relevant repository, using its templates.
- **Contribute code or assets:** fork, create a branch, and open a pull request.

## Guidelines
- Keep pull requests focused: one change per PR, with a clear description of what it changes and why.
- Rust code must pass `cargo fmt --check`, `cargo clippy -- -D warnings` and `cargo test`.
- **Licensing:**
  - By contributing code, you agree to license it under the MIT license.
  - Contributed assets must be CC0 or CC-BY, and you must have the right to release them.
  - Do not add GPL or AGPL dependencies to any binary.
- Write commit messages in English, in the imperative mood ("Add cell streaming", not "Added…").
- Contributions made with the help of AI tools are welcome. Please say so in the PR description, and make sure you understand and have checked what you submit.

## Code of conduct
All participants must follow our [Code of Conduct](CODE_OF_CONDUCT.md).
