# Configuration and installer: version notes

## History (before 7.x)
- Mautic 2.x used `app/console`. Since 3.x the console is `bin/console`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/cron_jobs.rst]
- Composer-based install has been available since 4.x, and Composer became the default install and update method in 5.x. Marketplace installs need the Composer setting (since 4.2). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#installing-with-composer] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/marketplace/marketplace.rst#using-the-mautic-marketplace]
- The browser-based updater was deprecated in 4.2 and removed in 5.0; updates run from the CLI. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-in-the-browser]
- 5.0 moved local.php from `app/config/local.php` to `config/local.php`. The loader still falls back to the legacy file when the new one is absent. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst#ssh-access-is-available] [code: app/bundles/CoreBundle/Loader/ParameterLoader.php:134-137 @7.x]
- 5.x replaced Swiftmailer with Symfony Mailer. Mailer settings became the single `mailer_dsn`, which makes the old `mailer_host`/`mailer_spool_*` keys and install options obsolete. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#email-transport-settings] [code: app/bundles/EmailBundle/Config/config.php:137-224 @7.x]
- 5.x removed the legacy shortener; shorteners are now Plugins selected under System Settings > Shortener Service. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/shortener.rst]
- 5.1 started requiring a complex admin password at install, and the default DDEV password became `Maut1cR0cks!`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#installing-with-command-line] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#install-mautic-using-ddev]
- The legacy RabbitMQ/Beanstalkd queue keys (`queue_protocol` etc.) are still documented, but Messenger DSN parameters replace them in 7.x. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/queue/queue.rst] [code: app/bundles/MessengerBundle/Config/config.php:7-13 @7.x]
- 3.0 moved configuration to env-var-backed parameters, so a UI save no longer rebuilds the container; the queue settings left the UI. [PR #8265]
- 3.0 renamed the `api_rate_limiter_cache` key `type` to `adapter`, which needed a manual local.php edit. [PR #8305]
- 4.0 stopped storing `db_server_version`; Doctrine detects the MySQL or MariaDB version and a migration removes the key. [PR #9739]
- 5.0 moved user config to `<project_root>/config/`; on a 4→5 upgrade the file moves after the migrations that edit it. [PR #11561] [PR #12796]
- 5.0 removed `%kernel.root_dir%`; local.php paths must use `%kernel.project_dir%`. [PR #11145]
- 5.0 removed the installer email step and the `--mailer_*` CLI options, and the installed check uses `db_driver` and `site_url` instead of `mailer_from_name`. [PR #12216]
- 5.0 introduced Messenger settings. Early 5.0 development used `messenger_dsn` and `messenger_type`; the release uses `messenger_dsn_email`, `messenger_dsn_hit`, `messenger_dsn_failed` and `messenger_retry_strategy_*`, defaulting to `sync://`. [PR #11598] [PR #12509]
- 5.0 added the read replica `db_host_ro`; it was ignored until 5.0.2. [PR #11792] [PR #13211]
- 5.0 set admin session cookies to `SameSite=Lax`. [PR #11511]
- 5.0.3 stores DSNs URL-encoded with `%` doubled and reads them through `urlencoded-dsn`. [PR #13255]
- 5.1.0 enables the GrapesJS builder again on a fresh install. [PR #13672]
- 5.2.2 made toggle-dependent config fields follow the live toggle state. [PR #14416]
- 6.x: no configuration or installer behaviour change was found in the 158 PRs reviewed; 6.0 only added a GitHub Codespaces dev container. [PR #14610]

## 7.x (authoritative: 7.x snapshot = release 7.3.0, tagged 2026-12-09)
- 7.0 removed the web-push notification settings from the UI; the `notification_*` parameters remain. [code: UPGRADE-7.0.md:30 @7.x] [code: app/bundles/NotificationBundle/Config/config.php:113-124 @7.x]
- Platform requirements are PHP 8.2.0–8.5.99 (enforced per request by `VersionCheckMiddleware`) and MySQL ≥ 8.4.0 or MariaDB ≥ 10.11.0 (enforced at install). [code: app/release_metadata.json:4-7 @7.x] [code: app/middlewares/VersionCheckMiddleware.php:46-59 @7.x] [code: app/bundles/InstallBundle/Helper/SchemaHelper.php:177-201 @7.x]
- `ConfigBundle/Config/services.php` still carries service aliases marked "@deprecated Remove all aliases in Mautic 6": `mautic.config.model.sysinfo`, `mautic.config.mapper`, `mautic.config.config_change_logger`, `mautic.config.form.escape_transformer` and `mautic.config.form.restriction_helper`. [code: app/bundles/ConfigBundle/Config/services.php:26-31 @7.x]
- New in 7.3.0 ([PR #16870]): the setting `validate_unsubscribe_emails` (default true), which the 8.0 docs describe as "Require email validation for unsubscribe". [code: app/bundles/EmailBundle/Config/config.php:137-224 @7.x] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/configuration/settings.rst#unsubscribe-settings]
- 7.0 removed the API rate limiter (`noxlogic/ratelimit-bundle`), so the `api_rate_limiter_*` parameters no longer exist. [code: UPGRADE-7.0.md:52 @7.x]
- 7.0 configures the mailer with the long `transports` form (`main` is Mautic's DSN), so plugins can add transports. [PR #15422]
- 7.0.1 made the minimum DB version check inclusive, so MySQL 8.4.0 installs and updates. [PR #15797]
- 7.1: no configuration or installer change was found in the 158 PRs reviewed. [unverified]
- 7.2.0 makes install fail if migration metadata sync or version marking fails, and the CLI installer prints plain text. [PR #17127] [PR #17100]
- 7.2.1 lets the CLI installer run on a Composer project that has never served a web request. [PR #17394]
- 7.2.2: the per-request session timezone is also applied to local-date rendering (`DateTimeHelper::setLocalTimezone()`). [PR #17627]
- 7.2.2: a Form's return URL is accepted only when relative, same-origin with `site_url`, or matching `cors_valid_domains`, so Valid Domains now also governs Form returns. [PR #16507] [code: app/bundles/FormBundle/Controller/PublicController.php:120-178 @7.x]
- Fixed in 7.2.3 (also in 7.3.0): the API `access_control` rule in `app/config/security.php` matches `^/api(?:/|$)` instead of `^/api`, so public paths such as `/api-keys` return 404 instead of 401. [PR #18058] [code: app/config/security.php:171 @7.x]
- Fixed in 7.2.3 (also in 7.3.0): a monitored-inbox password containing `%` is kept as stored when the Email Settings page is saved with the password field empty; the restore reads the form's original data instead of the resolved parameter, and the IMAP folder lookup unescapes `%%` before connecting. [PR #18018] [code: app/bundles/EmailBundle/EventListener/ConfigSubscriber.php:40-68 @7.x] [code: app/bundles/EmailBundle/Form/Type/ConfigMonitoredMailboxesType.php:159-166 @7.x]
- Fixed in 7.2.3 (also in 7.3.0): an unreadable `plugins/` directory or plugin sub-directory is logged with `error_log()` and skipped at kernel boot instead of stopping it. [PR #18025] [code: app/AppKernel.php:158-199 @7.x]
- Fixed in 7.2.4 (also in 7.3.0): `PathsHelper` gives an explicit `<name>_root` path (for example `images_root` or `translations_root` in `config/paths_local.php`) precedence over `local_root` again, and prefixes the root only when the path does not already start with it. The regression came with the 7.2.0 `local_root` support. [PR #17954] [PR #17023] [code: app/bundles/CoreBundle/Helper/PathsHelper.php:244-263 @7.x]
- 7.2.3 was tagged on 2026-11-25 and 7.2.4 on 2026-12-09; both are merged into 7.3.0. [PR #18382] [PR #18559]
- New in 7.3.0: each Configuration section is its own page and `last_shown_tab` is removed. [PR #17776] [code: app/bundles/ConfigBundle/Config/config.php:8-15 @7.x]
- New in 7.3.0: `ConfigBuilderEvent::getParametersFromConfig()` returns `[]` for a bundle without `config.parameters`. [PR #18045]
- New in 7.3.0: new Tracking setting `aggregate_analytics` (default true, "Record aggregate analytics"). [PR #17965] [code: app/bundles/PageBundle/Config/config.php:106 @7.x]
- New in 7.3.0: OpenID Connect settings (`open_id_*`) on the User/Authentication tab; saving tests the connection, keeps stored values while OIDC is off, and deletes all OIDC links when the client URL or identifier field changes. [PR #17527] [PR #18162] [code: app/bundles/UserBundle/EventListener/ConfigSubscriber.php:68-187 @7.x]
- New in 7.3.0: the Privacy Centre tab (`privacyconfig`) with `gravatar_enabled` (default false). [PR #17781] [code: app/bundles/CoreBundle/EventListener/ConfigPrivacySubscriber.php:21-34 @7.x]
- New in 7.3.0: Form setting `form_track_submitters` ("Track submitters on form submission", default true). The installer writes `false` on a new install, so new installs do not track Form submitters and upgraded installs still do. [PR #17908] [code: app/bundles/FormBundle/Config/config.php:150 @7.x] [code: app/bundles/InstallBundle/Install/InstallService.php:514-525 @7.x]
- New in 7.3.0: Tracking settings `track_asset_downloads` ("Track asset downloads", the starting value of each new Asset's own option) and `track_link_clicks` ("Track link clicks"), both default true. [PR #17983] [PR #17987] [PR #17995] [code: app/bundles/PageBundle/Config/config.php:107-108 @7.x] [code: app/bundles/PageBundle/Form/Type/ConfigTrackingPageType.php:80-100 @7.x]
- New in 7.3.0: parameter `marketplace_media_url` (no UI), the base URL for Marketplace package banners. [PR #18483] [code: app/bundles/MarketplaceBundle/Config/config.php:44 @7.x]
- New in 7.3.0: short choice lists on the Configuration pages render as segmented controls (`SegmentedControlType`) instead of select boxes: `email_frequency_time`, `successful_submit_action`, `events_orderby_dir`, `peak_interaction_timer_cache_timeout` and `peak_interaction_timer_fetch_interactions_from`. Field names and stored values are unchanged. [PR #18293] [code: app/bundles/EmailBundle/Form/Type/ConfigType.php:483-497 @7.x] [code: app/bundles/FormBundle/Form/Type/ConfigFormType.php:91-105 @7.x]
- 7.3.0 was tagged on 2026-12-09; `app/release_metadata.json` says 7.3.0, stable, with the same PHP and database minimums. [code: app/release_metadata.json:2-8 @7.x] [PR #18557]

Full history with reasons is in `pr-history.md`.

## 8.x delta: 8.x (snapshot pinned in SOURCES.md), not released
- `ConfigEvents` is deleted. Subscribe to `ConfigBuilderEvent::class` (now `final`), `ConfigPreSaveEvent::class` and `ConfigPostSaveEvent::class`. The old names were `mautic.config_on_generate`, `mautic.config_pre_save` and `mautic.config_post_save`. [PR #17625] [PR #17654]
- The `mautic.config.model.sysinfo` alias is removed, and `SysinfoModel::getLogTail(int)` is typed. [code: app/bundles/ConfigBundle/Model/SysinfoModel.php:121 @8.x] [code: UPGRADE-8.0.md:328 @8.x] [PR #17625]
- For code that must run on both 7.x and 8.x, register both keys and guard the 7.x constant:
  ```php
  $events = [ConfigBuilderEvent::class => ['onConfigGenerate', 0]];
  if (defined('Mautic\ConfigBundle\ConfigEvents::CONFIG_ON_GENERATE')) {
      $events[\Mautic\ConfigBundle\ConfigEvents::CONFIG_ON_GENERATE] = ['onConfigGenerate', 0];
  }
  ```
  On 7.x the pre/post-save handlers receive `ConfigEvent`, so type-hint loosely or guard with `class_exists()`. [PR #17625]
- `config.php` no longer reads the `services` group (including `models` and `menus`); plugins keep `parameters` and `routes` in `config.php`. Core bundle routes move to `#[Route]` attributes. [PR #17470] [PR #17169]
- `cache_adapter` must be a class name, because the `mautic.cache.adapter.*` service ids are removed; the default is `FilesystemTagAwareAdapter::class`. [code: UPGRADE-8.0.md:273 @8.x] [code: app/bundles/CacheBundle/Config/config.php:16 @8.x]
- The Redis Sentinel session handler is removed, so configs that reference it break. [PR #17050]
- SAML moves from `javer/sp-bundle` to `lightsaml2/sp-bundle`; the SAML settings are intended to be unchanged. [PR #17370]
- Platform: PHP minimum 8.4 [PR #16993], Symfony 8.1 [PR #17392], Doctrine ORM 3.7 / DBAL 4.4 [PR #17361]. The MySQL 8.4.0 and MariaDB 10.11.0 minimums are unchanged. [code: app/release_metadata.json @8.x]
- `app/release_metadata.json@8.x` still says version 7.2.2 with minimum PHP 8.4.0; treat 8.x as unreleased. [code: app/release_metadata.json:2-4 @8.x]
- 7.2.2 is merged into 8.x [PR #18036], and 7.x was merged into 8.x on 2026-11-17 up to commit `0b906d06a0` [PR #18236]. The 7.3.0 settings merged by then are therefore on 8.x: `validate_unsubscribe_emails` [PR #16870], `gravatar_enabled` [PR #17781], `aggregate_analytics` [PR #17965] and the `open_id_*` settings [PR #17527]. [code: app/bundles/EmailBundle/Config/config.php:108 @8.x] [code: app/bundles/CoreBundle/Config/config.php:185 @8.x] [code: app/bundles/PageBundle/Config/config.php:52 @8.x] [code: app/bundles/UserBundle/Config/config.php:88-90 @8.x]
- `ConfigBuilderEvent::getParametersFromConfig()` returns `[]` for a bundle with no parameters on 8.x too, as on 7.x. On 8.x it caches the bundle list in an instance property (`$allBundles`), not in a function-level static, so the cache no longer outlives the event object. [code: app/bundles/ConfigBundle/Event/ConfigBuilderEvent.php:93-100 @8.x] [PR #18045] [PR #18334]
- Part of 8.x but not on the 8.x snapshot yet (forward merge pending; 7.x was last merged into 8.x on 2026-11-17, and the Project Lead confirmed on 2026-12-10 that all 7.3 work will be ported): `form_track_submitters`, `track_asset_downloads`, `track_link_clicks`, `marketplace_media_url`, the installer writing `form_track_submitters = false`, and the 7.2.3 and 7.2.4 fixes for the API path boundary, monitored-inbox `%` passwords, unreadable plugin directories and explicit path roots. [code: app/bundles/FormBundle/Config/config.php @8.x] [code: app/bundles/PageBundle/Config/config.php:52 @8.x] [code: app/config/security.php:177 @8.x] [code: app/bundles/CoreBundle/Helper/PathsHelper.php:249 @8.x]
- 8.x test runs can be parallel (paratest): when `TEST_TOKEN` and `MAUTIC_LOCAL_CONFIG_FILE` are both set, `ParameterLoader` uses that file as the local config, so each worker has its own local.php. Without `TEST_TOKEN` the variable is ignored, so a normal install cannot be redirected. [PR #18432] [code: app/bundles/CoreBundle/Loader/ParameterLoader.php:129-137 @8.x]
- The 8.0 user docs settings page documents the per-section Configuration pages, "Require email validation for unsubscribe", the Privacy Centre, "Record aggregate analytics" and the OpenID Connect settings, as the 7.3 docs branch does; since 2026-12-04 it no longer has a Social settings section. It does not document "Track asset downloads". [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/configuration/settings.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/configuration/settings.rst#unsubscribe-settings]

The list of pull requests in 7.3.0: see [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
