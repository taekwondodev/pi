# Fork Rules (`taekwondodev/pi`)

This repository is a thin patch-stack fork of `earendil-works/pi` maintained for `taekwondodev/dev`. Upstream code conventions in `AGENTS.md` still apply unless overridden below.

## Patch-stack discipline

- Keep `main` as a clean mirror of `upstream/main`; do all fork work on branch `dev`, rebased onto upstream release tags (`git rebase --onto vX.Y.Z <prev-tag>`).
- Keep upstream source files intact. Do not delete upstream packages, modes, or providers from source; prune unused code at build time in `taekwondodev/dev`.
- Keep fork commits minimal, atomic, and seam-focused (exports, hooks, options) so each release tag rebases cleanly. Do not put `dev` business logic in this repository.
- Leave upstream `AGENTS.md`, `packages/*/CHANGELOG.md`, and `.github/workflows/` untouched for fork-only commits.

## Boundaries

- Do not run upstream publish or release scripts (`npm run publish`, `npm run release:*`), and do not push to `upstream` unless explicitly requested.
- Only commit lockfile or dependency changes when explicitly approved.
