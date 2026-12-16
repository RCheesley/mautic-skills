---
name: mautic-upgrades-and-versions
description: "Mautic versions and moving between them: release timeline 1.x to 7.3 with PHP and database requirements per major, support policy, branch and tag model, the CLI updater (mautic:update:find, mautic:update:apply), Composer-based updates, pre-update checks, migrations during an update, recovering from a failed update, UPGRADE-*.md breaking changes, and the authoritative Mautic 7.x to 8.x guide (PHP 8.4, Symfony 8, Doctrine ORM 3 / DBAL 4, event constants replaced by event classes, removed features, porting and dual-version plugins). Use whenever a task mentions upgrading or updating Mautic, which version or whether it is supported, minimum PHP, Mautic 8 or the 8.x branch, BC breaks, a listener that stopped firing after upgrading, porting a plugin to 8, making a plugin work on 7 and 8, a failed update, doctrine:migrations:migrate after update, or touches app/bundles/CoreBundle/Update/ or UPGRADE-*.md."
---
# Mautic upgrades and versions

## Scope
This skill covers which Mautic versions exist and what they require, how an installed instance is updated (CLI updater or
Composer), what happens to the database during an update and how to recover, the breaking changes of each major, and the
complete 7.x → 8.x migration guide for plugin and core code. Writing new migrations is in mautic-contributing and
mautic-architecture; installing Mautic and setting `local.php` is in mautic-configuration; local stacks are in
mautic-dev-environment.

Terms: **Contact** = a marketing record (code: `Lead`); **Plugin** = a bundle in `plugins/`; **major** = X in X.Y.Z;
**minor** = Y; **BC break** = backwards-compatibility break.

## Expected behaviour (essentials)

Versions and platform
- Current stable is 7.3.0 (tagged 2026-12-09; the `7.x` snapshot of these skills is that tag): PHP 8.2.0–8.5.99, MySQL ≥ 8.4.0, MariaDB ≥ 10.11.0, same as 7.2. Nothing on `7.x` is unreleased at this snapshot; the list of pull requests in 7.3.0 is references/7.3.0-prs.md [code: app/release_metadata.json:2-10 @7.x] [code: git tag @7.x] [PR #18557].
- Patch releases on the `7.2` branch after 7.2.2: 7.2.3 (2026-11-25, 36 PRs) and 7.2.4 (2026-12-09, 6 PRs). Both are merged into 7.3.0, so every 7.2.3 and 7.2.4 fix is also in 7.3.0 [code: git log --first-parent 7.2.2..7.2.4 @7.2.4] [PR #18345] [PR #18556] [PR #18382] [PR #18559].
- 7.3.0 was released without a release candidate: maintainers agreed to stop making RCs for minor releases [PR #18557]. 7.2.0 still had one [PR #16195].
- 8.x is unreleased development: PHP 8.4 minimum, Symfony 8.1, Doctrine ORM 3.7 / DBAL 4.4, PHPUnit 13; DB minimums unchanged. It contains 7.2.2 and 7.x up to the forward merge of 2026-11-16; 7.2.3, 7.2.4 and the later part of 7.3.0 will all be ported (confirmed by the Mautic Project Lead on 2026-12-10) and are not on the 8.x snapshot yet (forward merge pending; policy in SOURCES.md), so treat them as part of 8.x [code: app/composer.json @8.x] [PR #16993] [PR #17392] [PR #17361] [PR #18036] [PR #18236].
- 7.0 raised the floor from PHP 8.1 / MySQL 5.7.14 / MariaDB 10.2.7 to PHP 8.2 / MySQL 8.4.0 / MariaDB 10.11.0, so a 6.x host usually needs a DB server upgrade before Mautic 7 [code: UPGRADE-7.0.md:3-6 @7.x].
- Any version ≥ 5.0.0 can update directly to a 7.x release (`minimum_mautic_version`); 5.x needed ≥ 4.4.10; 4.0 needed ≥ 3.2.0; 2.x had to reach the latest 2.x before 3.0 [code: app/release_metadata.json @7.2.2, @5.0.0, @4.0.0] [code: UPGRADE-3.0.md:19 @7.x].
- The bug template in the 7.3.0 tag still lists only the 7.2.x series as supported; on 8.x it lists 7.3.x as supported and 7.2.x as "(not supported)". The authoritative matrix is https://www.mautic.org/mautic-releases [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:24-41 @7.x] [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:27-28 @8.x] [PR #18565] [code: SECURITY.md:17-21 @7.x].
- Branches: `8.x` = features, enhancements, deprecations and BC breaks (7.3 was the last 7.x minor, so `7.x` takes no new features) [code: .github/PULL_REQUEST_TEMPLATE.md:1-12 @0de7d594029]; `7.0`/`7.1`/`7.2` = bug fixes (merged upward after each release; 7.2.3 and 7.2.4 are merged into 7.x), `7.3` = exists at the 7.3.0 commit (the `a.b` bug-fix branch for 7.3.x). A fix merged to a patch branch is not on `7.x` until the next merge-up [code: .github/PULL_REQUEST_TEMPLATE.md:1-36 @7.x] [code: git rev-parse upstream/7.3 upstream/7.x 7.3.0 @7.x] [PR #18382] [PR #18559].

- Deprecation rule (Community Handbook): deprecate in a minor with at least one minor of notice (two for wide-impact changes), remove in the next major. In practice 7.3.0's in-code warnings are thin: only seven places raise a runtime deprecation notice, and most 8.0 removals carry no `@deprecated` tag in 7.x, so plan an 8.0 upgrade from `UPGRADE-8.0.md` and references/upgrade-to-8.md §1, not from logs. [handbook: https://contribute.mautic.org/en/latest/governance/deprecation_policy.html] [code: grep -rn E_USER_DEPRECATED app plugins --include=*.php @7.x]

The updater
- Updating is CLI-only from 7.0; the browser updater (`UpdateController`, `/s/update/schema`) existed through 6.0.x [code: UPGRADE-7.0.md:9 @7.x] [code: git ls-tree 6.0.0 / 7.0.0].
- `mautic:update:apply` is two-phase: phase 1 (checks, new files, deleted files, cache nuke) then a hard `exit()`; phase 2 `--finish` (language packs, migrations, finalise) [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php:90-108 @7.x] [code: app/bundles/CoreBundle/Update/StepProvider.php:33-60 @7.x].
- With `composer_updates` = true the command refuses to run at all, including `--finish` [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php:84-88 @7.x].
- Without `--force` phase 1 asks for confirmation, default No [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php:117-125 @7.x].
- `--update-package <zip>` skips all pre-update checks [code: app/bundles/CoreBundle/Update/Step/PreUpdateChecksStep.php:38-44 @7.x].
- Pre-update checks abort before any file changes when PHP is outside min/max, the DB is below the MySQL/MariaDB minimum, metadata is missing, or no newer compatible release exists; all failures print together [code: app/bundles/CoreBundle/Helper/UpdateHelper.php:166-196 @7.x].
- The release offered is the first GitHub release whose `release_metadata.json` exists, passes `update_stability`, accepts the running version via `minimum_mautic_version`, and is newer [code: app/bundles/CoreBundle/Helper/Update/Github/ReleaseParser.php:25-86 @7.x].
- Update data is cached 3 hours in `lastUpdateCheck.txt`; `mautic:update:find` bypasses the cache and always exits 0, even on error [code: app/bundles/CoreBundle/Helper/UpdateHelper.php:83-95 @7.x] [code: app/bundles/CoreBundle/Command/FindUpdatesCommand.php @7.x].
- An empty `system_update_url` disables update checks and reports "running the latest version" [code: app/bundles/CoreBundle/Helper/UpdateHelper.php:288-291 @7.x].

Migrations and recovery
- Phase 2 runs `doctrine:migrations:migrate`; Doctrine executes every unrecorded migration regardless of its date, so migrations must be idempotent [code: app/bundles/CoreBundle/Update/Step/UpdateSchemaStep.php:41-54 @7.x] [code: app/migrations/ @7.x].
- A `PreUpAssertionMigration` is skipped only if all its assertions are true [code: app/bundles/CoreBundle/Doctrine/PreUpAssertionMigration.php:26-45 @7.x].
- Fresh installs and functional tests never run migrations; they build schema from entity metadata and mark migrations executed [code: app/bundles/InstallBundle/Install/InstallService.php:531-550 @7.x].
- There is no rollback: files are replaced and cache nuked before the schema step [code: app/bundles/CoreBundle/Update/StepProvider.php @7.x].
- A failed migration step hides Doctrine's output (NullOutput); re-run `php bin/console doctrine:migrations:migrate` to see the error [code: app/bundles/CoreBundle/Update/Step/UpdateSchemaStep.php:41-54 @7.x].
- Some 7.2 migrations write data or files: `Version20260709103000` writes to `config/local.php` and throws if it is not writable [code: app/migrations/Version20260709103000.php @7.x].
- `--dry-run` does not protect a migration that writes with `executeStatement()`; such a migration must check `--dry-run` itself, as the 7.3.0 data migrations `Version20260715144000`, `Version20261015121426` and `Version20261113100000` do [code: app/migrations/Version20260715144000.php:31-38 @7.x] [code: app/migrations/Version20261113100000.php:81-86 @7.x] [PR #18164].
- 7.3.0 adds 7 migrations. Two backfill data and can take time on large tables: `Version20261113100000` fills `form_submission_totals` from all existing submissions, one day per statement, newest first, and can be re-run after an interruption; `Version20260715144000` backfills campaign log rows [code: app/migrations/Version20261113100000.php:79-117 @7.x] [PR #17966] [PR #18164].
- Deleted-file and language-pack failures are only logged; the update continues [code: app/bundles/CoreBundle/Update/Step/RemoveDeletedFilesStep.php:34-77 @7.x] [code: app/bundles/CoreBundle/Update/Step/UpdateTranslationsStep.php:36-80 @7.x].
- A Plugin bundle with `MINIMUM_MAUTIC_VERSION` above the running version is not loaded [code: app/AppKernel.php:187-193 @7.x].
- Since 7.2.3 an unreadable `plugins/` directory or plugin subdirectory no longer stops the kernel from booting: it is logged with `error_log()` and skipped [code: app/AppKernel.php:158-177 @7.x] [PR #18025].

7.x → 8.x
- 8.x dispatches events by class (`dispatch($event)`); subscribe to `SubmissionEvent::class`, not `FormEvents::FORM_ON_SUBMIT`. Most core listeners are `#[AsEventListener]` methods; a plugin subclass of a core subscriber must be autoconfigured and must re-declare the attribute on an overridden method [code: UPGRADE-8.0.md "Changed code" @8.x] [PR #17157] [PR #17625] [PR #17988].
- Save and delete on 8.x use four generic events for most entities: `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete`, `EntityPostDelete`. A listener gets them for every entity type and must check `getEntity() instanceof Lead` (or Email, Form, Page, …) first. The per-entity classes an earlier 8.x had (`LeadPostSaveEvent`, `EmailPreSaveEvent`, `PostSaveUserEvent`, …) are deleted. Company, Segment and API client saves keep their own classes [code: app/bundles/CoreBundle/Model/FormModel.php:393-420 @8.x] [PR #17824] [PR #18346] [PR #18347] [PR #18416].
- **Silent failure:** some constants still exist on 8.x (webhook type ids, BC) but are no longer dispatched; a listener keyed on them loads and never runs [code: UPGRADE-8.0.md "Changed code" @8.x] [code: app/bundles/*/*Events.php @7.x vs @8.x].
- 280 event constants are removed and `ApiEvents`, `CategoryEvents`, `ConfigEvents`, `CoreEvents`, `DashboardEvents`, `IntegrationEvents`, `PointGroupEvents`, `StatEvents`, `UserEvents` and `SocialEvents` are deleted (fatal on reference) [code: app/bundles/*/*Events.php @7.x vs @8.x] [PR #18347].
- Campaign actions registered without `batchEventName` are not executed on 8.x; `CampaignExecutionEvent` is removed [PR #17097] [PR #18159].
- Doctrine mappings are attributes on 8.x; plugin `loadMetadata()` still loads, but the trait helpers (`addDateAddedField()`, `addVariantMetadata()`, …) are gone [PR #17532] [code: app/bundles/CoreBundle/Doctrine/Mapping/AttributeAndStaticPhpDriver.php @8.x].
- Plugin extension points gain native parameter, return and property types; overrides and callers must match [code: UPGRADE-8.0.md "Native parameter and return types for plugin extension points" @8.x] [PR #18230].
- Removed on 8.x: the social bundle (Facebook, Twitter/X, Instagram, Foursquare, Social Monitoring, `twitter.tweet` action, Social Login field; remove them from Campaigns, Forms and cron before upgrading), Clearbit, Form "type", Form field `leadField`, emoji conversion, `CacheStorageHelper`, `AbstractSso*Integration`, `mautic:disable-tracking`, `file_lock`, `/sms/receive` [PR #17473] [PR #17785] [PR #17082] [PR #18158] [PR #17026] [PR #17033] [PR #18118] [code: UPGRADE-8.0.md "Social media integrations" @8.x].
- 7.2.2 and 7.x up to 2026-11-16 are on 8.x (squash merge, so compare trees, not ancestry); 7.x PRs merged later, 7.2.3, 7.2.4 and three 7.3.0 migrations (`assets.track_downloads`, `form_submission_totals`, `form_submissions.deleted_lead_id`) are not on the 8.x snapshot yet (forward merge pending). When porting to 8.x, expect every 7.2.3, 7.2.4 and 7.3.0 change there too (references/upgrade-to-8.md §1) [PR #18036] [PR #18236] [code: git diff --name-status 7.3.0 upstream/8.x -- app/migrations @8.x].
- `UPGRADE-8.0.md` says several removed constants are "kept"; code wins (references/upgrade-to-8.md §16) [code: UPGRADE-8.0.md "Changed code" @8.x].

## Where it lives

| Concern | Path(s) |
|---|---|
| Update commands | `app/bundles/CoreBundle/Command/{ApplyUpdatesCommand,FindUpdatesCommand}.php` |
| Update steps | `app/bundles/CoreBundle/Update/StepProvider.php`, `Update/Step/*Step.php` (orders 0–60; tag `mautic.update_step`) |
| Update data, stats, checks | `app/bundles/CoreBundle/Helper/UpdateHelper.php`, `Helper/Update/{Github,PreUpdateChecks,Exception}/`, `Helper/PreUpdateCheckHelper.php` (tag `mautic.update_check`) |
| Release metadata | `app/release_metadata.json`, `app/bundles/CoreBundle/Release/{Metadata,ThisRelease}.php`, `app/AppKernel.php:41-44` |
| Migrations | `app/migrations/`, `app/config/config.php:225-236`, `CoreBundle/Doctrine/{AbstractMauticMigration,PreUpAssertionMigration}.php` |
| Config params | `update_stability`, `system_update_url`, `stats_update_url`, `composer_updates` in `CoreBundle/Config/config.php:296,718-720,807` |
| Upgrade notes | `UPGRADE-{3.0,4.0,4.3,5.0,6.0,7.0}.md`, `UPGRADE-PHP-TO-TWIG-TEMPLATES.md`, `UPGRADE-8.0.md` @8.x |
| Policy | `SECURITY.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/BUG-REPORT.yml`, `.github/release.yml`, `RELEASE_LEADS.md` (stale) |
| Tests | `app/bundles/CoreBundle/Tests/Unit/{Update,Helper/Update,Release,Doctrine}/`, `Tests/Unit/Helper/UpdateHelperTest.php` |

Sources: [code: app/bundles/CoreBundle/ @7.x] [code: app/release_metadata.json @7.x]. Full detail in references/code-map.md.

## How to change or extend it

- Add an update step by implementing `StepInterface` and tagging `mautic.update_step`; pick an order between the existing 0/10/20/30 (before files are final) or 40/50/60 (after) [code: app/bundles/CoreBundle/Update/StepProvider.php:22-30 @7.x].
- Add a pre-update check by extending `AbstractPreUpdateCheck` and tagging `mautic.update_check` [code: app/bundles/CoreBundle/Helper/PreUpdateCheckHelper.php:20-27 @7.x].
- Bump `version` and `announcement_url` in `app/release_metadata.json` before tagging; the release workflow rejects a tag that differs [code: .github/workflows/release.yml:38-47 @7.x]. The workflow creates a draft release; since 7.3.0 the m.mautic.org asset is uploaded by a separate workflow when the release is published [code: .github/workflows/upload-release-asset.yml:6-8 @7.x] [PR #18563].
- Raise `minimum_php_version` / `minimum_mysql_version` / `minimum_mariadb_version` only in a major, and write the change into that major's `UPGRADE-X.0.md` under "Platform requirements" [code: UPGRADE-7.0.md:3-6 @7.x] [kb: https://kb.mautic.org/article/understanding-migrations-and-schema-update-with-doctrine-in-mautic.html].
- Every schema change needs both the entity mapping (fresh installs) and an idempotent migration (upgrades) [code: app/bundles/InstallBundle/Install/InstallService.php:531-550 @7.x]. Migration rules are in mautic-contributing.
- BC breaks go to the next-major branch (`8.x`) with an `UPGRADE-8.0.md` entry and the `bc-break` label [code: .github/PULL_REQUEST_TEMPLATE.md @7.x] [code: .github/release.yml @7.x].
- In new 7.x code, avoid everything 8.x removes: string event keys, `ON_CAMPAIGN_TRIGGER_ACTION`, `CacheStorageHelper`, `FormController`, `definePermissions()`, `config.php` `services`, string service ids, `Request::get()` (full list in references/upgrade-to-8.md §15) [code: UPGRADE-8.0.md @8.x].
- For code that must run on 7.x and 8.x: subscribe with both the class key and the guarded constant key; use `batchEventName` + `PendingEvent`; add native types to every override now (references/upgrade-to-8.md §12) [code: UPGRADE-8.0.md @8.x] [devdocs: https://devdocs.mautic.org/en/8.0/plugins/update_m7_to_m8.html].

## How to test it

- Updater: unit tests in `app/bundles/CoreBundle/Tests/Unit/Update/` (base `Update/Step/AbstractStepTestCase.php`), `Tests/Unit/Helper/UpdateHelperTest.php`, `Tests/Unit/Helper/Update/Github/ReleaseParserTest.php`, `Tests/Unit/Helper/Update/PreUpdateChecks/*` [code: app/bundles/CoreBundle/Tests/Unit/ @7.x].
- Copy from: `StepProviderTest.php` (ordering), `PreUpdateChecksStepTest.php` (skip with `--update-package`), `ReleaseParserTest.php:58-122` (release selection), `UpdateHelperTest.php:826,851` (platform failures), `Release/MetadataTest.php` [code: app/bundles/CoreBundle/Tests/Unit/ @7.x].
- Migrations: functional tests do not execute migrations, so unit-test a migration against a built `Schema` as in `Tests/Unit/Doctrine/CampaignLeadEventLogIndexMigrationTest.php`, or a data migration as in `CampaignEventLogBackfillMigrationTest.php` and `Version20260616075543Test.php` (new in 7.3.0 and 7.2.3) [code: app/bundles/CoreBundle/Tests/Unit/Doctrine/ @7.x] [code: app/bundles/CoreBundle/Test/AbstractMauticTestCase.php:149 @7.x].
- A good updater regression test asserts the observable outcome: which release is chosen for a given stability and running version, which messages print, and that no file step runs after a failed check.
- Manual end-to-end: clone production to staging (crons off, change `site_url`, capture mail), run the update there, then check System Info > Error Log [kb: https://kb.mautic.org/article/how-to-set-up-a-staging-server-to-test-new-mautic-releases.html].
- Testing a plugin on 7.x and 8.x: references/upgrade-to-8.md §14. Test base classes are in mautic-testing.

## Version notes

- 3.0: `bin/console`, `release_metadata.json`, GitHub-releases updater, `{contactfield=}` tokens [code: UPGRADE-3.0.md @7.x].
- 4.0: PHP 7.4, Symfony 4, OAuth1 removed; browser updater deprecated in 4.2 [code: UPGRADE-4.0.md @7.x] [docs: https://docs.mautic.org/en/7.2/getting_started/how_to_update_mautic.html#updating-in-the-browser].
- 5.0: PHP 8.0/8.1, Symfony 5, Symfony Mailer (DSN), Messenger, `config/local.php`, Twig-only templates, Composer default [code: UPGRADE-5.0.md @7.x].
- 6.0: Symfony 6, legacy builder and Froala removed, `MauticFactory` getters removed, `PluginDatabase` [code: UPGRADE-6.0.md @7.x].
- 5.0: all 4.x migrations were deleted (upgrade from ≥ 4.4.10); one deleted by mistake was restored in 5.0.1 [PR #12441] [PR #13183]. 5.2 rewrote `Migration.template` around `skipAssertion()`, `getPrefixedTableName()` and an optional `down()` [PR #13823].
- 6.0: `mautic:update:apply` works without a session [PR #14681]; legacy tables converted to `utf8mb4` [PR #14618]. No migrations were squashed at 6.0 or 7.0 [code: git diff --diff-filter=D 5.2.0 6.0.0 -- app/migrations @7.x].
- 7.0: PHP 8.2, MySQL 8.4 / MariaDB 10.11, browser updater removed; 7.1/7.2 additive only (9 and 13 migrations), no `UPGRADE-7.x` files; 7.2.1 to 7.2.4 have no new migrations [code: UPGRADE-7.0.md @7.x] [code: app/migrations/ @7.x].
- 7.2.3 (2026-11-25): two 7.2.0 migrations fixed in place for upgrades from 7.1.3 with several Roles and for signed `categories.id`, among 36 PRs. 7.2.4 (2026-12-09): Symfony 7.4.24 and Twig 3.31.1 security updates in `composer.lock`, explicit `<name>_root` paths take precedence over `local_root` again, and CI token fixes [PR #17274] [PR #17907] [PR #18394] [PR #17954] [PR #18551].
- 7.3.0 (tagged 2026-12-09): 7 new migrations (campaign log backfill, elFinder permissions, OIDC subject ids, per-asset download tracking, Contact tracking preferences, form submission totals, `form_submissions.deleted_lead_id`); same platform requirements; no `UPGRADE-7.3.md`, but `UPGRADE-7.0.md` gained two JavaScript deprecations (`Mautic.updateLiveSearchButton()`, `#btn-filter`) that 8.0 will remove. The PR list is references/7.3.0-prs.md and the summary by area is references/version-notes.md §4 [code: git diff --name-status 7.2.2 7.3.0 -- app/migrations @7.x] [code: UPGRADE-7.0.md:66-67 @7.x] [PR #17916].
- 8.x: see references/upgrade-to-8.md and references/event-map-7-to-8.md.

## Pitfalls

- Docs tell Composer users to run `mautic:update:apply --finish`; with `composer_updates` on, it fails. Run `doctrine:migrations:migrate --no-interaction` and `cache:clear` instead [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php:84-88 @7.x] [docs: https://docs.mautic.org/en/7.2/getting_started/how_to_update_mautic.html#updating-mautic-composer-based-installs]. An open docs PR fixes the 8.0 page only, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1041, open] (8.0).
- Docs still describe a browser updater "removed in 5.0" and a `/s/update/schema` tool; both existed until 6.0.x and are gone in 7.x [code: git ls-tree 6.0.0 / 7.0.0] [docs: https://docs.mautic.org/en/7.2/troubleshooting/troubleshooting.html#checking-for-schema-updates].
- Install docs still say PHP 7.4 and `recommended-project:^5` [docs: https://docs.mautic.org/en/7.2/getting_started/how_to_install_mautic.html#how-can-you-specify-a-php-version]. Open docs PRs, not merged by 2026-12-10, fix the 8.0 page [docs PR: mautic/user-documentation#1041, open] (8.0) and the 7.2 Recommended Project version [docs PR: mautic/user-documentation#1121, open] (7.2).
- Skipping phase 2 leaves new code on an old schema; errors look like random SQL failures [code: app/bundles/CoreBundle/Update/StepProvider.php @7.x].
- `mautic:update:find` exit code 0 does not mean the check succeeded [code: app/bundles/CoreBundle/Command/FindUpdatesCommand.php @7.x].
- `doctrine:schema:update --force --complete` (KB last resort) drops custom DB objects and the `migrations` table [kb: https://kb.mautic.org/article/understanding-migrations-and-schema-update-with-doctrine-in-mautic.html].
- Running updates as root breaks cache ownership (Doctrine proxy "failed to open stream") [docs: https://docs.mautic.org/en/7.2/troubleshooting/file_ownership_permissions.html].
- On 8.x a listener on a kept constant (`FormEvents::FORM_ON_SUBMIT`, `LeadEvents::LEAD_POST_SAVE` (now the generic `EntityPostSave`), `EmailEvents::EMAIL_ON_SEND`, `PageEvents::PAGE_ON_HIT`, the `ReportEvents` builder names, the five non-CRUD `ChannelEvents`) never fires and nothing logs it [code: UPGRADE-8.0.md "Changed code" @8.x] [code: app/bundles/*/*Events.php @7.x vs @8.x].
- 7.x reached 8.x as a squash merge, so `git rev-list 8.x..7.x` still lists 7.x commits that are on 8.x; compare trees (`git diff 7.x 8.x -- <path>`) to see what the snapshot holds. A 7.x change that the tree comparison does not find on 8.x is waiting for the pending forward merge; it is not an 8.x removal [PR #18236].
- `app/release_metadata.json@8.x` says 7.2.2, although 7.3.0 is out; do not read the version from it [code: app/release_metadata.json:2 @8.x].
- A GitHub milestone is not proof of what a tag contains: [PR #17303] has milestone 7.3.0 but shipped in 7.2.2, [PR #18115] has milestone 7.3.0 but first shipped in 7.2.3, and 53 PRs in 7.3.0 have no milestone. Use `git tag --contains` (references/7.3.0-prs.md §2) [code: git tag --contains ff1cab3f8 @7.2.2] [code: git tag --contains 6b16b8bf3 @7.2.3].
- `RELEASE_LEADS.md` dates are stale; use tags [code: RELEASE_LEADS.md @7.x].
- Signedness again: `Version20260616075543` (7.2.0) created `point_insights.category_id` unsigned, which fails the foreign key on databases where `categories.id` is signed; the fix in 7.2.3 derives the type and repairs a half-created table [PR #17907]. The same mistake was caught before release in the 7.3.0 migration `Version20261113100000` for `forms.id` [PR #18443] [code: app/migrations/Version20261113100000.php:54-55 @7.x].
- Skip assertions are ANDed: "skip if X or Y" must be one combined `skipAssertion()`. Two separate ones made the mailer DSN migration overwrite an existing `mailer_dsn` until 7.2.0 [PR #16925] [code: app/migrations/Version20230615101328.php:18-21 @7.x].
- Prefix bugs are the most repeated migration regression: apply the table prefix exactly once (`getPrefixedTableName()`) in table, index and foreign-key names and in every existence check [PR #10931] [PR #11371] [PR #13823] [PR #14824].
- Do not assume a column type in a migration: `leads.id` is `INT` on some upgraded databases and `BIGINT` on others, and a foreign key to it fails if the types differ [PR #13284] [PR #9720].
- Never ship a migration that deletes data third parties may still use; the Citrix table drop was removed from 6.0.5 and 7.0 instead of being fixed [PR #15384] [PR #15385].
- `release_metadata.json` `stability` must match the release type and `version` must equal the milestone name, or pre-releases reach production instances or the release workflow fails [PR #11172] [PR #14507].
- `FinalizeUpdateStep` prints a session `post_upgrade_message` that nothing sets [code: app/bundles/CoreBundle/Update/Step/FinalizeUpdateStep.php:34-56 @7.x].
- Open question: UPGRADE-3.0 lists PHP 7.2–7.4 while `release_metadata.json@3.0.0` caps PHP at 7.3.99 (later 3.x may have raised it) [code: UPGRADE-3.0.md:4 @7.x] [code: app/release_metadata.json @3.0.0].
- The devdocs 8.0 porting page is now only a pointer to `UPGRADE-8.0.md`. The 8.0 developer docs already document the 7.3.0 gauge and progress bar components; their code reaches 8.x with the pending forward merge and is not on the 8.x snapshot yet [devdocs: https://devdocs.mautic.org/en/8.0/plugins/update_m7_to_m8.html] [devdocs: github.com/mautic/developer-documentation-new/blob/8.0/docs/design_templates/gauge.rst] [code: app/bundles/CoreBundle/Resources/views/Components/ @8.x, no `gauge.html.twig`].

## Related skills

- mautic-contributing — branch to target, PR template, writing migrations and UPGRADE entries.
- mautic-plugin-development — plugin structure, plugin migrations, Marketplace packaging.
- mautic-architecture — kernel, bundles, Doctrine wiring, event dispatcher.
- mautic-configuration — install, `local.php`, Configuration settings (`update_stability`, `composer_updates`).
- mautic-dev-environment — DDEV and local stacks for running 7.x and 8.x side by side.
- mautic-troubleshooting — broader error diagnosis after an update.
- mautic-testing — test base classes and fixtures.
- Every area skill's `references/version-notes.md` — area-specific 5.x/6.x/7.x/8.x differences.

## Reference files

- references/behaviour.md — numbered rules for the updater, release selection, migrations during update, recovery, metadata, support and branches; open for exact conditions and messages.
- references/code-map.md — files, commands, config parameters, extension points and tests of the update system.
- references/docs-digest.md — what the user docs, devdocs and KB say about updating, with procedures and docs-vs-code discrepancies.
- references/version-notes.md — release timeline with platform per major, upgrade paths, UPGRADE-3.0 → 7.0 and PHP → Twig summaries, 7.x minors including 7.2.3, 7.2.4 and what 7.3.0 contains by area.
- references/7.3.0-prs.md — the list of pull requests in 7.3.0 (233 on 7.x since 7.2.2, with milestone), reconciled with the GitHub milestone, plus the 7.2.3 and 7.2.4 lists [code: git log --first-parent 7.2.2..7.3.0 @7.x].
- references/upgrade-to-8.md — the full 7.x → 8.x guide: platform, events, campaign actions, per-bundle BC breaks, behaviour changes, removals, dual-version code, porting steps, testing on both versions.
- references/event-map-7-to-8.md — every removed 7.x event constant and its 8.x event class, the generic entity save and delete events, plus the kept-constant trap list.
- references/pr-history.md — why the migration, updater and release rules exist: decisions with PR numbers (skip assertions, prefix, entity+migration pairs, no destructive data changes, squashing per major, `release_metadata.json`, branch and deprecation policy), a regression catalogue, timeline and open questions.
