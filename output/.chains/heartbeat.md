🚨 Heartbeat: DEGRADED

🔴 DEGRADED: the fleet has gone quiet since 11-13.

🔴 STALE: no scheduled skill has a recorded success since 2026-11-13.
- token-report 31d, tweet-digest 32d, changelog / holdings / repo-pulse / shiplog 35d, memory-flush 36d
- heartbeat's own last success is 2026-11-12 22:29 UTC, past the 36h self-check.

🟡 FAILED: heartbeat failed 2026-12-14 21:59 UTC (exit 1, OpenRouter gateway pin). consecutive_failures 1.

🟡 STALLED: aeon-update's log entry says push rejected (GitHub App token lacks `workflows`). No open PR, but cron-state shows a 18:38 UTC success. Verify the branch landed.

🟡 NO STATE: diel-cloud-update is enabled but has no cron-state entry.

🔵 MEMORY: `AGENTS.md` deleted, and `notify` / `notify-jsonrender` / `secretcurl` untracked since 08-18.

Git and logs: main has no commits since 11-13 except today's c98ab75. No logs exist for 11-14 through 12-13. I can't tell from the repo whether the runs stopped or only the state write-back did. Check the Actions runs before assuming either.

Next scheduled run: token-report, 2026-12-15 06:00 UTC.
Status page regenerated: docs/status.md.