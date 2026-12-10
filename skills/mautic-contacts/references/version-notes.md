# Contacts version notes

## History that still explains behaviour

- 2.1.0: the UI warns about contacts with the same unique identifier; it does not block them. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#managing-duplicates]
- 2.9: imports appear on the contact timeline as "Imported". [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst]
- 2.12: `LeadModel::isContactable()` deprecated in favour of the `DoNotContact` model. [code: app/bundles/LeadBundle/Model/LeadModel.php:2437 @7.x]
- 2.13: the third-party `mtc_id` cookie deprecated; `mautic_device_id` is the tracking cookie. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#cookies-used-by-mautic]
- 3: `create_custom_field_in_background` added; `mautic_session_id` cookie removed. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#creating-custom-fields-via-a-command] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#cookies-used-by-mautic]

## 5.x and 6.x

- 5.0: default values of identifying fields can no longer be edited. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#custom-fields]
- 5.1: `mautic:fields:analyse` and locally defined `countries.json`/`regions.json`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#analyzing-custom-fields-to-optimize-tables] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#locally-defined-countries-and-regions]
- The local config path moved from `app/config/local.php` to `config/local.php` in 5; the contacts docs still mix both. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#processing-company-updates-in-the-background]
- 5.0: `mtc_sid` is no longer set; only `mtc_id` remains (BC break). LeadBundle views moved to Twig, so plugin view overrides must move too. [PR #12440] [PR #11793]
- 5.0: unique identifiers are validated server-side on the full form, Quick Add and the API. `POST /api/contacts/new` merges keep stage and owner when not sent. `mautic:contacts:deduplicate` gained `--batch` and `--processes`. [PR #11716] [PR #12078] [PR #11697]
- 5.0: background CSV export (`contact_export_in_background`, `mautic:contacts:scheduled_export`); Excel export stays immediate. [PR #11272]
- 5.1: text fields get a maximum length and an indexable flag; the `html` field type arrives; single-company mode (`contact_allow_multiple_companies`); a separate Export permission; `contact_api_count_cache_ttl`. [PR #13319] [PR #13428] [PR #12219] [PR #12884] [PR #13288]
- 5.2: DNC-only changes no longer bump `date_modified`/`modified_by`; select values outside the options become NULL on every save; textarea "Allow HTML" removed by migration; the unique-identifier flag disabled for company fields. [PR #13994] [PR #14183] [PR #13926] [PR #14236]
- 5.x: the boolean field's third NULL option disappeared between 4.x and 5.x and was not restored; a boolean default "No" stores `0` from 5.2.5. [PR #14805]
- 6.0: `date_modified` is set on create and back-filled from `date_added` by migration. [PR #14433]
- 6.0: fields marked searchable match plain search without `alias:` ("Add to Search Index"). [PR #14393]
- 6.0: import rows are checked against the permissions of the user who last modified the import; `mautic.pre_batch_save`/`post_batch_save` events; `where[]` values are no longer entity-encoded. [PR #14554] [PR #14503] [PR #14550]
- 6.0: `LeadEvent` is final with `getLead(): Lead`; `FieldModel::getUniqueIdentiferFields` removed (UPGRADE-6.0). [PR #13842] [PR #14144]

## 7.0 to 7.2.4

- 7.0: the API rate limiter cache (`api_rate_limiter_cache`) is no longer available. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#api-rate-limiter-cache]
- 7.0: field `charLengthLimit` is editable after creation and shortening below stored data is rejected; background field delete with `mautic:custom-field:delete-column`; `dnc:` search; `contact_export_limit`; "Identify visitor by tracking URL" removed (BC break); `LeadGetCurrentEvent`. [PR #14762] [PR #14679] [PR #14952] [PR #14691] [PR #14974] [PR #15556]
- 7.0: batch API endpoints resolve merged-away ids to the winner. [PR #15447]
- 7.1: the unique-identifier flag is re-enabled for company fields; deleting a field used by a segment returns 409 through the API; `campaign:` search. [PR #15784] [PR #15882] [PR #15727]
- 7.2.0: companies are soft-deleted with cron cleanup; merge moves company links; `lead:notes` permission; `viewown` API fallback to unowned contacts the user created; import "Create new Contacts?"; tag merge events; API keeps number fractions. [PR #16176] [PR #16247] [PR #16067] [PR #16022] [PR #17176] [PR #15331] [PR #16591]
- 7.2.1: company names with `&` decoded once; "Import Another" follows the object type. [PR #17266] [PR #17221]
- 7.2.2 (2026-10-26): no contact behaviour change in the reviewed delta; a test that wrongly asserted FAILED for a closed EntityManager was removed (the caller sets DELAYED). [PR #17615]
- 7.2: `AjaxController::addLeadUtmTagsAction` deprecated. [code: app/bundles/LeadBundle/Controller/AjaxController.php:655 @7.x]
- 7.2.3 (2026-11-25; every fix is also in 7.3.0):
  - Merge: a winner without a stage inherits the loser's stage, with a stage-change log entry, and the whole merge runs in one transaction that rolls back on failure. [PR #17573] [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:56-96 @7.x] [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:212-229 @7.x]
  - Contact AJAX actions that change a contact (`toggleLeadList`, `togglePreferredLeadChannel`, `toggleCompanyLead`, `removeBounceStatus`, `setAsPrimaryCompany`, `removeTagFromLead`) require `lead:leads:editown`/`editother` and return 403 otherwise. [PR #18090] [code: app/bundles/LeadBundle/Controller/AjaxController.php:313-473 @7.x]
  - Company import "Finish in background" and cancel use the company session key and queue only a persisted import. [PR #18189] [code: app/bundles/LeadBundle/Controller/ImportController.php:133 @7.x]
- 7.2.4 (2026-12-09): no LeadBundle change (`git diff 7.2.3 7.2.4 -- app/bundles/LeadBundle` is empty); the release holds Symfony dependency updates, a path-root fix, a Point Groups toolbar fix and release tooling. [PR #18394] [PR #17954] [PR #18461]

## 7.3.0 (tagged 2026-12-09)

7.3.0 is the head of `7.x` at the snapshot and contains 7.2.3 and 7.2.4. Changes that were on `7.x` before 2026-11-23:

- `POST /api/companies/batch/addcontacts` [PR #16512], "Any associated company" segment filters [PR #15800], Quick Add "Save & New" and "No owner" in batch Change Owner [PR #16849], custom-field quick filters `is:indexed`/`is:unique` [PR #16872], email confirmation before the Preference Center [PR #16870], bulk remove contacts from a company [PR #16852], company `is:unowned` [PR #17451]. All are also on the 8.x code branch. [code: app/bundles/LeadBundle/Controller/Api/CompanyApiController.php:121-153 @7.x] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/contacts/manage_contacts.rst#quick-add] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/companies/companies_overview.rst#company-segments]

- Kiosk-mode and non-trackable form submitters store no IP, device id or cookie, start from a new contact, and leave no IP in audit, company, campaign or point-trigger logs. [PR #17847] [PR #17868] [code: app/bundles/FormBundle/Model/SubmissionModel.php:426-435 @7.x]
- `lead_tracking_preferences` table (migration `Version20261029120000`); email opens are not recorded for contacts who turned activity tracking off; an opt-out survives a merge. [PR #18006] [code: app/bundles/LeadBundle/Entity/TrackingPreference.php:14-64 @7.x]
- Search: `is:unsegmented`, `segment_source:manually_added|filter_added` (with `segment:`), Custom Fields `is:systemdefault`/`is:usercreated`. [PR #18076] [PR #16350] [PR #18072]
- `filters[leadIds][]` for the timeline and `GET /api/contacts/activity`; `TimelineTrait` gains `$leadIdColumn`. [PR #18182]
- `Lead::setPrimaryIdentifierOrder()`; `customContent()` hooks on Company views and the import mapping form. [PR #17687] [PR #18106]
- `htmlEntityDecode()` accepts null (Companies list with a NULL name); contact photo removed from the page title. [PR #18062] [PR #18082]

Merged to `7.x` between 2026-11-23 and the tag:
- `form_track_submitters` ("Track submitters on form submission"): No makes every form behave like kiosk mode; code default true, installer writes false for new installs. An untracked submission keeps only the page address and the five `utm_*` parameters in its referer and UTM record, and no user agent. [PR #17908] [code: app/bundles/FormBundle/Config/config.php:150 @7.x] [code: app/bundles/InstallBundle/Install/InstallService.php:518-523 @7.x] [code: app/bundles/LeadBundle/EventListener/FormSubscriber.php:249-300 @7.x]
- Preference centre tracking choice: the public preference form field `allow_activity_tracking` ("Record when I open your emails") and the `{trackingpreference}` landing-page token write the tracking preference with source `preference_centre`, only when the choice changes. [PR #18009] [code: app/bundles/LeadBundle/Controller/FrequencyRuleTrait.php:194-200 @7.x] [code: app/bundles/PageBundle/EventListener/BuilderSubscriber.php:46 @7.x]
- Contact search `segment_source:manually_removed`, and a fix so `segment:` plus `segment_source:` still combine when the search also has an unrelated OR group. [PR #18214] [PR #18215] [code: app/bundles/LeadBundle/Entity/LeadRepository.php:859-910 @7.x] [code: app/bundles/LeadBundle/Entity/LeadRepository.php:1692-1741 @7.x]
- UI: "Data" label on the Contacts and Companies options menu [PR #15915]; search boxes with a placeholder and clear control, `#btn-filter` and `Mautic.updateLiveSearchButton()` deprecated [PR #17916]; lead-space banner on the empty Contacts list [PR #15094]; quantity stepper for company score, segmented control for the custom-field object, chip checkboxes for note types [PR #18191] [PR #18293] [PR #18402]. [code: app/bundles/LeadBundle/Resources/views/Lead/_filter.html.twig:205-207 @7.x] [code: UPGRADE-7.0.md:66-67 @7.x]
- The 7.2.3 fixes arrived through the merge-up [PR #18382], and 7.2.4 through [PR #18559].

## 8.x delta: 8.x (snapshot pinned in SOURCES.md)

Topology: 7.2.2 and the 7.x work up to 2026-11-16 are in 8.x through the squash merge [PR #18236], so `git rev-list 8.x..7.x` still lists 7.x commits; compare trees, not ancestry. The batch add-contacts endpoint, "Any associated company" filters and Quick Add "Save & New" are on 8.x [code: app/bundles/LeadBundle/Controller/Api/CompanyApiController.php:133 @8.x]. Not on the 8.x snapshot yet (forward merge pending; all of it will be ported, so treat it as part of 8.x): the 7.2.3 fixes (stage on merge and transactional merge, AJAX edit-permission checks, company import session key) and the 7.3.0 changes merged after 2026-11-16 (`is:unsegmented`, Origin quick filters, `form_track_submitters`, the preference-centre tracking choice, `segment_source:manually_removed`, the "Data" menu label). The port of the AJAX checks will have to adapt to the 8.x removal of `lead:toggleCompanyLead` [PR #18091]. [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php @8.x] [code: app/bundles/LeadBundle/Controller/ImportController.php:148 @8.x] [code: app/bundles/LeadBundle/Form/Type/ContactFrequencyType.php @8.x]

- The unused contact companies modal is removed: `LeadController::companyAction()`, `@MauticLead/Lead/company.html.twig`, JS `Mautic.toggleCompanyLead` and AJAX `lead:toggleCompanyLead`; `/s/contacts/company/{id}` returns 404. Change a Contact's companies in the edit form or with `/api/companies/{companyId}/contact/{contactId}/add|remove`. (7.2 keeps the action and adds an edit-permission check [PR #18090].) [PR #18091] [code: UPGRADE-8.0.md "Other removed code" @8.x]
- Contact dashboard widgets honour `lead:leads:viewother` (a Contact owner's widgets show only their own Contacts), and API `Location` headers are absolute URLs [PR #17496] [code: app/bundles/LeadBundle/EventListener/DashboardSubscriber.php:71 @8.x] [code: app/bundles/ApiBundle/Controller/CommonApiController.php:568-571 @8.x].
- `lead.css` frequency selects use Bootstrap utilities; no behaviour change [PR #18286].
- Generic entity lifecycle events (merged 2026-11-24 to 2026-11-27). Save and delete of contacts, custom fields, notes, imports, tags and devices no longer have their own event classes: `LeadPreSaveEvent`, `LeadPostSaveEvent`, `LeadPreDeleteEvent`, `LeadPostDeleteEvent`, `FieldPre/PostSaveEvent`, `FieldPre/PostDeleteEvent`, and the `Note*`, `Import*`, `Tag*` and `Device*` save and delete classes are removed. `FormModel::dispatchEvent()` dispatches `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete` and `EntityPostDelete`; a listener subscribes to the generic class and returns early unless `$event->getEntity()` is the entity it wants (`Lead`, `LeadField`, `LeadNote`, `Import`, `Tag`, `LeadDevice`). `LeadEvent` still exists as a plain class, and `LeadFieldEvent`, `TagEvent`, `LeadNoteEvent` and `LeadDeviceEvent` are gone; `ImportEvent` only covers `IMPORT_BATCH_PROCESSED`. Company, merge, identification and segment events keep their own classes (`CompanyPreSaveEvent`, `CompanyPostSaveEvent`, `LeadPostMergeEvent` ...), because `CompanyModel` still overrides `dispatchEvent()`. `FieldSaveDispatcher::dispatchEvent()` is private; use `dispatchPreSaveEvent()`/`dispatchPostSaveEvent()`. [PR #17824] [PR #18346] [PR #18416] [code: UPGRADE-8.0.md:149-207 @8.x] [code: UPGRADE-8.0.md:524 @8.x] [code: app/bundles/CoreBundle/Model/FormModel.php:393-420 @8.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:297-301 @8.x]
- UI on 8.x only: one Points card on the contact page (contact total labelled "Individual", every point group with its score, and a bar of the positive group scores) [PR #18412] [code: app/bundles/LeadBundle/Resources/views/Lead/lead.html.twig:419-436 @8.x]; the contact and company import screens hide the left sidebar (`focusMode`) [PR #18413] [code: app/bundles/LeadBundle/Resources/views/Import/new.html.twig:12 @8.x].
- Type and style sweeps (native `mixed` and narrowed parameter types in LeadBundle, strict `in_array()`/`array_search()`, `::class` controller references) change signatures, not behaviour; check UPGRADE-8.0.md before overriding a LeadBundle method. [PR #18304] [PR #18306] [PR #18383] [PR #18385] [PR #18384]

- Platform: PHP 8.4, Symfony 8.1, Doctrine ORM 3.7 and DBAL 4.4; PHPUnit 13 with `dg/bypass-finals`. Custom-field DBAL writes and repository code must follow the Doctrine 3/4 API (`ArrayParameterType`, `getEntityManager()` instead of `$_em`).
- Events are dispatched by class. 56 `LeadEvents` constants were removed. Subscribe to concrete classes: `LeadIdentifiedEvent`, `LeadPreMergeEvent`, `LeadPostMergeEvent`, `TagPreMergeEvent` etc., `CompanyPreSaveEvent`, `CompanySoftDeleteEvent`, `CompanyPreMergeEvent`/`CompanyPostMergeEvent`, `ContactIdentificationEvent` for clickthrough identification, `LeadChangeEvent` for `CURRENT_LEAD_CHANGED`; for contact, field, note, import, tag and device save and delete use the generic entity events described above (the per-entity classes named in the 2026-11-22 snapshot, such as `LeadPostSaveEvent`, were removed again).
- Kept constants (`LEAD_POST_SAVE`, `LEAD_POST_DELETE`, `LEAD_POINTS_CHANGE`, `LEAD_COMPANY_CHANGE`, `COMPANY_POST_SAVE`, `COMPANY_POST_DELETE`, `CHANNEL_SUBSCRIPTION_CHANGED`) remain as webhook type ids; a listener keyed on the string still compiles but may never fire. Key on the class.
- `LEAD_UTMTAGS_ADD`, `IMPORT_ON_*`, `LEAD_FIELD_PRE_*_COLUMN*`, `TIMELINE_ON_GENERATE`, `LEAD_BUILD_SEARCH_COMMANDS` constants removed; use `LeadUtmTagsEvent`, `ImportInitEvent`/`ImportMappingEvent`/`ImportProcessEvent`/`ImportValidateEvent`, `Field\Event\{Add,Update,Delete}Column[Background]Event`, `LeadTimelineEvent`, `LeadBuildSearchEvent`.
- `DoNotContactAddEvent::ADD_DONOT_CONTACT` and `DoNotContactRemoveEvent::REMOVE_DONOT_CONTACT` constants removed; the event classes remain.
- `CompanyEvent`, `LeadMergeEvent`, `CompanyMergeEvent`, `TagMergeEvent`, `SaveBatchLeadsEvent`, `ContactExportSchedulerEvent` are abstract parents and `LeadEvent` is non-final; type-hint the parent, subscribe to the concrete class. `LeadFieldEvent`, `LeadNoteEvent`, `TagEvent` and `LeadDeviceEvent` no longer exist in the 8.x tree, although UPGRADE-8.0.md still names `LeadFieldEvent` among the abstract classes. [code: UPGRADE-8.0.md:149 @8.x] [code: app/bundles/LeadBundle/Event @8.x] [PR #18416]
- Removed APIs: `LeadModel::isContactable()` (use `DoNotContact::isContactable()`), `FieldModel::getFieldList()` (use `Field\FieldList`), `AjaxController::addLeadUtmTagsAction()`, `LeadModel::getTagRepository()`, `CompanyModel::getCompanyLeadRepository()`, `OperatorOptions::IN/NOT_IN`, `FieldDeleteDispatcher::dispatchPreDeleteEvent()`, `Helper\CampaignEventHelper`, `MauticTagManagerBundle\Entity\Tag` (use `LeadBundle\Entity\Tag`).
- `IdentifyCompanyHelper` becomes an autowired service with instance methods `identifyLeadsCompany($data, $lead)` and `findCompany()`.
- `SchemaDefinition` gives unique-identifier columns an explicit length of 255 (7.x: 191).
- ~45 public LeadBundle methods gain native parameter types (for example `ContactTracker::setUseSystemContact(bool)`, `CompanyModel::companyMerge(Company, Company): Company`, `LeadModel::getLead(int)`).
- Campaign actions in LeadBundle run only through `ON_CAMPAIGN_BATCH_ACTION` and `PendingEvent`.
- The Clearbit plugin (a `LEAD_POST_SAVE` enrichment listener in 7.x) is removed.

Source for the whole 8.x section: the 7.x to 8.x delta analysis (UPGRADE-8.0.md@8.x and three-dot diff), PRs #17218, #17545, #17077, #17625 (LeadBundle events), #17260 (IdentifyCompanyHelper), #17247, #17248 (repository getters), #17361 (Doctrine 3, TagManager Tag), #17785 (Clearbit). [PR #17218] [PR #17545] [PR #17260] [PR #17247] [PR #17248] [PR #17361] [PR #17785]

### Writing code that works on 7.x and 8.x

Register both keys in `getSubscribedEvents()`, guarded:

```php
$events = [];
if (class_exists(\Mautic\CoreBundle\Event\EntityPostSave::class)) {   // 8.x generic entity event
    $events[\Mautic\CoreBundle\Event\EntityPostSave::class] = ['onEntityPostSave', 0];
} else {                                                                // 7.x string dispatch
    $events[\Mautic\LeadBundle\LeadEvents::LEAD_POST_SAVE] = ['onLeadPostSave', 0];
}
return $events;
```

On 7.x the handler receives a `LeadEvent` (`getLead()`). On 8.x it receives `EntityPostSave` for every entity type, so start it with `if (!$event->getEntity() instanceof Lead) { return; }`. On 8.x the `LEAD_POST_SAVE` constant still exists (webhook type id) but nothing dispatches it as a name. For merge events register `LeadPostMergeEvent::class` on 8.x and `LeadEvents::LEAD_POST_MERGE` on 7.x in the same way. [PR #17218] [PR #18416] [code: UPGRADE-8.0.md:524 @8.x]

The list of pull requests in 7.3.0: see [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
