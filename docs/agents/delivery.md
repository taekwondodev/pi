# Delivery policy

- Default mode: `direct`.
- Integration target: `taekwondodev/pi`, remote `origin`, branch `dev` (rebased onto upstream release tags from `earendil-works/pi`, remote `upstream`; keep `main` mirroring `upstream/main`).
- PR base: `taekwondodev/pi`, remote `origin`, branch `dev` for fork PRs; `earendil-works/pi`, remote `upstream`, branch `main` for upstream PRs.
- PR source: branches on `origin`.
- Remote CI: none (upstream `.github/workflows/` are not required checks on the fork).
