# Agent instructions

## Agent skills

### Issue tracker

Issues and specs live in Jira, in the default project of your `jira init`, used through the `jira` CLI, with the label `pokemon-world-mcp`. Code and pull requests stay on GitHub. When you start or finish a ticket, move its status as in **Ticket lifecycle**. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical labels, each string equal to its role name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one root `GLOSSARY.md` and `docs/adr/`. See `docs/agents/domain.md`.

## Test levels

Each level runs a different set of tests. `pytest` is in the `dev` extra of `pyproject.toml`, so each local command uses `--extra dev`:

- **Ticket branch**: run only the test files that the ticket changed or added, for example `uv run --extra dev pytest -q tests/test_world.py`. Do not run all tests on a ticket branch.
- **Full tests**: run all tests one time on your machine, on your own branch, with `uv run --extra dev pytest -q -rs`. Do this run before you push a feature branch for its pull request into `master`. On a small-fix branch, this run is the last test run of `implement`. One full run takes about 1 minute. It needs no database and no secrets.
- **Pull request**: the `Tests` workflow is the last check.

For a full run, write the output to a file: `uv run --extra dev pytest -q -rs > <scratchpad>/pytest.txt 2>&1`. Then read the file with `tail` and `grep`. Do not run the tests again only to see the result.

The `Tests` workflow (`.github/workflows/tests.yml`) runs `uv run pytest -q -rs` on each pull request and on each push to `master`. It uses no secrets. The `Fly Deploy` workflow (`.github/workflows/fly-deploy.yml`) starts only after `Tests` passes on a push to `master`. When `Tests` fails, nothing deploys. After the merge, do not run the full tests again on `master`.
