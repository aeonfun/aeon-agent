# Changelog - Week of 2026-12-15

*Window: 2026-12-08 → 2026-12-15 · Sources: aeonfun/diel-cloud=ok, aeonfun/minitor=ok, aeonfun/opendia=ok, aeonfun/soul.md=ok*

## aeonfun/diel-cloud

> **Highlights:** The framework was renamed from Aeon to Diel Cloud, with a bridge so existing instances keep working. Qwen Code CLI became the eleventh supported harness.

### ⚠️ Breaking
- Aeon is now Diel Cloud across code, workflows, skills, dashboard and docs; the config file is `diel-cloud.yml`. Both old and new names are still read during the transition. ([#1468](https://github.com/aeonfun/diel-cloud/pull/1468), [#1451](https://github.com/aeonfun/diel-cloud/pull/1451), [#1452](https://github.com/aeonfun/diel-cloud/pull/1452))
- Repo links now point to `aeonfun/diel-cloud`, and release v0.2.0 dropped sponsor links. ([#1479](https://github.com/aeonfun/diel-cloud/pull/1479), [#1478](https://github.com/aeonfun/diel-cloud/pull/1478))

### Added
- Qwen Code CLI is supported as the eleventh harness, authenticated with `QWEN_API_KEY`. ([#1486](https://github.com/aeonfun/diel-cloud/pull/1486))
- `verify-secret-egress` and `verify-pack-claims` can emit `--github` inline PR annotations. ([#1449](https://github.com/aeonfun/diel-cloud/pull/1449), [#1450](https://github.com/aeonfun/diel-cloud/pull/1450))
- `sc-audit` reads Robinhood Chain (4663) contracts in on-chain mode. ([#1440](https://github.com/aeonfun/diel-cloud/pull/1440))
- `skill-scan` flags dynamic-linker preload backdoors (`ld.so.preload`, `LD_PRELOAD`). ([#1429](https://github.com/aeonfun/diel-cloud/pull/1429))
- The Enclaus Pack is listed in the packs docs. ([#1441](https://github.com/aeonfun/diel-cloud/pull/1441))

### Changed
- `verify-secret-egress` now follows secrets staged through files, aliased across lines, or placed in heredoc bodies, and classifies each line once. ([#1439](https://github.com/aeonfun/diel-cloud/pull/1439), [#1447](https://github.com/aeonfun/diel-cloud/pull/1447), [#1455](https://github.com/aeonfun/diel-cloud/pull/1455))
- README has a new tagline, Diel mark hero, DDK link and live proof numbers; dashboard menu and footer match www.aeon.fun. ([#1481](https://github.com/aeonfun/diel-cloud/pull/1481), [#1480](https://github.com/aeonfun/diel-cloud/pull/1480), [#1483](https://github.com/aeonfun/diel-cloud/pull/1483))

### Security
- Resolved CodeQL critical, high and further code-scanning alerts, including dashboard repo-path containment and the anatomy turn call. ([#1435](https://github.com/aeonfun/diel-cloud/pull/1435), [#1436](https://github.com/aeonfun/diel-cloud/pull/1436), [#1485](https://github.com/aeonfun/diel-cloud/pull/1485), [#1487](https://github.com/aeonfun/diel-cloud/pull/1487))
- Installers reserve the `security` slug so a pack cannot plant `skills/security`. ([#1442](https://github.com/aeonfun/diel-cloud/pull/1442))

*Internal: about 25 PRs hidden (rename sweeps, test flake fix, dependency bumps). Bots filtered: 1.*

---

## aeonfun/opendia

> **Highlights:** Browser tools handle far more form controls, and a new file-upload tool landed.

### Added
- New `element_upload_file` tool for file inputs and drop zones. ([#123](https://github.com/aeonfun/opendia/pull/123))

### Changed
- `element_fill` now handles selects, checkboxes, radios and nested contenteditable, refuses disabled options, and fills multi-selects. ([#121](https://github.com/aeonfun/opendia/pull/121), [#124](https://github.com/aeonfun/opendia/pull/124))

### Fixed
- `page_analyze` now finds elements inside open shadow roots. ([#122](https://github.com/aeonfun/opendia/pull/122))

### Security
- Fixed CodeQL code-scanning alerts. ([#127](https://github.com/aeonfun/opendia/pull/127))

*Internal: 3 commits hidden (README updates). Bots filtered: 0.*

---

## aeonfun/minitor

> **Highlights:** Security-only week: several CodeQL alerts were cleared.

### Security
- Cleared open CodeQL alerts: HTML stripping, double unescape and a format string issue. ([#204](https://github.com/aeonfun/minitor/pull/204))

### Changed
- Reads and dispatches both Skill Runner config names (`diel-cloud.yml`, `aeon.yml`). ([#198](https://github.com/aeonfun/minitor/pull/198))

*Internal: 5 commits hidden (README and rename chores). Bots filtered: 0.*

---

## aeonfun/soul.md

> **Highlights:** No user-facing changes this week besides one security fix; 4 internal commits.

### Security
- Removed a keyboard-nav script from saved steipete pages (CodeQL `js/xss-through-dom`). ([#64](https://github.com/aeonfun/soul.md/pull/64))

*Internal: 4 commits hidden (README and link updates). Bots filtered: 0.*
