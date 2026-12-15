Memory flush is done: `memory/MEMORY.md` now reflects the 12-14 and 12-15 logs, and the watermark is stamped to 2026-12-15.

The scan window was 2026-12-01 to 12-15. The last flush was 11-08, so the gap was clamped to 14 days and anything older is unrecoverable. I read the two logs in that window, 12-14 and 12-15.

**Added or updated in MEMORY.md**
- **Fleet stale (P0):** no scheduled skill has succeeded since 11-13, and there are no logs from 11-14 to 12-13. The cause is unknown. Heartbeat recovered on 12-14 and the status is WATCH. This replaces the outdated "shiplog stalled" priority.
- **aeon-update:** the 12-14 sync (86 commits, a large aeon→diel-cloud rename, 46 conflicts) was built on a branch but the push was rejected. The token lacks the `workflows` permission, so someone needs to grant it or push manually and open the PR. This replaces the 11-05 sync line.
- **Lesson:** syncs that touch `.github/workflows/*` need a token with `workflows` permission.
- **Working-tree anomaly:** the age is now 120+ days. `AGENTS.md` is still deleted and the helper scripts are still untracked.

There are no open `improve:` PRs, nothing was archived, and MEMORY.md is within budget. I logged the run under `### memory-flush` in `memory/logs/2026-12-15.md`.

## Summary
- Modified `memory/MEMORY.md`, `memory/logs/2026-12-15.md` and `memory/memory-flush-state.json` (via stamp).
- Follow-ups for the operator: grant the `workflows` permission to the token or push the `aeon-update/sync-b793479` branch manually. Also investigate why no scheduled skill has succeeded since 11-13.
