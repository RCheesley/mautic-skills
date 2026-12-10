# Integrations: version notes

## History (why there are two frameworks)
- IntegrationsBundle (interface-driven, with the sync engine) was introduced in the 2.15/3.x era next to the legacy PluginBundle framework, and both still ship in 7.3.0. [code: app/bundles/IntegrationsBundle/README.md:5-19 @7.x]
- `AbstractIntegration` was marked for removal in 6.0 but survives in 7.3.0. All bundled CRMs still extend it. [code: app/bundles/PluginBundle/Integration/AbstractIntegration.php:54 @7.x]
- Activity export defaults to `point.gained, form.submitted, email.read` for pre-2.11 BC. Salesforce segment-filter values stay unprefixed for the same reason. [code: plugins/MauticCrmBundle/Integration/CrmAbstractIntegration.php:178-266 @7.x] [code: plugins/MauticCrmBundle/EventListener/LeadListSubscriber.php:32-81 @7.x]

## Marketplace and Composer (4.x → 7.x)
- 4.0 introduced a read-only Marketplace. Since 4.2, install/update/remove requires the Composer setting. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/marketplace/marketplace.rst#using-the-mautic-marketplace]
- Composer install is available since Mautic 4 and is the default install/update method since 5. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/getting_started/switching_composer.rst]
- `marketplace_registry_url` replaced the older `marketplace_api_base`. [code: app/bundles/MarketplaceBundle/Service/Config.php:34-40 @7.x]
- `mautic-resource` packages (campaign ZIPs) install without Composer. [code: app/bundles/MarketplaceBundle/Service/ResourceInstaller.php:57-121 @7.x]

## 5.x / 6.x differences
### 4.4.x (last 4.x line)
- 4.4.5/4.4.6: HubSpot authenticates with a Private App access token, and the token fields can be edited. [PR #11470] [PR #11775]
- 4.4.9: Pipedrive and Citrix show deprecation notices in the config form, notification centre and CLI. [PR #12364] [PR #12367]

### 5.0
- Pipedrive (with `mautic:integration:pipedrive:fetch|push`) and MauticCitrixBundle (with `mautic:citrix:sync`) are removed. [PR #12081] [PR #12333]
- IntegrationsBundle, PluginBundle, MarketplaceBundle and plugin templates are Twig, referenced as `@Mautic<Bundle>/...`. [PR #11862] [PR #11960] [PR #11560] [PR #12139]
- Pulled values are validated against Mautic field type and length; invalid fields are skipped with a notification, and batch-completed events fire. [PR #11303]
- New extension points: `INTEGRATION_BEFORE_CONTACT_FIELD_CHANGES`/`..._COMPANY_...`, `ConfigFormNotesInterface`, `ObjectMappingRepository` locking helpers, and `--disable-activity-push`. [PR #10512] [PR #11451] [PR #11657] [PR #11255]
- The sync and `AbstractIntegration` detach entities instead of calling `EntityManager::clear()`. The CRM version of this change inverted the `getLeadData()` check, so `pushleadactivity` pushes nothing from 5.0.0 until 7.2.2. [PR #12341] [PR #12342] [PR #12361] [PR #17815]
- Each plugin `composer.json` requires `mautic/core-lib` of the same major. [PR #11593]
- S3 accepts a custom endpoint for S3-compatible storage. [PR #11693]
- Dynamics fetches the plural `Contacts` object from 5.0.4. [PR #13208]

### 5.1 and 5.2
- One-way "to integration" fields are never cleared by a pull. [PR #11251]
- `mautic:integrations:cleanup` deletes orphan change rows. [PR #13340]
- Sync changes are attributed to the integration; same-batch duplicates reuse one Contact; `--mautic-object-id` limits the push to the named objects. [PR #13426] [PR #13435] [PR #13454]
- OAuth2 tokens can carry a default expiry, and `ConfigAuthUrlEvent` can rewrite the auth URL. [PR #13429] [PR #13434]
- Salesforce pulls DNC for new opted-out records and ignores an opt-out that was ticked then unticked (with "Use latest updated Do Not Contact record"). [PR #13411] [PR #13444]
- ConnectWise uses a Client ID instead of the appcookie credential. [PR #13408]
- 5.2: Salesforce drops a deleted SF field from the mapping and keeps syncing; logged Authorization headers are `[REDACTED]`; plugin migrations skip the commit after DDL. [PR #13406] [PR #14277] [PR #14440]

### 6.0
- An empty value for a required Mautic field skips a new object, or that field of an existing object, instead of aborting the sync. [PR #14666]
- `MauticFactory::getDatabase()` and `FieldModel::getUniqueIdentiferFields()` are removed; plugin install/update receives the connection by DI. [PR #14418] [PR #14144]
- Froala styles and Gated Video are removed. [PR #14271] [PR #14284]
- No other 6.x-only integration difference was found in the 492 PRs read. [PR #14532] [PR #14571]

## 7.x minors
- 7.0: a `PLUGIN_IS_PUBLISHED_STATE_CHANGING` listener can veto publishing, and credential changes clear tokens. IntegrationsBundle ships a test `TestPass` for HTTP mocking. [PR #13696] [PR #15084]
- 7.1: the plugin config modal shows the plugin version. [PR #15789]
- 7.2: Clearbit, Gmail and Tag Manager move to `BasicIntegration`; IntegrationsBundle DAOs without children are `final`; IntegrationsBundle services are autowired in `services.php`; legacy mapping pagination reads POST. [PR #16586] [PR #16847] [PR #16795] [PR #16888] [PR #16781] [PR #16202]
- 7.2.2: `pushleadactivity` pushes activity again; 7.2.1 and earlier (from 5.0.0) contain the inverted check. 7.2.2 is merged into 7.x, which has the fix. [PR #17815] [code: plugins/MauticCrmBundle/Integration/CrmAbstractIntegration.php:245-254 @7.x]
- 7.2.3 (tagged 2026-11-25): the Gmail tracking pixel reads the secret through `IntegrationsHelper`, so signed Gmail requests no longer fail with an undefined `getDecryptedApiKeys()` (broken in 7.2.0 to 7.2.2). No file under IntegrationsBundle, PluginBundle, MarketplaceBundle or the CRM, enrichment, email-marketing, Gmail, Outlook, Zapier, S3 and Tag Manager plugins differs between 7.2.2 and 7.2.3; the fix is in EmailBundle. [PR #18061] [code: app/bundles/EmailBundle/Controller/PublicController.php:906-921 @7.x]
- 7.2.4 (tagged 2026-12-09): no change in this area. Its fixes cover the Point Groups toolbar, `local_root` path roots and Symfony 7.4 dependency updates; no file under `app/bundles/{IntegrationsBundle,PluginBundle,MarketplaceBundle}` or `plugins/` differs between 7.2.3 and 7.2.4. [PR #18461] [PR #17954] [PR #18394]
- 7.3.0 (tagged 2026-12-09) contains every 7.2.3 and 7.2.4 fix. The entries below are new in 7.3.0. [code: app/release_metadata.json:2 @7.x] [PR #18061]
- 7.3.0: duplicate tag names are refused on create and rename. [PR #17341]
- 7.3.0: Outlook moves from `AbstractIntegration` to `BasicIntegration` with `ConfigSupport` and `OutlookKeysType`; the stored secret stays valid. The Gmail tracking fix is merged forward. [PR #16848] [PR #18065]
- 7.3.0: `mautic:plugins:reload` no longer fails installing a plugin with entities when a schema-listener table such as `messenger_messages` already exists. [PR #17977]
- 7.3.0: Marketplace type filter (Plugin, Theme, Campaign), a Type column, Markdown descriptions and richer package metadata. [PR #17764]
- 7.3.0: the Plugins page is a grid of shared logo cards with an "Enabled" or "Disabled" tag on each Integration, replacing the greyscale logo for disabled Integrations; the plugin filter runs in the browser and shows a message when nothing matches. The bundled plugin logo files were replaced. [PR #18479] [code: app/bundles/PluginBundle/Resources/views/Integration/grid.html.twig:60-96 @7.x]
- 7.3.0: the Plugins page groups cards into "Enabled integrations" and "Other plugins". A valid Apply in either config modal now returns `name` and `enabled`, and the card moves between sections without a reload. [PR #18480] [code: app/bundles/PluginBundle/Controller/PluginController.php:364 @7.x] [code: app/bundles/IntegrationsBundle/Controller/ConfigController.php:235 @7.x]
- 7.3.0: Marketplace package details open with a lead-space header (type tag, title, banner). New parameter `marketplace_media_url` and optional registry field `banner_url`; a type that is not plugin, theme or resource is labelled "Other". [PR #18483] [code: app/bundles/MarketplaceBundle/Service/Config.php:46-61 @7.x] [code: app/bundles/MarketplaceBundle/Resources/views/Package/detail.html.twig:122-137 @7.x]
- 7.2 deprecates the aliases `mautic.integrations.sync.service` and `mautic.integrations.subscriber.controller` in favour of FQCN services. [code: app/bundles/IntegrationsBundle/Config/services.php:91-94 @7.x]
- 7.2 deprecates the Clearbit alias `mautic.plugin.clearbit.lookup_helper`. [code: plugins/MauticClearbitBundle/Config/services.php:24-25 @7.x]
- In 7.2 the devdocs still name string service ids (`mautic.integrations.helper`, `mautic.integrations.auth_provider.api_key`...). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_integrations/integrations_authentication.rst]

## 8.x delta (8.x snapshot pinned in SOURCES.md; unreleased)
- `IntegrationEvents` is removed (23 constants), and listeners subscribe by event class. New concrete classes: `InternalContactFieldChangesEvent`, `InternalCompanyFieldChangesEvent`, `InternalContactFullReportBuildEvent`, `InternalCompanyFullReportBuildEvent`, `IntegrationToMauticSyncCompletedEvent`, `MauticToIntegrationSyncCompletedEvent`, `ConfigBeforeSaveEvent` and `ConfigAfterSaveEvent`. `InternalContactEvent`, `InternalCompanyEvent`, `CompletedSyncIterationEvent` and `ConfigSaveEvent` become abstract. [PR #17160] [PR #17654] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_integrations/integrations_sync.rst#sync-events]
- `PluginEvents`: 12 constants are converted to class dispatch. `PLUGIN_ON_INTEGRATION_REQUEST`/`RESPONSE` are removed. Responses now arrive in the new `PluginIntegrationResponseEvent`, so a listener type-hinting the request event for responses gets a `TypeError`. [PR #17162] [PR #17625] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]
- `plugin.leadpush`: `ON_CAMPAIGN_TRIGGER_ACTION` is replaced by `ON_CAMPAIGN_BATCH_ACTION` with `PendingEvent`. [PR #17162]
- `AbstractIntegration`:
  - The 2nd constructor argument is `CacheProviderInterface`.
  - `getCache()` returns a PSR-16 cache.
  - `makeRequest()`/`prepareRequest()` take `array $parameters`.
  - About 18 methods gain `array` return types.
  - `IntegrationEntityModel::logDataSync()` is removed.
  - `AbstractSsoFormIntegration` and `AbstractSsoServiceIntegration` are both removed (no core or bundled integration extended them). The SSO hook is unchanged (`sso_service`/`sso_form` features, `/s/sso_login/{integration}`, `PreAuthenticationEvent`/`FormAuthenticationEvent`); `AuthenticationEvent` types integrations as `UnifiedIntegrationInterface`. A plugin still on `AbstractIntegration` must reproduce the overrides UPGRADE-8.0.md lists. [PR #18118] [code: UPGRADE-8.0.md:507 @8.x]
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]
- IntegrationsBundle API:
  - `DefaultConfigFormTrait` is removed.
  - `MappingManualDAO` takes object mappings in its constructor, and `addObjectMapping()` is private.
  - `ConfigurationTrait::getIntegrationConfiguration()` throws `LogicException` when unset.
  - `FieldHelper` takes `FieldList`.
  - The OAuth credential interfaces `Oauth1aThreeLegged\CredentialsInterface` and `Oauth2ThreeLegged\Credentials\{AccessToken,RefreshToken,State}Interface` are removed.
  - The exceptions `IntegrationMappingException` and `InvalidProviderException` are removed.
  [PR #17184] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_integrations/integrations_sync.rst]
- The service ids `mautic.integrations.helper*` are removed; use FQCNs. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_integrations/integrations_authentication.rst]
- Bundled plugins:
  - Clearbit is removed (service sunset). [PR #17785]
  - `ConnectwiseIntegration`, `HubspotIntegration`, `SalesforceIntegration` and `VtigerIntegration` are `final`, and `CrmAbstractIntegration` gains array return types.
  - `HubspotApi::createLead()` validates email itself.
  - The dead route `mautic_integration_companies` is removed. [PR #17231]
  - Mailchimp, Constant Contact and iContact (`MauticEmailMarketingBundle`) move to the IntegrationsBundle: each extends `BasicIntegration` and implements the new `PushContactInterface` (`getPushContactConfigFormName()`, `pushContact(Lead, array)`); `EmailAbstractIntegration` and the `Api\*Api` classes are replaced by `Client\{Mailchimp,ConstantContact,Icontact}Client`. [PR #18139] [code: app/bundles/IntegrationsBundle/Integration/Interfaces/PushContactInterface.php:15-29 @8.x] [code: plugins/MauticEmailMarketingBundle/Integration/MailchimpIntegration.php:19 @8.x] [code: UPGRADE-8.0.md:509-517 @8.x]
  - The "Push contact to integration" form, campaign and point actions also list IntegrationsBundle integrations that implement `PushContactInterface` and offer the `push_lead` feature; unpublished integrations are skipped. [PR #18139] [code: UPGRADE-8.0.md:791 @8.x]
  - Outlook extends `BasicIntegration` with its own `ConfigSupport` and `OutlookKeysType` (only the alias `mautic.integration.outlook`), as in 7.3.0. [PR #18135] [code: plugins/MauticOutlookBundle/Integration/OutlookIntegration.php:10 @8.x]
  - OneSignal (core NotificationBundle) extends `BasicIntegration`; its feature settings move under `featureSettings['integration']` by migration. [PR #18113] [code: app/bundles/NotificationBundle/Integration/OneSignalIntegration.php:10 @8.x] [code: UPGRADE-8.0.md:780-790 @8.x]
  - `MauticSocialBundle` (Facebook, Twitter/X, Instagram, Foursquare, Social Monitoring) is removed. [PR #17473] [code: UPGRADE-8.0.md "Social media integrations" @8.x]
  - `FullContact_Base` becomes abstract.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]
- Contact lifecycle listeners move to the generic entity events (8.x delta since the previous snapshot): IntegrationsBundle `LeadSubscriber` (change tracking on save, cleanup on delete at priority 255), PluginBundle `LeadSubscriber` (`integration_entity` cleanup and `lead-error` reset) and the FullContact auto-lookup now receive `Mautic\CoreBundle\Event\EntityPostSave`, `EntityPreDelete` or `EntityPostDelete` and return early unless `getEntity()` is a `Lead`. Company listeners keep `CompanyPostSaveEvent`, `CompanyPreDeleteEvent` and `CompanyPostDeleteEvent`. A plugin that subscribed to `LeadPostSaveEvent` to follow the same saves must switch. [PR #18416] [code: app/bundles/IntegrationsBundle/EventListener/LeadSubscriber.php:46-53,98-114 @8.x] [code: app/bundles/PluginBundle/EventListener/LeadSubscriber.php:26-37,54-65 @8.x] [code: UPGRADE-8.0.md:756-765 @8.x]
- `AbstractIntegration::getMauticLead()` and its overrides in `CrmAbstractIntegration` and `HubspotIntegration` type `$data` as `array|string` (an object now throws) and return `?Lead`; `prepareFieldsForSync()` types `$object` as `array|string|null`, `CrmAbstractIntegration::limitString()` types `$value`, and `SalesforceApi::getCampaignMembers()` types `$modifiedSince` as `?string`. [PR #18305] [PR #18386] [code: app/bundles/PluginBundle/Integration/AbstractIntegration.php:1651 @8.x] [code: UPGRADE-8.0.md:2029-2033 @8.x]
- Plugin routes stay in `Config/config.php` `routes`; only core moves to `#[Route]` attributes. [PR #17169] [PR #17222]
- 7.2.2 and the 7.x work up to 2026-11-16 are merged into 8.x. [PR #18036] [PR #18236] The three 7.3.0 UI changes merged to 7.x in December 2026 (Plugins card grid, grouped sections, Marketplace banner header) are part of 8.x but not on the 8.x snapshot yet (forward merge pending): the snapshot's Plugins grid still shows the single list and its `Service/Config.php` does not yet carry `marketplace_media_url`. [PR #18479] [PR #18480] [PR #18483] [code: app/bundles/PluginBundle/Resources/views/Integration/grid.html.twig:60-84 @8.x] [code: app/bundles/MarketplaceBundle/Service/Config.php:11-15 @8.x] UPGRADE-8.0.md contradicts itself about `IntegrationEvents`: one entry says the class is removed entirely, another that its constants "are kept for backwards compatibility". The code shows `IntegrationEvents.php` deleted; follow the code. [code: UPGRADE-8.0.md:102 @8.x] [code: UPGRADE-8.0.md:862 @8.x]
- Porting rule for plugins that target both 7.x and 8.x: never reference `IntegrationEvents::` unguarded; check with `defined()`/`class_exists()`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]
