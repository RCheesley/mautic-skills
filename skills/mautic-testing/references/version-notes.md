# Mautic testing: version notes

## 5.x and 6.x
Differences found in the merged PRs (588 dev-tooling-testing PRs; detail in pr-history.md):
- PHPUnit 9.6 on the 5.2 and 6.0 lines, bumped to 9.6.34 for CVE-2026-24765 [PR #15816] [PR #15817].
- `composer test` uses `-d memory_limit=1G` at 5.0.0 and 2G at 6.0.0 [code: composer.json:134 @5.0.0] [code: composer.json:152 @6.0.0].
- PHPStan is already at level 6 at 5.0.0 and 6.0.0 [code: phpstan.neon:6 @5.0.0] [code: phpstan.neon:6 @6.0.0].
- `MAUTIC_TABLE_PREFIX` defines in tests are removed by the php-cs-fixer rule `Mautic/no_table_prefix_definition_in_tests` [PR #11622] [code: .php-cs-fixer.php:39-42 @5.0.0] [code: .php-cs-fixer.php:47 @6.0.0].
- 5.0: separate-process detector, rollback verification, UTC in `phpunit.xml.dist`, PHPStan Symfony/PHPUnit extensions, single Rector dry-run, lock-sync check, merge-queue trigger [PR #12137] [PR #12138] [PR #12788] [PR #11970] [PR #13024] [PR #12473] [PR #12129].
- 5.1: private-service replacement through `TestContainer`, `symfony/phpunit-bridge`, `zend.assertions=1` in CI, PHPStan cache in `var/phpstan-cache`, fixture password `Maut1cR0cks!` [PR #13797] [PR #13150] [PR #13338] [PR #13302] [PR #13105].
- 5.2: Codeception E2E suite, `composer e2e-test` and the E2E CI job; PHP 8.0 dropped and 8.3 added; `afterRollback()` (5.2.2) [PR #13884] [PR #14079] [PR #14086] [PR #13972] [PR #13958] [PR #14482].
- 6.0: CI crosses PHP 8.1, 8.2, 8.3 with MySQL and MariaDB [code: .github/workflows/tests.yml:24-25 @6.0.0]; the 10x E2E flakiness workflow and JSON validation arrive [PR #14318] [PR #14622].

The KB's Gitpod-based PR-testing flow and
its admin/mautic login come from older setups; current DDEV and test fixtures use `Maut1cR0cks!`
[kb: https://kb.mautic.org/article/how-do-i-test-bug-fixes-and-new-features-in-mautic.html]
[code: app/bundles/UserBundle/DataFixtures/ORM/LoadUserData.php:24-49 @7.x]. The minimum version that 7.2.1 upgrades
from is 5.0.0 [code: app/release_metadata.json @7.x].

## 7.x (snapshot: release 7.3.0, tagged 2026-12-09)
- PHP `~8.2` (composer platform 8.2.0); release metadata allows PHP 8.2.0-8.5.99, MySQL >= 8.4.0, MariaDB >= 10.11.0 [code: app/composer.json:16 @7.x] [code: composer.json:214-216 @7.x] [code: app/release_metadata.json @7.x].
- PHPUnit 11.5 (locked 11.5.57), schema 10.5 config; Codeception 5.3.7; PHPStan 2.3.2 at level 6; Rector `dev-main`; php-cs-fixer 3.95 plus ECS 13; Symfony 7.4 [code: composer.json:28-54 @7.x] [code: composer.lock @7.x].
- DDEV runs PHP 8.5 with MariaDB 10.11 while CI's minimum cell is PHP 8.2; check behaviour that differs between PHP versions [code: .ddev/config.yaml:1-24 @7.x] [code: .github/workflows/tests.yml:22-32 @7.x].
- CI matrix: PHP 8.2 x (MySQL 8.4, MariaDB 10.11), PHP 8.5 x (MySQL 9.2, MariaDB 11.4) [code: .github/workflows/tests.yml:22-32 @7.x].
- Twig is patched so `IntegrationTestCase` data providers are static for PHPUnit 11 [code: composer.json:232-236 @7.x].
- 7.0: MySQL 8.4+/MariaDB 10.11+ in CI and DDEV; PHPUnit 10.5 runs without deprecations on PHP 8.4 [PR #14836] [PR #15280] [PR #15814].
- 7.1: `mautic:phpunit:config <N>` and deterministic E2E selectors [PR #15628] [PR #15937].
- 7.2.0: PHPUnit 11.5; custom PHPStan and Rector rules move to `utils/`; `NoTablePrefixDefinitionInTestsRule` replaces the CS fixer; baseline cut to about 14.1k lines; the baseline-change job and PR coverage removed, label-triggered coverage added; api-library CI; Actions pinned to SHAs; `EnvHelper` for E2E [PR #16891] [PR #16583] [PR #16578] [PR #16500] [PR #16581] [PR #16646] [PR #16697] [PR #16532] [PR #16227] [PR #16729].
- 7.2.2 (released 2026-10-26, merged into 7.x): the release workflow checks DomCrawler is in the package [PR #17616] [code: .github/workflows/release.yml:71 @7.x]; `symfony/dom-crawler` moved from the root `require-dev` to the core-lib `require` [PR #17592] [code: app/composer.json:79 @7.x]; tags publish the GrapesJS plugin with prebuilt assets to its split repository [PR #17831] [code: .github/workflows/publish-grapesjs-package.yml @7.x].
- 7.2.3 (tagged 2026-11-25, merged into 7.3.0 [PR #18382]): `AbstractMauticTestCase` stops calling `restore_exception_handler()` and core-lib conflicts with `symfony/error-handler <7.4.19` [PR #18053] [code: app/composer.json:117-120 @7.x]; three undefined-property baseline entries are removed by fixing the code [PR #18084] [PR #18085] [PR #18086]; CodeRabbit gets E2E review rules [PR #18063]; new E2E coverage for table sorting and the campaign builder tooltip [PR #18095] [PR #18119].
- 7.2.4 (tagged 2026-12-09, merged into 7.3.0 [PR #18559]): no change to test tooling or its constraints; the lock file moves the Symfony 7.4 components to v7.4.24 [PR #18394], and new PHPUnit tests come with its two product fixes [PR #17954] [PR #18461].
- 7.3.0 (tagged 2026-12-09): dev dependencies bumped, `rector/type-perfect` dropped in favour of type-coverage 2.5's `type_perfect` options, the `declare` coverage floor removed and all `symplify` rule sets switched off [PR #17846] [code: phpstan.neon:14-44 @7.x]; Rector runs in parallel with a 300 s timeout [code: rector.php:11 @7.x]; SonarCloud references removed [PR #17923]; `AGENTS.md` gains "Test Rules" [PR #17955]; CodeRabbit gets E2E review rules [PR #18064] and reviews the value of added tests [PR #18463] [code: .coderabbit.yaml:164-174,199-208 @7.x]; `AcceptanceTester::login()` gains `reuseSessionSnapshot` [PR #17830]; `DbHelper::deleteFromDatabase()` and `FocusTrackingCest` with its `tests/_data/focus-tracking.html` page are added [PR #18057] [PR #18109] [code: tests/_support/Helper/DbHelper.php:39-47 @7.x]; `ContactPage::$clearSearch` points at the new search field's clear button instead of `#btn-filter` [PR #17916] [code: tests/_support/Page/Acceptance/ContactPage.php:101 @7.x]; Rector skips `StringReturnTypeFromStrictStringReturnsRector` for `IpLookupHelper` [PR #17982] [code: rector.php:75-78 @7.x]. The tool constraints and locked tool versions are the same as at the previous snapshot [code: composer.json:28-54 @7.x].

## 8.x delta: 8.x (snapshot pinned in SOURCES.md), unreleased
| Item | 7.x | 8.x | Source |
|---|---|---|---|
| PHPUnit | ^11.5 | ^13.0 (via 12) | [code: composer.json @8.x] [PR #17004] [PR #17019] [PR #17063] [PR #17163] |
| PHP minimum | 8.2 | 8.4 | [code: app/composer.json @8.x] [PR #16993] |
| Symfony | ~7.4.0 | ~8.1.0 | [code: app/composer.json @8.x] [PR #17392] |
| Doctrine ORM / DBAL | 2.x / 3.x | ^3.7 / ^4.4 | [code: app/composer.json @8.x] [PR #17361] |
| data-fixtures / fixtures-bundle | ^1.6.6 / ^3.4.4 | ^2.2 / ^4.3 | [code: app/composer.json @8.x] [PR #17353] |
| Codeception | ^5.1 | ^5.3.5 | [code: composer.json @8.x] |
| PHPStan | level 6 | still level 6; baseline down to 6,782 lines (1,130 entries); 42 custom rule classes, the newest `EntityEventListenerMustCheckInstanceofRule` [PR #17824] and `NativeMixedTypeForMixedParamDocblockRule` [PR #18133]; rules incl. `NoServiceGetterRule`, `NoServiceInEventConstructorRule`, `NoLoadMetadataMethodRule` (static `loadMetadata()` forbidden), model single-param typing | [code: phpstan.neon:7,360,378,387 @8.x] [code: phpstan-baseline.neon @8.x] [PR #18142] [PR #17631] [PR #17766] [PR #17799] [PR #17365] [PR #17238] [PR #17640] |
| Rector | `dev-main`; `rector/type-perfect` dropped in 7.3.0 [PR #17846] | `^2.9.3`, paths `app/bundles`, `plugins` and `app/middlewares`, `withPhpSets(php84: true)`, `symfonyCodeQuality`, parallel with a 300 s timeout; the one-off `LoadMetadata*ToDoctrineAttributeRector` and `RequestGetToParameterBagsRector` rules were used and then deleted, leaving six custom rules in `utils/rector/src/` | [code: composer.json:46 @8.x] [code: rector.php:9-26 @8.x] [PR #17190] [PR #17498] [PR #17309] [PR #17324] [PR #18140] [PR #18361] [PR #18367] [PR #18457] |
| Parallel PHPUnit | not used in CI (`mautic:phpunit:config` only writes split suites) | `brianium/paratest ^7.8`; CI runs `vendor/bin/paratest -p"$(nproc)" --runner=WrapperRunner --bootstrap app/paratest_bootstrap.php ... --exclude-group non-parallel`, then plain PHPUnit with `--group non-parallel`; the coverage run stays serial. Each worker gets database `<DB_NAME>_<TEST_TOKEN>`, `var/cache/test_<token>/test`, `var/logs/test_<token>` and `config/local_test_<token>.php`, and `config_test.php` gives each worker its own cache prefix and import directory. Three test classes carry `#[Group('non-parallel')]` | [code: composer.json:29 @8.x] [code: .github/workflows/tests.yml:117-124 @8.x] [code: app/paratest_bootstrap.php:26-65 @8.x] [code: app/config/config_test.php:24-32 @8.x] [code: app/bundles/LeadBundle/Tests/Command/SegmentStressTest.php:14 @8.x] [PR #18432] |
| Database reset per test | `$useCleanupRollback = false` on the class | also `#[ResetDatabase]` on a single test method; the reset SQL runs on the open DBAL connection instead of a `mysql` process | [code: app/bundles/CoreBundle/Test/Attribute/ResetDatabase.php:7-14 @8.x] [code: app/bundles/CoreBundle/Test/MauticMysqlTestCase.php:45-47,223-229 @8.x] [PR #18338] [PR #18312] |
| Coding standard | php-cs-fixer + ECS | ECS only; `.php-cs-fixer.php` deleted; pre-commit runs `vendor/bin/ecs` | [PR #17280] [PR #17362] |
| Tool paths | `bin/phpunit`, `bin/phpstan`, ... | `vendor/bin/*` | [code: composer.json @8.x] [PR #17164] |
| Mocking finals | not possible | `dg/bypass-finals ^1.11` enabled in `app/tests/bootstrap.php` | [code: composer.json @8.x] [PR #17366] |
| Test helpers | `AbstractMauticTestCase::getService()` untyped | `getService(string $serviceId): object` with a conditional return type for common service ids; `ReflectionHelper::getAttributeListeners()` returns a class's `#[AsEventListener]` bindings as sorted `[event, method, priority]` triples | [code: app/bundles/CoreBundle/Test/AbstractMauticTestCase.php:161-164 @8.x] [code: app/bundles/CoreBundle/Test/ReflectionHelper.php:17-30 @8.x] [PR #18221] |
| Removed test helpers | present | `CoreBundle\Test\DoctrineExtensions\TablePrefix`, `Tests\Twig\TwigIntegrationTestTrait`, Codeception `FunctionalTester`/functional suite | [PR #17182] [PR #17183] [PR #17184] [PR #17185] [PR #17241] [PR #17696] [PR #17033] |

Consequences for tests on 8.x:
- Do not create test doubles of `Request`, `InputBag` or `Router`; they are final in Symfony 8 [PR #17392].
- Most events are dispatched by class name; assertions on `getSubscribedEvents()` keys and listener registrations must use event classes. Some constants still exist but are never dispatched, so a listener keyed on them loads but never fires [PR #17625].
- Most core subscribers no longer implement `EventSubscriberInterface`; their methods carry `#[AsEventListener]`, so a test that calls `getSubscribedEvents()` on them fails. Assert the wiring with `ReflectionHelper::getAttributeListeners()` instead. Listeners at equal priority now run in method-declaration order [code: UPGRADE-8.0.md "Changed code" @8.x] [code: app/bundles/CoreBundle/Test/ReflectionHelper.php:17-30 @8.x] [PR #17988].
- Entity mappings are `#[ORM\*]` attributes, not static `loadMetadata()`; a test entity or fixture that maps itself with `loadMetadata()` fails PHPStan [code: phpstan.neon:360 @8.x] [PR #17532] [PR #18142].
- Validators throw `UnexpectedTypeException` when given a foreign constraint, so a validator unit test must pass the matching constraint [PR #18093].
- A PHPStan rule enforces single-argument `dispatch()` [PR #17625].
- Event constructors may not receive services [PR #17640].
- Several models, repositories and events are `final`; prefer interfaces over mocks of concrete classes [PR #17536].
- `Request::get()` is removed; use `query`, `request` or `attributes` bags in code and tests [PR #17309] [PR #17347].
- The PHPStan level is unchanged; type-coverage thresholds are being raised PR by PR [PR #17766] [PR #17775].
- 8.x test-speed work since the previous snapshot: many classes moved from full database resets and separate processes to transaction rollback, real `sleep()` calls were removed, and PHPUnit mock notices were fixed [PR #18323] [PR #18333] [PR #18334] [PR #18421] [PR #18318] [PR #18446].
- 7.2.3, 7.2.4 and 7.3.0 are part of 8.x but not on the 8.x snapshot yet (forward merge pending; none of the tags is an ancestor of the 8.x head): the removal of the `restore_exception_handler()` override, `FocusTrackingCest`, `CampaignChosenTooltipCest` and the CodeRabbit test-value rule arrive with that merge, and the snapshot still shows the override [code: app/bundles/CoreBundle/Test/AbstractMauticTestCase.php:116 @8.x] [code: tests/acceptance/ @8.x].
- 7.2.2 is merged into 8.x [PR #18036], and 7.x was merged into 8.x on 2026-11-17 up to commit `0b906d06a0` [PR #18236], bringing `.agents/skills/mautic-dev/`, the AGENTS.md "Test Rules" section and the CodeRabbit E2E rules to 8.x [code: AGENTS.md:95 @8.x]. 7.x PRs merged after that point (for example [PR #17830], the Bootstrap 5 JS API and `reuseSessionSnapshot`) are not on the 8.x snapshot yet (forward merge pending).

To keep a test working on 7.x and 8.x, subscribe by event class and, where needed, both keys guarded with `defined()`;
see mautic-upgrades-and-versions for the full porting list [code: UPGRADE-8.0.md @8.x].
