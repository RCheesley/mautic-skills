# Plugin development — test patterns

## 1. Where plugin tests run
- Core's PHPUnit config includes `plugins/*Bundle/Tests` in the test suite and excludes test/config/translation/view directories from coverage [code: app/phpunit.xml.dist:23-35,53 @7.x].
- A plugin living in core's `plugins/` directory is therefore run by the normal core test command; a standalone plugin repository installs Mautic in CI and runs PHPUnit with `KERNEL_CLASS=AppTestKernel`, `KERNEL_DIR=app` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/continuous_integration.rst#adding-the-phpunit-xml-file].
- CI should install Mautic (`mautic:install --force http://localhost`) and the plugin (`mautic:plugins:install`) before tests; `PLUGIN_DIR` matches `extra.install-directory-name` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/continuous_integration.rst].
- Quick wiring check after container-affecting changes: `rm -rf var/cache && bin/console` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/update_m4_to_m5.rst#autowiring].

## 2. Base classes
| Base | Use for | Source |
|---|---|---|
| `PHPUnit\Framework\TestCase` | permission classes, subscribers with mocked events, helpers | [code: plugins/MauticTagManagerBundle/Tests/Unit/Security/Permissions/TagManagerPermissionsTest.php:11 @7.x] |
| `Mautic\CoreBundle\Test\MauticMysqlTestCase` | routes, controllers, repositories, commands (`$this->client`, `$this->em`, `testSymfonyCommand()`) | [code: plugins/MauticFocusBundle/Tests/Controller/FocusControllerTest.php:16 @7.x] [code: app/bundles/CoreBundle/Test/MauticMysqlTestCase.php:17 @7.x] |
| `Mautic\CoreBundle\Test\AbstractMauticTestCase` | kernel without DB reset (extends Symfony `WebTestCase`) | [code: app/bundles/CoreBundle/Test/AbstractMauticTestCase.php:30 @7.x] |
| `Symfony\Bundle\FrameworkBundle\Test\KernelTestCase` | container wiring checks | [code: app/bundles/PluginBundle/Tests/ConfigFormTest.php @7.x] |

## 3. Representative tests to copy
1. `app/bundles/PluginBundle/Tests/Helper/ReloadHelperTest.php` — `testDisableMissingPlugins`, `testEnableFoundPlugins`, `testUpdatePlugins`, `testInstallPlugins`; uses `PluginBundleBaseStub` [code: app/bundles/PluginBundle/Tests/Helper/ReloadHelperTest.php:17-160 @7.x].
2. `app/bundles/PluginBundle/Tests/Controller/PluginControllerTest.php` — runs `mautic:plugins:install` then reads `/s/plugins/info/MauticFocusBundle` [code: app/bundles/PluginBundle/Tests/Controller/PluginControllerTest.php:138-140 @7.x].
2a. `app/bundles/PluginBundle/Tests/Functional/Command/ReloadCommandFunctionalTest.php` — `testFirstReloadInstallsPluginWhenMessengerTableExists`: a first reload of an entity plugin succeeds when `messenger_messages` already exists (new in 7.3.0) [code: app/bundles/PluginBundle/Tests/Functional/Command/ReloadCommandFunctionalTest.php:37 @7.x] [PR #17977].
2b. `app/bundles/CoreBundle/Tests/Unit/AppKernelTest.php` — `testUnreadablePluginDirectoryDoesNotPreventBundleRegistration` and `testUnreadablePluginRootDoesNotPreventBundleRegistration`: an unreadable plugin directory or `plugins/` root is skipped and the other bundles still register (7.2.3, 7.3.0) [code: app/bundles/CoreBundle/Tests/Unit/AppKernelTest.php:64,99 @7.x] [PR #18025].
2c. `app/bundles/PluginBundle/Tests/Controller/PluginControllerTest.php` — `testManagePluginsRendersEnabledIntegrationsInTheirOwnSection`, `testApplyingValidConfigReturnsSavedIntegrationState`, `testApplyingInvalidConfigDoesNotReturnIntegrationState`: the Plugins page sections and the `name`/`enabled` state returned by a valid Apply (new in 7.3.0) [code: app/bundles/PluginBundle/Tests/Controller/PluginControllerTest.php:14,80,109 @7.x] [PR #18480].
3. `plugins/MauticTagManagerBundle/Tests/Unit/Security/Permissions/TagManagerPermissionsTest.php` — `testBuildFormMethodAddsStandardFormFields` [code: plugins/MauticTagManagerBundle/Tests/Unit/Security/Permissions/TagManagerPermissionsTest.php:30 @7.x].
4. `plugins/MauticFocusBundle/Tests/Controller/FocusControllerTest.php` — index/new pages return 200 [code: plugins/MauticFocusBundle/Tests/Controller/FocusControllerTest.php:18-34 @7.x].
5. `app/bundles/CoreBundle/Tests/Unit/DependencyInjection/Builder/BundleMetadataBuilderTest.php` — expected plugin metadata shape [code: app/bundles/CoreBundle/Tests/Unit/DependencyInjection/Builder/BundleMetadataBuilderTest.php:59-82 @7.x].
6. `app/bundles/SmsBundle/Tests/DependencyInjection/Compiler/SmsTransportPassTest.php` — tagged service collection [code: app/bundles/SmsBundle/Tests/DependencyInjection/Compiler/SmsTransportPassTest.php @7.x].

## 4. What a good plugin regression test asserts
- Route + permission: a User with the permission gets 200; a User without gets 403; anonymous `main` access redirects to login [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:219-247 @7.x].
- Extension registration: after dispatching the builder event the plugin's key is present (`CampaignBuilderEvent::getActions()`, `FormBuilderEvent`, `ReportBuilderEvent`) [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#registering-campaign-events].
- Action execution: every `LeadEventLog` passed to a `PendingEvent` ends up in `getSuccessful()` or `getFailures()` [code: app/bundles/CampaignBundle/Event/PendingEvent.php:217-225 @7.x].
- Subscriber keys: `getSubscribedEvents()` contains the 8.x class key (and the 7.x constant when defined) [code: UPGRADE-8.0.md:823 @8.x]. Core dropped these assertions for its own listeners before moving them to `#[AsEventListener]` [PR #18003].
- Migration idempotence: `isApplicable()` true before, `up()` SQL valid, `isApplicable()` false after; no core test covers the engine [code: app/bundles/IntegrationsBundle/Migration/AbstractMigration.php:23-45 @7.x].
- Install/update: after bumping `version`, `mautic:plugins:reload` reports the plugin as updated and the `plugins.version` column changes [code: app/bundles/PluginBundle/Helper/ReloadHelper.php:67-95 @7.x].

## 5. Skeletons
Unit test for a permission class (pattern from TagManager) [code: plugins/MauticTagManagerBundle/Tests/Unit/Security/Permissions/TagManagerPermissionsTest.php:11-30 @7.x]:
```php
final class HelloWorldPermissionsTest extends \PHPUnit\Framework\TestCase
{
    public function testNameAndLevels(): void
    {
        $permissions = new HelloWorldPermissions([]);        // 7.x signature; 8.x: new HelloWorldPermissions()
        $this->assertSame('helloWorld', $permissions->getName());
        $this->assertTrue($permissions->isSupported('worlds', 'view'));
    }
}
```

Subscriber registration test (works on 7.x and 8.x):
```php
public function testRegistersCampaignAction(): void
{
    $event = new CampaignBuilderEvent($this->createMock(TranslatorInterface::class));
    (new CampaignSubscriber())->onBuild($event);
    $this->assertArrayHasKey('helloworld.say_hello', $event->getActions());
    $this->assertArrayHasKey(CampaignBuilderEvent::class, CampaignSubscriber::getSubscribedEvents());
}
```
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#registering-campaign-events] [code: UPGRADE-8.0.md:491 @8.x]

Functional route test:
```php
final class WorldControllerFunctionalTest extends MauticMysqlTestCase
{
    public function testIndexLoadsForAdmin(): void
    {
        $this->client->request('GET', '/s/hello');
        $this->assertResponseIsSuccessful();
    }
}
```
[code: plugins/MauticFocusBundle/Tests/Controller/FocusControllerTest.php:16-26 @7.x]

Migration test (no core precedent — build schema with the DBAL schema manager):
```php
public function testMigrationIsIdempotent(): void
{
    $migration = new Version_1_0_1($this->em, MAUTIC_TABLE_PREFIX);
    $this->assertTrue($migration->shouldExecute());
    $migration->execute();
    $this->assertFalse($migration->shouldExecute());
}
```
[code: app/bundles/IntegrationsBundle/Migration/AbstractMigration.php:17-45 @7.x]

## 6. Fixtures and data
- Create entities in the test with `$this->em->persist()`/`flush()`; `MauticMysqlTestCase` wraps each test in a transaction and rolls it back, or resets the database when `$useCleanupRollback` is false or the rollback cannot be used [code: app/bundles/CoreBundle/Test/MauticMysqlTestCase.php:24-30,60-90 @7.x].
- `MauticMysqlTestCase` installs the `LeadFieldData`, role and user fixtures; `LoadLeadData` lives in `LeadBundle/DataFixtures/ORM` [code: app/bundles/CoreBundle/Test/MauticMysqlTestCase.php:227 @7.x] [code: app/bundles/LeadBundle/DataFixtures/ORM/LoadLeadData.php @7.x].

## 7. 8.x testing changes
- PHPUnit 13; about 2,500 core classes are `final`, so mocking them needs `DG\BypassFinals` enabled in a plugin bootstrap, as core's own `app/tests/bootstrap.php` does [code: composer.json:34,45 @8.x] [code: app/tests/bootstrap.php:5-14 @8.x] [code: grep of app/bundles and plugins for final class, 2471 of 2738 non-test classes @8.x]. Core's bootstrap excludes `vendor/` and the Rector and PHPStan rule fixtures from `BypassFinals`, because rewriting them breaks DBAL query building and the fixtures' expected output [PR #18429]. Whether core forbids test doubles of `Request`/`InputBag`/`Router` was not re-checked [unverified].
- Tests asserting on `getSubscribedEvents()` must expect class keys [code: UPGRADE-8.0.md:823 @8.x]. To unit-test a listener that uses `#[AsEventListener]`, register it on a dispatcher with `Mautic\CoreBundle\Test\AttributeEventListenerRegistrar::register($dispatcher, $listener)`, because no container runs `RegisterListenersPass` [code: app/bundles/CoreBundle/Test/AttributeEventListenerRegistrar.php:10-16 @8.x] [PR #18004].
- `AbstractMauticTestCase::getService()` is a typed replacement for `static::getContainer()->get()` [code: app/bundles/CoreBundle/Test/AbstractMauticTestCase.php:161 @8.x] [PR #18221].
- A plugin test that built a lifecycle event such as `new CampaignPostSaveEvent($campaign)` or `new LeadPostSaveEvent($lead)` to call a listener must build the generic event instead, for example `new EntityPostSave($entity, $isNew)`, and should also assert that the listener ignores an entity of another class [code: app/bundles/CoreBundle/Event/AbstractEntityEvent.php:11-15 @8.x] [code: UPGRADE-8.0.md:524-546 @8.x] [PR #17824].
- Core runs its PHPUnit suite in parallel with `brianium/paratest` on 8.x [code: composer.json:29 @8.x] [PR #18432].
- For deeper testing conventions see mautic-testing.

## 8. Regression tests worth adding
Rows from the regression catalogue in [pr-history.md](pr-history.md) with no matching test found by a grep of the 7.x PluginBundle, IntegrationsBundle, MarketplaceBundle and CoreBundle `Tests` directories.

| Behaviour to pin | PR | Suggested home |
|---|---|---|
| Updating a plugin without an `Entity` directory succeeds and `PluginUpdateEvent::getMetadata()` is `null` | [PR #15951] | `ReloadHelperTest` |
| A plugin whose stored version is empty and whose config now has one is updated and its migrations run | [PR #13423] | `ReloadHelperTest` |
| The migration engine does not commit after DDL implicitly committed the transaction | [PR #14440] | new `Migration\Engine` functional test |
| `mautic:plugins:reload` installs an entity plugin without "No active transaction" | [PR #13249] | `ReloadCommandFunctionalTest` |
| `makeRequest()` `curl_options` keep their `CURLOPT_*` keys and override defaults | [PR #5022] | `AbstractIntegration` unit test |
| `INTEGRATION_CONFIG_BEFORE_SAVE` listeners see the submitted values | [PR #9886] | IntegrationsBundle config controller test |
| `INTEGRATION_CONFIG_ON_GENERATE_AUTH_URL` can rewrite the OAuth2 authorisation URL | [PR #13434] | IntegrationsBundle auth unit test |
| Config form templates resolve for a bundle not prefixed `Mautic` | [PR #8564] | IntegrationsBundle config controller test |
