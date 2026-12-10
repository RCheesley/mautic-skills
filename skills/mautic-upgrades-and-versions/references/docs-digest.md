# Docs digest: updating, upgrading and versions

What docs.mautic.org (7.2), devdocs.mautic.org (7.2 and 8.0), the 7.3 docs branches and kb.mautic.org say about updates,
upgrades, staging and version porting. Docs snapshots: user docs 2026-12-04, developer docs 2026-12-07 (7.2, 7.3) and
2026-12-09 (8.0); the knowledge base was not re-crawled after 2026-11-23. Where docs disagree with 7.x code, the code behaviour is in [behaviour.md](behaviour.md) and the
discrepancy is listed in §6.

## 1. Updating Mautic (user docs)

Page: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst

- Two ways are documented: command line (recommended) and the browser. The CLI is strongly recommended for production, large or shared-hosting instances [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst].
- Always keep a tested backup: files and DB, restored in a test environment [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-at-the-command-line-non-composer-based-installations].
- Do not run update commands as root; on Apache/Linux run them as the web-server user (`sudo -u www-data`) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#running-update-commands-as-the-web-server-user].
- Stability levels: "Minimum stability level" controls notifications for Alpha/Beta/RC; default stable; never enable early access on production [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#stability-levels] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#update-settings].
- "Update Mautic through Composer [beta]" = Yes is a prerequisite for Marketplace installs/updates [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#update-settings].
- Recommended permissions: files 644, directories 755, group-writable `var/cache`, `var/logs`, `app/config`, `media/files`, `media/images`, `translations` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/file_ownership_permissions.rst#reset-the-file-and-folder-permissions].
- Ask for help on the Community Forums first, include steps, PHP version, from/to versions, errors from `var/logs` and server logs; GitHub only for confirmed bugs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#what-to-do-if-you-need-help-updating-mautic].

## 2. Procedures

**Non-Composer CLI update** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#installing-updates-at-the-command-line]
1. Take a tested backup.
2. `cd` to the Mautic directory as the web-server user.
3. `php bin/console mautic:update:find`; read the announcement.
4. `php bin/console mautic:update:apply`.
5. `php bin/console mautic:update:apply --finish`.
6. `php bin/console cache:clear`; fix permissions if needed.

**Composer-based update** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-mautic-composer-based-installs]
1. Back up `composer.json` and `composer.lock`.
2. Bump every `mautic/*` version constraint.
3. `composer update --with-dependencies`.
4. `git diff` the scaffold files (`mautic/core-composer-scaffold` rewrites them when `mautic/core-lib` updates; a customised `.htaccess` may conflict) and restore customisations.
5. Commit in one commit.
6. `cache:clear`, `mautic:update:apply --finish`, `doctrine:migration:migrate --no-interaction`, `cache:clear`.
   Code check: with `composer_updates` = true, step 6's `mautic:update:apply --finish` is refused (see §6 item 1).

**Switch a ZIP install to Composer** (Mautic ≥ 4.0.0; codebase only, DB untouched) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst]
- `composer create-project` into `html-new`; copy `local.php`, plugins, media files/images, dashboards, themes, translations into `docroot/...`; swap directories; point the web root at `docroot`; turn on the Composer setting.

**Recover a failed update** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst]
- Clear cache (`cache:clear` or `rm -rf var/cache`); rerun `mautic:update:find` / `apply`; `doctrine:migration:status` then `doctrine:migration:migrate`; otherwise replace files by hand keeping `config/local.php` (pre-5.0: `app/config/local.php`), `media/files`, `plugins`, `themes`, `translations`.
- Without SSH, a PHP troubleshooting script (gist escopecz/9a1a0b10861941a457f4) can do most steps [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst#ssh-access-isn-t-available].
- The docs also point to a schema check tool at `/s/update/schema` — this no longer exists in 7.x (§6) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst#checking-for-schema-updates].
- PHP errors: `Allowed memory size … exhausted` → raise `memory_limit`; `Class 'ZipArchive' not found` → install the zip extension [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst#there-is-a-php-error-when-running-a-command].
- Resource-limit errors are server configuration, not Mautic bugs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/working_with_resource_limits.rst].

## 3. Knowledge base articles

| Article | What it says | Status for 7.x |
|---|---|---|
| Understanding Migrations and Schema Update with Doctrine [kb: https://kb.mautic.org/article/understanding-migrations-and-schema-update-with-doctrine-in-mautic.html] | Migrations in `app/migrations`, recorded in the `migrations` table (prefixed in code); `doctrine:migrations:status` shows Executed / Available / New / "Executed Unavailable" (row with no file, rarely a problem); most migrations have no `down()`; recovery: rerun update → `doctrine:migrations:migrate` → `doctrine:schema:update --force` (`--dump-sql` to preview); last resort `--force --complete` (drops custom DB objects and the `migrations` table) then migrate; breaking DB changes only in majors | Concepts valid (2022, 3.x era) |
| How to set up a staging server to test new Mautic releases [kb: https://kb.mautic.org/article/how-to-set-up-a-staging-server-to-test-new-mautic-releases.html] | Comment out crons before snapshotting; change vhost `ServerName` and `site_url`, then `cache:clear`; capture mail with MailHog (SMS and push are not captured); `update_stability` appears in `local.php` only after the config is first saved; run update, migrations and schema commands, then check System Info > Error Log | Outdated paths (`app/config/local.php`) and pre-5 commands; the clone-and-test approach still applies |
| Update from Mautic 4 to 5.1 (Softaculous) [kb: https://kb.mautic.org/article/update-from-mautic-4-to-5-1-when-installed-by-softaculous-quick-guide.html] | Keep `local.php`, replace files, `mautic:update:apply --finish`, clear cache, fix `.htaccess` and permissions, redo SMTP | Historical |
| Troubleshooting "The site is currently offline…" [kb: https://kb.mautic.org/article/troubleshooting-the-site-is-currently-offline-due-to-encountering-an-error-in-mautic.html] | Causes include PHP version mismatch, permissions, corrupted files or a failed update; check Mautic logs (`var/logs`) then web-server logs; stay within one minor release | Valid |
| How do I test bug fixes and new features [kb: https://kb.mautic.org/article/how-do-i-test-bug-fixes-and-new-features-in-mautic.html] | Release cadence: bug fixes monthly, features quarterly, breaking changes about annually | 2025 |

## 4. Developer docs: porting guides

- **M4 → M5** [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/update_m4_to_m5.rst]: add PHP 8.1/8.2 and Mautic 5.1 in CI; `local.php` moved to `config/`; verify wiring with `rm -rf var/cache && bin/console`; controllers become `Class::method`; PHP views to Twig (`@MauticCore/...html.twig`), check with `bin/console lint:twig plugins/MyBundle`; IntegrationsBundle expects service key `mautic.integration.[NAME]`; tests use `static::getContainer()`; run Rector, php-cs-fixer, PHPStan.
- **M7 → M8** (new in the 8.0 branch; this summary is of the page at devdocs commit `4e37690`, which has since been cut to a ten-line pointer to `UPGRADE-8.0.md` as the checklist, so use upgrade-to-8.md instead) [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]: type declarations added; the risk is signature mismatch (fatal `TypeError` or compile error); four break kinds (new parameter type, new return type, new property type, removed property); `CommonRepository`, `AbstractPermissions`, `AbstractIntegration`/`CrmAbstractIntegration`/`SocialIntegration`, controller and API controller signatures; per-bundle event/entity changes in 16 bundles; `FormController` removal with a `setStandardParameters()` mapping; protected controller helpers; nullable getters; `PluginIntegrationResponseEvent`; `MappingManualDAO` constructor; 300+ `final` classes and the `DG\BypassFinals` bootstrap; typed class constants. It does not cover PHP/Symfony/Doctrine versions or Twig/JS asset changes. Condensed in [upgrade-to-8.md](upgrade-to-8.md) §5 and §10.
- Plugin lifecycle: `ON_PLUGIN_INSTALL` / `ON_PLUGIN_UPDATE` since 4.2.0, no uninstall hook; on 8.0 subscribe to `PluginInstallEvent::class` / `PluginUpdateEvent::class` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/installation.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/installation.rst#install-and-update-events].

## 5. Changes in the 8.0 docs branches

Developer docs (33 changed files, 2 new) [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst]:
- New `plugins/update_m7_to_m8` and an xref `UPGRADE_GUIDE_8` → https://github.com/mautic/mautic/blob/8.x/UPGRADE-8.0.md.
- `plugins/event_listeners`: "Mautic 8 class-name event dispatch", `debug:event-dispatcher`, per-bundle mapping tables, all examples keyed on `::class`.
- `plugins/event_listeners` was rewritten again by 2026-12-09 for the generic entity events: the Contact examples subscribe to `EntityPostSave` / `EntityPostDelete` and check `getEntity() instanceof Lead`; a new section "Entity save and delete events" lists the four classes, the 26 entity classes they are dispatched for, the `AbstractEntityEvent` methods (`getEntity()`, `isNew()`, `getChanges()`, `addDependencyError()`, `getDependencyErrors()`), and says models with their own events, such as `CompanyModel`, dispatch only those; the per-entity rows (Asset, Contact, custom field, note, import, Tag, device, User, Role, Webhook) are removed from the mapping tables. This matches the 8.x code [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst] [code: app/bundles/CoreBundle/Model/FormModel.php:393-420 @8.x] [PR #17824].
- `plugin_extensions/*`: examples switched to event classes with "Former constant → Mautic 8.0 subscription key" tables.
- `plugins/cache`: "Migrating to CacheBundle in Mautic 8" [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/cache.rst#migrating-to-cachebundle-in-mautic-8].
- `plugins/config`: menus via `services.php`; `ConfigEvents` replaced [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/config.rst].
- `plugins/mvc`, `plugins/permissions`, `plugins/database`, `plugin_services/{security,ip_lookups}`: FQCN services, constructor permissions, `getName()` model registration, Doctrine builders [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/mvc.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/permissions.rst].
- `rest_api/forms`: `formType` removed [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/forms.rst].
- `rest_api/companies` and `themes/getting_started` document features that are new in 7.3.0; both are on 8.x code since the 7.x merge [PR #16512] [PR #16870] [PR #18236].
- New by 2026-12-09: `design_templates/gauge` and `design_templates/progress_bar`, a custom report filter section in `plugin_extensions/reports`, and a full `rest_api/roles` reference. The gauge and progress bar templates and the `Mautic.updateGauge()` / `Mautic.updateProgressBar()` functions are 7.3.0 features that the 8.0 docs already document; their code is not on the 8.x snapshot yet and arrives with the pending forward merge, so this is not a docs-versus-code discrepancy [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/design_templates/gauge.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/design_templates/progress_bar.rst] [code: app/bundles/CoreBundle/Resources/views/Components/ @8.x, no `gauge.html.twig` or `progress-bar.html.twig`] [PR #18231] [PR #18217] [PR #18236].

User docs (100 files differ from the 7.2 branch at the 2026-12-04 snapshot): mostly features that are new in 7.3.0 (quick filters, search
commands, send tests for selected emails, preference centre tracking, Stage contact counts). The 8-specific changes are the
`mautic:disable-tracking` removal and, new since 2026-11-23, the removal of the Social Monitoring and Social Login pages and of
the `mautic:social:monitoring` entries from the cron jobs and command line pages, which brings the docs in line with the 8.x code
[docs: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/configuration/cron_jobs.rst] [PR #17473].
The update pages are unchanged in 8.0; the install page changed only its login screen wording and image
[docs: https://github.com/mautic/user-documentation/tree/8.0/docs].

## 5a. Docs changes since 2026-10-15 and new in 7.3 (7.3 docs branch)

- The 7.2 docs pages this skill cites (update, install, switching to Composer, troubleshooting, plugin database and installation) are unchanged between the 2026-10-15 snapshots and the 7.2 branch head; only `configuration/settings` changed, in areas owned by mautic-configuration [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst].
- New in 7.3 (7.3 docs branch): the developer docs say Mautic 7.3 uses Bootstrap 5.3.8 with a temporary Bootstrap 3 compatibility layer (`_bootstrap-3-compatibility.scss`, `1.bootstrap-compatibility.js`) that Mautic 8 removes, so Plugin templates and JavaScript should move to Bootstrap 5 before upgrading to 8 [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/development-environment/building_assets.rst] [PR #17767].
- New in 7.3 (7.3 docs branch): the Marketplace page documents type filtering and a details view for packages [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/marketplace/marketplace.rst] [PR #17764].
- New in 7.3 (7.3 docs branch): the settings page says each Configuration section opens on its own screen and saving updates only the current section; its "Update settings" text is unchanged [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] [PR #17776].
- New in 7.3 (7.3 docs branch): the update page `getting_started/how_to_update_mautic.rst` is identical to 7.2, so it still documents "Updating in the browser" and `mautic:update:apply --finish` for Composer installs (§6 items 1 to 3 apply to 7.3 as well); the install page changed only the login screen wording and image [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/getting_started/how_to_update_mautic.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/getting_started/how_to_install_mautic.rst].
- Between the 2026-11-23 and 2026-12-04 snapshots the 7.2 user docs changed only `components/assets`, and the 7.2 developer docs only `rest_api/roles`; none of the pages this skill cites changed [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/database.rst].
- Neither docs repository has release notes or an upgrade page for 7.2.3, 7.2.4 or 7.3.0; the announcement is the GitHub release named in `announcement_url` [code: app/release_metadata.json:10 @7.x].
- No new KB articles about updating or migrations appeared in the 2026-11-23 crawl (the knowledge base was not crawled again for the 7.3.0 snapshot) [kb: https://kb.mautic.org/article/understanding-migrations-and-schema-update-with-doctrine-in-mautic.html].

## 6. Discrepancies between docs and 7.x code

1. Composer update procedure runs `mautic:update:apply --finish`, but the command returns FAILURE whenever `composer_updates` is true, before checking `--finish` [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php:84-88 @7.x] vs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-mautic-composer-based-installs]. On such installs, run `doctrine:migrations:migrate` and `cache:clear` directly.
2. Docs say the browser updater was "completely removed" from 5.0 and still document "Updating in the browser". Code: `UpdateController` exists through 6.0.x and was removed in 7.0.0 [code: git ls-tree 6.0.0 / 7.0.0] [code: UPGRADE-7.0.md:9 @7.x] vs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-in-the-browser].
3. The `/s/update/schema` schema check tool belonged to `UpdateController` and does not exist in 7.x [code: git show 6.0.0:app/bundles/CoreBundle/Config/config.php] vs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst#checking-for-schema-updates].
4. Docs disagree on when Composer became the default (5 vs 6) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#checking-for-updates-at-the-command-line]. The setting tooltip still says "will be the default … in Mautic 5" and the label still says [BETA] [code: app/bundles/CoreBundle/Translations/en_US/messages.ini:241-242 @7.x].
5. Install page states PHP 7.4 minimum and `platform.php` "7.4"; 7.x requires 8.2.0–8.5.99 [code: app/release_metadata.json @7.x] vs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#how-can-you-specify-a-php-version].
6. Recommended Project commands pin `mautic/recommended-project:^5` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#using-the-recommended-project]; use the current major.
7. Marketplace listing example pins `"php": ">=8.0 <8.1"`, `"mautic/core-lib": "^5.0"` — stale for 7.x [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/marketplace/listing.rst].
8. Devdocs 8.0 call `CompanyEvent`, `LeadListEvent`, `ListChangeEvent`, `WebhookEvent` `final`; 8.x code has three `abstract` and `ListChangeEvent` non-final [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst#affected-classes] [code: UPGRADE-8.0.md @8.x].
9. The KB staging article uses `app/config/local.php`; since 5.0 the file is `config/local.php` [kb: https://kb.mautic.org/article/how-to-set-up-a-staging-server-to-test-new-mautic-releases.html] [code: app/migrations/Versionzz20230929183000.php @7.x].

10. The 7.3 docs branch carries items 1 to 3 unchanged: its update page still describes the browser updater and the `--finish` step for Composer installs, while 7.3.0 code has neither a browser updater nor a `--finish` that runs with `composer_updates` on [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/getting_started/how_to_update_mautic.rst] [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php:84-88 @7.x].
11. The bug-report template in the 7.3.0 tag lists 7.2.x as the only supported series, while the 8.x copy lists 7.3.x as supported and 7.2.x as not supported [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:24-41 @7.x] [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:27-28 @8.x] [PR #18565].

## 7. Terminology

- Docs say "update" for moving within a major via the updater or Composer and "upgrade" in porting guides (`update_m7_to_m8`) and `UPGRADE-*.md` files; both are used loosely [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst].
- "Stability level": alpha, beta, rc (release candidate), stable [code: app/bundles/CoreBundle/Form/Type/ConfigType.php:553-558 @7.x].
