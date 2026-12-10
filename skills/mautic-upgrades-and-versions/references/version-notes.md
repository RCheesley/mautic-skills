# Version notes: release timeline and per-major breaking changes (1.x → 8.x)

Open this file to answer "what changed in version N", "what PHP/DB does version N need", or "why does the code look like this".
Dates are commit dates of the tagged commits [code: git tag @7.x]. Platform values come from `app/release_metadata.json`
at the named tag unless stated. The 7.x → 8.x guide is separate: [upgrade-to-8.md](upgrade-to-8.md).

## Contents
1. Release timeline and platform requirements
2. Upgrade paths between majors
3. Per-major summaries: 3.0, 4.0, 4.3, 5.0, 6.0, 7.0, PHP → Twig
4. 7.x minors (7.0 → 7.1 → 7.2 → 7.2.1 → 7.2.2 → 7.2.3 → 7.2.4, and 7.3.0), with what 7.3.0 contains by area
5. 8.x (in development)

## 1. Release timeline and platform requirements

| Series | First stable tag | Last tag in the 7.x clone | PHP | MySQL / MariaDB | Can update from (`minimum_mautic_version`) | Source |
|---|---|---|---|---|---|---|
| 1.x | 1.0.0 (2015-03-10) | 1.4.1 (2016-05-31) | not covered by inputs | not covered | — | [code: git tag] |
| 2.x | 2.0.0 (2016-07-05) | 2.16.5 (2021-01-14) | not covered | MySQL 5.5.3 (implied by UPGRADE-3.0 "from v5.5.3") | — | [code: git tag] [code: UPGRADE-3.0.md:17] |
| 3.x | 3.0.0 (2020-06-15) | 3.3.5 (2022-02-28) | 7.2.21 – 7.3.99 at 3.0.0 | MySQL ≥ 5.7.14 | 3.0.0-alpha | [code: app/release_metadata.json @3.0.0] [code: UPGRADE-3.0.md:17] |
| 4.x | 4.0.0 (2021-08-30) | 4.4.13 (2024-09-18) | 7.4.0 – 8.0.99 | MySQL ≥ 5.7.14 / MariaDB ≥ 10.2.7 (at 4.4.0) | 3.2.0 | [code: app/release_metadata.json @4.0.0, @4.4.0] |
| 5.x | 5.0.0 (2024-01-09) | 5.2.11 (2026-05-28) | 8.0.2 – 8.1.99 at 5.0.0; 8.1.0 – 8.3.99 at 5.2.0 | MySQL ≥ 5.7.14 / MariaDB ≥ 10.2.7 | 4.4.10 | [code: app/release_metadata.json @5.0.0, @5.2.0] |
| 6.x | 6.0.0 (2025-03-25) | 6.0.9 (2026-05-28) | 8.1.0 – 8.3.99 | MySQL ≥ 5.7.14 / MariaDB ≥ 10.2.7 | 5.0.0 | [code: app/release_metadata.json @6.0.0] |
| 7.x | 7.0.0 (2026-01-20) | 7.3.0 (2026-12-09); last 7.2.x tag 7.2.4 (2026-12-09) | 8.2.0 – 8.4.99 at 7.0.0; 8.2.0 – 8.5.99 from 7.1.0 | MySQL ≥ 8.4.0 / MariaDB ≥ 10.11.0 | 5.0.0 | [code: app/release_metadata.json @7.0.0, @7.1.0, @7.x] |
| 8.x | unreleased | branch `8.x` (snapshot pinned in SOURCES.md) | 8.4 – 8.5.99 | MySQL ≥ 8.4.0 / MariaDB ≥ 10.11.0 | 5.0.0 (metadata still says version 7.2.2) | [code: app/release_metadata.json:2-10 @8.x] |

7.x minor dates: 7.0.0-alpha 2025-08-04, -beta 2025-10-20, -rc 2025-11-11, -rc2 2025-12-10, 7.0.0 2026-01-20, 7.1.0-rc 2026-03-06,
7.1.0 2026-04-14 … 7.1.3 2026-07-07, 7.2.0-rc 2026-06-02, 7.2.0 2026-09-02, 7.2.1 2026-09-23, 7.2.2 2026-10-26, 7.2.3 2026-11-25,
7.2.4 2026-12-09, 7.3.0 2026-12-09 (tagged about three hours after 7.2.4; no release candidate tag). The docs repositories have `7.3`
branches. 5.1.0 2024-06-12; 5.2.0 2024-12-02 [code: git tag @7.x] [code: git for-each-ref refs/tags @7.x].

Note: majors overlap. 5.2.x and 6.0.x patch releases continued in 2026 while 7.x was current [code: git tag @7.x].
Only the 7.2.x series is "supported" in the bug template of the 7.3.0 tag; the 8.x copy lists 7.3.x as supported and 7.2.x as
"(not supported)" [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:24-41 @7.x] [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:27-28 @8.x] [PR #18565].

Branches at the snapshot:

| Branch | Role | State on 2026-12-09 | Source |
|---|---|---|---|
| `7.x` | Feature branch | Head is the 7.3.0 tag (`5e4837c2c`); nothing unreleased. 233 first-parent PRs since 7.2.2 ([7.3.0-prs.md](7.3.0-prs.md)) | [code: git log --first-parent 7.2.2..7.3.0 @7.x] [PR #18557] |
| `7.3` | Bug fixes for 7.3.x | Same commit as the 7.3.0 tag | [code: git rev-parse upstream/7.3 7.3.0 @7.x] |
| `7.2` | Bug fixes for 7.2.x | Head is the 7.2.4 tag; 7.2.3 and 7.2.4 are merged into `7.x` | [code: git log --first-parent 7.2.2..upstream/7.2 @7.2.4] [PR #18382] [PR #18559] |
| `7.0`, `7.1` | Former bug-fix branches | "not supported" in the bug template | [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:24-41 @7.x] |
| `8.x` | Next major, BC breaks | Unreleased; the snapshot has 7.x up to the forward merge of 2026-11-16 and the rest of 7.3.0 is pending; see section 5 | [code: app/release_metadata.json @8.x] [PR #18236] |


## 2. Upgrade paths between majors

- 2.x → 3.0: upgrade to the latest 2.x first, because all 2.x migrations were removed from 3.x [code: UPGRADE-3.0.md:19 @7.x].
- 3.x → 4.x: the 4.0.0 updater accepts sources ≥ 3.2.0 [code: app/release_metadata.json @4.0.0].
- 4.x → 5.x: the 5.x updater accepts sources ≥ 4.4.10 [code: app/release_metadata.json @5.0.0]. The email transport must be re-configured as a DSN; a migration converts most Mautic 4 transport settings [code: UPGRADE-5.0.md @7.x]. The KB Softaculous guide (4.4 → 5.1) keeps `local.php`, replaces files, runs `mautic:update:apply --finish`, clears cache and redoes SMTP [kb: https://kb.mautic.org/article/update-from-mautic-4-to-5-1-when-installed-by-softaculous-quick-guide.html].
- 5.x/6.x → 7.x: any version ≥ 5.0.0 can take a 7.x release through the updater, provided PHP ≥ 8.2 and MySQL ≥ 8.4.0 / MariaDB ≥ 10.11.0 are already in place (pre-update checks enforce both) [code: app/release_metadata.json @7.x] [code: app/bundles/CoreBundle/Helper/UpdateHelper.php:166-196 @7.x]. Upgrade the database server before updating Mautic: 6.x allowed MySQL 5.7.14.
- Switching a ZIP install to Composer requires Mautic ≥ 4.0.0 and touches only the codebase [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst].
- Stay current within a series (for example, do not lag more than one minor behind) [kb: https://kb.mautic.org/article/troubleshooting-the-site-is-currently-offline-due-to-encountering-an-error-in-mautic.html].

## 3. Per-major summaries

### 3.0 (`UPGRADE-3.0.md`)
- PHP 7.2/7.3/7.4 per the upgrade note (release metadata at 3.0.0 caps at 7.3.99); MySQL minimum raised from 5.5.3 to 5.7.14 [code: UPGRADE-3.0.md:3-17 @7.x] [code: app/release_metadata.json @3.0.0].
- Console moved: `app/console` → `bin/console`; update cron jobs [code: UPGRADE-3.0.md @7.x].
- `app/version.txt` → `app/release_metadata.json`; `AppKernel::*_VERSION` constants removed (use `ThisRelease::getMetadata()`); the updater switched to GitHub releases (`system_update_url`) [code: app/bundles/*/*Events.php @7.x vs @8.x].
- `{leadfield=…}` tokens removed; use `{contactfield=…}` [code: UPGRADE-3.0.md:3 @7.x].
- IntegrationsBundle moved into core; configuration no longer depends on the container (parameters used in compiler passes must be set in `local.php`) [code: UPGRADE-3.0.md @7.x].
- `CommonSubscriber` removed (use DI; subscriber members private); jQuery 2 → jQuery 3.3.1; Rackspace/OpenStack remote-asset plugins removed [code: UPGRADE-3.0.md @7.x].

### 4.0 (`UPGRADE-4.0.md`)
- PHP minimum 7.3 → 7.4 [code: UPGRADE-4.0.md:3-4 @7.x].
- OAuth1 removed (OAuth2 incl. Client Credentials grant) [code: UPGRADE-4.0.md @7.x].
- Symfony 4: services private by default; `YesNoButtonGroupType` uses true/false [code: UPGRADE-4.0.md @7.x].
- Guzzle 7 `mautic.http.client` (PSR-18); `mautic.http.connector` removed; `makeRequest` raw responses are PSR-7; Webhook queue methods removed; company unique fields [code: app/bundles/*/*Events.php @7.x vs @8.x].
- PHP templating deprecated in Symfony 4.3; Mautic 4.3 introduced `content.html.twig` so new bundles and plugins use Twig [code: UPGRADE-4.0.md @7.x].
- The browser updater was deprecated in 4.2 [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-in-the-browser].
- `ON_PLUGIN_INSTALL` / `ON_PLUGIN_UPDATE` events available since 4.2.0 [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/installation.rst].

### 4.3 (`UPGRADE-4.3.md`)
- Deprecated `CoreEvents::ON_FORM_TYPE_BUILD`, `CustomFormEvent`, `mautic.form.extension.custom` [code: UPGRADE-4.3.md @7.x].

### 5.0 (`UPGRADE-5.0.md`)
- PHP 7.4 → 8.0/8.1; Symfony 5; `%kernel.root_dir%` → `%kernel.project_dir%/app` [code: UPGRADE-5.0.md:20-22 @7.x].
- Local config moved from `app/config/local.php` to `config/local.php` (migration `Versionzz20230929183000`) [code: app/migrations/Versionzz20230929183000.php @7.x].
- Swift Mailer → Symfony Mailer: transports became plugins, a single `mailer_dsn`, SMTP only after a fresh install, installer email step removed [code: UPGRADE-5.0.md @7.x].
- Queue → Symfony Messenger (`mautic:emails:send`, `mautic:queue:process` removed); `mautic:segments:update` no longer updates campaign membership [code: app/bundles/*/*Events.php @7.x vs @8.x].
- Autowiring/autoconfigure in `Config/services.php` (legacy `config.php` services marked for removal); JS dependencies via npm (CKEditor 5); `addFlash()` → `addFlashMessage()` [code: app/bundles/*/*Events.php @7.x vs @8.x].
- Removed: Pipedrive, Citrix, LinkedIn plugins and the calendar; Froala assets disabled by default; new URL shortener configuration [code: UPGRADE-5.0.md @7.x].
- Composer became the default install/update method [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst]. A complex admin password is required from 5.1 [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#installing-with-command-line].
- Plugin porting guide M4 → M5: controllers as `Class::method`, PHP views to Twig (`@MauticCore/...html.twig`), `bin/console lint:twig`, `static::getContainer()` in tests [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/update_m4_to_m5.rst].
- PR-derived (migrations and releases): all 4.x migrations were deleted from `app/migrations` [PR #12441]; one added during 5.0 alpha was deleted by mistake and restored in 5.0.1 [PR #13183]. Migrations rewrite `local.php`: `%kernel.root_dir%` → `%kernel.project_dir%` [PR #12526], legacy mailer settings → `mailer_dsn`, with `%` doubled from 5.0.3 [PR #13256]. 5.0.2/5.0.3 fixed the point-groups migration for existing tables and `INT` `leads.id` [PR #13195] [PR #13284].
- 5.0 cadence: alpha, beta1, beta2, rc1, rc2, GA on 2024-01-09 [PR #12517] [PR #12793] [PR #12806] [PR #12897] [PR #13089] [PR #13177]. Release-prep PRs touch only `release_metadata.json` from 5.0 [PR #13177]. Security reports moved to GitHub private vulnerability reporting [PR #12876].
- 5.1/5.2: entity metadata and a migration are both required for every index [PR #13413]; `emails.read_count` recalculated in 5.1.1 [PR #13915]; `Migration.template` rewritten around `skipAssertion()`, `getPrefixedTableName()` and an optional `down()` in 5.2 [PR #13823]; Türkiye rename migration [PR #13997] [PR #14170].

### 6.0 (`UPGRADE-6.0.md`)
- Symfony 6; legacy builder, Froala and Gated Video removed; Froala, CodeMirror (outside GrapesJS), jQuery UI Safe Blur and Modernizr JS removed [code: UPGRADE-6.0.md @7.x].
- `MauticFactory` getters removed (use DI); `PluginBundleBase` hooks replaced by `PluginEvents` and `PluginDatabase::installPluginSchema/dropPluginSchema` (`updatePluginSchema` removed) [code: UPGRADE-6.0.md:27-33 @7.x].
- `AbstractIntegration::__construct()` lost `SessionInterface` (session via `RequestStack`); session service gone [code: UPGRADE-6.0.md:25 @7.x].
- `$request->request->get()` must return a scalar (use `->all()[...]`); Doctrine `Order` enum; functional-test API changes (`xmlHttpRequest` + `setCsrfHeader`, `loginUser($user)`, `assertResponseIsSuccessful`); form submissions stored without HTML-entity encoding; `CoreParametersHelper::getParameter()` → `get()` [code: app/bundles/*/*Events.php @7.x vs @8.x].
- PR-derived: `mautic:update:apply` works from the CLI without a session [PR #14681]; remaining legacy tables converted to `utf8mb4` [PR #14618]; release `version` must carry the stability suffix of the milestone (`6.0.0-alpha`) [PR #14507]. 6.0.1 fixed index existence checks in two migrations [PR #14824] [PR #14852]. 6.0.5 removed the Citrix table-drop migration [PR #15385]. No migrations were squashed at 6.0 [code: git diff --diff-filter=D 5.2.0 6.0.0 -- app/migrations @7.x].

### 7.0 (`UPGRADE-7.0.md`)
- PHP 8.1 → 8.2; MySQL 5.7.14 → 8.4.0; MariaDB 10.2.7 → 10.11.0 [code: UPGRADE-7.0.md:3-6 @7.x].
- Browser updater removed: update from the command line [code: UPGRADE-7.0.md:9 @7.x].
- API rate limiter removed "temporarily" (the note says it should return before 7 stable); it did not: 7.2.1 has no rate-limiting code [code: UPGRADE-7.0.md:10 @7.x] [code: app/config/security.php:118-121 @7.x].
- `track_by_tracking_url` removed; `ct` identification was already the default [code: UPGRADE-7.0.md:11 @7.x].
- Many deprecated classes removed: `MauticFactory`, `MauticSqliteTestCase`, `CustomFormEvent`, `UTF8Helper`, `EmojiExtension`, `TwilioApi`, Oauth2ThreeLegged interfaces (→ `AuthenticationInterface`/`AuthCredentialsInterface`), and more [code: UPGRADE-7.0.md:13-30 @7.x].
- Composer deps removed (`symfony/yaml`, `symfony/templating`, `php-amqplib/rabbitmq-bundle`, `symfony/amqp-messenger`, `noxlogic/ratelimit-bundle`, …); JS `Mautic.insertTextInEditor` → `Mautic.insertHtmlInEditor` [code: app/bundles/*/*Events.php @7.x vs @8.x].
- Citrix migration `Version20230522141144` removed; `plugin_citrix_events` may be dropped by hand [code: UPGRADE-7.0.md @7.x].
- PR-derived: the Citrix drop migration was removed to avoid data loss for forks [PR #15384]; a missing `point_groups.uuid` migration was added before GA [PR #15351]; the list-permission migration creates the row first [PR #15456]. Cadence: beta 2025-10-20, rc 2025-11-11, rc2, GA 2026-01-20 [PR #15581] [PR #15630] [PR #15717] [PR #15793]. No migrations were squashed at 7.0 [code: git diff --diff-filter=D 6.0.0 7.0.0 -- app/migrations @7.x].

### PHP → Twig (`UPGRADE-PHP-TO-TWIG-TEMPLATES.md`)
- Templates extend `@MauticCore/Default/content.html.twig` and fill blocks (`headerTitle`, `mauticContent`, `actions`); use `{% trans %}`, `path()`, `form_start/row/end`, `securityHasEntityAccess()` [code: UPGRADE-PHP-TO-TWIG-TEMPLATES.md @7.x].
- `strict_variables` is on in dev and prod: everything in a child of `content.html.twig` must be inside a block; prefer `is defined and … is not empty` over `!empty` [code: UPGRADE-PHP-TO-TWIG-TEMPLATES.md @7.x]. See mautic-theme-development.

## 4. 7.x minors

There are no `UPGRADE-7.1.md` / `UPGRADE-7.2.md` files; minor BC notes live only in GitHub release notes [code: repository root @7.x].
Schema changes shipped per minor (all additive) [code: app/bundles/*/*Events.php @7.x vs @8.x]:

- **7.0.0** (33 migrations): `lead_fields.column_is_not_removed`; page drafts; `pages.public_preview`; orphan form-result column cleanup; `campaign_events.channel_id` VARCHAR(64); `emails.continue_sending`; `webhook_queue` reshaped (drop `payload`, add `retries`) and `id` BIGINT; webhook health columns; `dynamic_content.type`; `form_fields.field_width`; Projects (`projects` + 15 xref tables); `<prefix>idx_scheduled_events`; multiselect segment operators rewritten (`including_any`→`including_all`, `excluding_any`→`excluding_all`); point-group `uuid`; optimistic-lock `campaign_lead_event_log.version`; SMS and push translation parents; `date_queued`.
- **7.1.0** (9): Segment soft delete (`lead_lists.deleted` + index); campaign `redirect_event_id`; `campaigns.republish_behavior`; project name index; `monitoring.uuid`; `pages.version` / `emails.version`; `assets.alias` nullable.
- **7.2.0** (13): `sms_messages.media` JSON and `is_mms`; `emails.send_to_dnc`; `user_invites`; `campaign_events.date_linked/date_added`; `lead:notes` permission backfill; Company soft delete; Form submission limits; `point_insights`; `emails.settings`; `leads.last_active` index; form auto-fill config flag written to `local.php`; `campaign_lead_event_log` index reorder.
- **7.2.1**: no migrations.
- **7.2.2** (2026-10-26): no migrations. A security release: the release PR carried fixes for seven GitHub security advisories from the private security repository (SQL injection, path traversal, unsafe deserialisation, theme sandbox escape and others) together with the version bump; it was merged into 7.x the next day [PR #17934] [PR #17953] [code: git log 7.2.1..7.2.2 @7.2.2].
- **7.2.3** (2026-11-25): no new migrations; two 7.2.0 migrations fixed in place, `Version20211209022550` for updates with several Roles [PR #17274] and `Version20260616075543` for signed `categories.id` [PR #17907]. 36 PRs on the `7.2` branch since 7.2.2 ([7.3.0-prs.md](7.3.0-prs.md) §5), `75 files changed` against 7.2.2. Besides the migrations: permission checks (Contact edit permission in Contact AJAX actions [PR #18090], API access control limited to the API path [PR #18058], inaccessible child Segments filtered from dependency trees [PR #17924]), email (embedded images after a mailer reset, with query strings, and with the right content type [PR #18272] [PR #18275] [PR #18276]; monitored inbox passwords containing `%` [PR #18018]; MJML inline content and fonts, and a silent MJML save failure [PR #17794] [PR #17608]), Contacts and Companies (a Contact's Stage kept in merges [PR #17573], company import queue [PR #18189]), Forms (API handling of custom form fields [PR #18163], success message in a Focus item [PR #18115]), Campaigns (source replacement state on deletion [PR #18183]), platform (unreadable plugin directories skipped at boot [PR #18025]; tracking pixel for IntegrationsBundle integrations [PR #18061]; MaxMind postal code [PR #18084]) and the release preparation [PR #18345] [code: git log --first-parent 7.2.2..7.2.3 @7.2.3] [code: git diff --shortstat 7.2.2 7.2.3 @7.2.3].
- **7.2.4** (2026-12-09): no migrations. 6 PRs: 17 Symfony components to 7.4.24 and Twig to 3.31.1 in `composer.lock` only [PR #18394]; explicit `<name>_root` paths (`images_root`, `translations_root`, …) take precedence over `local_root` again [PR #17954]; duplicated Point Groups toolbar on list refresh [PR #18461]; the subtree split and GrapesJS publish workflows use a GitHub App token, because the personal access token had become invalid and the split had failed since 2026-12-04 [PR #18551] [PR #18562]; release preparation [PR #18556]. The tag is the merge of [PR #18562], after the release-preparation PR [code: git log --first-parent 7.2.3..7.2.4 @7.2.4].
- **7.3.0** (tagged 2026-12-09; no release candidate [PR #18557]): 7 migrations, all additive: `Version20260715144000` (campaign log `non_action_path_taken` backfill, skipped under `--dry-run` [PR #18164]), `Version20261015121426` (elFinder permissions [PR #17870]), `Version20261022064630` (OIDC subject ids [PR #17527]), `Version20261028145757` (`assets.track_downloads` [PR #17987]), `Version20261029120000` (Contact tracking preferences table [PR #18006] [PR #18009]), `Version20261113100000` (`form_submission_totals`, with a backfill [PR #17966] [PR #18443]), `Version20261119000000` (`form_submissions.deleted_lead_id` [PR #18232]) [code: git diff --name-status 7.2.2 7.3.0 -- app/migrations @7.x]. The first five are also on 8.x; the last three are not yet [code: git diff --name-status 7.3.0 upstream/8.x -- app/migrations @8.x] [PR #18236].
- 7.3.0 platform and upgrade facts: requirements are unchanged from 7.2 (`release_metadata.json` differs only in `version` and `announcement_url`) [code: app/release_metadata.json:2-10 @7.x]; there is no `UPGRADE-7.3.md`; `UPGRADE-7.0.md` gained two JavaScript deprecations to be removed in 8.0, `Mautic.updateLiveSearchButton()` (now a no-op) and the `#btn-filter` button (hidden, still works) [code: UPGRADE-7.0.md:66-67 @7.x] [PR #17916]. New configuration defaults an upgrade brings: `gravatar_enabled` false, `validate_unsubscribe_emails` true, `form_track_submitters` true, `aggregate_analytics` true, `track_asset_downloads` true, `track_link_clicks` true and the `open_id_*` keys (disabled); `track_by_fingerprint` and `notification_tracking_page_enabled` are removed as dead keys [code: git diff 7.2.4 7.3.0 -- app/bundles/*/Config/config.php @7.x] [PR #17671]. The updater code (`CoreBundle/Update`, `Helper/UpdateHelper.php`, `Helper/Update`, the two update commands, `Release/`) did not change between 7.2.2 and 7.3.0 [code: git diff --stat 7.2.2 7.3.0 -- app/bundles/CoreBundle/Update app/bundles/CoreBundle/Helper/UpdateHelper.php app/bundles/CoreBundle/Helper/Update app/bundles/CoreBundle/Helper/PreUpdateCheckHelper.php app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php app/bundles/CoreBundle/Command/FindUpdatesCommand.php app/bundles/CoreBundle/Release @7.x].
- PR-derived 7.2.0: skip assertions are ANDed, so the mailer DSN migration now uses one combined assertion and never overwrites `mailer_dsn` [PR #16925]; API Library tests run in core CI, so release-prep PRs no longer link a manual run [PR #17227]. 7.2.1 was a metadata-only release PR [PR #17504], as were 7.2.3, 7.2.4 and 7.3.0 [PR #18345] [PR #18556] [PR #18557]. The earlier lists of 7.x PRs that were in no release (87 after 7.2.1 at snapshot `419a08a9b35`, then 181 after 7.2.2) are superseded by [7.3.0-prs.md](7.3.0-prs.md) [PR #17504]. Background for all of this: [pr-history.md](pr-history.md) [PR #13823].

Each area skill's `references/version-notes.md` holds the area-specific 5.x/6.x/7.x differences.

### What 7.3.0 contains, by area

From the PR list ([7.3.0-prs.md](7.3.0-prs.md)) and the 7.3.0 tree. 7.3.0 is `1,500 files changed` against 7.2.2 [code: git diff --shortstat 7.2.2 7.3.0 @7.x]. Behaviour detail is in each area skill.

- **Interface**: Bootstrap 3.4.1 → 5.3.8 with a temporary Bootstrap 3 compatibility layer, and the markup, JavaScript attributes and JavaScript API calls migrated [PR #17767] [PR #17826] [PR #17827] [PR #17829] [PR #17830] [code: app/composer.json:113 @7.x]; Chart.js 4 [PR #17917] [code: package.json:53 @7.x]; a new login page, password strength display and generated avatars instead of Gravatar [PR #13766] [PR #18470] [PR #17862]; configuration split into separate pages [PR #17776]; quick filters and new search commands on most list views [PR #18069] [PR #17281] [PR #17916]; new Twig components (progress bar, gauge, toggle, segmented control, quantity stepper, hold-to-confirm, code block, partition bar) [PR #18217] [PR #18231] [PR #18372] [PR #18293] [PR #18191] [PR #18202] [PR #18201] [PR #18234]; clearer deletion confirmations [PR #17442] [PR #17448].
- **Privacy and tracking** (the Mautic Privacy Project): a Privacy Centre configuration page with a Gravatar toggle [PR #17781]; "Record aggregate analytics" [PR #17965]; settings to stop tracking Asset downloads and link clicks while still counting them, and a per-Asset toggle [PR #17982] [PR #17983] [PR #17987] [PR #17991] [PR #17995]; a setting to track submitters on Form submission, kiosk-mode submissions without IP address or device id, and IP addresses of untracked submitters kept out of logs [PR #17908] [PR #17847] [PR #17899]; Contacts can turn tracking off in the preference centre, and their email opens are then not recorded [PR #18009] [PR #18006]; untracked visitors are not recognised on the tracking pixel and `/mtc` [PR #18013]; Focus items load without tracking and write cookies only after consent [PR #18057] [PR #18109]; form submission totals kept apart from submission rows [PR #17966]; `mautic:forms:delete-submissions-of-deleted-contacts` [PR #18232] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:51 @7.x].
- **Users and security**: OpenID Connect login, with fixes for account takeover, case-sensitive subject ids and provider changes made before release [PR #17527] [PR #18117] [PR #18148] [PR #18162] [code: app/bundles/UserBundle/Config/config.php:130-140 @7.x]; elFinder (file manager) permissions [PR #17870]; SAML entity id fallback [PR #17602]; company permission checked in email preview [PR #18129]; "never logged in" Users filter [PR #17452].
- **Emails**: unsubscribe and resubscribe behind an email-validation page (`validate_unsubscribe_emails`) and split unsubscription templates [PR #16870] [PR #15680]; send tests for selected emails [PR #16845]; preview improvements and HTML download [PR #17549]; favourite themes [PR #18138]; translation children no longer sent as separate broadcasts [PR #16492]; Reply-to precedence [PR #17356]; A/B test improvements and a slider for variant weights [PR #17296] [PR #18417]; multi-section copy and paste in GrapesJS [PR #17590]; faster send query and email report [PR #17765] [PR #17859].
- **Contacts, Companies and Segments**: "Any associated company" Segment filters [PR #15800]; batch Contact-to-Company assignment through the API [PR #16512]; bulk clearing of Contact owners and removing selected Contacts from a Company [PR #16849] [PR #16852]; the existing Contact wins a merge on Form submission [PR #16426]; Segment view cards and removal of the Contacts tab [PR #16350] [PR #18214] [PR #18216]; timeline `leadid` filter [PR #18182]; phone field validation by country [PR #15419].
- **Campaigns**: rescheduled events no longer skipped by a race condition [PR #17245]; actions directly after conditions no longer get stuck [PR #16513]; manual Segment adds through a Campaign [PR #16474].
- **Assets, Projects, Stages, Points, Reports**: download selected Assets as a ZIP [PR #15609]; Projects API [PR #15569]; Contact counts and a funnel for Stages [PR #15403] [PR #18190]; relative dates in Report filters, scheduled-report filter, custom filter conditions from Report listeners, multiselect dynamic filter fix [PR #17256] [PR #17449] [PR #18233] [PR #18252].
- **Plugins and Marketplace**: Marketplace type filter and richer package details, new Plugins card grid with enabled integrations first [PR #17764] [PR #18483] [PR #18479] [PR #18480]; Outlook plugin moved off `AbstractIntegration` [PR #16848]; extension points for company views and the Contact list identifier [PR #18106] [PR #17472] [PR #17687]; plugin install no longer fails when `messenger_messages` exists [PR #17977].
- **Platform and tooling**: 15 Symfony components to 7.4.24 and Twig 3.31.1 in `composer.lock` [PR #18397]; `ModeratedCommand` throws a clear error when the lock file cannot be opened [PR #17188]; a `mautic-dev` Agent Skill and `DESIGN.md` in core [PR #17459] [PR #17879]; CodeRabbit configuration [PR #17689]; the release-asset upload moved to its own workflow [PR #18563].
- **Carried in from the `7.2` branch**: everything in 7.2.3 and 7.2.4 above [PR #18382] [PR #18559].

## 5. 8.x (in development)

- Snapshot pinned in SOURCES.md (2026-12-09, 69 first-parent PRs after the previous one). 7.2.2 is merged in [PR #18036]; 7.x was squash-merged up to 2026-11-16 [PR #18236], so compare trees rather than ancestry. 7.2.3, 7.2.4 and the part of 7.3.0 merged after 2026-11-16 are not on the 8.x snapshot yet (forward merge pending): the Mautic Project Lead confirmed on 2026-12-10 that all of it will be ported, so treat it as part of 8.x (policy in SOURCES.md). `release_metadata.json` says 7.2.2 with minimum PHP 8.4.0 [code: app/release_metadata.json:2-4 @8.x] [code: git log --first-parent --since=2026-11-23 upstream/8.x @8.x].
- PHP 8.4, Symfony 8.1, Doctrine ORM 3.7 / DBAL 4.4, PHPUnit 13 [PR #16993] [PR #17392] [PR #17361] [PR #17004].
- Events dispatched by class; 280 constants removed; most core listeners are `#[AsEventListener]` methods; legacy campaign actions and `CampaignExecutionEvent` removed [PR #17157] [PR #17988] [PR #17097] [PR #18159].
- New since 2026-11-22: save and delete of most entities dispatch four generic events (`EntityPreSave`, `EntityPostSave`, `EntityPreDelete`, `EntityPostDelete`), and the per-entity event classes and 54 more constants are removed, with `CategoryEvents` and `PointGroupEvents` [PR #17824] [PR #18346] [PR #18347] [PR #18416]; Bootstrap Vertical Tabs, custom typography utilities and the old category templates removed [PR #18255] [PR #18261] [PR #18274]; Category colours must be hex [PR #18274]; more native types and explicit `null` returns [PR #18365] [PR #18386]; the test suite runs in parallel with paratest [PR #18432].
- Doctrine mappings moved to attributes; native parameter and return types across plugin extension points [PR #17532] [PR #18230].
- Removed: the social bundle (`mautic/plugin-social`), Clearbit, form types, Form field `leadField`, `AbstractSso*Integration`; EmailMarketing, Outlook and OneSignal moved to `BasicIntegration` [PR #17473] [PR #17785] [PR #17082] [PR #18158] [PR #18118] [PR #18139] [PR #18135] [PR #18113].
- Three 8.x-only migrations: `Version20260814141635` (drop `forms.form_type`), `Version20261109120000` (OneSignal settings), `Version20261111164904` (drop `form_fields.lead_field`); no migration was added on 8.x between 2026-11-22 and 2026-12-09, and the three 7.3.0 migrations `Version20261028145757`, `Version20261113100000` and `Version20261119000000` are not on the 8.x snapshot yet (forward merge pending) [code: app/migrations/ @7.x vs @8.x] [code: git diff --name-status 7.3.0 upstream/8.x -- app/migrations @8.x].
- Full guide: [upgrade-to-8.md](upgrade-to-8.md); event mapping: [event-map-7-to-8.md](event-map-7-to-8.md).
