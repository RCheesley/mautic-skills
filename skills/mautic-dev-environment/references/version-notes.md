# Version notes: Mautic development and test environment

## 1. History before 7.x (why things are the way they are)
| Version | What changed for dev and test setup | Source |
|---|---|---|
| 2.x → 3.0 | The console moved from `app/console` to `bin/console`, and logs from `app/logs` to `var/logs`. | [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/cron_jobs.rst] [kb: https://kb.mautic.org/article/how-to-set-up-a-staging-server-to-test-new-mautic-releases.html] |
| 4.0 | The config file moved from `app/config/local.php` to `config/local.php` (KB). The troubleshooting docs say "since 5.0", so the inputs disagree. 7.x code still reads the legacy path when the new one is missing. | [kb: https://kb.mautic.org/article/how-to-set-up-a-staging-server-to-test-new-mautic-releases.html] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/troubleshooting/troubleshooting.rst#ssh-access-is-available] [code: app/bundles/CoreBundle/Loader/ParameterLoader.php:134-137 @7.x] |
| 4.0 | Composer install became available, and it is the minimum version for switching a ZIP install to Composer. | [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#installing-with-composer] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst] |
| 4.2 → 5.0 | The browser updater was deprecated in 4.2. The docs say it was removed in 5.0. | [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_update_mautic.rst#updating-in-the-browser] |
| 5.0 | Composer became the default install and update method. | [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst] |
| 5.1 | A complex admin password became required. The DDEV default password changed from `mautic` to `Maut1cR0cks!`. | [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#install-mautic-using-ddev] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/how_to_install_mautic.rst#installing-with-command-line] |
| 3.3 | DDEV became the supported dev environment, with a first-start auto-install. | [PR #9669] |
| 4.1-4.2 | Gitpod replaced Mautibox for PR testing, and DDEV opened Mautic through `index_dev.php` by default. | [PR #10500] [PR #10986] |
| 5.0 | `index_dev.php` was removed; `.env` (prod defaults), `.env.local` and `.env.test` select the environment. Generated assets stopped being committed. Front-end libraries moved to npm, and `node_modules` stays out of builds. | [PR #12206] [PR #11865] [PR #12373] [PR #12356] |
| 5.1 | DDEV runs in dev mode via `.ddev/.env.local.dist`, takes its project name from the folder, and declares `upload_dirs`. `remove-git-submodules` was removed. | [PR #13295] [PR #13293] [PR #13545] [PR #12816] |
| 5.2 | The repo ships `.ddev/config.yaml`, post-start hooks fix CRLF line endings, PHP 8.3 was added and the minimum rose to PHP 8.1. | [PR #14207] [PR #13813] [PR #13958] [PR #13972] |
| 6.0 | Update packages list vendor files removed since the minimum version. `.devcontainer` exists alongside Gitpod, and 6.0.5 excludes it from builds. CI tests PHP 8.1 to 8.3. | [PR #14683] [PR #15374] [code: .devcontainer/devcontainer.json @6.0.0] [code: .github/workflows/tests.yml:24-25 @6.0.0] |
| 5.x (KB Ubuntu guide) | PHP 8.1, Node 20, `recommended-project:^5`. This is outdated for 7.x versions, but the Composer approach still holds. | [kb: https://kb.mautic.org/article/how-to-install-mautic-5-on-ubuntu-22-04-with-ssl-and-node-js-20.html] |

## 2. 7.x (authoritative: 7.x snapshot, release 7.3.0, tagged 2026-12-09)
- The platform is PHP 8.2.0–8.5.99, MySQL 8.4.0 or later, or MariaDB 10.11.0 or later. The minimum version you can upgrade from is 5.0.0. [code: app/release_metadata.json:4-9 @7.x]
- Symfony is `~7.4.0`, Doctrine ORM `^2.14` and DBAL `<3.8`. [code: app/composer.json:18-116 @7.x]
- The UI uses `twbs/bootstrap` 5.3.8 (new in 7.3.0; 7.2.x releases ship `bootstrap-sass` 3.4.1) [PR #17767], compiled by `symfonycasts/sass-bundle` and served by Symfony AssetMapper through `importmap.php`. Webpack builds only CKEditor 5. [code: app/composer.json:113 @7.x] [code: importmap.php:3-12 @7.x] [code: webpack.config.js:28-37 @7.x]
- DDEV runs PHP 8.5, MariaDB 10.11 and Node 24. [code: .ddev/config.yaml:1-24 @7.x]
- Dev tool binaries are in `bin/` (`bin/phpunit`, `bin/phpstan`, `bin/rector`, `bin/codecept`). Code style uses php-cs-fixer plus ECS. Tests run on PHPUnit 11.5. [code: composer.json:28-54 @7.x] [code: composer.json:171-176 @7.x]
- `composer install` builds the GrapesJS assets without failing on errors, through `build/gjs_build.php`. [code: build/gjs_build.php:1-13 @7.x]
- 7.0: MySQL 8.4+ and MariaDB 10.11+ (DDEV moved to MariaDB 10.11), Symfony minor-locked to `~7.4.0`, Node 24 in DDEV from 7.0.1, and update zips carry generated pictograms from 7.0.1. [PR #14836] [PR #15705] [PR #15828] [PR #15841]
- 7.1: DDEV runs in UTC, Guzzle is minor-locked, the release upload is stable-only and remote, and templates point to Codespaces from 7.1.1. Gitpod is still present at 7.1.0. [PR #15650] [PR #15737] [PR #15938] [PR #15704] [PR #16032] [code: .gitpod.yml @7.1.0]
- 7.2.0: Gitpod removed, Codespaces prebuilds and a Codespaces `post-checkout` hook, grouped lock-only Dependabot with scaffold-lock sync, Actions pinned to SHAs, `js-cookie` and `doctrine/annotations` removed. [PR #16310] [PR #16309] [PR #16405] [PR #16219] [PR #16234] [PR #16227] [PR #16161] [PR #16178]
- 7.2.1 and 7.2.2: runtime libraries such as DomCrawler moved to `require`, vendor exclusions dropped from `build/exclude_files.txt`, the release checks `Crawler.php`, and `package_devhead.php` was deleted. 7.2.2 (released 2026-10-26) is merged into 7.x, so all of this is in the 7.x head. [PR #17265] [PR #17592] [PR #17616] [PR #17832] [code: build/exclude_files.txt @7.x] [code: .github/workflows/release.yml:71 @7.x]
- 7.2.2 also publishes the GrapesJS plugin with prebuilt assets on each tag, so Composer installs get a working builder [PR #17831], and `mautic:assets:generate` rebuilds a stale `media/css/libraries.css` [PR #17597]. [code: .github/workflows/publish-grapesjs-package.yml @7.x] [code: app/bundles/CoreBundle/Command/GenerateProductionAssetsCommand.php:80-84 @7.x]
- 7.2.3 (tagged 2026-11-25): core-lib conflicts with `symfony/error-handler <7.4.19` [PR #18053] [code: app/composer.json:117-120 @7.x]; no other change to DDEV, build or dependency constraints. [code: composer.json:28-54 @7.2.3]
- 7.2.4 (tagged 2026-12-09): `composer.lock` moves the Symfony 7.4 components to v7.4.24 and Twig to 3.31.1 [PR #18394] [code: composer.lock @7.2.4]; the subtree split and the GrapesJS package publish push with a Mautic CI GitHub App token instead of the expired `ACCESS_TOKEN` [PR #18551] [PR #18562] [code: .github/workflows/split-monorepo-in-multi-repo.yml:106-132 @7.x]. 7.2.3 and 7.2.4 are merged into 7.3.0. [PR #18382] [PR #18559]
- 7.3.0 (tagged 2026-12-09; `release_metadata.json` says 7.3.0, stable [code: app/release_metadata.json:2-3 @7.x]): Bootstrap 5.3.8 [PR #17767]; Chart.js `^4.6.1` [PR #17917] [code: package.json:53 @7.x]; new runtime packages `dicebear/core`, `dicebear/styles` for generated user avatars [PR #17862], `jumbojett/openid-connect-php` and `league/commonmark` [code: app/composer.json:32-61 @7.x]; dev tools bumped and `rector/type-perfect` dropped [PR #17846]; Rector runs in parallel with a 300 s timeout [code: rector.php:11 @7.x]; `DESIGN.md` added with an `AGENTS.md` design gate [PR #17879]; Symfony 7.4 components locked at v7.4.24 [PR #18397]; new installs get `form_track_submitters` false from the installer's final step [PR #17908] [code: app/bundles/InstallBundle/Install/InstallService.php:514-526 @7.x]; the m.mautic.org asset upload moved to `upload-release-asset.yml` [PR #18563]. Platform requirements, DDEV versions and the root `require-dev` constraints are the same as in 7.2.x. [code: app/release_metadata.json:4-9 @7.x] [code: .ddev/config.yaml:1-24 @7.x]

## 3. 8.x delta: 8.x (snapshot pinned in SOURCES.md), unreleased
| Item | 7.x | 8.x | Source |
|---|---|---|---|
| PHP minimum | 8.2 | 8.4 (max 8.5.99) | [code: app/release_metadata.json @8.x] [PR #16993] |
| Symfony | `~7.4.0` | `~8.1.0` | [code: app/composer.json @8.x] [PR #17392] |
| Doctrine ORM / DBAL | `^2.14` / `^3.6 <3.8` | `^3.7` / `^4.4` | [code: app/composer.json @8.x] [PR #17361] |
| PHPUnit | `^11.5` | `^13.0` | [code: composer.json @8.x] [PR #17004] |
| Tool binaries | `bin/*` | `vendor/bin/*` (composer scripts updated) | [code: composer.json @8.x] [PR #17164] |
| Code style | php-cs-fixer + ECS | ECS only; `.php-cs-fixer.php` deleted; pre-commit runs `vendor/bin/ecs` | [PR #17280] [PR #17362] |
| Test finals | — | `dg/bypass-finals` enabled in `app/tests/bootstrap.php` | [PR #17366] |
| Bootstrap | `twbs/bootstrap` 5.3.8 (new in 7.3.0 [PR #17767]; 7.2.x ships `bootstrap-sass` 3.4.1) | `twbs/bootstrap` 5.3.8 plus the BS3 compatibility layer (`1.bootstrap-compatibility.js`, `_bootstrap-3-compatibility.scss`), from the 7.x merge; the 7.3 devdocs say Mautic 8 removes the layer | [code: app/composer.json:114 @8.x] [PR #18236] |
| DB minimums | MySQL 8.4 / MariaDB 10.11 | unchanged | [code: app/release_metadata.json @8.x] |
| Version string | 7.3.0 | `release_metadata.json` still says 7.2.2 (minimum PHP 8.4.0); treat 8.x as unreleased dev | [code: app/release_metadata.json:2-4 @8.x] |
| Rector | `dev-main` | `^2.9.3`; `app/middlewares` added to the Rector paths | [code: composer.json:46 @8.x] [code: rector.php:10-15 @8.x] [PR #18361] [PR #18457] [PR #18367] |
| Parallel tests | — | `brianium/paratest ^7.8` in `require-dev`; CI runs the suite with `vendor/bin/paratest` and a serial `non-parallel` group; `composer test` still runs plain PHPUnit | [code: composer.json:29,196 @8.x] [code: .github/workflows/tests.yml:120-123 @8.x] [PR #18432] |
| Agent files | `AGENTS.md`, `DESIGN.md`, `.agents/skills/mautic-dev/` | same files, from the 7.x merge; AGENTS.md still says "Platform Requirements (Mautic 7.0)", PHP 8.2+ | [code: AGENTS.md:112-114 @8.x] [PR #18236] |

Consequences for a dev environment on 8.x:
- DDEV's PHP 8.5 already meets the 8.4 minimum; `.ddev/config.yaml` is identical on 7.x and 8.x. [code: .ddev/config.yaml:3 @8.x]
- Commands documented as `bin/phpunit` or `bin/phpstan` become `vendor/bin/phpunit` and `vendor/bin/phpstan`. `composer test` and `composer phpstan` keep working because the scripts were updated. [PR #17164]
- `composer cs` and `composer fixcs` run `vendor/bin/ecs check` and `vendor/bin/ecs check --fix`, because php-cs-fixer is gone. [code: composer.json:200-201 @8.x] [PR #17280]
- The 7.2.1 and 7.2.2 packaging fixes (runtime DomCrawler, no vendor paths in `build/exclude_files.txt`, no `package_devhead.php`) are on 8.x, because 7.2.2 is merged into 8.x. [PR #18036]
- 7.2.3, 7.2.4 and 7.3.0 are part of 8.x but not on the 8.x snapshot yet (forward merge pending; none of the three tags is an ancestor of the 8.x head, and the last forward merge was [PR #18236]), so the `symfony/error-handler` conflict, the GitHub App token workflows and `upload-release-asset.yml` arrive with that merge. The 8.x bug-report template already lists "7.3.x series" first and marks 7.2.x "(not supported)". [code: app/composer.json:114-120 @8.x] [code: .github/ISSUE_TEMPLATE/BUG-REPORT.yml:27-28 @8.x] [PR #18565]
- The developer-environment devdocs pages are unchanged in the 8.0 branch, so they say nothing about PHP 8.4. [devdocs: https://github.com/mautic/developer-documentation-new/tree/8.0/docs]

The list of pull requests in 7.3.0: see [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
