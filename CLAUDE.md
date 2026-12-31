# board

A Typer + Rich CLI that renders a repo's open GitHub issues as a wayfinding / specs / backlog board.

## The standards live in waystation

Board has no rules of its own. It follows its sibling project's, so read these before your first edit:

- **`../waystation/CLAUDE.md`** (on GitHub: `jeffrichley/waystation`) covers the workflow. **Claiming the ticket is your first write**: `gh issue edit <n> --add-assignee jeffrichley`. After that: a branch, conventional commits with no `Co-Authored-By` trailer, a PR, and **green means land it**.
- **`../waystation/tests/CLAUDE.md`** covers test idiom: name the behaviour, and move a helper to the shared file on its second use.

Take the workflow, commit and test rules. Waystation's library-specific machinery (ADRs, `CONTEXT.md`, the public-import contract, docker and async test tiers) has no counterpart here.

## Done means CI is green

`just check` is the local signal. CI runs the same recipe on Ubuntu and Windows, and the PR's run decides.

## Tests

Every outside call — `gh`, `git`, `tmux`, `claude` — goes through one runner (`board/run.py`), so one fake describes the whole world. Fake it with `FakeRun` from `tests/helpers.py`, keyed by the whole command program-first (`("gh", "repo", "view")`, `("tmux", "-V")`). It answers only the calls it's given, so an unexpected one fails the test. Reach it by injection where a seam takes it (`GhClient(runner=...)`), or through the CLI with `monkeypatch.setattr("board.cli.default_runner", run)`. Widen `FakeRun` rather than forking it.

Test rendering through `render_board` with a recording `Console`.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`jeffrichley/board`), via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels, each named for its role. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
