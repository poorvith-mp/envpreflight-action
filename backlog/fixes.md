# Fixes and open questions

Found during the repo-standard pass on 2026-12-05.

## Shell injection through inputs
`action.yml` interpolates `${{ inputs.skip }}` unquoted (and `version`, `cwd`) directly into the bash `run:` line. A crafted input can run arbitrary commands. Move all three to `env:` (`ENVPREFLIGHT_SKIP: ${{ inputs.skip }}` etc.) and reference them quoted (`"$ENVPREFLIGHT_SKIP"`).

## No remote, branch was master
No GitHub repo exists for it yet. Create `poorvith-mp/envpreflight-action` (public, since Marketplace Actions must be public) once Poorvith decides, push `main`, tag `v1`.

## No test workflow
Add `.github/workflows/test.yml` that runs the Action against a fixture on the three OS runners.
