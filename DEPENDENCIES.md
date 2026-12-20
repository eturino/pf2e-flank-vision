# Dependency State

Last reviewed: 2026-12-20

State file for the `upgrade-deps` skill (rules: `~/.agents/custom-skills/upgrade-deps/SKILL.md`).
Full per-pass detail lives in `git log -p DEPENDENCIES.md pnpm-lock.yaml`.

## House rules

- **Package manager:** pnpm 12.29.0, pinned in `mise.toml` and `packageManager` (CI `pnpm/action-setup` reads `packageManager`; pnpm 12 needs action-setup v6.1.0 or newer). pnpm 12 records itself under `packageManagerDependencies` in `pnpm-lock.yaml`. **Runtime:** Node 26 (`mise.toml`, `engines`, CI `node-version: 26`). No direct `@types/node`.
- **Gate:** `pnpm-workspace.yaml` `minimumReleaseAge: 7200` (minutes, 5 days). `pnpm audit --fix update` adds `minimumReleaseAgeExclude` entries for patched versions inside the gate: that is a gate bypass, so revert it.
- **Green gate:** `pnpm typecheck && pnpm test && pnpm build`, then `git diff -- dist` must be empty or the rebuilt `dist/flank-vision.js` is committed with the bump (CI fails on a stale `dist/`). The media server loads `dist/` straight from git.
- **Foundry types follow the Foundry the module targets.** `@dfreds/foundry-types` is versioned to Foundry builds (`14.369.1` = Foundry 14 build 369). Never past the Foundry major in `module.json` `compatibility` (14), and never past the build the live server runs (`felddy/foundryvtt` tag in `foundry-vtt-data/docker-compose.yml`, 14.369 on 2026-10-28). Hence the `~` range: a new Foundry build needs the server upgraded first.
- **pnpm keeps locked transitive versions** even when a newer in-range one clears the gate: `pnpm update --depth Infinity <pkg>` reported "Already up to date" for `vite` 8.2.1 while 8.3.5 qualified. A temporary `overrides` entry, an install, then removing the override moves it.
- **Deploy:** nothing deploys on push or merge. A release is a `vX.Y.Z` tag (`README.md`, `.github/workflows/release.yml`).

## Why these packages are here

### `@dfreds/foundry-types`

The Foundry client and PF2e type definitions; see the House rule. It pins `handlebars` to exactly 4.7.9, which carries three advisories, hence the override below.

### Smaller additions

| Package | Range | Why |
| ------- | ----- | --- |
| `@dfreds/foundry-types` | `~14.369.1` | Foundry/PF2e types; see above. |
| `esbuild` | `^0.28.2` | Bundles `src/main.ts` into `dist/flank-vision.js`. |
| `typescript` | `^7.0.2` | `tsc --noEmit` typecheck only; esbuild does the emit. |
| `vitest` | `^5.1.2` | Unit tests (`pnpm test`), no config file. |

## Major Upgrades Blocked

None.

## Open security advisories

None. Re-checked 2026-11-09 (`pnpm audit`: no known vulnerabilities).

## Active supply-chain exceptions

- `typescript` 7.1.2 and its `@typescript/typescript-*` platform packages (published 2026-12-17) came in on 2026-12-21 inside the 5-day gate: Edu's exception for this round. `pnpm-workspace.yaml` `minimumReleaseAgeExclude` names both at 7.1.2 exactly, because pnpm 12 checks the lockfile against the gate on every frozen install. Remove both entries on or after 2026-12-23.

## Last upgrade pass (2026-12-20)

**Gate exception, 2026-12-21:** `typescript` 7.0.2 -> 7.1.2. See Active supply-chain exceptions.

Base `9b2719c` (`main`), gate 5 days, no PR (manual run, local branch `chore/deps-upgrade` only).

**Upgraded**

| Package | From | To | Notes |
| ------- | ---- | -- | ----- |
| `vitest` | 5.1.0 | 5.1.2 | |
| `vite` (transitive, via `vitest`) | 8.3.5 | 8.4.4 | Moved with a temporary `overrides` entry, removed before commit (House rules). Clears GHSA-p4f5-76q4-ffq7 (critical). |
| `pnpm` | 11.5.1 | 12.29.0 | `mise.toml`, `packageManager`, `engines.pnpm` `>=12`. 12.30.1 was inside the gate. |
| Node | 24 | 26 | `mise.toml`, `engines.node` `>=26`, CI `node-version: 26`. Resolves to 26.15.1 locally. |

**Majors landed:** `pnpm` v12, Node v26, no code change. Action majors: `actions/checkout` v7.0.1, `actions/setup-node` v7.2.0, `pnpm/action-setup` v6.1.1, `softprops/action-gh-release` v3.0.6, all now pinned by SHA.

**Skipped this round**

| Package | Wanted | Reason |
| ------- | ------ | ------ |
| `@dfreds/foundry-types` | 14.370.0 | House rule: the live server runs Foundry 14.369. Upgrade the server first. |
| `softprops/action-gh-release` | v3.1.0 | Published 2026-12-19, inside the gate; pinned to v3.0.6 instead. |

**Nested refresh:** `pnpm update` moved only `vitest`; `vite` needed the override. **Security:** `pm audit-fix` left GHSA-p4f5-76q4-ffq7 open (`vite` >=8.3.0 <8.3.7), cleared by the `vite` move above. Final `pnpm audit`: no known vulnerabilities.

**Still outdated after this pass:** `@dfreds/foundry-types` 14.370.0 (server-version House rule).

**LLM models:** none; the module calls no model.

**Tested:** on the final commit, `pnpm typecheck` exit 0, `pnpm test` 36 passed (4 files), `pnpm build` exit 0, `git diff -- dist` empty, `pnpm audit` clean. The workflow changes are unproven until CI runs on a push.

## Upgrade history

- **2026-12-20**: minor+patches + `pnpm` v12 + Node v26 + action majors pinned by SHA; `vite` GHSA-p4f5-76q4-ffq7 cleared
- **2026-11-09**: minor+patches (`vitest` 5.1)
- **2026-11-06**: lockfile refresh only (transitive, via `vite`)
- **2026-10-28**: first pass: minor+patches + `vitest` v5 + `typescript` v7; 19 advisories cleared (`handlebars` override)

## Overrides

| Package | Pinned to | Why | Remove when |
| ------- | --------- | --- | ----------- |
| `handlebars` | 4.7.10 | `@dfreds/foundry-types` pins 4.7.9 exactly, which carries GHSA-8r5x-fm3f-whwj and GHSA-p8wg-vrv2-v86f (critical) and GHSA-xw65-4hp5-5hc7. Types only, never bundled. | A `@dfreds/foundry-types` release depends on `handlebars` >= 4.7.10. |
