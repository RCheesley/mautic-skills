# Integrations: what the official docs say (7.2, with 8.0 changes)

All six developer pages under `plugin_integrations/` carry the banner "requires a major update... potentially inaccurate", and five of them are orphan pages. Prefer the code where they disagree. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations.html]

## Terminology
- "Plugin" = the Mautic package; "Integration" = the configured connection/class. Both are capitalised. [docs: https://docs.mautic.org/en/7.2/plugins/plugin_resources.html]
- Config tabs are named "Enabled/Auth", "Features" and "Contact Field Mapping". The buttons are "Install/Upgrade Plugins", "Save & Close", "Authorize"/"Reauthorize" and "Push Contact to Integration". [docs: https://docs.mautic.org/en/7.2/plugins/hubspot.html#configure-the-hubspot-crm-plugin]
- Dev-doc sync terms are "Sync Engine", "sync report", "sync order", "sync judge", "mapping manual" and "sync data exchange". [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_sync.html]
- The MailChimp docs call a MailChimp list a "Segment"; do not confuse it with a Mautic Segment. [docs: https://docs.mautic.org/en/7.2/plugins/mailchimp.html#configure-the-plugin]

## User procedures
- **Install plugins**: Settings > Plugins > Install/Upgrade Plugins. If a new third-party plugin is missing, clear the cache and click again. [docs: https://docs.mautic.org/en/7.2/plugins/plugin_resources.html#install-plugins]
- **A coloured icon means active.** [docs: https://docs.mautic.org/en/7.2/plugins/amazon.html#setting-up-s3-in-mautic] This is right for 7.2.x only; see "Known doc errors" for 7.3.0.
- **Test an Integration**:
  1. Build a Form with `email` and `firstname`.
  2. Add the action Push Contact to Integration.
  3. Submit the public Form.
  4. Check the remote system.
  If `firstname` is missing, check the Form's "Save result" option and the field mapping. [docs: https://docs.mautic.org/en/7.2/plugins/plugin_resources.html#how-to-test-an-integration]
- **Field mapping**: you only need to map the fields you want pushed. [docs: https://docs.mautic.org/en/7.2/plugins/plugin_resources.html#field-mapping]
- **HubSpot**:
  1. Create a private app token and paste it into "HubSpot API key".
  2. Set Features.
  3. Save & Close, then reopen to map fields.
  4. Activate.
  5. Add the cron `mautic:integration:fetchleads --integration=Hubspot --fetch-all`.
  [docs: https://docs.mautic.org/en/7.2/plugins/hubspot.html#configure-the-hubspot-crm-plugin]
- **MailChimp**: enter the username and API key, choose the list, save, reopen and map fields. The options are push, double opt-in and welcome Email. [docs: https://docs.mautic.org/en/7.2/plugins/mailchimp.html]
- **Zoho**:
  1. Set both accounts to English.
  2. Create a Server Based Application with callback `https://<mautic>/plugins/integrations/authcallback/Zoho`.
  3. Pick the data centre.
  4. Authorize.
  5. Set Features ("Update blank values", objects).
  6. Add a cron job.
  [docs: https://docs.mautic.org/en/7.2/plugins/zoho_crm.html]
- **Vtiger**: enable the Contacts module in Vtiger Cloud. The URL is the base URL for Cloud, or the base URL plus `/webservice.php` for Open Source. [docs: https://docs.mautic.org/en/7.2/plugins/vtiger.html#authenticate-the-vtiger-plugin]
- **Clearbit**: needs a public URL (it does not work on localhost) and an API key. The lookup runs from Contact/Company toolbar buttons. [docs: https://docs.mautic.org/en/7.2/plugins/clearbit.html]
- **Salesforce**: the page only links to the KB. ConnectWise, FullContact, iContact, Dynamics, Outlook, Pipedrive, SugarCRM, Twitter and Zapier pages are title only. [docs: https://docs.mautic.org/en/7.2/plugins/salesforce.html] [docs: https://docs.mautic.org/en/7.2/plugins/connectwise.html]

## Developer docs (IntegrationsBundle)
- Register a class tagged `mautic.basic_integration` that implements `BasicInterface` (usually by extending `BasicIntegration`). The `NAME` must contain only letters. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations.html#registering-the-integration]
- Config: `ConfigFormInterface` (+ `DefaultConfigFormTrait`). Auth-tab values are encrypted, while Features-tab values are not. `FEATURE_SYNC='sync'` and `FEATURE_PUSH_ACTIVITY='push_activity'`. `ConfigFormNotesInterface` returns `Note` objects of `TYPE_INFO`/`TYPE_WARNING`. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_configuration.html] [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_configuration_form_notes.html]
- Auth providers:
  - API key, as a parameter or a header.
  - Basic.
  - OAuth1a two-legged; three-legged is not implemented.
  - OAuth2 three-legged (`code`, `refresh_token`) and two-legged (`client_credentials`, `password`), using the kamermans middleware.
  - `TokenPersistenceFactory` stores `access_token`, `refresh_token` and `expires_at` encrypted.
  - `IntegrationTokenFactory(['extra_key'])` keeps extra token values.
  [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_authentication.html]
- Three-legged callback: route `mautic_integration_public_callback` (parameter `integration`). [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_authentication.html#oauth2-three-legged]
- Builder: `BuilderInterface::isSupported()` for `email`/`page`. It decides which Themes are listed. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_builder.html]
- Sync:
  - Tag `mautic.sync_integration` and implement `SyncInterface` (mapping manual + sync data exchange).
  - Run `mautic:integrations:sync HelloWorld --start-datetime=... --end-datetime=...`.
  - The engine calls `getSyncReport()` repeatedly until a report is empty.
  - The Integration must report back created ids and any conversions or deletions.
  - First-time sync handling is up to the Integration.
  [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_sync.html]

## Marketplace docs
- The Marketplace is reached from the Settings cog. It is read-only since 4.0. Since 4.2, install/update/remove needs "Update Mautic through Composer" = Yes. [docs: https://docs.mautic.org/en/7.2/marketplace/marketplace.html#using-the-mautic-marketplace] [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#update-settings]
- It is not compatible with ZIP installs. [docs: https://docs.mautic.org/en/7.2/getting_started/switching_composer.html]
- It does not verify Mautic version compatibility. Column sorting is not available. Ratings and reviews are managed on the public Marketplace website. [docs: https://docs.mautic.org/en/7.2/marketplace/marketplace.html]
- CLI: `mautic:marketplace:list -p 1 -l 15 -f <filter>`. [docs: https://docs.mautic.org/en/7.2/marketplace/marketplace.html#list-plugins]
- Listing requirements:
  - `composer.json` with `type: mautic-plugin`.
  - `extra.install-directory-name` equal to the bundle namespace (typos can crash Mautic).
  - `require.php`, `require.ext-*` and `require.mautic/core-lib`.
  - No `mautic/composer-plugin` dependency.
  - Publish on Packagist.
  [devdocs: https://devdocs.mautic.org/en/7.2/marketplace/listing.html]
- Allowlist: the core team must allowlist each plugin. Apply via mau.tc/marketplace-allowlist; the list is github.com/mautic/marketplace-allowlist. [devdocs: https://devdocs.mautic.org/en/7.2/marketplace/allowlist_what_and_why.html]
- Best practices: a README, GitHub issues, tagged releases with changelogs, CI, and semver starting at 1.0. [devdocs: https://devdocs.mautic.org/en/7.2/marketplace/best_practices.html]
- New in 7.3 (7.3 docs branch): the Marketplace page describes Plugins, Themes and Campaigns with a Type column, a **Quick filters** Type option that writes `type:mautic-plugin`, `type:mautic-theme` or `type:mautic-resource` into the search box (one type at a time; the search survives paging and a visit to a package), an Overview tab with the Markdown description, optional "Expected outcomes" and the CLI install command (not for Campaign packages), and a Details tab with author-supplied metadata (supported Mautic versions, languages, industry, price, support and funding links). It says the supported versions come from the author and must be verified. This matches the code of [PR #17764]. [docs: github.com/mautic/user-documentation/blob/7.3/docs/marketplace/marketplace.rst]
- The 7.3 docs branch (snapshot 2026-12-04) does not yet describe the 7.3.0 package banner header or the "Other" type label, and no docs page lists the `marketplace_*` parameters, including the new `marketplace_media_url`. The Marketplace and plugin pages did not change on the 7.2 or 7.3 docs branches between the two snapshots. [PR #18483] [docs: github.com/mautic/user-documentation/blob/7.3/docs/marketplace/marketplace.rst] Open docs PRs replace only the package detail screenshots for the new header, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1263, open] (7.3) [docs PR: mautic/user-documentation#1264, open] (8.0). The draft PRs that describe the header text [docs PR: mautic/user-documentation#1279, open, draft] (7.3) [docs PR: mautic/user-documentation#1280, open, draft] (8.0) [docs PR: mautic/user-documentation#1281, open, draft] (7.3) [docs PR: mautic/user-documentation#1282, open, draft] (8.0) document clickable type and version tags and a Description section from core PRs #18528 and #18529, which are not merged; the 7.3.0 header has one read-only type tag and no version tag [code: app/bundles/MarketplaceBundle/Resources/views/Package/detail.html.twig:122-133 @7.x]. No open docs PR covers the "Other" label or the `marketplace_*` parameters.

## Knowledge base
- Salesforce setup: create a Connected App with the "Access and manage your data (API)" and "refresh_token, offline_access" scopes, enter the consumer key and secret, authorise, then map the required SF Lead and Contact fields to Mautic Email, Last Name and Company. Only the Enterprise, Unlimited, Developer and Performance editions have the API. [kb: https://kb.mautic.org/article/how-to-integrate-mautic-with-salesforce.html]
- The article's activity options: a custom `mautic_timeline` object with seven named fields (reportable in SF), or a URL field mapped to "Contact's timeline link" (Mautic → SF; SF users need Mautic logins to open it). It says blank required SF fields are pushed as `Unknown`, which matches the placeholder rule in pr-history.md section 2.4. It also says republishing pushes activity for the last 7 days, and that "8-10 minutes" is the sync interval. Both depend on the cron set-up and are unverified against the code. [kb: https://kb.mautic.org/article/how-to-integrate-mautic-with-salesforce.html] [PR #4718]

## 8.0 doc changes
- The sync page gains "Sync events" (six event classes) and the removal of `IntegrationEvents`, with a constant → class map. [devdocs: https://devdocs.mautic.org/en/8.0/plugin_integrations/integrations_sync.html#sync-events]
- The authentication page drops string service ids in favour of FQCNs. [devdocs: https://devdocs.mautic.org/en/8.0/plugin_integrations/integrations_authentication.html]
- The feature constants become `public const string`. [devdocs: https://devdocs.mautic.org/en/8.0/plugin_integrations/integrations_configuration.html#configformfeaturesinterface]
- User plugin pages: the 8.0 branch deletes the Social login page and the title-only Twitter page, following the removal of the Social bundle. The other plugin pages are unchanged in 8.0. [PR #17473] [docs: https://docs.mautic.org/en/8.0/plugins/plugin_resources.html] [docs: github.com/mautic/user-documentation/blob/7.2/docs/plugins/social_login.rst] The 8.0 branch still has the Clearbit page although 8.x removes the plugin; an open docs PR deletes it, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1048, open] (8.0) [PR #17785] [docs: github.com/mautic/user-documentation/blob/8.0/docs/plugins/clearbit.rst].
- The 8.0 plugin event-listener page now subscribes to `EntityPostSave` and `EntityPostDelete` with an `instanceof Lead` guard instead of `LeadPostSaveEvent` and `LeadPostDeleteEvent`, and says `LEAD_POST_SAVE` and `LEAD_POST_DELETE` survive only as webhook event type identifiers. This matches the 8.x IntegrationsBundle and PluginBundle listeners. [PR #18416] [devdocs: https://devdocs.mautic.org/en/8.0/plugins/event_listeners.html] [code: app/bundles/IntegrationsBundle/EventListener/LeadSubscriber.php:46-53 @8.x]
- Open 8.0 docs PRs document the 8.x `PushContactInterface` and `FEATURE_PUSH_LEAD` for the Push Contact action [devdocs PR: mautic/developer-documentation-new#915, open] (8.0) and the new MailChimp API key setup and per-action list settings [docs PR: mautic/user-documentation#1171, open] (8.0), neither merged by 2026-12-10; the interface methods and constant in #915 match the 8.x code. [PR #18139] [code: app/bundles/IntegrationsBundle/Integration/Interfaces/PushContactInterface.php:22-29 @8.x]

## Known doc errors (code wins)
- The auth tag is documented as `mautic.auth_integration`; the code uses `mautic.authentication_integration`. [code: app/bundles/IntegrationsBundle/Helper/AuthIntegrationsHelper.php:24 @7.x] An open 8.0 docs PR corrects the tag, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#769, open] (8.0).
- The builder page text says `mautic.config_integration`; it should be `mautic.builder_integration`. [code: app/bundles/IntegrationsBundle/DependencyInjection/IntegrationsExtension.php:33 @7.x] An open 8.0 docs PR replaces the sentence, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#769, open] (8.0).
- The sync order is documented as Mautic → Integration first; the code pulls first. [code: app/bundles/IntegrationsBundle/Sync/SyncProcess/SyncProcess.php:63-70 @7.x]
- The three-legged example returns a `Response` and imports two-legged classes; the interface returns `string`. [code: app/bundles/IntegrationsBundle/Integration/Interfaces/AuthenticationInterface.php:21 @7.x] An open 8.0 docs PR fixes the example, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#769, open] (8.0).
- Several dev pages say `app/config.php`; plugins use `Config/config.php` / `Config/services.php`. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_configuration.html] An open 8.0 docs PR changes them to `Config/services.php`, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#769, open] (8.0).
- The Amazon S3 page says an active plugin's icon is "in color rather than Grayscale" on the 7.2, 7.3 and 8.0 branches. That holds for 7.2.x. In 7.3.0 the greyscale rule is gone: an enabled Integration has a green "Enabled" tag and sits under "Enabled integrations", and a valid save moves the card without the page refresh the docs ask for. Docs changes for both PRs were proposed during review but are not on any docs branch at the snapshot. [PR #18479] [PR #18480] [code: app/bundles/PluginBundle/Resources/views/Integration/grid.html.twig:63-67 @7.x] [docs: github.com/mautic/user-documentation/blob/7.3/docs/plugins/amazon.rst] [docs: https://docs.mautic.org/en/8.0/plugins/amazon.html] Open docs PRs now replace the greyscale wording with the 'Enabled' status [docs PR: mautic/user-documentation#1260, open] (7.3) [docs PR: mautic/user-documentation#1261, open] (8.0) and describe the two sections and the card move on save [docs PR: mautic/user-documentation#1277, open] (7.3) [docs PR: mautic/user-documentation#1278, open] (8.0), none merged by 2026-12-10.
- The Marketplace docs say "Packagist API". The code uses the `marketplace.mautic.org` registry API. [code: app/bundles/MarketplaceBundle/Api/Connection.php:26-53 @7.x] [devdocs: https://devdocs.mautic.org/en/7.2/marketplace/getting_started.html#marketplace-under-the-hood]
- The listing example pins `mautic/core-lib ^5.0` and PHP `>=8.0 <8.1`, which is stale for 7.x. [devdocs: https://devdocs.mautic.org/en/7.2/marketplace/listing.html]

## Gaps in the docs
- No docs for the legacy cron commands, the sync command options, the judge modes or the sync tables. No docs for which plugins use which framework. No troubleshooting for the sync engine. These are covered in references/behaviour.md. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_integrations/integrations_sync.html]
