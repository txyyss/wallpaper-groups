# Project instructions for Codex

Before editing code, read and follow:

- `docs/AGENTS.md`
- `docs/ROADMAP.md`
- `docs/ROADMAP_V2.md`
- `docs/PROGRESS.md`
- `docs/references/PAPER_GUIDE.md`

`docs/ROADMAP.md` is the completed Version 1 record. Treat
`docs/ROADMAP_V2.md` as the active normative project plan. The active task is
the first unchecked milestone in `docs/PROGRESS.md`. Work on only one milestone
at a time. Do not commit `sorry`, `admit`, new axioms, or opaque placeholders.
Keep `lake build` passing. Record material design decisions under `docs/`. Use
Conventional Commits for commit messages (for example, `feat:`, `docs:`, or
`chore:`).

## Shared mathlib (local only)

When `.lake/package-overrides.json` points to a shared mathlib checkout:

- Clean only this project with `lake clean wallpaper_groups`. Never run bare
  `lake clean`: it also removes build artifacts used by other projects.
- When upgrading Lean or mathlib, update the local override to point to the
  matching versioned checkout. Do not switch the shared checkout in place.
  Verify that `lake env printenv LEAN_PATH` resolves to the intended checkout
  and that its Git revision matches the mathlib entry in `lake-manifest.json`.
