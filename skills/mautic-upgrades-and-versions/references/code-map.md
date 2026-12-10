# Code map: update system, release metadata, migrations wiring, upgrade notes (7.x)

All paths relative to the repository root at the 7.x snapshot (release 7.3.0) unless marked @8.x. The updater classes below are unchanged between 7.2.2 and 7.3.0 [code: git diff --stat 7.2.2 7.3.0 -- app/bundles/CoreBundle/Update app/bundles/CoreBundle/Helper/UpdateHelper.php app/bundles/CoreBundle/Helper/Update app/bundles/CoreBundle/Release @7.x].

## Updater (CLI)

| Concern | Path | Notes |
|---|---|---|
| Apply command | `app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php` | `mautic:update:apply` `--force`, `--update-package`/`-p`, `--finish`; `composer_updates` guard :84-88; hard `exit()` :92-99 [code: app/bundles/CoreBundle/Command/ApplyUpdatesCommand.php @7.x] |
| Find command | `app/bundles/CoreBundle/Command/FindUpdatesCommand.php` | `mautic:update:find`; always returns 0 [code: app/bundles/CoreBundle/Command/FindUpdatesCommand.php @7.x] |
| Step provider | `app/bundles/CoreBundle/Update/StepProvider.php` | Collects `mautic.update_step` services; splits initial/final by `shouldExecuteInFinalStage()`; sorts by `getOrder()` [code: app/bundles/CoreBundle/Update/StepProvider.php:22-60 @7.x] |
| Step interface | `app/bundles/CoreBundle/Update/Step/StepInterface.php` | `getOrder(): int`, `shouldExecuteInFinalStage(): bool`, `execute(ProgressBar, InputInterface, OutputInterface): void` [code: app/bundles/CoreBundle/Update/Step/StepInterface.php @7.x]; 8.x adds native return types [code: UPGRADE-8.0.md @8.x] |
| Steps | `app/bundles/CoreBundle/Update/Step/{PreUpdateChecksStep(0),InstallNewFilesStep(10),RemoveDeletedFilesStep(20),DeleteCacheStep(30),UpdateTranslationsStep(40),UpdateSchemaStep(50),FinalizeUpdateStep(60)}.php` | Tags at `app/bundles/CoreBundle/Config/services.php:243-265` [code: app/bundles/CoreBundle/Config/services.php:243-265 @7.x] |
| Update helper | `app/bundles/CoreBundle/Helper/UpdateHelper.php` | `fetchData($overrideCache)`, `fetchPackage($url)`, `runPreUpdateChecks()`, stats POST; cache file `lastUpdateCheck.txt` [code: app/bundles/CoreBundle/Helper/UpdateHelper.php @7.x] |
| GitHub release parsing | `app/bundles/CoreBundle/Helper/Update/Github/{ReleaseParser,Release}.php` | First compatible release; `update.zip` asset [code: app/bundles/CoreBundle/Helper/Update/Github/ReleaseParser.php:25-86 @7.x] |
| Pre-update checks | `app/bundles/CoreBundle/Helper/PreUpdateCheckHelper.php`, `Helper/Update/PreUpdateChecks/{AbstractPreUpdateCheck,CheckPhpVersion,CheckDatabaseDriverAndVersion}.php` | Tag `mautic.update_check` (`services.php:268,271`) [code: app/bundles/CoreBundle/Helper/PreUpdateCheckHelper.php:20-27 @7.x] |
| Exceptions | `app/bundles/CoreBundle/Helper/Update/Exception/` | `UpdateFailedException`, `UpdatePackageNotFoundException` [code: app/bundles/CoreBundle/Helper/Update/Exception/ @7.x] |
| In-app notice | `app/bundles/CoreBundle/Model/NotificationModel.php:168-203` | Admin-only update notification [code: app/bundles/CoreBundle/Model/NotificationModel.php:168-203 @7.x] |
| Browser updater | `app/bundles/CoreBundle/Controller/UpdateController.php` — **removed in 7.0.0** (present through 6.0.x, with route `/s/update/schema`) | [code: git ls-tree 6.0.0 / 7.0.0] |

## Release metadata

| Concern | Path | Notes |
|---|---|---|
| Metadata file | `app/release_metadata.json` | version, stability, PHP min/max, MySQL/MariaDB min, `minimum_mautic_version`, `announcement_url` [code: app/release_metadata.json @7.x] |
| Value object | `app/bundles/CoreBundle/Release/Metadata.php` | `final readonly`; version regex `#^(\d+)\.(\d+)\.(\d+)[\. \-]?(.*+)?$#` [code: app/bundles/CoreBundle/Release/Metadata.php @7.x] |
| Reader | `app/bundles/CoreBundle/Release/ThisRelease.php` | `ThisRelease::getMetadata()` [code: app/bundles/CoreBundle/Release/ThisRelease.php @7.x] |
| Version constant | `app/AppKernel.php:41-44` | defines `MAUTIC_VERSION` [code: app/AppKernel.php @7.x] |
| Plugin min version | `app/AppKernel.php:187-193` | `MINIMUM_MAUTIC_VERSION` on plugin bundle class [code: app/AppKernel.php:187-193 @7.x] |
| Plugin discovery | `app/AppKernel.php:158-177` | scans `plugins/*/*Bundle.php`; since 7.2.3 unreadable directories are logged with `error_log()` and skipped [code: app/AppKernel.php:158-177 @7.x] [PR #18025] |
| Release workflow | `.github/workflows/release.yml:38-47` | tag must equal metadata `version`; creates a draft release, then tests a fresh install and an update from the previous version [code: .github/workflows/release.yml:38-47,99,138-139,185-186 @7.x] |
| Release asset upload | `.github/workflows/upload-release-asset.yml` | new in 7.3.0: runs on `release: published` or by hand, stable releases only, registers the release ZIP on m.mautic.org after checking the install tests passed [code: .github/workflows/upload-release-asset.yml:6-14,23-68 @7.x] [PR #18563] |
| Subtree split and GrapesJS publish | `.github/workflows/split-monorepo-in-multi-repo.yml`, `publish-grapesjs-package.yml` | push to the split repositories with a GitHub App token since 7.2.4 [code: .github/workflows/split-monorepo-in-multi-repo.yml:117 @7.x] [code: .github/workflows/publish-grapesjs-package.yml:118 @7.x] [PR #18551] [PR #18562] |
| Release notes grouping | `.github/release.yml` | label → section [code: .github/release.yml @7.x] |

## Migrations wiring (detail in mautic-architecture / mautic-contributing)

| Concern | Path | Notes |
|---|---|---|
| Doctrine migrations config | `app/config/config.php:225-236` | namespace `Mautic\Migrations`, dir `app/migrations`, template `app/migrations/Migration.template` [code: app/config/config.php @7.x] |
| Migration table name | `app/bundles/CoreBundle/Loader/EnvVars/MigrationsEnvVars.php:14` | `<db_table_prefix>migrations` [code: app/bundles/CoreBundle/Loader/EnvVars/MigrationsEnvVars.php @7.x] |
| Base classes | `app/bundles/CoreBundle/Doctrine/{AbstractMauticMigration,PreUpAssertionMigration,MigrationFactoryDecorator}.php` | prefix + container injection; skip-when-all-assertions-true [code: app/bundles/CoreBundle/Doctrine/PreUpAssertionMigration.php:26-45 @7.x] |
| Post-migrate generated columns | `app/bundles/CoreBundle/EventListener/MigrationCommandSubscriber.php:28-75` | runs on `doctrine:migrations:migrate` terminate [code: app/bundles/CoreBundle/EventListener/MigrationCommandSubscriber.php @7.x] |
| Installer marks migrations | `app/bundles/InstallBundle/Install/InstallService.php:528-547` | `sync-metadata-storage` + `version --add --all` [code: app/bundles/InstallBundle/Install/InstallService.php @7.x] |
| Plugin migrations | `Mautic\IntegrationsBundle\Migration\{Engine,AbstractMigration}` | plugin `Migrations/Version_X_Y_Z.php` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/database.rst#plugin-schema-migrations] |
| 7.3.0 migrations | `app/migrations/Version20260715144000.php`, `Version20261015121426.php`, `Version20261022064630.php`, `Version20261028145757.php`, `Version20261029120000.php`, `Version20261113100000.php`, `Version20261119000000.php` | campaign log backfill; elFinder permissions; OIDC subject ids; `assets.track_downloads`; Contact tracking preferences; `form_submission_totals` with backfill; `form_submissions.deleted_lead_id` [code: git diff --name-status 7.2.2 7.3.0 -- app/migrations @7.x] [PR #18164] [PR #17870] [PR #17527] [PR #17987] [PR #18009] [PR #17966] [PR #18232] |
| Migration unit tests | `app/bundles/CoreBundle/Tests/Unit/Doctrine/{Version20211209022550Test,Version20260616075543Test,CampaignEventLogBackfillMigrationTest}.php` | added with the 7.2.3 migration fixes and the 7.3.0 campaign log backfill [code: app/bundles/CoreBundle/Tests/Unit/Doctrine/ @7.x] [PR #17274] [PR #17907] [PR #16513] |
| 8.x-only migrations | `app/migrations/Version20260814141635.php`, `Version20261109120000.php`, `Version20261111164904.php` @8.x | drop `forms.form_type`; move OneSignal settings; drop `form_fields.lead_field` [PR #17082] [PR #18113] [PR #18158]. The last three 7.3.0 migrations are not on the 8.x snapshot yet (forward merge pending) [code: git diff --name-status 7.3.0 upstream/8.x -- app/migrations @8.x] |

## Configuration parameters

| Parameter | Default | Effect | Source |
|---|---|---|---|
| `update_stability` | `stable` | lowest stability offered (`alpha`/`beta`/`rc`/`stable`) | [code: app/bundles/CoreBundle/Config/config.php:296 @7.x] |
| `system_update_url` | `https://api.github.com/repos/mautic/mautic/releases` | release list; empty disables checks | [code: app/bundles/CoreBundle/Config/config.php:720 @7.x] |
| `stats_update_url` | `https://updates.mautic.org/stats/send` | anonymous stats; empty disables | [code: app/bundles/CoreBundle/Config/config.php:718 @7.x] |
| `install_source` | `Mautic` | sent in stats; part of instance id | [code: app/bundles/CoreBundle/Config/config.php:719 @7.x] |
| `composer_updates` | `false` | `true` makes `mautic:update:apply` refuse to run | [code: app/bundles/CoreBundle/Config/config.php:807 @7.x] |
| `translations_list_url` / `translations_fetch_url` | `https://language-packs.mautic.com/manifest.json` / `https://language-packs.mautic.com/` | language packs refreshed in step 40 | [code: app/bundles/CoreBundle/Config/config.php:716-717 @7.x] |
| `db_table_prefix` | install-time | injected into migrations as `$this->prefix` | [code: app/bundles/CoreBundle/Doctrine/MigrationFactoryDecorator.php:27-35 @7.x] |

## Extension points

| Hook | How | Source |
|---|---|---|
| Custom update step | implement `Mautic\CoreBundle\Update\Step\StepInterface`, tag `mautic.update_step`, pick an order relative to 0/10/20/30 (initial) or 40/50/60 (final) | [code: app/bundles/CoreBundle/Update/StepProvider.php:22-30 @7.x] |
| Custom pre-update check | extend `AbstractPreUpdateCheck`, return `PreUpdateCheckResult`, tag `mautic.update_check` | [code: app/bundles/CoreBundle/Helper/PreUpdateCheckHelper.php:20-27 @7.x] |
| Entity save and delete (8.x only) | subscribe to `Mautic\CoreBundle\Event\EntityPreSave` / `EntityPostSave` / `EntityPreDelete` / `EntityPostDelete` and check `getEntity()`; dispatched by the default `FormModel::dispatchEvent()` | [code: app/bundles/CoreBundle/Model/FormModel.php:393-420 @8.x] [PR #17824] |
| Plugin install/update | 7.x: `PluginEvents::ON_PLUGIN_INSTALL` / `ON_PLUGIN_UPDATE`; 8.x: `PluginInstallEvent::class` / `PluginUpdateEvent::class` | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/installation.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/installation.rst#install-and-update-events] |
| 7.x pre/post upgrade events | `CoreEvents::PRE_UPGRADE` / `POST_UPGRADE` existed but were unused; removed on 8.x with `CoreBundle\Event\UpgradeEvent` | [PR #17183] |

## Upgrade notes in the repository

| File | Covers |
|---|---|
| `UPGRADE-3.0.md`, `UPGRADE-4.0.md`, `UPGRADE-4.3.md`, `UPGRADE-5.0.md`, `UPGRADE-6.0.md`, `UPGRADE-7.0.md` | major BC breaks [code: repository root @7.x] |
| `UPGRADE-PHP-TO-TWIG-TEMPLATES.md` | template migration [code: repository root @7.x] |
| `UPGRADE-8.0.md` @8.x | 7 → 8 BC breaks (internally inconsistent; code wins) [code: UPGRADE-8.0.md @8.x] |
| `SECURITY.md`, `RELEASE_LEADS.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/BUG-REPORT.yml` | support, release leads, branch rules [code: repository root @7.x] |

## Tests

| Test | What it covers |
|---|---|
| `app/bundles/CoreBundle/Tests/Unit/Update/StepProviderTest.php` | step split and ordering |
| `app/bundles/CoreBundle/Tests/Unit/Update/Step/*Test.php` (base `AbstractStepTestCase.php`) | each step, incl. `PreUpdateChecksStepTest`, `InstallNewFilesStepTest`, `RemoveDeletedFilesStepTest`, `UpdateSchemaStepTest`, `FinalizeUpdateStepTest`, `UpdateTranslationsStepTest` |
| `app/bundles/CoreBundle/Tests/Unit/Helper/UpdateHelperTest.php` | caching (:145,181,217), stats (:253-500), disabled URL (:782), pre-update checks (:826,851) |
| `app/bundles/CoreBundle/Tests/Unit/Helper/Update/Github/ReleaseParserTest.php` | release selection (:58-122) |
| `app/bundles/CoreBundle/Tests/Unit/Helper/Update/PreUpdateChecks/{CheckPhpVersionTest,CheckDatabaseDriverAndVersionTest}.php` | platform checks |
| `app/bundles/CoreBundle/Tests/Unit/Release/MetadataTest.php` | metadata parsing |
| `app/bundles/CoreBundle/Tests/Unit/Doctrine/PreUpAssertionMigrationTest.php`, `CampaignLeadEventLogIndexMigrationTest.php`, `CampaignEventLogBackfillMigrationTest.php`, `Version20211209022550Test.php`, `Version20260616075543Test.php` | migration skip semantics; unit-testing a concrete migration, including a data backfill |
| `app/bundles/CoreBundle/Tests/{Unit,Functional}/EventListener/MigrationCommandSubscriberTest.php` | generated columns after migrate |

[code: app/bundles/CoreBundle/Tests/ @7.x]
