# Migration 2026-12-14: aeon-agent -> diel-cloud-aeon

Repo renamed `aeonfun/aeon-agent` -> `aeonfun/diel-cloud-aeon`. Engine rebuilt on canon
`aeonfun/diel-cloud` main at `711e77f` (full tree), with operator content carried over:
`memory/`, `soul/`, `STRATEGY.md`, `output/`, `CHANGELOG.md`, `apps/dashboard/outputs/`,
and the 6 instance-only skills (glyphs, catalogs and eyebrow lock entries included).
Config moved from root `aeon.yml` to `diel-cloud.yml` (canon format).

## Skills enabled before the migration (old aeon.yml) - all kept enabled

| Old key | New key | Schedule (UTC) | var | Model pin | Source |
|---|---|---|---|---|---|
| changelog | changelog | `0 8 * * 1` | `push-to:aeonfun/aeon-website` | - | canon |
| aeon-update | diel-cloud-update | `0 13 * * 1` | `""` | claude-sonnet-5-5 | canon (renamed) |
| shiplog | shiplog | `0 9 * * 1` | - | - | canon |
| memory-flush | memory-flush | `0 18 * * 0` | - | - | canon |
| heartbeat | heartbeat | `0 19 * * *` | `""` | claude-haiku-5-5 | canon |
| token-report | token-report | `0 6 * * *` | - | - | instance custom |
| holdings | holdings | `0 8 * * 1` | - | - | instance custom |
| repo-pulse | repo-pulse | `0 10 * * 1` | - | - | instance custom |
| tweet-digest | tweet-digest | `0 17 * * *` | `""` | - | instance custom |

Kept but disabled (as before): custom skills `ctrl`, `secured-watch`.
Every other canon skill stays `enabled: false` (canon's default-on entries were not added).
Chains: `dev-loop` (workflow_dispatch only, same as before). Reactive: none.

## Other settings carried

- `harness: claude`, `model: claude-sonnet-5-5` (unchanged).
- `telegram.enabled: false` (instance value; canon default is true).
- `gateway.provider: openrouter` (was `auto`, which meant the Claude subscription;
  pinned for testing on the OpenRouter key; set back to `auto` once a Claude token is added).
- Repo vars kept: `EGRESS_AUDIT=1`, `LANGFUSE_HOST`.
- `SOLANA_RPC_URL` added to the `ALL_SECRETS` allowlists (holdings reads it, optional).
- Update watermark: `memory/topics/diel-cloud-update-state.json` baseline = `711e77f`.
