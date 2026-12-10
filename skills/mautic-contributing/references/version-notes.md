# Mautic contributing: version notes

## 1. History that explains current rules
- 3.0: `app/console` → `bin/console`; `app/version.txt` → `app/release_metadata.json`; updater switched to GitHub releases;
  `CommonSubscriber` removed (use DI). [code: UPGRADE-3.0.md @7.x]
- 4.0: Symfony 4, services private by default. [code: UPGRADE-4.0.md @7.x]
- 5.0: Symfony 5; autowiring/autoconfigure in `Config/services.php` (legacy `config.php` services slated for removal);
  local config moved from `app/config` to `config/`; JS dependencies via npm. [code: UPGRADE-5.0.md @7.x]
- 6.0: Symfony 6; `MauticFactory` removed; plugin schema via `PluginDatabase` and `PluginEvents`; functional-test API
  changes (`loginUser`, `assertResponseIsSuccessful`). [code: UPGRADE-6.0.md @7.x]
- 7.0: PHP 8.2, MySQL 8.4.0, MariaDB 10.11.0; browser-based updater removed (CLI only); many deprecated classes removed.
  [code: UPGRADE-7.0.md @7.x]

## 2. 7.x minors
- 7.0.0 (2026-01-20), 7.1.0 (2026-04-14), 7.2.0 (2026-09-02), 7.2.1 (2026-09-23), 7.2.2 (2026-10-26, security release,
  merged into 7.x and 8.x). [code: git tag @7.x] [PR #17934] [PR #17953] [PR #18036]
- 7.2.3 (tagged 2026-11-25): 36 PRs since 7.2.2, bug fixes plus two fixes to existing migrations, the CodeRabbit
  Codeception instructions and the corrected README links; merged into 7.x the next day. [PR #18345] [PR #18382]
  [PR #17274] [PR #17907] [PR #18063] [PR #18246]
- 7.2.4 (tagged 2026-12-09): 6 PRs since 7.2.3: the Symfony 7.4.24 lock update, two product fixes and the GitHub App
  token for the subtree split and GrapesJS publish workflows; merged into 7.x the same day. The second workflow fix has
  no milestone and was added by moving the tag after the release-prep PR. [PR #18556] [PR #18394] [PR #17954]
  [PR #18461] [PR #18551] [PR #18562] [PR #18559]
- 7.3.0 (tagged 2026-12-09; `release_metadata.json` says 7.3.0, stable): the head of both `7.x` and the new `7.3`
  branch; contains 7.2.3 and 7.2.4. [code: git tag @7.x] [code: git branch -r @7.x] [code: app/release_metadata.json:2-3 @7.x]
  [PR #18557] The list of pull requests in 7.3.0 is in
  [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
- Minors carry additive schema changes: 7.1.0 added 9 migrations, 7.2.0 added 13, 7.3.0 added 7; 7.2.1 to 7.2.4 added
  none. [code: app/migrations/ @7.x] 7.2.3 fixes two existing migrations. [PR #17274] [PR #17907] One of the new 7.3.0
  migrations was itself fixed before the release, for databases with a signed `forms.id`. [PR #18443]
- No `UPGRADE-7.1.md` or `UPGRADE-7.2.md` exists; minor-release notes are on GitHub releases, grouped by PR label.
  [code: .github/release.yml @7.x]
- The bug form in the 7.3.0 tag still lists only 7.2.x as supported; the 8.x form lists 7.3.x and marks 7.2.x "(not
  supported)". [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:24-41 @7.x] [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:27-28 @8.x] [PR #18565] 5.2 and
  6.0 still received security releases 5.2.12 and 6.0.10 on 2026-10-26. [PR #17932] [PR #17933]

## 3. The 8.x delta for contributors
| Area | 7.x | 8.x | Tag |
|---|---|---|---|
| PHP | 8.2–8.5 | 8.4 minimum | [PR #16993] [code: app/release_metadata.json @8.x] |
| Symfony | 7.4 | 8.1 | [PR #17392] |
| Doctrine | ORM 2.14 / DBAL 3.6 | ORM 3.7 / DBAL 4.4 | [PR #17361] |
| Entity mapping | `loadMetadata()` | moving to `#[ORM\*]` attributes (partial) | [PR #17382] [PR #17454] |
| Routes (core) | `Config/config.php` | native `#[Route]` attributes (plugins may keep `config.php` routes) | [PR #17169] [PR #17222] |
| Event dispatch | constant names | by event class; PHPStan enforces single-argument dispatch | [PR #17625] |
| PHPUnit | 11.5 | 13 (+ `dg/bypass-finals`) | [PR #17004] [PR #17366] |
| PHPStan | level 6, ~2040-entry baseline | level 6, more custom rules, rising type-coverage floors | [PR #17631] [PR #17766] |
| Rector | `dev-main` (no `rector/type-perfect` since 7.3.0 [PR #17846]) | `^2.9.3`, PHP 8.4 sets, `app/middlewares` in its paths | [PR #17190] [PR #17498] [PR #18457] [PR #18367] [code: composer.json:46 @8.x] |
| Running PHPUnit in CI | one serial run | paratest across all cores plus a serial `non-parallel` group | [PR #18432] [code: .github/workflows/tests.yml:120-123 @8.x] |
| Coding standard | php-cs-fixer + ECS | ECS only | [PR #17280] [PR #17362] |
| Tool binaries | `bin/*` | `vendor/bin/*` | [PR #17164] |
| Classes | — | many more `final` classes; do not extend or mock them | [PR #17536] |

Notes:
- `app/release_metadata.json@8.x` still says 7.2.2, minimum PHP 8.4.0; treat 8.x as unreleased development.
  [code: app/release_metadata.json @8.x]
- 7.2.3, 7.2.4 and 7.3.0 are not on the 8.x snapshot yet (forward merge pending): the last forward merge was
  [PR #18236], the next one has not been opened, and all of that work will be ported, so treat it as part of 8.x. 8.x did
  take two repository-file PRs of its own on 2026-12-09: the bug form's 7.3.x series and the README analytics image.
  [PR #18565] [PR #18567] [code: app/composer.json:118-120 @8.x]
- 8.x PRs since the previous snapshot are mostly type-hardening, Rector and test-speed sweeps, nearly all with milestone
  8.0.0-alpha; per-entity lifecycle events are being replaced by generic entity events, with a PHPStan rule that makes
  entity-event listeners check `instanceof`. [PR #17824] [PR #18346] [PR #18347] [PR #18416]
  [code: phpstan.neon:392 @8.x]
- 7.2.1 and 7.2.2 are in 8.x (7.2.2 merged on 2026-11-03 [PR #18036]), and 7.x up to #15680 was squash-merged into 8.x on 2026-11-17
  [PR #18236]. Because of the squash, `git rev-list 8.x..7.x` still lists 7.x commits; compare trees, not ancestry, to
  see whether a 7.x change is on 8.x. 7.x work merged after #15680 reaches 8.x at the next forward merge or through an
  `[8.x]` "Backport of #N" PR. [PR #17253] [PR #18135] [PR #18136]
- Plugin-facing type and signature changes must be recorded in `UPGRADE-8.0.md` and checked against the 8.x source.
  [PR #17877] [PR #18230] [code: UPGRADE-8.0.md "Native parameter and return types for plugin extension points" @8.x]
- 8.x CI caches Rector by `composer.lock` hash, which hides findings in unchanged files; run
  `vendor/bin/rector process --dry-run --clear-cache` locally for the full set. [PR #18299] PHPStan on 8.x reports
  unmatched ignored errors, so remove an ignore once the error it covers is fixed. [PR #17852]
- `UPGRADE-8.0.md` is appended per PR and contradicts itself in places (for example constants described as "kept" that
  the code removed, or `LeadEvents::TIMELINE_ON_GENERATE` listed as "unchanged" although `LeadModel` dispatches
  `LeadTimelineEvent` by class); prefer the code. [code: UPGRADE-8.0.md:1132 @8.x]
  [code: app/bundles/LeadBundle/Model/LeadModel.php:2023-2025 @8.x]

## 4. Writing code that lands on 7.x and survives 8.x
Avoid in new 7.x contributions: `*Events::CONST` subscriber keys or second `dispatch()` argument; `CacheStorageHelper`;
`Core\Controller\FormController`; `services`/`menus`/`models` arrays in `config.php`; string service ids; `Request::get()`;
`$this->_em` in repositories; Symfony constraint option arrays; Clearbit. Add native types to every override now.
[code: UPGRADE-8.0.md @8.x] (full list and dual-version subscriber pattern: mautic-upgrades-and-versions)

## 5. Process changes by version (from merged PRs)
Full history and conflicts: pr-history.md sections 12 and 13.

### Before 5.x
- 1.x–2.x: all work went to `staging`; releases were `Release x.y.z` PRs to `master`, back-merged afterwards. [PR #6531] [PR #7744]
- April 2020: no further 2.x minors; features and fixes rebased onto 3.x. [PR #7312] [PR #7933] [PR #8467]
- From about August 2020 cla-bot enforces the CLA. [PR #7211] [PR #8769]
- Late 2021: the PR template's a.b / a.x / c.x branch rule. [PR #10589] [PR #10722] [PR #10802]

### 5.x
- 4.4/5.x era: fix 5.x first, then a duplicate backport PR; no back-merges. [PR #11644] [PR #11676] [PR #11775] [PR #11857]
- January 2024: classic branching with merge-up restored. [PR #13110]
- 5.0 / 4.4.11: supported versions moved to mautic.org; security reports to GitHub private reporting. [PR #12876] [PR #12877]
- 5.x: php-cs-fixer chosen over ECS; heavy Rector sets kept out of CI. [PR #13037] [PR #13035]
- 5.2: developer docs moved to devdocs.mautic.org. [PR #14207]
- 5.2.9: GitHub Codespaces with DDEV for testing PRs. [PR #15515] [PR #15561]
- New migrations land in minors from 5.2; fixes to existing migrations may land in patches. [PR #9542] [PR #14824]

### 6.x
- 6.0 entered beta closed to features, which went to 7.x. [PR #14657] [PR #14668] [PR #14745]
- 6.0.7: Codespaces image backport as a separate `[6.0]` PR. [PR #15560]

### 7.0, 7.1, 7.2
- 7.0: updates are CLI-only; `AGENTS.md` added for coding agents. [PR #14689] [PR #15697]
- 7.1: PHP 8.5 support accepted after the 7.1.0 RC by release-team agreement; the 7.1 patch line ended after 7.1.3. [PR #15721] [PR #16877]
- 7.2: review labels and Promptless docs PRs; composer-hook commands must not fail the build. [PR #16337] [PR #16226]
- 7.2.0: builder `dist` files no longer committed; builder fixes go straight into mautic/mautic. [PR #16435] [PR #16436]
- 7.2.0: hundreds of classes made `final` in a minor without an UPGRADE note (recorded exception). [PR #16754] [PR #16898]
- 7.2.0: `UserModel` public signatures changed without deprecation. [PR #16980]
- 7.3.0: `.agents/skills/mautic-dev` added to core. [PR #17459]
- 7.2.2: Composer releases include prebuilt GrapesJS assets. [PR #17831]
- After 7.2.2: `[7.x]` and `[8.x]` counterpart PRs for fixes needed before the next merge-up; merge-up PRs titled
  "Merge 7.2.2 into 7.x" and "Merge 7.x into 8.x <date>". [PR #17918] [PR #18064] [PR #18136] [PR #17953] [PR #18236]
- 7.2.3: CodeRabbit Codeception review instructions; README contributing and troubleshooting links fixed.
  [PR #18063] [PR #18246]
- 7.2.4: subtree split and GrapesJS publish use a Mautic CI GitHub App token; merge-up PRs titled "Merge 7.2.3 into
  7.x" and "Merge 7.2.4 into 7.x". [PR #18551] [PR #18562] [PR #18382] [PR #18559]
- 7.3.0: `DESIGN.md` and `AGENTS.md` test rules; SonarCloud removed; CodeRabbit auto-labels PRs and issues,
  warns on an unfilled PR template and reviews the value of added tests; `declare` type-coverage floor and
  `rector/type-perfect` dropped; release-asset upload moved to its own workflow; a `7.3` branch created at the tag.
  [PR #17879] [PR #17955] [PR #17923] [PR #18198] [PR #18240] [PR #18463] [PR #17846] [PR #18563] [code: git branch -r @7.x]
