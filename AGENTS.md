# Repository Guidelines

## Project Structure & Module Organization

This project is titled `ollamex` and is at an initial stage: there is no source tree, package manifest, or test suite yet. When adding code, keep the layout predictable:

- `src/` for application or library source.
- `tests/` for automated tests that exercise public behavior.
- `docs/` for contributor notes, architecture decisions, and usage examples.
- `assets/` for static files such as images, fixtures, or sample data.

Keep feature code grouped by domain rather than by file type when the project grows.

## Build, Test, and Development Commands

No build or test commands are defined yet. Add a single obvious entry point before introducing substantial code, such as a `Makefile` or `package.json`.

Recommended command names:

- `make test` or `npm test`: run the full test suite.
- `make lint` or `npm run lint`: check formatting and static analysis.
- `make build` or `npm run build`: produce distributable output.
- `make dev` or `npm run dev`: run the project locally.

Document any required environment variables next to the command that uses them.

## Coding Style & Naming Conventions

Follow the conventions of the language and framework introduced into the repo. Until tooling is added, prefer small modules, descriptive names, and consistent formatting. Use two-space indentation for JavaScript, TypeScript, JSON, YAML, and Markdown. Use lowercase, hyphenated names for scripts and docs, for example `setup-local.md`.

If a formatter or linter is added, make it the source of truth and include its command in this file.

## Testing Guidelines

Add tests with the first non-trivial behavior. Place tests under `tests/`, or colocate them only if the chosen framework strongly prefers that pattern. Use names that describe behavior, such as `parses-config.test.ts` or `test_config_parser.py`.

Tests should be deterministic and should not require network access unless explicitly marked as integration tests.

## Commit & Pull Request Guidelines

There is minimal Git history, so no project-specific commit convention exists yet. Use concise imperative commit messages, for example `Add config parser` or `Document setup commands`.

Pull requests should include a short summary, the commands run for verification, linked issues when applicable, and screenshots or terminal output for user-visible changes.

## Agent-Specific Instructions

Before editing, inspect the current tree and preserve any user-created files. Keep changes narrowly scoped, update this guide when project commands or layout become real, and avoid inventing generated artifacts unless the task requires them.
