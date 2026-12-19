# AGENTS.md

Instructions for coding agents working in this repository.

## Project

This repository is a fork of [cloud-ru-tech/guardrails-llm-filter](https://github.com/cloud-ru-tech/guardrails-llm-filter).

- `origin` is the fork.
- `upstream` is `https://github.com/cloud-ru-tech/guardrails-llm-filter.git`.

The upstream service is an HTTP guardrail in front of an LLM: it masks sensitive data on the request path and restores the originals on the response path, including SSE.

## Goal

Land upstream pull requests and issue fixes faster than upstream does, and run extra security testing of the guardrail.

Do not treat an upstream proposal as merged until it is applied on this fork and the tests below still pass.

## Branches

| Branch | Role |
|---|---|
| `main` | Fork sync only. Keep it identical to upstream `main`. Do not commit feature work, issue fixes, or docs here. |
| `patched` | Primary branch. Integration branch for landed upstream PRs, issue fixes, and docs. |
| `patched-docs` | Only branch for edits to `README.md`, `AGENTS.md`, and `REPRODUCE-FORK.md`. |
| `pr-<id>` | One upstream pull request, for example `pr-37`. Apply that PR from this branch. |
| `<type>/<issue>-<short-description>` | One issue fix. Examples: `fix/123-auth-timeout`, `feat/45-add-dark-mode`. |

Rules:

- Sync `main` from upstream. Do not develop on `main`.
- Land work on `patched`.
- Apply an upstream pull request only on a `pr-<id>` branch, then integrate that branch into `patched`.
- Fix an issue only on its own branch named `<type>/<issue-number>-<short-description>`. Do not fix an issue directly on `patched` or `main`.
- Edit `README.md`, `AGENTS.md`, and `REPRODUCE-FORK.md` only on `patched-docs`. After the docs commit, merge `patched-docs` into `patched`. Do not edit those three files on `patched`, `main`, or a feature branch.

```bash
git switch patched-docs
# edit README.md, AGENTS.md, or REPRODUCE-FORK.md
git add README.md AGENTS.md REPRODUCE-FORK.md
git commit -m "docs: update fork documentation"
git switch patched
git merge --ff-only patched-docs
```

## Development

Use TDD for every behavior change:

1. Write a failing test for the new or fixed behavior.
2. Run it and confirm that it fails for the expected reason.
3. Write the minimum code that makes the test pass.
4. Run the tests again.
5. Refactor only while the tests stay green.

If an issue contains proposals, write the code according to those proposals first. Do not replace a stated proposal with a different design unless the proposal cannot be implemented; in that case stop and ask the user.

If an issue contains reproduction instructions, do not trust them. Re-check the reproduction yourself.

- If the bug or the requested behavior cannot be reproduced, stop the agent and call the user.
- If tests degrade after a change, stop and call the user. Do not continue, skip, or weaken the tests to get a green run.

## Tests

After every change, run all tests from the `tests/` directory.

Go tests in that directory:

```bash
go test -race ./tests/...
```

End-to-end harness in `tests/e2e/`:

```bash
cd tests/e2e
./run.sh up
./run.sh test
./run.sh down
```

Also run the repository unit tests that the change can affect:

```bash
make test
```

`make test` runs `go test -race ./...`. Use `make test-short` only when Docker is unavailable, and say so. A skipped or shortened run is not a passing full run.

Compare the result with the previous run. A newly failing test, a newly skipped test, or a worse benchmark number is a degradation: stop and call the user.

## Go skills

When writing Go, use these skills if they are available:

- [superpowers](https://github.com/obra/superpowers)
- [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang), especially `golang-security`, `golang-testing`, and `golang-concurrency`

If those skills are not installed, stop and ask the user to install them before continuing the Go change.

## REPRODUCE-FORK.md

`REPRODUCE-FORK.md` records how the current `patched` branch was built from upstream.

Keep it consistent with the current state of `patched`. After a pull request, issue fix, conflict resolution, or docs change lands on `patched`, update `REPRODUCE-FORK.md` on `patched-docs` and merge that branch into `patched`.

The file must stay aligned with `patched` on:

- the upstream base commit
- the order of applied pull requests and issue branches
- pull request heads and links
- conflict files and how each conflict was resolved
- the commands in the short section
- the expected tree after each step

Do not leave `REPRODUCE-FORK.md` describing an older `patched`.

## Upstream sync

Watch [cloud-ru-tech/guardrails-llm-filter](https://github.com/cloud-ru-tech/guardrails-llm-filter) for pull requests that were open and have since been merged.

```bash
gh pr list -R cloud-ru-tech/guardrails-llm-filter --state merged --limit 50
git fetch upstream
```

If a previously open pull request has been merged upstream:

1. Tell the user which pull requests were merged.
2. Update `main` to upstream `main`:

```bash
git switch main
git merge --ff-only upstream/main
```

3. Check whether merging that `main` into `patched` would create merge conflicts. Do this as a trial merge, then abort it. Do not leave the trial merge on `patched`.

```bash
git switch patched
git merge --no-commit --no-ff main
git merge --abort
```

4. Report the result to the user: clean merge, or the files that would conflict.

Do not update `main` or trial-merge it into `patched` silently.
