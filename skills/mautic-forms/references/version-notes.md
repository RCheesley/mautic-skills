# Forms version notes

## Before 7.x (history only)

- Forms were split into "standalone" and "campaign" types. Only campaign forms could be campaign sources. That split is why `formType` still appears in 7.x payloads, fixtures and API responses. [code: app/bundles/FormBundle/Entity/Form.php:166-172 @7.x] [code: app/bundles/FormBundle/Tests/FormTestHelperTrait.php:22 @7.x]
- `Field::$leadField` was the original mapping column. A code comment says it would be removed "in Mautic 4". It is still persisted and kept in sync with `mappedObject`/`mappedField`. [code: app/bundles/FormBundle/Entity/Field.php:728-746 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:1100-1113 @7.x]
- From Mautic 5, plugins may drop subscriber and form-type service definitions from `config.php` in favour of autowiring. This affects how `FORM_ON_BUILD` subscribers are registered. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugins/autowiring.rst#remove-commands-subscribers-and-forms]
- Merged PRs give the 5.x and 6.x differences below; reasons are in pr-history.md. [PR #11905] [PR #14604]

### 5.x
- 5.0.0: FormBundle templates moved from PHP to Twig. Theme field overrides must be `.html.twig`. [PR #11898] [PR #12115]
- 5.0.0: mapping is stored in `mapped_object`/`mapped_field`. Migration `20200415135706` converts `leadField`. [PR #11905]
- 5.0.0: URL query pre-fill works on external JS embeds, and `+` is kept. [PR #11077]
- 5.0.0: `successful_submit_action` (top/bottom, default top) and `form_results_data_sources` (default false) were added. [PR #10726] [PR #11567]
- 5.0.0: reserved-word aliases are backticked at query time as well as prefixed. [PR #12272]
- 5.0.4 and 5.1.0: the UI default post action became "Display message". The API default stays `return`. [PR #12813] [PR #13410]
- 5.1.0: forms gained a language for validation and "please wait" strings. A form without a theme falls back to the default theme. [PR #12814] [PR #13043]
- 5.1.0: API alias collisions return 400 and roll back. [PR #13599]
- 5.2: company lookup field, `{pagelink=}` in redirects and HTML in labels through `purify`. [PR #13990] [PR #14099] [PR #14026]
- 5.2.3 and 5.2.7: mapped choice fields use their own options unless `syncList` is on. [PR #14560] [PR #14048]

### 6.x
- 6.0.0: submission values are stored without HTML entity encoding. This is a BC break for integrations that expected encoded data. [PR #14604]
- 6.0.0: read-only fields, and builder labels for field and action configuration. [PR #14422] [PR #14513] [PR #14514]
- 6.0.0: "Code mode" is not offered as a form theme. [PR #14650]
- 6.0.6: API-created group fields without `formId` no longer warn. [PR #15363]

## 7.0 – 7.3

- 7.1 deprecated form types. `Form::getFormType()`, `setFormType()`, `isStandalone()` and `FormRepository::getFormList($formType)` now trigger deprecations, and removal is planned for 8.0. Every form can be a campaign source. The builder no longer shows a form-type field, and `Mautic.selectFormType` JS is deprecated. [code: app/bundles/FormBundle/Entity/Form.php:778-800 @7.x] [code: app/bundles/FormBundle/Entity/Form.php:853-860 @7.x] [code: app/bundles/FormBundle/Entity/FormRepository.php:62-67 @7.x]
- The 7.2 REST docs list `formType` (`standalone`/`campaign`). Since the October 2026 docs update they carry a warning that it is deprecated since 7.1 and removed in 8. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#form-properties]
- 7.x enables Symfony `framework.validation.enable_attributes`, so plugin entities may use attribute constraints. Core `Form` still uses static `loadValidatorMetadata`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms_advanced.rst#using-entity-attribute-constraints] [code: app/bundles/FormBundle/Entity/Form.php:311-324 @7.x]
- 7.0.0: field width, `hideform`, `noIndex` on by default, slider field, deleting a field drops its results column. [PR #14800] [PR #15118] [PR #15255] [PR #15332] [PR #15129]
- 7.1.0: stage and owner pseudo-fields, free-email blocking, checkbox min/max, the "Update contact" action, ARIA error messages. [PR #15267] [PR #15420] [PR #15423] [PR #15690] [PR #15712]
- 7.2.0: global `form_field_autofill` (off on new installs), mandatory To on "Send form results", submission limit, rating field, duplicate-submit guard. [PR #16954] [PR #17137] [PR #15396] [PR #15342] [PR #17138]
- 7.2.0: the two cleanup commands `mautic:forms:delete-results-table` and `mautic:forms:delete-orphan-form-submission-records-from-form-results-table` first ship here; deleting submissions in the UI also deletes their results rows. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#deleting-orphan-form-submission-records] [PR #16123] [code: app/bundles/FormBundle/Command/DeleteOrphanFormResultsTableCommand.php:24 @7.x]
- 7.2.1: forms from two Mautic instances on one page, and results sorting stays on the current form. [PR #17354] [PR #17403]
- 7.2.2 (2026-10-26): the submission return URL is used only when it is relative, same-origin with `site_url` or on a `cors_valid_domains` origin; an untrusted one is ignored and the visitor sees `/form/message` (security fix for an open redirect, issue #16419). The same fix was backported to 5.2.12 and 6.0.10. [PR #16507] [PR #17880] [PR #17881]
- 7.2.2: Free HTML and free text fields render through `purify_builder_preview` in the builder, so stored markup with a nested `<form>` no longer breaks the editor. Published output is unchanged. [PR #17796]
- 7.2.3 (tag date 2026-11-25; also in 7.3.0): plugin form fields created through the API keep their registered metadata, and the API answers 400 for a field type that is not registered [PR #18163] [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:229-251,374-390 @7.x]; the builder shows "Hide when value exists" only for an explicit false, not for an unset value [PR #18160] [code: app/bundles/FormBundle/Resources/views/Builder/_labels.html.twig:95-96 @7.x].
- 7.2.4 (2026-12-09): no forms change; FormBundle is identical in 7.2.3 and 7.2.4. The release holds a Point Groups toolbar fix, a path-root fix and a Symfony 7.4 dependency update. [PR #18461] [PR #17954] [PR #18394]
- 7.3.0 (tagged 2026-12-09): the existing contact wins the merge for cookie-less submissions. Repost errors without `violations` no longer block the visitor. [PR #16426] [PR #17461]
- 7.3.0: kiosk submissions store no IP address or device ID, and contact actions, campaign decision, points and campaign membership are skipped when a submission has no contact [PR #17847]. The same applies to any submitter whose request is not trackable (DNT, Global Privacy Control, bot, prefetch); no IP reaches the points, campaign or audit logs [PR #17868].
- 7.3.0: new global setting `form_track_submitters` ("Track submitters on form submission"). Off means no form tracks its submitter, on load or on submit. The code default is true, so upgrades do not change; a new install gets `false` from the installer. The same PR made the untracked referer keep its `utm_*` tags (it lost the whole query string in the first version of [PR #17868]) and limited "Record UTM tags" to those tags for untracked submitters. [PR #17908] [code: app/bundles/FormBundle/Config/config.php:150 @7.x] [code: app/bundles/InstallBundle/Install/InstallService.php:514-526 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1295-1304 @7.x]
- 7.3.0: recorded submission totals. New table `form_submission_totals` (migration `Version20261113100000`, back-filled from existing submissions), a "Submissions recorded" card and a chart that no longer shrink when results are deleted; gated by `aggregate_analytics`; preview submissions are not counted. [PR #17966] [code: app/bundles/FormBundle/EventListener/SubmissionTotalSubscriber.php:36-67 @7.x] [code: app/migrations/Version20261113100000.php @7.x]
- 7.3.0: `mautic:forms:delete-submissions-of-deleted-contacts`, with the new column `form_submissions.deleted_lead_id` (migration `Version20261119000000`) that is filled when a contact is deleted. Contacts deleted before the upgrade are not covered. [PR #18232] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:24-157 @7.x] [code: app/migrations/Version20261119000000.php @7.x]
- 7.3.0: country-specific phone validation on `tel` fields (`validation.country`, `country_validationmsg`), with a flag badge in the builder. An empty option keeps the old behaviour. [PR #15419] [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:115-161 @7.x] [code: app/bundles/FormBundle/Resources/views/Builder/_labels.html.twig:169-180 @7.x]
- 7.3.0: `has:actions` search filter and quick filter on the forms list [PR #18077]; the `form.field_value` campaign condition is not met when its field is gone, and imported forms get results columns [PR #17928].
- 7.3.0, UI only: the forms list has a search placeholder and its empty-state introduction moved to `Form/List/introduction.html.twig`; the rating "star count" option is a quantity stepper; "Successful submit action" position in Configuration is a segmented control. Stored values are unchanged. [PR #18484] [PR #18191] [PR #18293] [code: app/bundles/FormBundle/Form/Type/ConfigFormType.php:91-108 @7.x] [code: app/bundles/FormBundle/Form/Type/FormFieldRatingType.php:28-45 @7.x]
- 7.2 adds theme `config.json` `tags`. This affects theme packaging, not form rendering. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/themes/getting_started.rst#configuration-file]

## 8.x delta: 8.x (snapshot pinned in SOURCES.md)

Topology: 7.2.2 and the 7.x work up to 2026-11-16 are in 8.x through the squash merge [PR #18236]; compare trees, not ancestry. On 8.x: existing-contact merge wins and repost-error handling [PR #16426] [PR #17461], untrackable and kiosk submissions [PR #17847] [code: app/bundles/FormBundle/Model/SubmissionModel.php @8.x], field-condition and import fixes [PR #17928]. Not on the 8.x snapshot yet (forward merge pending; all of it will be ported, so treat it as part of 8.x): the `has:actions` filter [PR #18077], the 7.2.3 fixes [PR #18163] [PR #18160] [code: app/bundles/FormBundle/Resources/views/Builder/_labels.html.twig @8.x], and everything that reached 7.3.0 after 2026-11-16: `form_track_submitters` [PR #17908], recorded submission totals [PR #17966], the delete-submissions command [PR #18232] and country-specific phone validation [PR #15419] [code: app/bundles/FormBundle/Config/config.php @8.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php @8.x]. The delete-submissions work listens to `LeadEvents::LEAD_PRE_DELETE`, so its port will have to adapt to the generic `EntityPreDelete` event that 8.x dispatches for contacts [PR #18416]. `app/release_metadata.json` on 8.x still says 7.2.2 [code: app/release_metadata.json @8.x].

Removed
- MauticSocialBundle is removed, and with it the Social Login field `plugin.loginSocial`. A retained field cannot be rendered: remove it, save the form to regenerate its HTML and update any externally embedded static form HTML before upgrading [PR #17473] [code: UPGRADE-8.0.md "Social media integrations" @8.x].
- Form type is gone from the entity, the API, exports and `FormListType`. Migration `Version20260814141635` drops `forms.form_type`. API input `formType` is ignored. [code: app/migrations/Version20260814141635.php @8.x] [PR #17082] [PR #17059] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/forms.rst#form-properties]
- `FormRepository::getFormList()` lost its `$formType` parameter. [PR #17082]
- The core `Controller\FormController` base class is removed. Extend `AbstractFormController` or `AbstractStandardFormController`. `mautic_core_form_action` moves to `LockController`. This is the CoreBundle base class, not FormBundle's own `FormController`. [PR #17481] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/mvc.rst#abstractformcontroller-mautic-corebundle-controller-abstractformcontroller]

Events (dispatch by class name, [PR #17223])
- `FORM_ON_SUBMIT`, `FORM_ON_BUILD`, `ON_OBJECT_COLLECT` and `ON_FIELD_COLLECT` are dispatched as `SubmissionEvent::class`, `FormBuilderEvent::class`, `ObjectCollectEvent::class` and `FieldCollectEvent::class`. The constants are kept. That is a trap: a listener keyed on the string constant silently never runs. Subscribe with the class name. [PR #17223]
- Since [PR #18347] (8.x, merged 2026-11-26) the form and field CRUD events are generic too: `FormEvents::FORM_PRE_SAVE`, `FORM_POST_SAVE`, `FORM_PRE_DELETE`, `FORM_POST_DELETE` and the four `FIELD_*` constants are removed, with the `FormEvent` and `FormFieldEvent` classes and the `dispatchEvent()` overrides in `FormModel` and `FieldModel`. Listen to `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete` or `EntityPostDelete` and return early unless `getEntity()` is a `Form` or a `Field`; core's `FormConditionalSubscriber` and `FormFieldSubscriber` do exactly that. The 8.0 devdocs note that contact custom-field listeners on these generic events also receive form `Field` entities. [code: app/bundles/FormBundle/FormEvents.php:8-81 @8.x] [code: app/bundles/FormBundle/EventListener/FormFieldSubscriber.php @8.x] [code: UPGRADE-8.0.md "More bundles moved to the generic entity lifecycle events" @8.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst#entity-save-and-delete-events]
- `mautic.form_on_submit` stays the persisted webhook event-type identifier. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst#form-integration-and-focus-events-dispatched-by-class-name-in-mautic-8]
- Plugin-registered `eventName`s for submit actions and validators stay strings (`ON_EXECUTE_SUBMIT_ACTION`, `ON_FORM_VALIDATE`), as do the campaign constants. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst#form-integration-and-focus-events-dispatched-by-class-name-in-mautic-8] [code: app/bundles/FormBundle/FormEvents.php:8-81 @8.x]

Signatures
- `SubmissionEvent` is `final`. `setPostSubmitCallbackResponse()` now requires a `RedirectResponse`; the porting guide calls this the "biggest impact" change for forms. `getPostSubmitPayload()` returns `?array`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]
- Other signature changes:
  - `Field::setCustomParameters(array)`.
  - `Form\FormController::clearSessionComponents()` is `protected`.
  - `Submission` declares `$deletedId`. [PR #17421]
  - `FormModel` single-parameter methods are typed (`saveEntity(object)`, …). [PR #17365]
- Symfony 8 constraints need named arguments. A Symfony 8 regression returned 500 on submissions with email, url or captcha fields; it is fixed. Check custom constraints in plugins. [PR #17392] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/forms_advanced.rst#data-validation]
- `form.css` clean-up: submit-action group header styles and the fixed 200px height of HTML text areas are removed; no other intended visual change [PR #18288].
- Generated aliases are checked against a MySQL+MariaDB `ReservedWords` list. A few aliases that were previously left alone now get a prefix. [PR #17361]

Docs
- The 8.0 devdocs `plugin_extensions/forms.rst` is unchanged and still shows constant-keyed subscriptions. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/forms.rst]
- UPGRADE-8.0.md contradicts itself: one entry says the `form_type` column is unchanged, while another entry and the migration drop it. The migration is authoritative. [code: app/migrations/Version20260814141635.php @8.x]
