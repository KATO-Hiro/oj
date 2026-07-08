# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` is a symlink to this file.

## Working conventions

- **Config-file comments in English.** In config/CI files (mise.toml, pyproject.toml, workflows, .gitignore, ...) keep inline comments English, even though dev-notes / PRs / chat are Japanese. (This repo only.)
- **Verify the git index before each scoped commit.** Here Write/Edit changes can end up auto-staged, so `git add <path>` may stage more than that path. Before committing: clear the index (`git reset -q HEAD .`), re-add the exact paths, and confirm `git diff --cached --name-status` matches the intended set.

## What this project is

`oj` is a CLI tool (`online-judge-tools`) that helps competitive programmers automate downloading sample cases, testing solutions, and submitting to online judges. Network communication with judge websites is delegated entirely to the [`online-judge-tools/api-client`](https://github.com/online-judge-tools/api-client) package — this repo contains only the CLI layer.

## Installation for development

```bash
uv sync
```

This creates a `.venv` from `uv.lock` (Python pinned to 3.13) and installs the package in editable mode with the dev dependency group: `ruff`, `mypy`, `pytest`. Run tools via `uv run <cmd>`.

## Commands

```bash
# Run the local-only, deterministic test set (network tests are run separately)
uv run pytest -v tests/command_test.py tests/output_comparators.py tests/format_utils.py

# Run a single test file
uv run pytest -v tests/command_test.py

# Run a single test case
uv run pytest -v tests/command_test.py::TestTest::test_call_test_simple

# Lint
uv run ruff check .

# Type check
uv run mypy onlinejudge_command tests

# Format check
uv run ruff format --check .

# Format in-place (+ apply import ordering and other autofixes)
uv run ruff format .
uv run ruff check --fix .
```

## Architecture

```
onlinejudge_command/
  main.py                  # Entry point: argparse setup, subcommand dispatch
  subcommand/              # One file per subcommand (download, login, submit, test, ...)
  utils.py                 # Shared helpers (file I/O, subprocess, etc.)
  format_utils.py          # Test case filename pattern parsing (%d, %s placeholders)
  output_comparators.py    # AC/WA comparison logic (exact, float, token-based)
  pretty_printers.py       # Colored terminal output for test results
  log_formatter.py         # Logging formatter ([INFO], [ERROR], etc.)
  download_history.py      # Tracks previously downloaded problems
  update_checking.py       # Checks PyPI for newer versions at startup
tests/
  command_*.py             # End-to-end tests that invoke the CLI via subprocess
  utils.py                 # Test helpers: run_in_sandbox, cat, sleep_1sec
```

### Key design decisions (from DESIGN.md)

- **No config file** — deliberate; avoids hard-to-reproduce user environments.
- **Safety-first defaults** — `test` subcommand defaults are strict so that local AC implies submission AC (soundness over completeness).
- **End-to-end tests only** — unit tests are limited; the test suite exercises the CLI as a subprocess in a temp directory (`tests/utils.run_in_sandbox`).
- **No network calls in this repo** — all judge communication lives in `api-client`.

### Subcommand pattern

Each subcommand file exports two functions:
- `add_subparser(subparsers)` — registers CLI flags
- `run(args)` — executes the subcommand, returns `True`/`False` or `int`

`main.py` dispatches by `args.subcommand` string (aliases like `'d'`/`'dl'` for `download` are handled there).

### Test infrastructure

Tests use `tests.utils.run_in_sandbox(args, files)` which:
1. Creates a temp directory
2. Writes fixture files into it
3. Calls the `oj` CLI as a subprocess
4. Returns stdout/stderr and exit code

Test cases are typically verified against a JSON log file written with `--log-file`.
