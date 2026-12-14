*aeon-update - 2026-12-14*
Sync prepared but NOT delivered: push of aeon-update/sync-b793479 rejected, the token lacks the `workflows` permission (sync touches .github/workflows/*).

Upstream aeonfun/aeon is 86 commits ahead (5981e1c..b793479). 668 files apply cleanly, 46 need manual review. Upstream includes an aeon → diel-cloud rename wave, so review before merging.

Fix: grant workflows permission to the token, then re-run.