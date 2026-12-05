# envpreflight-action

A GitHub composite Action that runs the envpreflight CLI on a CI runner and reports results as GitHub annotations. The whole Action is `action.yml`; the checks themselves live in `../envpreflight`.

This file is the single source of repo rules for every agent (Antigravity, Gemini, Codex, Claude). `CLAUDE.md` and `GEMINI.md` only point here. Workspace rules (engineer mode, explain before merge) still apply: `../../engineering-system/README.md`. The repo is one file, so there is no `CONTEXT.md` or architecture doc; add them if it grows.

## The repo

| File | What it is |
|---|---|
| `action.yml` | Inputs `version` (default `1.1`), `skip` (default `ports,docker`), `cwd` (default `.`); one bash step running `npx @envpreflight/cli@<version> --format github` |
| `README.md` | Public usage |
| `backlog/` | Work not done |

## Commandments
1. **Inputs never reach the shell raw.** Pass them through `env:` and quote them; never interpolate `${{ inputs.* }}` straight into `run:`.
2. **The exit code passes through.** envpreflight returns 0 pass, 1 fail, 2 warnings; the Action must not swallow it.
3. **Stay in step with the CLI.** A new CLI flag or format change is reflected here and in the README in the same change; the default `version` points at a published release.
4. **No secrets needed.** The Action must never ask for or print tokens.

## Workflow rules
- Test a change by running the Action from a workflow in a test repo (or `act`) on Ubuntu, macOS and Windows runners before tagging.
- Release: tag `vX.Y.Z` and move the major tag (`v1`) only when Poorvith asks.
- A change that makes the README wrong fixes it in the same change.
- Plain, short words in every document.

## Easy to get wrong
- **`ports,docker` are skipped by default** because CI runners rarely have the app's services or Docker running.
- **`npx` downloads the CLI at run time,** so an unpublished `version` breaks every user's CI.
- **No GitHub remote yet.** `README.md` already says `poorvith-mp/envpreflight-action`; create the repo before anyone can use it.
