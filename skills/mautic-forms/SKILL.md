---
name: mautic-forms
description: "Mautic Forms: the form builder, field types, submit actions, validation (captcha, honeypot, blocked domains, file uploads), the public submission pipeline and how a submission identifies, merges or creates a Contact (lead) and company, kiosk mode, progressive profiling, auto-fill, conditional fields, results and export, embedding (generate.js, iframe, {form=ID} token, self-hosted HTML), the mautic-form.js SDK and MauticFormCallback hooks, post-submit messages and redirects, the /api/forms API, and form-to-campaign/points/webhook integration. Use whenever a task mentions forms, form submissions, form fields, form actions, embedding a form, captcha, honeypot, progressive profiling, kiosk mode, /form/submit, MauticFormCallback, form_results tables, FormEvents (FORM_ON_BUILD, FORM_ON_SUBMIT), FormBuilderEvent, SubmissionModel, adding a custom form field or action, or touches app/bundles/FormBundle/ or themes/*/html/MauticFormBundle/."
---
# Mautic forms

## Scope
A **Form** is a Mautic-hosted web form that you embed anywhere. It validates a submission, stores it in `form_submissions`
plus a per-form results table, and identifies or creates the **Contact** (code name `Lead`) and Company from mapped
fields. It then runs its **Form actions** in order, feeds Campaigns, Points and Webhooks, and shows the **Successful
Submit Action** (message, redirect, return or hide form). Contact merge rules and tracking cookies belong to
mautic-contacts. Campaign execution belongs to mautic-campaigns. Theme packaging belongs to mautic-theme-development.

Terms: **Kiosk mode** turns off visitor tracking for shared devices. **Progressive profiling** hides fields whose values
are already known. A **honeypot** is a captcha field with no question, hidden by CSS, that must stay empty. **DNC** is
Do Not Contact.

## Expected behaviour (essentials)
Builder and storage
- Fields and actions are edited in the PHP session. Nothing reaches the DB until the form is saved. On save `FORM_PRE_SAVE`/`FORM_POST_SAVE` fire once. [code: app/bundles/FormBundle/Controller/FormController.php:309-362 @7.x]
- The form alias (max 10 characters) is set once at creation and never regenerated. The results table `form_results_<id>_<alias>` depends on it. [code: app/bundles/FormBundle/Model/FormModel.php:323-326 @7.x] [code: app/bundles/FormBundle/Entity/SubmissionRepository.php:533-536 @7.x]
- Saving adds missing results columns and never renames them. Deleting a field drops its column and loses its data. Deleting a form drops the table. [code: app/bundles/FormBundle/Model/FormModel.php:538-598 @7.x] [code: app/bundles/FormBundle/EventListener/FormFieldSubscriber.php:29-36 @7.x]
- `button`, `captcha`, `freetext`, `freehtml` and `pagebreak` are view-only: no column, never saved, never exported. [code: app/bundles/FormBundle/Model/FormModel.php:659-665 @7.x]
- Field aliases come from the label (`f_` prefix, 25 characters), are unique per form only in code, and cannot be edited after creation. [code: app/bundles/FormBundle/Model/FieldModel.php:101-126 @7.x] [code: app/bundles/FormBundle/Form/Type/FieldType.php:216-231 @7.x]
- A contact or company field can be mapped to only one top-level form field per form. [code: app/bundles/FormBundle/Form/Type/FieldType.php:495-500 @7.x]

Rendering and embedding
- Cached HTML is served unless the form uses progressive profiling. Those forms are rendered per request from up to 200 earlier submissions. [code: app/bundles/FormBundle/Model/FormModel.php:373-405 @7.x]
- `generate.js` returns an empty body for unpublished forms. Manually copied HTML still renders, but `/form/submit` refuses the submission. [code: app/bundles/FormBundle/Controller/PublicController.php:660-682 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:200-252 @7.x]
- Auto-fill needs `form_field_autofill=true` and kiosk mode off. It works on every server-rendered path (generate.js, `/form/ID`, `{form=ID}`) but not on self-hosted static HTML. [code: app/bundles/FormBundle/Model/FormModel.php:372-388 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:769-773 @7.x]
- The JS SDK posts into a hidden iframe with `mauticform[messenger]=1`. It reads the reply via `postMessage` and accepts only origins in `window.MauticDomains` or the form's action origin. [code: app/assets/js/mautic-form-src.js:215-312 @7.x] [code: app/assets/js/mautic-form-src.js:759-827 @7.x]
- `MauticFormCallback[<formName>]` hooks (`onValidate`, `onResponse`, `onErrorMark`, …) work for JS and manual embeds, not iframes. [code: app/assets/js/mautic-form-src.js:200-213 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/getting_started.rst]

Submission and validation
- `/form/submit` is POST-only. It checks, in order: form exists, publish window, published state, submission limit. [code: app/bundles/FormBundle/Controller/PublicController.php:54-271 @7.x]
- Since 7.2.2 the return URL (posted `mauticform[return]`, else the referer) is kept only when it is relative, same-origin with `site_url`, or its origin matches `cors_valid_domains`. Otherwise it is dropped, so a standard POST ends on `/form/message` instead of going back to the page. [code: app/bundles/FormBundle/Controller/PublicController.php:111-181 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:273-288 @7.x] [PR #16507]
- Any field error returns errors and persists nothing: no contact update, no submission, no actions. [code: app/bundles/FormBundle/Model/SubmissionModel.php:339-341 @7.x]
- Order after validation: contact/company resolution, file upload, submission save, actions in `action_order`, campaign-source membership, then `FORM_ON_SUBMIT` (campaign decision, points, webhooks). [code: app/bundles/FormBundle/Model/SubmissionModel.php:343-414 @7.x]
- A honeypot must be blank. A question captcha must equal the answer. Captcha values are never stored. [code: app/bundles/FormBundle/Model/SubmissionModel.php:197-205 @7.x]
- Core validation is limited to required checks, Symfony `Email`/`Url`, phone `international` and (new in 7.3.0) a per-country phone check, email `donotsubmit`/`blockfreeemail`, checkbox min/max, and file size/extension. Core has no regex validator and no reCAPTCHA. [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:37-228 @7.x] [PR #15419]
- A hidden conditional field (parent value not matching) is skipped entirely, including its required check. [code: app/bundles/FormBundle/Entity/Field.php:863-895 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:217-219 @7.x]
- An action that throws `ValidationException` (for example `form.repost` receiving `violations`) deletes the saved submission and its files. Emails already sent by earlier actions stay sent. [code: app/bundles/FormBundle/Model/SubmissionModel.php:380-391 @7.x]

Contact identification
- With no contact/company-mapped fields, the submission attaches to the tracked contact (may be null) and no contact is created or updated. [code: app/bundles/FormBundle/Model/SubmissionModel.php:285-290 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:344-348 @7.x]
- If a unique identifier (usually email) matches an existing contact, the tracked anonymous contact is merged into it and the existing contact wins. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1077-1116 @7.x]
- If the submitted email conflicts with the tracked contact's email and matches nobody, a new contact is created. The tracked contact is not overwritten. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1118-1138 @7.x]
- Non-empty mapped values always overwrite contact fields. Empty values never clear them. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1155 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:597-668 @7.x]
- Pseudo-fields `stagebyname`, `ownerbyemail` and `ownerbyid` set stage and owner. No form action does that. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1161-1196 @7.x]
- Kiosk mode ignores the tracked contact, reuses an email match without merging, stores no IP and sets no cookie. It also turns progressive profiling off. [code: app/bundles/FormBundle/Model/SubmissionModel.php:982-1005 @7.x] [code: app/bundles/FormBundle/Entity/Field.php:818-821 @7.x]
- New in 7.3.0: kiosk submissions, any submission whose request is not trackable (DNT, Global Privacy Control, bot, prefetch or HEAD), and every submission while `form_track_submitters` is off, store no IP address or tracking ID on the submission. The referer keeps only the page address and its `utm_*` campaign tags. With no mapped contact fields there is no contact at all, so contact actions, the campaign decision, form points and campaign-source membership are skipped. In 7.2.x and earlier, kiosk submissions still stored the IP on the submission. [code: app/bundles/FormBundle/Model/SubmissionModel.php:142-167 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:426-435 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1295-1304 @7.x] [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:270-302 @7.x] [PR #17847] [PR #17868] [PR #17908]
- New in 7.3.0: the global setting `form_track_submitters` ("Track submitters on form submission", Configuration > Forms) is true in code, so upgrades keep tracking, but the installer writes false on a new install. When it is off, no form looks up the visitor while rendering either, so auto-fill and contact-based progressive profiling do nothing. [code: app/bundles/FormBundle/Config/config.php:150 @7.x] [code: app/bundles/InstallBundle/Install/InstallService.php:514-526 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:407-413,425,797 @7.x] [PR #17908]

Actions, response, integration
- Contact actions act on the contact resolved for this submission, and since 7.3.0 they are skipped when the submission has no contact. `email.send.lead` ignores DNC. [code: app/bundles/LeadBundle/EventListener/FormSubscriber.php:165-400 @7.x] [code: app/bundles/EmailBundle/EventListener/FormSubscriber.php:83-87 @7.x]
- `hideform` hides the form only on the JS path. A standard POST shows the message page, as for `message`. [code: app/bundles/FormBundle/Controller/PublicController.php:446-458 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:499-563 @7.x]
- `{formfield=}`, `{contactfield=}` and `{pagelink=}` tokens are replaced in redirect URLs and messages. [code: app/bundles/FormBundle/Controller/PublicController.php:711-733 @7.x]
- Any form can be a campaign source (form types were deprecated in 7.1). Submitting adds the contact to every published campaign that uses the form as a source. [code: app/bundles/FormBundle/Model/SubmissionModel.php:399-406 @7.x] [code: app/bundles/FormBundle/Entity/Form.php:778-800 @7.x]
- The submission limit compares the atomic counter `submission_count` without a lock. Deleting results reopens the form. [code: app/bundles/FormBundle/EventListener/SubmissionSubscriber.php:30-46 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:263-271 @7.x]
- New in 7.3.0: every successful submission also adds one to an hourly total in `form_submission_totals`, unless `aggregate_analytics` is off or the submission came from the form's Preview page in Mautic. The details page shows it as "Submissions recorded" and draws its chart from it. Deleting results does not lower it; `submission_count` still drives the limit. [code: app/bundles/FormBundle/EventListener/SubmissionTotalSubscriber.php:36-67 @7.x] [code: app/bundles/FormBundle/Controller/FormController.php:232-268 @7.x] [PR #17966]
- API: `PUT /api/forms/ID/edit` removes fields and actions missing from the payload, while `PATCH` keeps them. The default `postAction` is `return` via the API but `message` in the entity. Since 7.2.3 a field whose `type` is not a registered core or plugin type is refused with 400. [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:132-396 @7.x] [PR #18163]

## Where it lives
| Concern | Path |
|---|---|
| Entities / tables | `app/bundles/FormBundle/Entity/{Form,Field,Action,Submission,SubmissionTotal}.php` → `forms`, `form_fields`, `form_actions`, `form_submissions`, `form_submission_totals` (7.3.0), dynamic `form_results_<id>_<alias>` |
| Models | `app/bundles/FormBundle/Model/{FormModel,SubmissionModel,FieldModel,ActionModel}.php` |
| Field registry / validation | `app/bundles/FormBundle/Helper/FormFieldHelper.php`, `EventListener/FormValidationSubscriber.php` |
| Events | `app/bundles/FormBundle/FormEvents.php`, `Event/{FormBuilderEvent,SubmissionEvent,ValidationEvent}.php` |
| Actions registered | `app/bundles/{FormBundle,LeadBundle,EmailBundle,AssetBundle,PluginBundle}/EventListener/FormSubscriber.php` |
| Public controller | `app/bundles/FormBundle/Controller/PublicController.php` (`/form/submit`, `/form/generate.js`, `/form/{id}`) |
| Admin / API | `Controller/{FormController,FieldController,ActionController,ResultController}.php`, `Controller/Api/{FormApiController,SubmissionApiController}.php` |
| JS SDK | `app/assets/js/mautic-form-src.js` → `media/js/mautic-form.js`; `Resources/views/Builder/_script.html.twig` |
| Templates | `Resources/views/Builder/form.html.twig`, `Field/*.html.twig`, `messenger.html.twig`; theme overrides `themes/<t>/html/MauticFormBundle/` |
| Commands | `mautic:forms:delete-results-table`, `mautic:forms:delete-orphan-form-submission-records-from-form-results-table`, `mautic:forms:delete-submissions-of-deleted-contacts` (7.3.0) |
| Config | `form_upload_dir`, `blacklisted_extensions`, `do_not_submit_emails`, `blocked_free_email_providers`, `form_results_data_sources`, `successful_submit_action`, `form_field_autofill`, `form_track_submitters` (7.3.0) (`Config/config.php:142-151`) |
| Permissions | `form:forms:*`, `form:categories:*`, `form:export:enable` (`Security/Permissions/FormPermissions.php`) |
| Tests | `app/bundles/FormBundle/Tests/` |

Sources: [code: app/bundles/FormBundle/Config/config.php:8-151 @7.x] [code: app/bundles/FormBundle/Security/Permissions/FormPermissions.php:8-39 @7.x]. Field-type and action registries are in references/code-map.md.

## How to change or extend it
- Add a field type, submit action or validator from a plugin. Subscribe to `FormEvents::FORM_ON_BUILD` and call `addFormField()`, `addSubmitAction()` or `addValidator()` on `FormBuilderEvent`; do not edit FormBundle. [code: app/bundles/FormBundle/Event/FormBuilderEvent.php:28-215 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms.rst]
- In an action listener:
  - Guard with `$event->checkContext('<key>')`.
  - Read `getActionConfig()`, `getResults()`, `getTokens()` and `getContactFieldMatches()`.
  - Throw `ValidationException` with `setViolations([alias => msg])` to reject.
  - Use `setPostSubmitCallback()` or `setPostSubmitResponse()` to control the response.

  [code: app/bundles/FormBundle/Event/SubmissionEvent.php:181-210 @7.x]
- Set `builderOptions.addSaveResult=false` for custom view-only fields so that no results column is created. [code: app/bundles/FormBundle/Model/FormModel.php:659-665 @7.x]
- A plugin mapping object (`ON_OBJECT_COLLECT`) is not applied by core. Consume `getContactFieldMatches()`/results yourself. [code: app/bundles/FormBundle/Model/SubmissionModel.php:286 @7.x]
- React to any submission with a `FORM_ON_SUBMIT` listener. In 8.x, key it on `SubmissionEvent::class`. [code: app/bundles/FormBundle/Model/SubmissionModel.php:408-414 @7.x] [PR #17223]
- New form or field columns need entity mapping, a migration, the API serializer (`loadApiMetadata`), the builder form type (`Form/Type/FormType.php` or `FieldType.php`), translations, and import/export subscribers together. [code: app/bundles/FormBundle/Entity/Form.php:217-384 @7.x] [code: app/bundles/FormBundle/Entity/Field.php:240-331 @7.x]
- Never change how results-table names or columns are derived. Existing tables are only extended, and renames orphan data. [code: app/bundles/FormBundle/Model/FormModel.php:538-563 @7.x]
- Keep the public HTML contract stable: element ids, `mauticform[...]` names, `data-mautic-form*` attributes and messenger JSON keys. Self-hosted copies and `MauticFormCallback` code depend on it. [code: app/bundles/FormBundle/Resources/views/Builder/form.html.twig:17-139 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:404-497 @7.x]
- After changing `mautic-form-src.js`, rebuild `media/js/mautic-form.js`. [code: app/bundles/FormBundle/Resources/views/Builder/_script.html.twig:1-35 @7.x]

## How to test it
- Use `MauticMysqlTestCase` with `FormTestHelperTrait`. Set `$useCleanupRollback = false` (results-table DDL) and drop `form_results*` tables in `beforeTearDown()`. [code: app/bundles/FormBundle/Tests/Controller/SubmissionFunctionalTest.php:28-35 @7.x] [code: app/bundles/FormBundle/Tests/FormTestHelperTrait.php:82-95 @7.x]
- Copy from:
  - `Tests/Controller/SubmissionFunctionalTest.php` (end-to-end)
  - `Tests/Model/SubmissionModelFunctionalTest.php` (contact merge)
  - `Tests/Entity/FieldTest.php` (visibility matrices)
  - `Tests/Controller/Api/FormApiControllerFunctionalTest.php`
  - `Tests/Model/FormCaptchaHoneypotFunctionalTest.php`
  - `Tests/EventListener/FormSubscriberTest.php` (repost)

  [code: app/bundles/FormBundle/Tests @7.x]
- The test client is a logged-in user, so `ContactTracker` returns null. Map an email field when you need a contact. [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:51-60 @7.x]
- Since 7.3.0 a test that needs a tracked submitter or auto-fill sets `$this->configParams['form_track_submitters'] = true;` before `parent::setUp()`, because a fresh install has it off. [code: app/bundles/FormBundle/Tests/Controller/AutoFillReadOnlyFormSubmissionTest.php:17-24 @7.x] [PR #17908]
- A good regression test asserts the visitor outcome (redirect, message or JSON), the `form_submissions` row and the results row, the contact result (created, merged or untouched values), and, on failure, that nothing was persisted. Details: references/test-patterns.md.

## Version notes
- 5.x/6.x: forms were `standalone` or `campaign`; only campaign forms could be sources. `leadField` was the original mapping column and is still synced. [code: app/bundles/FormBundle/Entity/Form.php:166-172 @7.x] [code: app/bundles/FormBundle/Entity/Field.php:728-746 @7.x]
- 7.1: form types deprecated; every form is usable in campaigns; the builder hides the type. [code: app/bundles/FormBundle/Entity/Form.php:778-800 @7.x]
- 8.x: `form_type` column dropped (`Version20260814141635`) and `formType` ignored by the API. [PR #17082]
- 8.x: `FORM_ON_SUBMIT`, `FORM_ON_BUILD`, `ON_OBJECT_COLLECT` and `ON_FIELD_COLLECT` are dispatched by class name; their constants still exist but receive nothing. [PR #17223]
- 8.x: the `FORM_PRE/POST_SAVE`, `FORM_PRE/POST_DELETE` and `FIELD_*` constants and the `FormEvent` and `FormFieldEvent` classes are removed. Subscribe to `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete` or `EntityPostDelete` and return early unless the entity is a `Form` or `Field`. [PR #18347] [code: UPGRADE-8.0.md "More bundles moved to the generic entity lifecycle events" @8.x]
- 8.x: `SubmissionEvent` is final, and `setPostSubmitCallbackResponse()` requires a `RedirectResponse`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst]
- 8.x: the Social Login field (`plugin.loginSocial`) is gone with MauticSocialBundle; remove it from forms and re-save them before upgrading, or the form cannot render it [PR #17473] [code: UPGRADE-8.0.md "Social media integrations" @8.x].
- 8.x: a Symfony 8 regression returned 500 on email, url and captcha submissions; it is fixed. [PR #17392]
- 5.0: form templates are Twig, so theme field overrides must be `.html.twig`. Mapping moved to `mapped_object`/`mapped_field`. URL pre-fill works on external JS embeds. [PR #11898] [PR #11905] [PR #11077]
- 5.1: new forms default to "Display message"; the API default stays `return`. Forms gained a language setting. [PR #12813] [PR #13410] [PR #12814]
- 5.2.3–5.2.7: a mapped choice field uses its own options unless `syncList` is on. [PR #14560] [PR #14048]
- 6.0: submission values are stored without HTML entity encoding (BC break). Read-only fields were added. [PR #14604] [PR #14422]
- 7.2.2: return URLs are validated (also backported to 5.2.12 and 6.0.10). Free HTML and free text previews in the builder are purified, so a nested `<form>` no longer breaks saving. [PR #16507] [PR #17880] [PR #17881] [PR #17796]
- 7.2.3 (2026-11-25): API-created plugin fields get their registered metadata, an unregistered field type returns 400, and the builder no longer shows "Hide when value exists" for an unset value. 7.2.4 has no forms change. [PR #18163] [PR #18160]
- 7.3.0 (tagged 2026-12-09): no IP or device ID for kiosk and untracked submitters; the global "Track submitters on form submission" setting; recorded submission totals; country-specific phone validation; `mautic:forms:delete-submissions-of-deleted-contacts`; the existing contact wins a cookie-less merge; the `has:actions` list filter. [PR #17847] [PR #17868] [PR #17908] [PR #17966] [PR #15419] [PR #18232] [PR #16426] [PR #18077]
- Full detail: references/version-notes.md.

## Pitfalls
- A submission with no mapped fields does not create or update a contact, and from a logged-in admin browser it has `lead_id` NULL. [code: app/bundles/FormBundle/Model/SubmissionModel.php:285-290 @7.x] [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:51-60 @7.x]
- `saveResult=false` keeps the value out of results, but mapped contact fields still update. [code: app/bundles/FormBundle/Model/SubmissionModel.php:307-309 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#general]
- UTM tags are not stored on submissions. Add the "Record UTM tags" action. Since 7.3.0, for an untracked submitter the action keeps only the five `utm_*` tags and the page addresses, and stores no user agent. [code: app/bundles/LeadBundle/EventListener/FormSubscriber.php:249-301 @7.x] [PR #17908]
- The submission limit can be overshot by concurrent posts (no lock). [code: app/bundles/FormBundle/Controller/PublicController.php:263-271 @7.x]
- `getCustomComponents()` caches components statically per process, so long-running workers miss newly enabled plugin fields and actions. [code: app/bundles/FormBundle/Model/FormModel.php:645-669 @7.x]
- Duplicate `addValidator` keys silently overwrite, and only one validator per field type survives. [code: app/bundles/FormBundle/Event/FormBuilderEvent.php:160 @7.x] [code: app/bundles/FormBundle/Event/FormBuilderEvent.php:195-215 @7.x]
- Validators run twice for non-empty core values, and `form`-level validators run once per field. Write idempotent validators. [code: app/bundles/FormBundle/Model/SubmissionModel.php:273-280 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1258 @7.x]
- Docs vs code (kiosk): the 7.2 docs say kiosk mode "always creates a new Contact". The code reuses an existing contact matched by unique identifier, without merging. The 7.3 docs branch now says the same as the code [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst]. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#limits-of-progressive-profiling] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1077-1100 @7.x]
- External embeds need their site's origin in CORS **Valid Domains**, even with Restrict Domains off. Otherwise the visitor is not returned to the page: a "Return to form" submit action shows a Mautic "Thank you" page, and errors show on `/form/message`. Redirect URL actions are not affected. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#adding-forms-to-pages] [code: app/bundles/FormBundle/Controller/PublicController.php:499-563 @7.x] [PR #16507]
- Docs vs code (auto-fill): one docs page says auto-fill works "with Mautic Landing Pages only". The code applies it on every server-rendered embed. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#behavior] [code: app/bundles/FormBundle/Model/FormModel.php:372-388 @7.x]
- Docs vs code (conditional parents): the docs list Select, Select-Multiple and Boolean as conditional parents. The code allows `select`, `country`, `checkboxgrp` and `radiogrp`, with `expr` `in`/`notIn` only. The API docs' `eq`/`neq`/`!in` and `isConditionallyHidden` do not exist in code. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#adding-conditional-fields-to-a-mautic-form] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#conditional-fields] [code: app/bundles/FormBundle/Enum/ConditionalFieldEnum.php:12 @7.x] [code: app/bundles/FormBundle/Form/Type/FormFieldConditionType.php:73-78 @7.x]
- Docs vs code (phone): the docs say Phone validates international format. The code validates only when the field's `international` option is on, which is off by default, or (7.3.0) when a country is chosen under "Country-specific validation". [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields] [code: app/bundles/FormBundle/Form/Type/FormFieldTelType.php:44-49 @7.x] [code: app/bundles/FormBundle/Form/Type/FormFieldTelType.php:27-42 @7.x] [PR #15419]
- Open question (API serializer): the API docs list `submissionLimit`, `submissionLimitMessage` and `submissionCount` in GET responses. The v1 serializer does not expose them, nor `progressiveProfilingLimit` or the field behaviour properties (`showWhenValueExists`, `showAfterXSubmissions`, `alwaysDisplay`). Verify against a live response or API v2. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst] [code: app/bundles/FormBundle/Entity/Form.php:351-384 @7.x] [code: app/bundles/FormBundle/Entity/Field.php:300-331 @7.x]
- Open question (isAutoFill): the API docs say `isAutoFill=false` means "the value is not saved". The code shows no such link. [unverified] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#form-field-properties]
- "Existing contact wins" (B73) is new in 7.3.0: in 7.2.x and earlier, a known contact submitting without a cookie lost the merge, and its ID was deleted. [PR #16426]
- A fresh 7.3.0 install has `form_track_submitters` off: forms set no tracking cookie, a returning visitor is not recognised, and auto-fill and progressive profiling by contact stay inactive until an admin turns the setting on. An upgraded install keeps tracking. [code: app/bundles/InstallBundle/Install/InstallService.php:514-526 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:407-413 @7.x] [PR #17908]
- `mautic:forms:delete-submissions-of-deleted-contacts` (7.3.0) only removes submissions whose contact was deleted through the contact model after the upgrade. Contacts removed earlier, or by `mautic:maintenance:cleanup` (including `--gdpr`), leave their submissions behind. [code: app/bundles/FormBundle/Entity/SubmissionRepository.php:764-773 @7.x] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:27-47 @7.x] [PR #18232]
- Auto-fill is off on new installs from 7.2.0 (`form_field_autofill=false`). Upgrades that already use it get it switched on by a migration. [PR #16954]
- "Send form results" needs a To address from 7.2.0. Actions saved with only CC/BCC (allowed since 4.4.2) must get a To when next edited. [PR #17137] [PR #11405]
- Repost failures: in 7.2.x and earlier, a 4xx from the target shows on the form. Since 7.3.0, only a `violations` response blocks the visitor; other errors send the failure email. [PR #13482] [PR #17461]
- Mapped select/radio/checkbox fields have regressed several times to showing the contact field's options. They should use their own list unless `syncList` is on. Turning `syncList` off does not restore custom labels. [PR #8646] [PR #14117] [PR #14560] [PR #14048]
- The devdocs plugin example has bugs (`onFormValidateCustomFIeld` typo, inverted validation branch, `.html.php` templates). Use core subscribers such as `FormValidationSubscriber` as the reference instead. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms.rst#example-code] [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:37-84 @7.x]

## Related skills
- mautic-contacts: unique identifiers, `ContactTracker`, `ContactMerger`, `setFieldValues`, company identification, DNC.
- mautic-campaigns: form sources, the `form.submit` decision, the `form.field_value` condition, real-time execution.
- mautic-points-and-stages: the `form.submit` point action, point groups, and stages set by `stagebyname`.
- mautic-emails: "Send email to contact/user" and "Send form results" delivery, email A/B winner by submissions.
- mautic-pages-and-tracking: the `{form=ID}` landing-page token, tracking cookies, `generate.js` and tracking.
- mautic-assets-categories-projects: the "Download an asset" action, form categories and projects.
- mautic-theme-development: theme `form.html.twig`, `message.html.twig`, `MauticFormBundle` overrides.
- mautic-plugin-development: plugin structure, service registration, the 8.x event-class dispatch.
- mautic-rest-api: API auth, pagination, API v2/API Platform.
- mautic-testing: `MauticMysqlTestCase`, fixtures, running suites.
- mautic-upgrades-and-versions: the broader 7→8 porting guide.

## Reference files
- references/behaviour.md: the full numbered behaviour specification (B1–B118, plus lettered additions such as B53a). Open it before asserting any edge case.
- references/code-map.md: entities, the results table, models, the **field-type and submit-action registry tables**, validators, events, routes, commands, config, permissions and integrations.
- references/docs-digest.md: what docs.mautic.org and devdocs say (user procedures, JS hooks, plugin extension, REST endpoints), with URLs.
- references/test-patterns.md: base classes, helpers, cleanup rules, representative tests and a functional-test skeleton.
- references/version-notes.md: pre-7 history, 7.0–7.3 changes and the 8.x delta.
- references/pr-history.md: why and when forms behaviour changed, from merged PRs: decisions, a regression catalogue, a feature timeline, removals, maintainer norms and open questions.
