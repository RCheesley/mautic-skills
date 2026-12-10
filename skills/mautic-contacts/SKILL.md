---
name: mautic-contacts
description: Mautic contacts, companies, custom fields, CSV import, Do Not Contact (DNC), contact identification and merging, deduplication, web tracking identity (mautic_device_id, mtc_id), UTM tags, tags, notes, frequency rules and the contact/company/field/note REST API. Use whenever a task mentions contacts, leads, visitors, anonymous contacts, companies, primary company, custom fields, unique identifiers, merge or duplicate contacts, import, doNotEmail, DNC, unsubscribe reasons, tags, UTM, owner, notes, frequency rules, contact export, /api/contacts, /api/companies, /api/fields, /api/notes, mautic:import, mautic:contacts:deduplicate, mautic:custom-field:*, LeadModel, FieldModel, CompanyModel, ContactMerger, ContactTracker, DoNotContact, LeadField, CustomFieldRepositoryTrait, LeadEvents, or touches app/bundles/LeadBundle/ outside Segment/ and LeadList*.
---
# Mautic contacts, companies and fields

## Scope
This skill covers the Contact record (code name `Lead`, table `leads`), Companies, custom fields, identification and
merging, web tracking identity, tags, UTM tags, DNC, frequency rules, notes, import, export and their REST API, all in
`app/bundles/LeadBundle/`. Segments (`Segment/`, `LeadList*`) are in mautic-segments; points actions, triggers and stages
are in mautic-points-and-stages; email unsubscribe and bounce processing is in mautic-emails.

Terms: a **Contact** is a person; a **Visitor** is an anonymous tracked contact; a **unique identifier** is a field used
to find an existing record; **DNC** (Do Not Contact) is a per-channel opt-out with a reason; a **Channel** is a medium
such as `email` or `sms`; a **Frequency rule** caps messages per channel per period.

## Expected behaviour (essentials)
Identification and tracking
- A contact is anonymous unless firstname, lastname, company, email or a social field has a value; phone and other fields do not identify. [code: app/bundles/LeadBundle/Entity/Lead.php:1189-1198 @7.x]
- `date_identified` is set once, the first time a contact stops being anonymous, and then `LEAD_IDENTIFIED` fires and the `lead_post_save_new` webhook fires; anonymous saves never fire contact webhooks. [code: app/bundles/LeadBundle/Entity/Lead.php:1444-1450 @7.x] [code: app/bundles/LeadBundle/EventListener/WebhookSubscriber.php:131-158 @7.x]
- The Contacts list hides anonymous contacts unless the search contains `is:anonymous` (= `date_identified IS NULL`). [code: app/bundles/LeadBundle/Controller/LeadController.php:192-206 @7.x]
- Logged-in Mautic users, `Blocked-Tracking` cookies, bots and console contexts are never tracked; bots get an unsaved Lead and no IP lookup. Since 7.3.0 a form submitter Mautic does not track (kiosk form, non-trackable request, or any form while `form_track_submitters` is No) is treated the same way. [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:49-60 @7.x] [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:247-275 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:430-435 @7.x] [PR #17868] [PR #17908]
- Current-contact order: `LeadGetCurrentEvent` listener, `mautic_device_id` device, legacy `mtc_id` cookie, same IP (only if `track_contact_by_ip`), new contact. [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:191-270 @7.x]
- Tracking query parameters update only published fields marked publicly updatable, and find existing contacts only through unique identifiers. [code: app/bundles/LeadBundle/Helper/ContactRequestHelper.php:97-150 @7.x]

Duplicates and merge
- Duplicate lookup uses published unique-identifier fields (email by default) combined with OR by default (`contact_unique_identifiers_operator`); the newest match wins. [code: app/bundles/LeadBundle/Config/config.php:356-357 @7.x] [code: app/bundles/LeadBundle/Entity/LeadRepository.php:252-263 @7.x]
- Unique identifiers are not DB unique constraints; duplicates exist until `mautic:contacts:deduplicate` merges them. [code: app/bundles/LeadBundle/Command/DeduplicateCommand.php:30-115 @7.x]
- In a merge the loser is deleted and its id resolves to the winner forever (merge records), including through the API. Since 7.2.3 the whole merge runs in one database transaction. [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:56-96 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:303-355 @7.x] [PR #17573]
- Merged field values come from the most recently modified contact, not from the winner; points sum, tags union, owner, stage and primary company kept unless empty. [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:137-311 @7.x]
- The loser's DNC rows, frequency rules, UTM tags and categories are not merged; SMS and push stats are not moved. A winner without a stage inherits the loser's stage since 7.2.3; up to 7.2.2 the loser's stage was dropped. [code: app/bundles/LeadBundle/Entity/Lead.php:341-348 @7.x] [code: app/bundles/SmsBundle/Entity/StatRepository.php:169 @7.x] [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:212-229 @7.x] [PR #17573]
- The winner depends on the caller: UI = viewed contact, API edit = URL contact, clickthrough = tracked contact, form = identified contact, dedupe command = newest. [code: app/bundles/LeadBundle/Controller/LeadController.php:1064 @7.x] [code: app/bundles/LeadBundle/Deduplicate/ContactDeduper.php:93-130 @7.x]

Field values
- Every write passes `addUpdatedField()`: trims strings, turns '' into null, joins arrays with `|`, records only real changes. [code: app/bundles/LeadBundle/Entity/CustomFieldEntityTrait.php:106-157 @7.x]
- A `select` value outside its option list is reset to null on every save. [code: app/bundles/LeadBundle/Model/LeadModel.php:2518-2544 @7.x]
- New contacts receive field default values for empty fields. [code: app/bundles/LeadBundle/Model/LeadModel.php:501 @7.x]
- Points are changed by atomic SQL after save; never write `points` as a plain field. [code: app/bundles/LeadBundle/Entity/LeadRepository.php:1492-1557 @7.x]

Companies
- One primary company per contact; `leads.company` mirrors its name; adding companies makes the first new one primary. [code: app/bundles/LeadBundle/Entity/CompanyLeadRepository.php:22-52 @7.x]
- Setting the contact `company` field finds or creates the company by company unique identifiers and makes it primary. [code: app/bundles/LeadBundle/Helper/IdentifyCompanyHelper.php:11-113 @7.x]
- API `companies` on a contact replaces the whole list. [code: app/bundles/LeadBundle/Model/LeadModel.php:1882-1907 @7.x]
- Deleting a company is a soft delete followed by cleanup and hard delete (immediate unless `update_company_mapping_data_in_background`); the hard delete nulls `leads.company` for every contact with that company name. [code: app/bundles/LeadBundle/EventListener/CompanySubscriber.php:61-115 @7.x]

DNC
- Reasons: 0 contactable, 1 unsubscribed, 2 bounced, 3 manual; DNC is per channel. [code: app/bundles/LeadBundle/Entity/DoNotContact.php:17-32 @7.x]
- An existing unsubscribe is overwritten only with override enabled; `DoNotContactAddEvent` enables it by default, the campaign action does not. [code: app/bundles/LeadBundle/Model/DoNotContact.php:79-140 @7.x] [code: app/bundles/LeadBundle/Event/DoNotContactAddEvent.php:15-24 @7.x]
- DNC changes save the contact, so `CHANNEL_SUBSCRIPTION_CHANGED` fires per channel. [code: app/bundles/LeadBundle/Helper/LeadChangeEventDispatcher.php:74-87 @7.x]
- API DNC add defaults to reason 3 and rejects reason 0 with 400. [code: app/bundles/LeadBundle/Controller/Api/LeadApiController.php:450-513 @7.x]

API
- `POST /api/contacts/new` updates an existing contact matched by unique identifiers (200) instead of creating one (201). [code: app/bundles/LeadBundle/Controller/Api/LeadApiController.php:579-582 @7.x]
- PATCH edit with identifiers matching another contact merges that contact into the URL contact. [code: app/bundles/LeadBundle/Controller/Api/LeadApiController.php:616-628 @7.x]
- POST and PATCH ignore blanks and numeric 0 unless `overwriteWithBlank`; PUT writes blanks. [code: app/bundles/LeadBundle/Controller/Api/CustomFieldsApiControllerTrait.php:175-210 @7.x]
- API `tags` are additive (`-tag` removes); the UI form replaces the tag set. [code: app/bundles/LeadBundle/Model/LeadModel.php:1788-1874 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:1641-1682 @7.x]
- Batches over `api_batch_max_limit` (200) get 400; per-item status codes sit inside the overall response. [code: app/bundles/ApiBundle/Controller/FetchCommonApiController.php:730-733 @7.x]

Custom fields and import
- Creating a field runs `ALTER TABLE` synchronously unless `create_custom_field_in_background`, which saves it unpublished, returns 202 from the API, and waits for `mautic:custom-field:create-column`. [code: app/bundles/LeadBundle/Model/FieldModel.php:627-633 @7.x] [code: app/bundles/LeadBundle/Controller/Api/FieldApiController.php:82-93 @7.x]
- A field used in a segment filter cannot be deleted (API 409). [code: app/bundles/LeadBundle/Field/EventListener/LeadFieldSubscriber.php:33-52 @7.x]
- Import matches by `id` column or unique identifiers; empty cells never overwrite; literal `NULL` clears; `doNotEmail` applies only when the row has an email. [code: app/bundles/LeadBundle/Model/LeadModel.php:1342-1350 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:2553-2583 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:1471-1489 @7.x]
- Background imports wait for `mautic:import` cron; one runs at a time by default; imports stuck over 2 hours become FAILED. [code: app/bundles/LeadBundle/Model/ImportModel.php:121-186 @7.x]

## Where it lives
| Concern | Path |
|---|---|
| Contact entity / table `leads` | `app/bundles/LeadBundle/Entity/Lead.php`, `CustomFieldEntityTrait.php`, `LeadRepository.php`, `CustomFieldRepositoryTrait.php` |
| Field definitions / `lead_fields` | `app/bundles/LeadBundle/Entity/LeadField.php`, `Model/FieldModel.php`, `Field/` (schema, background commands) |
| Companies / `companies`, `companies_leads` | `app/bundles/LeadBundle/Entity/Company.php`, `CompanyLead.php`, `Model/CompanyModel.php`, `Helper/IdentifyCompanyHelper.php` |
| Contact model | `app/bundles/LeadBundle/Model/LeadModel.php` |
| Merge / dedupe | `app/bundles/LeadBundle/Deduplicate/` |
| Tracking identity | `app/bundles/LeadBundle/Tracker/`, `Helper/ContactRequestHelper.php` |
| DNC / `lead_donotcontact` | `app/bundles/LeadBundle/Model/DoNotContact.php`, `Entity/DoNotContact.php`, `EventListener/DoNotContactSubscriber.php` |
| Import / `imports` | `app/bundles/LeadBundle/Model/ImportModel.php`, `Controller/ImportController.php`, `Command/ImportCommand.php` |
| Events | `app/bundles/LeadBundle/LeadEvents.php`, `Helper/LeadChangeEventDispatcher.php` |
| API | `app/bundles/LeadBundle/Controller/Api/` (`LeadApiController`, `CompanyApiController`, `FieldApiController`, `CustomFieldsApiControllerTrait`) |
| Routes and parameters | `app/bundles/LeadBundle/Config/config.php` (routes 7-289, parameters 332-370) |
| Permissions | `app/bundles/LeadBundle/Security/Permissions/LeadPermissions.php` (`lead:leads`, `lead:notes`, `lead:fields`, `lead:imports`, `lead:export`) |
| Tests | `app/bundles/LeadBundle/Tests/` |

[code: app/bundles/LeadBundle/Config/config.php:7-370 @7.x] Full detail: references/code-map.md.

## How to change or extend it
- React to contact changes with a `LEAD_POST_SAVE` listener and `$event->getChanges()`; do not add logic to `LeadModel::saveEntity`. [code: app/bundles/LeadBundle/EventListener/LeadSubscriber.php:87 @7.x]
- Any plugin table keyed by contact id needs a `LEAD_POST_MERGE` listener that moves rows from `getLoser()` to `getVictor()`, or the data is orphaned. [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:90 @7.x]
- Change DNC through the `DoNotContact` model or `DoNotContactAddEvent`/`DoNotContactRemoveEvent`, never by writing `lead_donotcontact` directly, so the channel-subscription event and audit log fire. [code: app/bundles/LeadBundle/Model/DoNotContact.php:31-227 @7.x]
- Change points with `adjustPoints()`/`setPoints()`; change tags with `modifyTags()` when additive semantics are wanted. [code: app/bundles/LeadBundle/Entity/Lead.php:832-895 @7.x]
- Write custom-field values via `addUpdatedField()`/`setFieldValues()`; dynamic columns are written by DBAL after flush. [code: app/bundles/LeadBundle/Entity/CustomFieldRepositoryTrait.php:263-289 @7.x]
- A new fixed column on `leads` needs: entity mapping in `Lead.php`, a migration in `app/migrations/`, a `FieldModel::$coreFields` entry, API serializer groups, translations and docs. Custom fields need no migration because `FieldModel` alters the table at runtime. [code: app/bundles/LeadBundle/Model/FieldModel.php:49-478 @7.x]
- Use timeline (`TIMELINE_ON_GENERATE`), import (`IMPORT_ON_*`) and search (`LEAD_BUILD_SEARCH_COMMANDS`) events to extend the UI. [code: app/bundles/LeadBundle/LeadEvents.php:160-409 @7.x]
- Keep backward compatible: the misspelled `is_unique_identifer` column, the API field names, the `LeadEvents` string names on 7.x, and webhook type ids. [code: app/bundles/LeadBundle/Controller/Api/FieldApiController.php:117-121 @7.x]
- For code that must also run on 8.x, subscribe by event class as well as by string and avoid APIs removed in 8 (see Version notes). [PR #17218]

## How to test it
- Functional tests extend `MauticMysqlTestCase` (admin logged in, transaction rolled back); set `$this->configParams` before `parent::setUp()`. [code: app/bundles/CoreBundle/Test/MauticMysqlTestCase.php:35-64 @7.x]
- Set `$useCleanupRollback = false` for tests that create custom fields, because `ALTER TABLE` commits the transaction. [code: app/bundles/CoreBundle/Test/MauticMysqlTestCase.php:22-30 @7.x]
- Copy from: `Tests/Controller/Api/LeadApiControllerFunctionalTest.php` (API, DNC, batch), `Tests/Deduplicate/ContactMergerTest.php` and `ContactMergerFunctionalTest.php` (merge), `Tests/Model/LeadModelTest.php` (import, duplicates), `Tests/Tracker/ContactTrackerFunctionalTest.php` (tracking), `Tests/Controller/Api/FieldApiControllerFunctionalTest.php` (fields). [code: app/bundles/LeadBundle/Tests @7.x]
- A good regression test asserts the stored outcome: surviving ids, field values, DNC reason and channel, 200 versus 201, and the timeline or audit entry. Full detail: references/test-patterns.md.

## Version notes
- 5.0 locked default values of identifying fields; 5.1 added `mautic:fields:analyse` and custom country/region lists. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#custom-fields]
- 7.2 deprecated `AjaxController::addLeadUtmTagsAction`. [code: app/bundles/LeadBundle/Controller/AjaxController.php:655 @7.x]
- New in 7.3.0 (tagged 2026-12-09), not in 7.2.x: `POST /api/companies/batch/addcontacts` [PR #16512], "Any associated company" filters [PR #15800] and Quick Add "Save & New" [PR #16849]; they are also on the 8.x branch. [code: app/bundles/LeadBundle/Controller/Api/CompanyApiController.php:121-153 @7.x] [code: app/bundles/LeadBundle/Controller/Api/CompanyApiController.php:133 @8.x]
- Also new in 7.3.0: email opens are not recorded for contacts who turned tracking off, and the preference centre lets a contact make that choice (`{trackingpreference}` token on landing-page preference centres); untracked form submitters store no IP or device, and `form_track_submitters` = No (written by the installer for new installs) treats every form that way; `is:unsegmented` and `segment_source:` contact searches (`manually_added`, `filter_added`, `manually_removed`), custom-field Origin quick filters, a `leadIds` timeline filter, plugin-defined primary-identifier order, company view hooks, and a "Data" label on the Contacts and Companies options menu. [PR #18006] [PR #18009] [PR #17847] [PR #17868] [PR #17908] [PR #18076] [PR #16350] [PR #18214] [PR #18072] [PR #18182] [PR #17687] [PR #18106] [PR #15915]
- Fixed in 7.2.3 (2026-11-25; also in 7.3.0): stage kept on merge and merges made transactional, edit-permission checks on six contact AJAX actions, company import queue/cancel. 7.2.4 (2026-12-09) changes nothing in LeadBundle. [PR #17573] [PR #18090] [PR #18189]
- 8.x dispatches events by class (56 LeadBundle constants removed; subscribe to `LeadPostMergeEvent`, `CompanySoftDeleteEvent` ...). On the current 8.x head the save and delete events of contacts, custom fields, notes, imports, tags and devices are the generic `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete` and `EntityPostDelete` (guard with `instanceof Lead`); `LeadPostSaveEvent` and its siblings no longer exist. [PR #17218] [PR #17545] [PR #17824] [PR #18416] [PR #18346] [code: UPGRADE-8.0.md:149-207 @8.x] [code: app/bundles/CoreBundle/Model/FormModel.php:393-420 @8.x]
- 8.x removes `LeadModel::isContactable()`, `FieldModel::getFieldList()`, `CompanyModel::getCompanyLeadRepository()`, `LeadModel::getTagRepository()`, and makes `IdentifyCompanyHelper` an instance service. [PR #17247] [PR #17248] [PR #17260]
- 8.x removes the contact companies modal (`/s/contacts/company/{id}` returns 404) and makes Contact dashboard widgets honour `lead:leads:viewother`. [PR #18091] [PR #17496]
- 8.x unique-identifier columns get length 255 (7.x: 191) and require PHP 8.4, Symfony 8.1, Doctrine ORM 3 / DBAL 4. [PR #17361]
- The 7.2.3 fixes above and the 7.3.0 changes merged after 2026-11-16 (preference-centre tracking choice, `form_track_submitters`, `is:unsegmented`, Origin quick filters, `segment_source:manually_removed`) are part of 8.x but not on the 8.x snapshot yet (forward merge pending). 8.x-only UI: a Points card on the contact page and sidebar-free import screens. [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php @8.x] [code: app/bundles/LeadBundle/Controller/ImportController.php:148 @8.x] [PR #18412] [PR #18413]
- 5.0 removed the `mtc_sid` cookie, moved LeadBundle views to Twig and validated unique identifiers server-side. [PR #12440] [PR #11793] [PR #11716]
- 5.1 added field length and indexable flags, the HTML field type, single-company mode and the Export permission. [PR #13319] [PR #13428] [PR #12219] [PR #12884]
- 5.2 stopped DNC-only changes bumping `date_modified`, nulled select values outside the option list, removed textarea "Allow HTML" and disabled the company unique flag (re-enabled in 7.1). [PR #13994] [PR #14183] [PR #13926] [PR #14236] [PR #15784]
- 6.0 sets `date_modified` on create, adds alias-free searchable fields, checks import rows against the last modifier's permissions and makes `LeadEvent` final. [PR #14433] [PR #14393] [PR #14554] [PR #13842]
- 7.0 made field length editable after creation and removed "Identify visitor by tracking URL". [PR #14762] [PR #14974]
- 7.2 soft-deletes companies, moves company links on merge and adds the `lead:notes` permission. [PR #16176] [PR #16247] [PR #16067]
Full detail: references/version-notes.md.

## Pitfalls
- The docs say the default duplicate operator is AND; the code default is OR for contacts and companies. [code: app/bundles/LeadBundle/Config/config.php:356-357 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#managing-duplicates]
- The docs say merging only fills empty fields; the code takes the most recently modified contact's non-empty values. [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:137-190 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#merge-two-contacts]
- The docs say the most recently attached company becomes primary after a company delete; the code takes the first row of an unordered query. [code: app/bundles/LeadBundle/Entity/CompanyLeadRepository.php:54-76 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#deleting-companies]
- "Own" differs: entity access uses owner or creator, the UI `is:mine` list uses owner only, the API list uses owner or (no owner and creator). [code: app/bundles/LeadBundle/Entity/Lead.php:667-670 @7.x] [code: app/bundles/LeadBundle/Controller/Api/LeadApiController.php:137-164 @7.x]
- Setting `owner` through the API does not check permissions on the target user. [code: app/bundles/LeadBundle/Controller/Api/LeadApiController.php:645-649 @7.x]
- Maintenance cleanup deletes anonymous contacts with raw SQL; no delete events, webhooks or audit entries. [code: app/bundles/LeadBundle/EventListener/MaintenanceSubscriber.php:26-83 @7.x]
- Import and new contacts never fire `LEAD_POINTS_CHANGE`, and imported contacts skip IP geolocation. [code: app/bundles/LeadBundle/Helper/LeadChangeEventDispatcher.php:42-62 @7.x]
- Campaign "change owner" bypasses `LeadModel::saveEntity` extras. [code: app/bundles/LeadBundle/Model/LeadModel.php:2375-2381 @7.x]
- `LEAD_IDENTIFIED`, `LEAD_UTMTAGS_ADD`, batch-save and column events have no core listener; a missing side effect there is expected. [code: app/bundles/LeadBundle/LeadEvents.php:50-140 @7.x]
- Marking a field unique silently changes its column to varchar and adds an index. [code: app/bundles/LeadBundle/Field/SchemaDefinition.php:17-23 @7.x]
- Suspected bugs to verify before relying on them: `analyzePermissions()` uses `==` where `!=` looks intended; `addDncForContact()` return value with an unsubscribe and no override; `removeBounceStatusAction` dereferences the DNC row without a null check (its missing permission check was fixed in 7.2.3 [PR #18090]); `setFrequencyRules(persist: false)` deletes all rules. [code: app/bundles/LeadBundle/Model/DoNotContact.php:105-130 @7.x] [code: app/bundles/LeadBundle/Controller/AjaxController.php:440-473 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:1180-1183 @7.x]
- An unsubscribe (reason 1) is protected only against being overwritten by another reason; every remove path deletes it: profile toggle, API `dnc/{channel}/remove`, API reason 0, import `doNotEmail` false, campaign and form Remove DNC, and the resubscribe URL. [code: app/bundles/LeadBundle/Model/DoNotContact.php:32-62 @7.x] [PR #7567] [PR #3905]
- DNC-only changes do not update `date_modified` or `modified_by` on purpose (deadlock avoidance), so `date_modified` cannot detect DNC changes. [code: app/bundles/LeadBundle/Entity/Lead.php:1948-1960 @7.x] [PR #13994]
- Editing an existing contact does not move `date_modified` forward: `setModifiedData()` writes it only when it is empty, and every contact has one since 6.0; `modified_by` is still updated. Do not use `date_modified` as a "changed since" marker. [code: app/bundles/CoreBundle/Model/FormModel.php:269-293 @7.x] [PR #14433]
- `{leadfield=…}` no longer renders; only `{contactfield=…}` and `{companyfield=…}` match. [code: app/bundles/LeadBundle/Helper/TokenHelper.php:11 @7.x] [PR #1893]
- "Identify visitor by tracking URL" was removed in 7.0; clickthrough identification runs through `ON_CLICKTHROUGH_IDENTIFICATION` subscribers, although the 7.2 docs still describe the setting. [PR #14974]
- Time fields are stored and shown as entered with no timezone conversion, so the server must run in UTC. [PR #11040]
- Open question: one docs page says UTM tags are recorded only by the "Record UTM Tags" form action, while the UTM pages say page visits record them too. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#utm-code] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_landing_pages.rst]
- Open question: the docs say companies are matched strictly by name, city and country/state; the code matches on the configured company unique identifiers. [code: app/bundles/LeadBundle/Helper/IdentifyCompanyHelper.php:11-60 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#identifying-companies]

## Related skills
- mautic-segments: segment filters, membership, `mautic:segments:update`, manual add/remove flags.
- mautic-points-and-stages: point actions, triggers, groups and stages that write to contacts.
- mautic-campaigns: campaign actions and conditions on contacts (update contact, change tags, add DNC, delete contact).
- mautic-emails: DNC created by unsubscribes and bounces, frequency enforcement at send, Preference Center email flow.
- mautic-forms: contact creation and merging from form submissions, Record UTM Tags action.
- mautic-pages-and-tracking: tracking script and pixel, page hits, landing-page identity.
- mautic-rest-api: authentication, pagination and batch conventions shared by all endpoints.
- mautic-users-and-permissions: the role and permission framework behind `lead:*` permissions.
- mautic-integrations: CRM sync of contacts and companies through the integrations framework.
- mautic-testing: test environment, base classes and running the suite.
- mautic-upgrades-and-versions: platform upgrades and the 7.x to 8.x porting guide.

## Reference files
- references/behaviour.md — the full numbered behaviour specification with citations and the contradiction list; open it before changing or testing any rule.
- references/code-map.md — entities, tables, models, events, routes, API endpoints, commands, parameters, permissions, extension points.
- references/docs-digest.md — what docs.mautic.org and devdocs say, with URLs, procedures and terminology.
- references/test-patterns.md — base classes, helpers, representative tests and test skeletons.
- references/version-notes.md — history, 5.x/6.x, 7.x minors and the 8.x delta with dual-version code.
- references/pr-history.md — why and when contact, company, field, DNC and import behaviour changed: decisions, questions resolved against 7.x code, a regression catalogue, a feature timeline and removals, from merged PRs.
