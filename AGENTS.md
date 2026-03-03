# Repository Guidelines

## Project Structure & Module Organization
This repository is a Rust CLI for Polymarket.
- `src/main.rs`: CLI entry point and command routing.
- `src/commands/`: command implementations by domain (`markets`, `clob`, `wallet`, etc.).
- `src/output/`: table/JSON renderers paired to command groups.
- `src/auth.rs`, `src/config.rs`, `src/shell.rs`: auth/config/REPL support.
- `tests/cli_integration.rs`: end-to-end CLI behavior tests.
- `scripts/` and `Formula/`: release/install helpers (including Homebrew formula updates).

## Build, Test, and Development Commands
Use Cargo for all local workflows:
- `cargo build`: compile in debug mode.
- `cargo build --release`: optimized release binary.
- `cargo run -- --help`: run CLI locally (pass args after `--`).
- `cargo test`: run unit/integration tests.
- `cargo fmt --check`: verify formatting (CI-enforced).
- `cargo clippy -- -D warnings`: lint and fail on warnings (CI-enforced).
- `cargo install --path .`: install `polymarket` from local source.

## Coding Style & Naming Conventions
- Follow `rustfmt` defaults (4-space indentation; no manual alignment hacks).
- Keep modules focused by command/output domain.
- Prefer descriptive snake_case for functions/variables and lowercase module filenames (for example `markets.rs`, `price_history`).
- Use `anyhow` for error propagation and return actionable CLI errors.
- Keep table and JSON outputs consistent across command modules.

## Testing Guidelines
- Frameworks: standard Rust test harness + `assert_cmd` and `predicates`.
- Add integration tests in `tests/` for user-visible CLI behavior.
- Test names should describe behavior, e.g. `markets_get_requires_id`.
- Verify both success and failure paths, including output mode differences (`--output table` vs `--output json`).
- Run `cargo test`, `cargo fmt --check`, and `cargo clippy -- -D warnings` before opening a PR.

## Commit & Pull Request Guidelines
- Follow Conventional Commit style seen in history: `feat:`, `fix:`, `ci:`, `chore:`.
- Keep commits scoped and atomic; avoid mixing refactors with behavior changes.
- PRs should include:
  - clear summary of user-facing impact,
  - linked issue (if applicable),
  - test evidence (commands/results),
  - sample CLI output for changed UX.

## Security & Configuration Tips
- Never commit private keys or wallet secrets.
- Use environment variables or local config (`~/.config/polymarket/config.json`) for sensitive values.
- Sanitize logs/examples so addresses and keys are not exposed.
