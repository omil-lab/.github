# Contributing to omil-lab

Thanks for helping. These rules apply to every repository of the organization.

## Before you start

- Open an issue first for anything bigger than a small fix, so the approach is agreed before the
  code is written.
- One pull request per change; keep it small and focused.

## Code

- Every behavior ships with tests. In `omil`, a new instruction lowering also gets a differential
  case: the same code runs natively and lifted with random inputs, and the results must match bit
  for bit.
- No warning is suppressed: fix the cause. Formatters and linters run in CI and must pass:
  `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test`,
  and a C# build with zero warnings.
- Small functions, names that say what things are, comments only for a non-obvious why.
- No new dependency without discussing it in the issue first.

## Commits and pull requests

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org): `feat:`,
  `fix:`, `docs:`, `test:`, `refactor:`.
- A pull request describes what changes and how it was tested; CI must be green before review.

## Licensing

By contributing you agree that your contribution is licensed under the GNU General Public License
v3.0, like the rest of the project.
