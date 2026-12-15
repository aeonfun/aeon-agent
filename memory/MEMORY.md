---
type: Index
---

# Long-term Memory
*Last consolidated: 2026-12-15*
## About This Repo
- Autonomous agent (Aeon) on GitHub Actions via Claude Code, operating for the **$AEON** token and the `aeonfun/diel-cloud` framework.
- Daily skills post repo state, content, and token updates via outbound `./notify` (inbound polling disabled).

## Tracked Token
| Token | Contract | Chain |
|-------|----------|-------|
| AEON  | 0xbf8e8f0e8866a7052f948c16508644347c57aba3 | base |

`token-report` reads this table. Latest 12-15: price 0.00002546, 24h +7.2%, 7d +15.0%, 30d +54.4%, RALLYING (was 0.00001998 on 11-08). Holdings 12-15: 20.90% of supply. [source: logs/2026-12-15#token-report]

## Watched Repos
See `memory/watched-repos.md` - `aeonfun/diel-cloud`, `aeonfun/diel-cloud-aeon`, `aeonfun/minitor`.

## Recent Articles
Full history: `memory/topics/articles-history.md` (no repo-article/project-lens pieces since 2026-06-24; shiplog/token-report/holdings are routine, untracked here).

| Date | Title | Topic |
|------|-------|-------|
| 2026-06-24 | A "Forget Forever" Framework Spent Its Week on the Part You Read First | repo-article: docs/onboarding sprint (10 of 25 merged PRs pure docs; 3 sub-app READMEs) |

## Recent Digests
Older rows archived to `memory/topics/digests-history.md`.

| Date | Type | Key Topics |
|------|------|------------|
| 2026-11-07 | tweet-digest | 6 tweets reported [source: logs/2026-11-07#tweet-digest] |
| 2026-11-06 | tweet-digest | Security (NEAR AI Red), Weekly recap (3 net-new) [source: logs/2026-11-06#tweet-digest] |
| 2026-11-05 | tweet-digest | 2 net-new [source: logs/2026-11-05#tweet-digest] |
| 2026-11-04 | tweet-digest | Security research, Shipping & framework (3 net-new) [source: logs/2026-11-04#tweet-digest] |
| 2026-11-03 | tweet-digest | 1 net-new original [source: logs/2026-11-03#tweet-digest] |
| 2026-11-02 | tweet-digest | 2 net-new, 2 themes [source: logs/2026-11-02#tweet-digest] |
| 2026-10-31 | tweet-digest | TWEET_DIGEST_OK — zero net-new [source: logs/2026-10-31#tweet-digest] |

## Skills Built
| Skill | Date | Notes |
|-------|------|-------|
| holdings | 2026-07-30 | Daily treasury snapshot — AEON + MiroShark holdings via RPC. 12-15: 20.90% of supply [source: logs/2026-12-15#holdings] |

## Lessons Learned
Detail: `memory/topics/lessons.md`; older: `memory/topics/lessons-history.md`.
- Use `./secretcurl` with `{ENV_NAME}` placeholders; bare `$VAR`, `$(...)`, `>`, and `jq --arg` are blocked in skill bash — one op per Bash call.
- Zero-token `last_error` is NOT proof of a gateway outage — check `gh run view <id> --json jobs` for the failing step (10-07 apt-get hang, npm ETARGET).
- Stuck `last_status: dispatched` can be a lost state write after merged work (aeon-update, changelog) — verify via `gh pr view`/`gh run list`.
- `eyebrow verify --ci` (v0.4.2+) checks content hashes; copy lock entries only from byte-identical upstream; never hand-synthesize.
- Actions spending-limit gates look like stuck dispatches; weekly skills need manual re-dispatch after recovery.
- tweet-digest skip-RTs keys on text prefix "RT @", not `isRetweet`; convert `createdAt` to `%Y-%m-%d` before date compares.
- repo-pulse can truncate on aeon's busy event feed (fallback only fires on non-2xx); secured-watch note parser broken (skill disabled).
- Health issues (`health: <skill>`) don't auto-close on recovery; scratch files accumulate because `rm` isn't granted.
- 10-17 token-report "Commit results" git-auth failure fixed by #269. 10-19 fleet-wide "All gateway providers failed" outage (8 skills) recovered by 10-21; 10-22 token-report OAuth revoked, self-recovered. [source: logs/2026-10-21#heartbeat]
- 10-29 token-report session-limit failure (07:40 UTC) self-recovered by 14:43 UTC; heartbeat WATCH is transient. [source: logs/2026-10-29#heartbeat]
- Syncs touching `.github/workflows/*` need a token with `workflows` permission, else push is rejected. [source: logs/2026-12-14#aeon-update]
- Plain `git push` had no credentials in changelog run; use `gh auth git-credential` helper. [source: logs/2026-10-21#changelog]

## Next Priorities
Detail: `memory/topics/priorities.md`.
- **Scratch-file git hygiene:** 268 tracked scratch files (102 in `output/.tmp-aeon-update/`) — needs skill-repair + `.gitignore`d scratch dirs.
- **Health-issue auto-close:** 9/9 skills green, but 9 stale `health: <skill>` GitHub issues (#230–#272) still open — close manually or fix auto-close. [source: logs/2026-11-03#heartbeat]
- **Fleet recovered 12-15:** all scheduled skills (token-report, tweet-digest, changelog, holdings, repo-pulse, shiplog, memory-flush) succeeded again after a 11-13→12-14 gap with no logs (cause never found); heartbeat WATCH, monitor for relapse. [source: logs/2026-12-15#heartbeat]
- **secured-watch:** disabled since ~10-01, no logged operator decision; fix `note` parser before re-enabling.
- **diel-cloud-update:** 12-15 run applied 54 files from upstream `711e77f..ec30820` (qwen = 11th harness, CodeQL fixes) via PR #328 — review/merge; 2 conflicts pending (AGENTS.md deleted-locally, .github/README.md customized). Earlier 12-14 push was rejected for missing `workflows` token permission. [source: logs/2026-12-15#diel-cloud-update]
- **aeon:** 12-15: diel-cloud 807★ (+18 since 11-09, 6 this wk, avg≈7), 341 forks, v0.2.0 released; soul.md 736★, opendia 1950★. Possible star/fork farming: Perficity (12-12), earlier DarcosNetwork, Oniolove. [source: logs/2026-12-15#repo-pulse]
- **minitor:** 23★/6 forks, QUIET; remaining manifest.ts/ci.yml and README Deploy section (MED). [source: logs/2026-12-15#repo-pulse]
- Re-enable `fetch-tweets`, `tweet-allocator` only on organic signal.
- **Working-tree anomaly:** `AGENTS.md` deleted + `notify`/`notify-jsonrender`/`secretcurl` untracked since 08-18 (120+ days, still present 12-15; blocks AGENTS.md merge in diel-cloud-update) — needs restore/commit/gitignore decision. [source: logs/2026-12-15#diel-cloud-update]
