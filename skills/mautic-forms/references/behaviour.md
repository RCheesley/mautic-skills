# Forms behaviour specification (Mautic 7.x)

Authoritative for 7.x at the snapshot pinned in SOURCES.md. Code wins over docs where they disagree; each disagreement is listed in
SKILL.md "Pitfalls". Terms: a **Form** is a Mautic-hosted web form; a **Field** is one input; a **Submit action** (UI:
"Form action") runs after a valid submission; the **post action** (UI: "Successful Submit Action") decides what the
visitor sees; a **Contact** is a person record (code `Lead`); **Kiosk mode** turns off visitor tracking;
**progressive profiling** hides fields whose values are already known.

## Contents
- A. Form lifecycle and builder (B1–B19)
- B. Fields and field options (B20–B27)
- C. Rendering and embedding (B28–B40)
- D. Client-side SDK and JS hooks (B41–B46)
- E. Progressive profiling, auto-fill and kiosk mode (B47–B54, B53a–B53c)
- F. Submission pipeline and validation (B55–B70, B63a)
- G. Contact and company identification (B71–B80)
- H. Submit actions (B81–B86)
- I. Post-submit response (B87–B92)
- J. Campaigns, points, webhooks, timeline, counts (B93–B99, B98a)
- K. Results, export and API (B100–B108, B101a, B105a, B105b, B108a)
- L. Landing pages, tokens and A/B (B109–B111)
- M. Known performance and race behaviour (B112–B118)

## A. Form lifecycle and builder

B1. A new form gets an alias from `cleanAlias(name, '', 10)` (max 10 characters) when none is set; the alias is never regenerated, so the results-table name stays stable. [code: app/bundles/FormBundle/Model/FormModel.php:323-326 @7.x] [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:138-143 @7.x]

B2. Every form save back-fills deprecated `leadField` from `mappedField` and the reverse (object inferred as `company` when the alias starts with `company` and is not exactly `company`, else `contact`), persists, creates the results table or adds missing columns, and regenerates cached HTML. [code: app/bundles/FormBundle/Model/FormModel.php:319-339 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:1100-1113 @7.x]

B3. The builder keeps fields and actions in the PHP session (`mautic.form.<sessionId>.fields.modified|deleted`, `.actions.modified|deleted`); nothing reaches the database until the form is saved. New items get ids `new<sha1>`. [code: app/bundles/FormBundle/Controller/FormController.php:309-317 @7.x] [code: app/bundles/FormBundle/Controller/FieldController.php:103-151 @7.x]

B4. On save the controller persists the form through the repository (no events), then actions, then calls `FormModel::saveEntity` so `FORM_PRE_SAVE`/`FORM_POST_SAVE` fire once. Session ids used by action `mappedFields` and by conditional `parent` are translated to real ids. [code: app/bundles/FormBundle/Controller/FormController.php:350-362 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:251-276 @7.x] [code: app/bundles/FormBundle/EventListener/FormConditionalSubscriber.php:35-47 @7.x]

B5. A form needs at least one field (error `mautic.form.form.fields.notempty`). A new form starts with a `button` field aliased `submit`, which cannot be deleted in the builder. [code: app/bundles/FormBundle/Controller/FormController.php:330-338 @7.x] [code: app/bundles/FormBundle/Controller/FormController.php:439-451 @7.x] [code: app/bundles/FormBundle/Resources/views/Builder/_field_wrapper.html.twig:28 @7.x]

B6. Field order is reassigned 1..n from the session order on save; rendering sorts by order, then id. Reordering is an AJAX call that rewrites the session array. [code: app/bundles/FormBundle/Model/FormModel.php:169-205 @7.x] [code: app/bundles/FormBundle/Controller/AjaxController.php:34-54 @7.x]

B7. A field alias equal to the generated form name is prefixed `f_` to avoid HTML id collisions. [code: app/bundles/FormBundle/Model/FormModel.php:185-188 @7.x]

B8. Field aliases come from `cleanAlias(label, 'f_', 25)`, get a numeric suffix when already used in the form, and get `f_` when they collide with `message`, `error`, `id`, `return`, `name`, `messenger`. Existing aliases cannot be edited in the UI. [code: app/bundles/FormBundle/Model/FieldModel.php:101-126 @7.x] [code: app/bundles/FormBundle/Form/Type/FieldType.php:216-231 @7.x]

B9. Alias uniqueness is enforced in code only; there is no database unique index on `form_fields.alias`. [code: app/bundles/FormBundle/Model/FieldModel.php:101-126 @7.x] [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:277-283 @7.x]

B10. A captcha field is forced required only when a question/answer is configured; with empty `properties.captcha` it is a honeypot. [code: app/bundles/FormBundle/Controller/FieldController.php:121-124 @7.x]

B11. Deleting a field deletes its uploaded files and the entity on form save; `FIELD_POST_DELETE` then drops the results column, so that field's stored results are lost. [code: app/bundles/FormBundle/Model/FormModel.php:213-243 @7.x] [code: app/bundles/FormBundle/EventListener/FormFieldSubscriber.php:29-36 @7.x]

B12. After `FORM_POST_SAVE`, conditional child fields whose parent no longer exists are deleted. [code: app/bundles/FormBundle/EventListener/FormConditionalSubscriber.php:49-59 @7.x]

B13. Deleting a form removes its upload directory and drops `form_results_<id>_<alias>`; fields, actions and submissions go by `ON DELETE CASCADE`. Batch delete does the same per id. [code: app/bundles/FormBundle/Model/FormModel.php:568-603 @7.x] [code: app/bundles/FormBundle/Entity/Submission.php:82 @7.x]

B14. Cloning copies fields and actions, sets `isPublished=false`, and only persists when the clone is saved. [code: app/bundles/FormBundle/Controller/FormController.php:856-896 @7.x]

B15. Opening the edit page locks the form; cancel unlocks; a locked form cannot be edited or deleted by another user. [code: app/bundles/FormBundle/Controller/FormController.php:561-563 @7.x] [code: app/bundles/FormBundle/Controller/FormController.php:1007-1008 @7.x]

B16. Saving a form clears the stored results-list order and filter session keys. [code: app/bundles/FormBundle/Controller/FormController.php:674-677 @7.x]

B17. "Rebuild HTML" batch action regenerates cached HTML (needs `editown|editother`); cached HTML is also rebuilt when a contact select/multiselect field used by a `syncList` form field is saved. [code: app/bundles/FormBundle/Controller/FormController.php:1120-1181 @7.x] [code: app/bundles/FormBundle/EventListener/CustomFieldSubscriber.php:35-61 @7.x]

B18. The audit log records `create`/`update` with the form change set (field and action changes folded in) and `delete` with the name; fields and actions have no audit entries of their own. [code: app/bundles/FormBundle/EventListener/FormSubscriber.php:56-90 @7.x] [code: app/bundles/FormBundle/Entity/Form.php:559-581 @7.x]

B19. Post action `message` and `hideform` require message text; `redirect` requires a URL that is valid after `{pagelink=}`, `{formfield=}`, `{contactfield=}` are replaced by dummy data; `progressiveProfilingLimit` must be > 0 when set. [code: app/bundles/FormBundle/Entity/Form.php:311-346 @7.x] [code: app/bundles/FormBundle/Validator/Constraint/IsPostActionRedirectUrlValidator.php:22-57 @7.x]

B19a. Since 7.2.2, `freehtml` and `freetext` content in the builder preview passes through `purify_builder_preview` (HTML Purifier with `form` and `script` removed, plus event handlers and unsafe URLs). Published output still renders the stored HTML raw, and stored content is not rewritten. [code: app/bundles/FormBundle/Resources/views/Field/freehtml.html.twig:189-193 @7.x] [code: app/bundles/CoreBundle/Twig/Extension/PurifyExtension.php:25-28 @7.x] [PR #17796]

## B. Fields and field options

B20. Builder field types are the `FormFieldHelper::$types` keys plus plugin fields from `FormBuilderEvent::addFormField` (core ships only `plugin.loginSocial`, when MauticSocialBundle is published). Full table: code-map.md section 4. [code: app/bundles/FormBundle/Helper/FormFieldHelper.php:23-74 @7.x] [code: plugins/MauticSocialBundle/EventListener/FormSubscriber.php:27-45 @7.x]

B21. View-only types `button`, `captcha`, `freetext`, `freehtml`, `pagebreak`, and any custom field with `builderOptions.addSaveResult === false`, get no results column, are not saved and are not exported. [code: app/bundles/FormBundle/Model/FormModel.php:659-665 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:244-247 @7.x]

B22. Builder defaults: `showLabel=true`, `isRequired=false`, `saveResult=true`, `showWhenValueExists=true`, `alwaysDisplay=false`, `isAutoFill=false`, `isReadOnly=false`, `fieldWidth='100%'`; an empty label becomes the translated type name; mapped object defaults to `contact`; a new email field is pre-mapped. [code: app/bundles/FormBundle/Form/Type/FieldType.php:179-198 @7.x] [code: app/bundles/FormBundle/Form/Type/FieldType.php:393-542 @7.x]

B23. Per-type options differ: `freetext`/`freehtml` have no help, default, required, mapping, save-result or behaviour options; `hidden` has no label/help/required/width; `captcha` has no show-label/required/default/mapping/behaviour; `file` has no default or behaviour; `rating` has no default; `slider` has no required toggle; conditional children have no behaviour tab. [code: app/bundles/FormBundle/Form/Type/FieldType.php:104-169 @7.x]

B24. A contact or company field can be mapped to only one top-level form field: the mapped-field dropdown excludes fields already mapped in the builder session. [code: app/bundles/FormBundle/Form/Type/FieldType.php:495-500 @7.x] [code: app/bundles/FormBundle/Collector/AlreadyMappedFieldCollector.php:21-77 @7.x]

B25. With `properties.syncList`, a select/radio/checkbox field mapped to a list-type contact field (select, multiselect, lookup, boolean, country, region, timezone, locale) takes its options from that contact field at load time. [code: app/bundles/FormBundle/Model/FormModel.php:110-125 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:1020-1082 @7.x]

B26. Conditional parents may be `select`, `country`, `checkboxgrp` or `radiogrp`; conditions are `expr` `in` or `notIn` plus an "any value" switch. [code: app/bundles/FormBundle/Enum/ConditionalFieldEnum.php:12 @7.x] [code: app/bundles/FormBundle/Form/Type/FormFieldConditionType.php:73-78 @7.x]

B27. Blacklisted extensions (`php`, `sh` by default) cannot be allowed on a file field. [code: app/bundles/FormBundle/Validator/Constraint/FileExtensionConstraintValidator.php:22-37 @7.x]

## C. Rendering and embedding

B28. Once the submission limit is reached, `getContent()` returns the limit message (through `InputHelper::strict_html`) instead of the form. [code: app/bundles/FormBundle/Model/FormModel.php:347-353 @7.x]

B29. Cached HTML is used unless the form uses progressive profiling; then HTML is regenerated per request using up to 200 of the tracked contact's submissions. [code: app/bundles/FormBundle/Model/FormModel.php:373-405 @7.x]

B30. `usesProgressiveProfiling()` is true when not in kiosk mode and either a profiling limit is set or any field has `showWhenValueExists === false` or `showAfterXSubmissions > 0`. [code: app/bundles/FormBundle/Entity/Form.php:888-915 @7.x]

B31. HTML structure: wrapper `#mauticform_wrapper_<name>`; `<form method="post" action=".../form/submit?formId=ID" id="mauticform_<name>" data-mautic-form="<name>" enctype="multipart/form-data">`; page wrappers `div.mauticform-page-wrapper[data-mautic-form-page=N]`; field containers `div#mauticform_<name>_<alias>.mauticform-row`; inputs `#mauticform_input_<name>_<alias>` named `mauticform[<alias>]` (`[]` for multiple); hidden `mauticform[formId]`, `mauticform[return]`, `mauticform[formName]`. `formAttributes` is injected raw into the `<form>` tag. [code: app/bundles/FormBundle/Resources/views/Builder/form.html.twig:17-139 @7.x] [code: app/bundles/FormBundle/Resources/views/Field/text.html.twig:29-158 @7.x]

B32. `<name>` is the lowercase transliterated alphanumeric form name, or `form-<id>` if that is empty. [code: app/bundles/FormBundle/Entity/Form.php:867-884 @7.x]

B33. `pagebreak` fields split the form into pages; the last page wrapper has `data-mautic-form-pagebreak-lastpage`. [code: app/bundles/FormBundle/Model/FormModel.php:491-530 @7.x]

B34. `showLabel=false` omits the label; label and help text pass through `purify_allow_target_blank`; required fields render `span.mauticform-errormsg` with the custom or translated generic message in the form language. [code: app/bundles/FormBundle/Resources/views/Field/text.html.twig:112-157 @7.x]

B35. A honeypot captcha renders in a `.mauticform-honeypot` container hidden by inline CSS and is not required; a question captcha is a required text input. [code: app/bundles/FormBundle/Resources/views/Field/captcha.html.twig:4-21 @7.x] [code: app/bundles/FormBundle/Resources/views/Builder/form.html.twig:32-35 @7.x]

B36. Conditional children render with `mauticform-field-hidden`, `data-mautic-form-show-on="<parentAlias>:v1|v2"` (or `*` for any value unless `notIn`) and `data-mautic-form-expr`; the SDK shows them on matching parent values and sets `data-validate-disable` on hidden ones. Children of a `hidden` parent are not rendered. [code: app/bundles/FormBundle/Resources/views/Field/text.html.twig:96-110 @7.x] [code: app/assets/js/mautic-form-src.js:314-375 @7.x]

B37. The details page offers automatic JS (`<script src="/form/generate.js?id=ID">`), iframe (`<iframe src="/form/ID">`), manual copy (HTML + `getFormScript()`) and a self-hosted script variant. [code: app/bundles/FormBundle/Resources/views/Form/details.html.twig:389-447 @7.x]

B38. `generate.js` returns an empty body for unpublished forms, is a non-trackable request, and inserts the HTML with `document.currentScript.insertAdjacentHTML` (scripts appended to `<head>`), falling back to `document.write`. [code: app/bundles/FormBundle/Controller/PublicController.php:660-682 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:679-715 @7.x]

B39. `renderStyle` defaults to true for a new form; when true the theme's `_style`/`style` template is injected before the HTML; theme templates can override `Builder/form.html.twig` and `Field/<type>.html.twig`. [code: app/bundles/FormBundle/Form/Type/FormType.php:158-169 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:430-448 @7.x]

B40. Query parameters named like a field alias are URL-encoded and injected as field values on server-rendered paths (page token, preview, `TokenHelper`); the SDK also fills empty non-hidden inputs from `window.location.search` with tags stripped. [code: app/bundles/FormBundle/Model/FormModel.php:749-764 @7.x] [code: app/assets/js/mautic-form-src.js:1026-1041 @7.x]

## D. Client-side SDK and JS hooks

B41. The loader registers the Mautic origin in `window.MauticDomains`, loads `media/js/mautic-form.js` once (`MauticSDKLoaded` guard), and sets `MauticLang.submittingMessage`. [code: app/bundles/FormBundle/Resources/views/Builder/_script.html.twig:1-35 @7.x]

B42. For each `form[data-mautic-form]` the SDK targets a hidden iframe `mauticiframe_<name>`, appends `mauticform[messenger]=1`, collects required fields from `[data-validate]`, and wires show-on rules and pagination. On submit it validates required fields (checked options, basic `@`/`.` email check, non-empty), sets `mauticform[return]` to `document.URL`, disables submit buttons and posts into the iframe. [code: app/assets/js/mautic-form-src.js:215-312 @7.x] [code: app/assets/js/mautic-form-src.js:551-702 @7.x]

B43. The server answers messenger posts with `messenger.html.twig`, which calls `parent.postMessage(json, '*')`. The SDK accepts messages only from http(s) origins equal to a `MauticDomains` entry or a loaded form's `action` origin. It then handles `download`, `redirect` (`window.top.location`), `validationErrors` (marks fields, jumps to the first page with an error), `errorMessage`, `success` with `hideform`/`successMessage`, adds `mauticform-post-success`, and resets the form. Download plus redirect waits 2 s. [code: app/bundles/FormBundle/Resources/views/messenger.html.twig @7.x] [code: app/assets/js/mautic-form-src.js:759-827 @7.x] [code: app/assets/js/mautic-form-src.js:946-1000 @7.x]

B44. `MauticFormCallback[<formName>]` hooks: `onValidate`, `onValidateStart`, `onValidateEnd`, `onValidateField`, `onErrorMark`, `onErrorClear`, `onResponse`, `onResponseStart`, `onResponseEnd`, `onSubmitButtonDisable`, `onSubmitButtonEnable`, `onShowNextPage`, `onShowPreviousPage`, `onMessageSet`. A non-null return from `onValidate`/`onResponse` replaces default handling. [code: app/assets/js/mautic-form-src.js:200-213 @7.x] [code: app/assets/js/mautic-form-src.js:443-463 @7.x] [code: app/assets/js/mautic-form-src.js:842 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/validation_hooks.rst]

B45. `onValidate` returning true skips default validation and submits; false prevents submission; null continues default validation. `onValidateStart` is skipped when `onValidate` returned true; `onResponseStart`/`onResponseEnd` are skipped when `onResponse` returns true. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/validation_hooks.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/response_hooks.rst]

B46. Hooks work for automatic-JS and manual embeds, not for iframes; declare `MauticFormCallback` before the form loads. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/getting_started.rst]

## E. Progressive profiling, auto-fill and kiosk mode

B47. In kiosk mode `showForContact()` returns true for every field: progressive profiling is off. [code: app/bundles/FormBundle/Entity/Field.php:818-821 @7.x]

B48. `showAfterXSubmissions > 0` (and not `alwaysDisplay`) hides the field until the contact has at least X earlier submissions of this form. [code: app/bundles/FormBundle/Entity/Field.php:823-826 @7.x]

B49. `showWhenValueExists === false` (and not `alwaysDisplay`) hides the field when any earlier submission by the contact has a non-empty value for the alias or the mapped contact field has a value, unless the field is `isAutoFill`. [code: app/bundles/FormBundle/Entity/Field.php:828-847 @7.x]

B50. `progressiveProfilingLimit` caps the number of non-view-only fields displayed: `alwaysDisplay` fields count first; others show while `displayed + (alwaysDisplayTotal - alwaysDisplayShown) < limit`. Rendering and submission both drive `DisplayManager`, so required errors for fields not displayed are dropped. Since 7.3.0 this pruning also runs when the submission has no contact (untracked submitter), matching how the form was rendered. [code: app/bundles/FormBundle/ProgressiveProfiling/DisplayManager.php:21-74 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:321-336 @7.x] [PR #17868]

B51. Auto-fill runs only when `form_field_autofill` is true and the form is not in kiosk mode. It runs inside `getFormHtml()`, so it applies to every server-rendered path: `generate.js`, `/form/ID`, `/form/embed/ID`, the `{form=ID}` token. It does not apply to self-hosted static HTML. Fields with `isAutoFill` mapped to contact/company are prefilled from the tracked contact and primary company. With `isReadOnly` the input gets `readonly`. Since 7.3.0 the tracked contact is not looked up when `form_track_submitters` is off, so nothing is prefilled (B53c). [code: app/bundles/FormBundle/Model/FormModel.php:372-388 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:769-821 @7.x] [code: app/bundles/FormBundle/Helper/FormFieldHelper.php:162-183 @7.x]

B52. Top-level auto-fill fields with a known value render as `hidden` inputs when `showWhenValueExists` is false. [code: app/bundles/FormBundle/Resources/views/Builder/form.html.twig:56-69 @7.x]

B53. Kiosk mode on submit ignores the tracked contact. It starts from a fresh contact. If a unique-identifier match exists, that contact is used without merging. No IP is associated with the contact, and `setSystemContact()` replaces `setTrackedContact()`, so no tracking cookie is set. [code: app/bundles/FormBundle/Model/SubmissionModel.php:982-1005 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1092-1100 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1207-1213 @7.x]

B53a. New in 7.3.0: the submitter is tracked only when the form is not in kiosk mode, the global `form_track_submitters` setting is on (B53c) and `IpLookupHelper::isRequestTrackable()` is true. HEAD, prefetch/prerender, `Sec-GPC: 1`, `DNT: 1` and bot or do-not-track IPs are not trackable. For an untracked submitter (kiosk or not) the submission stores no IP address and no tracking ID, the referer loses its fragment and every query parameter except `utm_campaign`, `utm_content`, `utm_medium`, `utm_source` and `utm_term`, the tracked contact is never looked up, and B53's kiosk rules apply. The request is marked untracked, so the points log, campaign event logs and contact audit entries it writes carry no IP. Mapped fields still create or update a contact, and form point actions still award points. In 7.2.x and earlier, kiosk submissions stored the IP on the submission and the device ID. [code: app/bundles/FormBundle/Model/SubmissionModel.php:142-167 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:321-322 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:350-355 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:426-435 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1295-1304 @7.x] [code: app/bundles/LeadBundle/Entity/UtmTag.php:352-362 @7.x] [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:176-187 @7.x] [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:270-302 @7.x] [PR #17847] [PR #17868] [PR #17908]

B53b. New in 7.3.0: an untracked submission with no contact-mapped fields has no contact (`lead_id` NULL). Contact submit actions, the `form.submit` campaign decision, the `form.submit` point action and campaign-source membership are all skipped for it. [code: app/bundles/FormBundle/Model/SubmissionModel.php:399-406 @7.x] [code: app/bundles/LeadBundle/EventListener/FormSubscriber.php:390-400 @7.x] [code: app/bundles/FormBundle/EventListener/CampaignSubscriber.php:68-76 @7.x] [code: app/bundles/FormBundle/EventListener/PointSubscriber.php:49-57 @7.x] [PR #17847]

B53c. New in 7.3.0: `form_track_submitters` (Configuration > Forms, "Track submitters on form submission") turns submitter tracking off for every form at once. The parameter default is true, so an upgraded install keeps tracking; the installer writes `false` into the local config of a new install. When it is off, each submission is handled as in B53a (no cookie, device or IP, existing `mtc_id`/`mautic_device_id` cookies ignored, mapped fields still create or update the contact matched by its unique identifier), and rendering no longer calls `ContactTracker::getContact()`: a form load creates no anonymous contact, auto-fill does nothing and progressive profiling sees no contact and no earlier submissions. A form inside a Focus Item follows the same rule; the Focus Item's own tracking is separate. [code: app/bundles/FormBundle/Config/config.php:150 @7.x] [code: app/bundles/FormBundle/Form/Type/ConfigFormType.php:32-41 @7.x] [code: app/bundles/InstallBundle/Install/InstallService.php:514-526 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:407-413,425,797 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:426-435 @7.x] [PR #17908]

B54. Docs: progressive profiling needs a server-rendered embed (JS, iframe, preview, landing page) and inspects at most 200 earlier submissions. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#limits-of-progressive-profiling]

## F. Submission pipeline and validation

B55. `/form/submit` accepts POST only (403 otherwise). `post` = `request['mauticform']`. The return URL is the posted `mauticform[return]`, else `HTTP_REFERER`, with `mauticError`/`mauticMessage` removed. Since 7.2.2 it is used only when it is trusted: relative (starts with `/` but not `//`), same-origin with `site_url` (scheme, host and port), or its scheme and host match a `cors_valid_domains` pattern (`fnmatch`, case-insensitive). URLs containing a backslash, or `@` outside a relative path, are rejected. An untrusted posted return is removed before `saveSubmission()`, so the stored referer falls back to the browser's `HTTP_REFERER`. Messenger mode = `post.messenger` is `1`, `'1'`, `true` or `'true'`; AJAX = query `ajax`. [code: app/bundles/FormBundle/Controller/PublicController.php:54-181 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:273-288 @7.x] [PR #16507]

B56. Pre-checks run in this order:
1. A missing or unknown form gives "unavailable".
2. A form whose publish-up date has not arrived (`pending`) gives an error with the publish-up date.
3. An expired form gives an error with the publish-down date.
4. Any other non-published state gives "unavailable".
5. The form is reloaded. If the submission limit is reached, the owner is notified and the limit message (or the default) is returned. [code: app/bundles/FormBundle/Controller/PublicController.php:200-271 @7.x]

B57. `saveSubmission()` order: (1) build `Submission` (now, form, page from `mauticpage`, IP and full referer only for a tracked submitter, see B53a); (2) validate each field; (3) get tracked contact and prune progressive-profiling errors; (4) on any error return errors and persist nothing; (5) `createLeadFromSubmit()` if contact/company fields are mapped; (6) ensure contact is managed, read tracking id; (7) upload files; (8) persist submission and results row; (9) transform file values to URLs; (10) run submit actions in order; (11) update contact with file URLs; (12) add the contact, if there is one, to published campaigns sourcing this form; (13) dispatch `FORM_ON_SUBMIT`; (14) return callback or submission event. [code: app/bundles/FormBundle/Model/SubmissionModel.php:125-424 @7.x]

B58. Captcha with an answer must be non-blank and equal to it; a honeypot must be blank. The error is the field's `errorMessage` or the translated default. Captcha values are never saved. [code: app/bundles/FormBundle/Model/SubmissionModel.php:197-205 @7.x] [code: app/bundles/FormBundle/Helper/FormFieldHelper.php:106-149 @7.x]

B59. An empty required value yields the field's `validationMessage` or `mautic.form.field.generic.validationfailed`. A required field with `showWhenValueExists=false` that was not posted at all is skipped. [code: app/bundles/FormBundle/Model/SubmissionModel.php:221-242 @7.x]

B60. A conditional field is processed only when `showForConditionalField($post)` is true: parent value present and (any + non-empty, or `notIn` → not in list, else in list). Otherwise it is skipped entirely (no required error, no result). [code: app/bundles/FormBundle/Entity/Field.php:863-895 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:217-219 @7.x]

B61. Non-empty values are filtered by type: `email`→email, `url`→url, `number`/`slider`→float, `checkboxgrp`/`radiogrp`/`select`→raw, others→string; custom fields use their `valueFilter`. [code: app/bundles/FormBundle/Helper/FormFieldHelper.php:23-101 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:250-277 @7.x]

B62. `email` gets Symfony `Email`, `url` gets Symfony `Url`; then every validator registered for the field type and for `form` is dispatched as a `ValidationEvent`; the first failure wins. [code: app/bundles/FormBundle/Model/SubmissionModel.php:269-283 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1250-1276 @7.x]

B63. Core validators: `tel` `international` and, new in 7.3.0, `tel` `country` (B63a); `email` `donotsubmit` (fnmatch on `do_not_submit_emails`) and `blockfreeemail`; `checkboxgrp` min/max. Core has no regex or length validator and no reCAPTCHA. [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:37-228 @7.x]

B63a. New in 7.3.0: a `tel` field has a "Country-specific validation" choice (`validation.country`, an ISO region code from the countries libphonenumber supports; none by default) and its own message (`validation.country_validationmsg`). A non-blank value must then contain only digits, spaces and phone punctuation with an optional leading `+`, and be a valid number for that region (`isValidNumberForRegion`), so national format is accepted. The error is the custom message, else the translated "Please enter a valid <country> phone number." The `international` check runs only when the country check passed or no supported country is set; with both on, the number must be valid for the country and parse without a default region, which needs the `+` form. An empty or whitespace-only value skips both. [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:115-180 @7.x] [code: app/bundles/FormBundle/Helper/PhoneCountryValidationHelper.php:11-43 @7.x] [code: app/bundles/FormBundle/Form/Type/FormFieldTelType.php:25-85 @7.x] [PR #15419]

B64. File fields read `request->files['mauticform'][alias]`, check size (`allowed_file_size`, MB) and extension (`allowed_file_extensions`); a missing file errors only when required; the stored value is the final file name under `<form_upload_dir>/<formId>/<fieldId>/`; JPEGs are EXIF-rotated. [code: app/bundles/FormBundle/Model/SubmissionModel.php:206-215 @7.x] [code: app/bundles/FormBundle/Validator/UploadFieldValidator.php:27-49 @7.x] [code: app/bundles/FormBundle/Helper/FormUploader.php:102-151 @7.x]

B65. `companyLookup` posts a company id, stores the company name and links the company. Arrays are stored joined by `, `. `{formfield=alias}` tokens resolve option labels from `properties.list`. [code: app/bundles/FormBundle/Model/SubmissionModel.php:292-309 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1278-1290 @7.x]

B66. `saveResult=false` fields are validated and mapped but their value is not written to the results row; the column still exists. [code: app/bundles/FormBundle/Model/SubmissionModel.php:307-309 @7.x] [code: app/bundles/FormBundle/Entity/SubmissionRepository.php:61-72 @7.x]

B67. The results insert quotes aliases that are SQL reserved words. [code: app/bundles/FormBundle/Entity/SubmissionRepository.php:25-48 @7.x]

B68. Each submission stores form, IP (none for untracked submitters since 7.3.0, B53a), contact, tracking id, `date_submitted` (UTC), referer and page, and since 7.3.0 `deleted_lead_id` (B101a). UTM values are stored only by the "Record UTM tags" action. For an untracked submitter that action (7.3.0) reads only the five campaign `utm_*` parameters, uses the submission's stripped referer, drops the query string from the stored URL and stores no user agent. [code: app/bundles/FormBundle/Entity/Submission.php:68-111 @7.x] [code: app/bundles/LeadBundle/EventListener/FormSubscriber.php:249-301 @7.x] [PR #17908]

B69. Files are uploaded before actions run. An action throwing `ValidationException` deletes the submission and its files and returns the violations as field errors. [code: app/bundles/FormBundle/Model/SubmissionModel.php:357-391 @7.x]

B70. `validateFieldValue` runs twice for non-empty core values, and `form`-level validators run once per field. [code: app/bundles/FormBundle/Model/SubmissionModel.php:273 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:280 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:1258 @7.x]

## G. Contact and company identification

B71. Only fields mapped to `contact` or `company` feed contact matching; with none mapped, the submission attaches to the tracked contact (possibly null) and no contact is created or updated. [code: app/bundles/FormBundle/Model/SubmissionModel.php:285-290 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:344-348 @7.x]

B72. Tracked, non-kiosk submissions start from `ContactTracker::getContact()`, which creates an anonymous contact and cookies for an unknown visitor. Unique-identifier fields (typically email) with non-empty values are looked up excluding the current contact. [code: app/bundles/FormBundle/Model/SubmissionModel.php:991-1076 @7.x] [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:49-78 @7.x]

B73. If a match is found, it is used as-is in these cases: kiosk mode (since 7.3.0, any untracked submitter); the found contact's unique fields conflict case-insensitively with the tracked contact's (both non-empty); or the tracked contact has no id. Otherwise the tracked contact is merged into the found one. The found contact keeps its id and the anonymous contact is deleted. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1077-1116 @7.x]

B74. For a tracked submitter, when submitted unique values conflict with the current contact's, a new contact is created instead of overwriting. Example: the tracked contact has email A and the form submits email B, which matches nobody. The result is a new contact B. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1118-1138 @7.x]

B75. Values apply through `LeadModel::setFieldValues($lead, $data, false, true, true)`. Empty submitted values never clear existing values. Invalid values are dropped. Non-empty values always overwrite; there is no "only if empty" option. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1155 @7.x] [code: app/bundles/LeadBundle/Model/LeadModel.php:597-668 @7.x]

B76. Pseudo-fields: `stagebyname` sets the stage and logs it (warning if missing); `ownerbyemail`/`ownerbyid` set the owner when a user is found. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1161-1196 @7.x]

B77. The contact gets `lastActive`, a `LeadManipulator('form','submission',id,name)`, is saved, then (tracked submitters only) becomes the tracked contact with cookies and gets the request IP. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1140-1213 @7.x]

B78. A `companyLookup` field links its company directly; otherwise company-mapped values go through `IdentifyCompanyHelper::identifyLeadsCompany`, which finds or creates the company, updates it, sets it primary and logs the change. [code: app/bundles/FormBundle/Model/SubmissionModel.php:1215-1242 @7.x]

B79. Contact merges move all submissions to the winner (`LEAD_POST_MERGE`). [code: app/bundles/FormBundle/EventListener/LeadSubscriber.php:87-90 @7.x]

B80. `ContactTracker::getContact()` returns null for logged-in Mautic users and `Blocked-Tracking` cookies, so such test submissions get `lead_id` NULL unless fields are mapped. [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:51-60 @7.x]

## H. Submit actions

B81. Actions run in `action_order`, only if their type is still registered; each is dispatched separately on its `eventName` with the action set on the `SubmissionEvent`. [code: app/bundles/FormBundle/Model/SubmissionModel.php:965-975 @7.x]

B82. Contact actions act on `ContactTracker::getContact()` (the contact resolved in B77), except `lead.remove_do_not_contact`, which uses `$event->getLead()`. Since 7.3.0 they return early when the submission has no contact, so a kiosk submission without mapped fields no longer changes the contact the device cookie points to (and "Adjust contact's points" no longer fails with a 500). The points log takes its IP from the submission. [PR #17847] [code: app/bundles/LeadBundle/EventListener/FormSubscriber.php:165-400 @7.x]

B83. `email.send.lead` ignores DNC (`ignoreDNC => true`). [code: app/bundles/EmailBundle/EventListener/FormSubscriber.php:83-87 @7.x]

B84. `form.repost` POSTs non-button values (keys remappable), `mautic_contact` (an empty array when the submission has no contact) and `mautic_form` with `X-Forwarded-For` (only when the submission has an IP) and optional `authorization_header`, 15 s timeout. A `redirect` in the response becomes a redirect. `error`/`errors`/non-2xx raises `ResponseParsingException`. `violations` raise `ValidationException` (submission deleted). On failure `failure_email` receives the data with passwords masked. [code: app/bundles/FormBundle/EventListener/FormSubscriber.php:191-354 @7.x]

B85. `asset.download` registers callback `asset.download_file`, which returns `download` in messenger mode or a themed page with the link; the URL carries `lead` and `channel=form`. [code: app/bundles/AssetBundle/EventListener/FormSubscriber.php:63-150 @7.x]

B86. Emails sent by earlier actions are not rolled back when a later action rejects the submission. [code: app/bundles/FormBundle/Model/SubmissionModel.php:380-391 @7.x]

## I. Post-submit response

B87. Post-submit callbacks are dispatched after `saveSubmission`; a listener that stops propagation and sets a response short-circuits (direct `Response` in standard mode, JSON data in messenger mode). [code: app/bundles/FormBundle/Controller/PublicController.php:370-399 @7.x] [code: app/bundles/FormBundle/Controller/PublicController.php:476-494 @7.x]

B88. Messenger/AJAX JSON keys: `success`, `validationErrors` or `errorMessage`, `results`, `redirect`, `hideform`, `successMessage` (joined `<br /><br />`), `download`, `formName`. `?ajax=1` returns `JsonResponse`; `/form/submit/ajax` adds `message`/`type`. [code: app/bundles/FormBundle/Controller/PublicController.php:404-497 @7.x] [code: app/bundles/FormBundle/Controller/AjaxController.php:138-160 @7.x]

B89. Standard POST: errors → redirect to the trusted return URL (B55) with `?mauticError=<html>#<alias>`; `redirect` → 302 to the saved URL; `return` → 302 to the trusted return URL (+`mauticMessage` if set); `message`/`hideform`, or no trusted return URL → session message and `/form/message` (theme `message.html.twig`), which for `return` is the translated "Thank you" text. [code: app/bundles/FormBundle/Controller/PublicController.php:499-563 @7.x]

B90. `hideform` behaves as `message` on the standard path; only the JS path hides the form. [code: app/bundles/FormBundle/Controller/PublicController.php:446-458 @7.x]

B91. `{formfield=alias}`, `{contactfield=alias}` (resolved contact) and `{pagelink=ID}` are replaced in the redirect URL and message after success. [code: app/bundles/FormBundle/Controller/PublicController.php:711-733 @7.x]

B92. The API default `postAction` is `return`; the entity default is `message`. [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:398-416 @7.x] [code: app/bundles/FormBundle/Entity/Form.php:107 @7.x]

## J. Campaigns, points, webhooks, timeline, counts

B93. Since 7.1 every form can be a campaign source and trigger campaigns; form type is deprecated. [code: app/bundles/FormBundle/Entity/Form.php:778-800 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]

B94. A contact submitting a form that is a source of a published campaign is added via `MembershipManager::addContact` before `FORM_ON_SUBMIT`. Since 7.3.0 a submission without a contact is skipped. [code: app/bundles/FormBundle/Model/SubmissionModel.php:399-406 @7.x]

B95. Campaign decision `form.submit` fires in real time through `RealTimeExecutioner` (since 7.3.0 only when the submission has a contact); condition `form.field_value` is not met when the form or the field no longer exists (7.3.0, [PR #17928]), else compares stored results with `=,!=,gt,gte,lt,lte,like,!like,startsWith,endsWith,contains`. [code: app/bundles/FormBundle/EventListener/CampaignSubscriber.php:45-150 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:823-884 @7.x]

B96. Point action `form.submit` fires on `FORM_ON_SUBMIT` when the submission has a contact (7.3.0), without storing the IP for an untracked submitter; webhook `mautic.form_on_submit` uses serializer groups `submissionDetails, ipAddress, leadList, pageList, formList`. [code: app/bundles/FormBundle/EventListener/PointSubscriber.php:46-57 @7.x] [code: app/bundles/FormBundle/EventListener/WebhookSubscriber.php:44-59 @7.x]

B97. The timeline shows `form.submitted` with referer and every non-empty saved value (files as links). [code: app/bundles/FormBundle/EventListener/LeadSubscriber.php:39-85 @7.x]

B98. `forms.submission_count` changes atomically on submission persist/remove, never below 0; deleting submissions below the limit reopens the form. [code: app/bundles/FormBundle/EventListener/SubmissionSubscriber.php:30-46 @7.x] [code: app/bundles/FormBundle/Entity/FormRepository.php:304-327 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#submission-limits]

B98a. New in 7.3.0: a second count, the recorded total, lives in `form_submission_totals` (one row per form and UTC hour, unique on `form_id`+`hour`, `ON DELETE CASCADE` with the form). `SubmissionTotalSubscriber` adds one on `FORM_ON_SUBMIT` with a single `INSERT … ON DUPLICATE KEY UPDATE`. It skips the write when `aggregate_analytics` is off and when the path of the submission's referer equals the admin preview route for that form (`mautic_form_action`, `objectAction=preview`); a submission from the public `/form/{id}` page counts. The total never goes down: deleting results or contacts does not touch it. It is not linked to any contact, and the submission limit keeps using `forms.submission_count`. Migration `Version20261113100000` creates the table and back-fills it from `form_submissions`, one day per statement from the newest day back, so an interrupted run can be repeated; `--dry-run` skips the back-fill. [code: app/bundles/FormBundle/Entity/SubmissionTotal.php:17-47 @7.x] [code: app/bundles/FormBundle/Entity/SubmissionTotalRepository.php:18-39 @7.x] [code: app/bundles/FormBundle/EventListener/SubmissionTotalSubscriber.php:36-67 @7.x] [code: app/migrations/Version20261113100000.php @7.x] [PR #17966]

B99. Form details show a submissions chart, total and unique (`COUNT(DISTINCT lead_id)`) counts and the audit log. Since 7.3.0 there is a third card, "Submissions recorded" (`SubmissionModel::getSubmissionTotal()`), and the chart is built from the recorded totals (`getSubmissionTotalsLineChartData()`, a sum of `form_submission_totals.total`) instead of the submission rows, so neither drops when results are deleted. [code: app/bundles/FormBundle/Controller/FormController.php:228-283 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:875-896 @7.x] [code: app/bundles/FormBundle/Resources/views/Form/details.html.twig:178-183 @7.x] [PR #17966]

## K. Results, export and API

B100. The results list joins the results table with `form_submissions` and `ip_addresses`. It shows only `save_result=1`, non-view-only columns. Default order is `date_submitted DESC`, and filters persist in the session. [code: app/bundles/FormBundle/Controller/ResultController.php:64-208 @7.x] [code: app/bundles/FormBundle/Entity/SubmissionRepository.php:50-180 @7.x]

B101. Deleting results needs `editown|editother` and removes files, the results row and the submission (count decremented). [code: app/bundles/FormBundle/Controller/ResultController.php:345-400 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:464-495 @7.x]

B101a. New in 7.3.0: when a contact is deleted through the contact model (`LEAD_PRE_DELETE`), its id is copied to `form_submissions.deleted_lead_id` before the foreign key sets `lead_id` to NULL; the submission and its results row stay. `mautic:forms:delete-submissions-of-deleted-contacts` then deletes, for every form or for `--form-id`/`-i` (or all but `--exclude`/`-d`, repeatable; the two cannot be combined), the submissions with `lead_id IS NULL AND deleted_lead_id IS NOT NULL`, their results rows and their uploaded files, in batches of `--batch-limit`/`-l` (default 1000), and lowers `forms.submission_count` in the same transaction (never below 0). `--dry-run` only counts. A submission whose file could not be removed is kept and reported. Submissions that never had a contact, whose contact was deleted before 7.3.0, or whose contact was deleted without the contact model (for example by `mautic:maintenance:cleanup`, also with `--gdpr`) are never selected. The recorded total (B98a) is not changed. [code: app/bundles/FormBundle/EventListener/LeadSubscriber.php:92-99 @7.x] [code: app/bundles/FormBundle/Entity/SubmissionRepository.php:604-612,721-773 @7.x] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:24-157,162-254 @7.x] [code: app/migrations/Version20261119000000.php @7.x] [PR #18232]

B102. Export (`csv`, `html`, `xlsx`) needs admin or `form:export:enable`; columns: submission id, contact id, date (UTC), IP, referer, saved field labels. [code: app/bundles/FormBundle/Controller/ResultController.php:286-343 @7.x] [code: app/bundles/FormBundle/Model/SubmissionModel.php:522-622 @7.x]

B103. "Add to segment" from results uses the distinct contact ids of the filtered results. [code: app/bundles/FormBundle/Controller/ResultController.php:463-553 @7.x]

B104. File downloads are public only when the field's `public` property is set; otherwise `viewown|viewother` is required. [code: app/bundles/FormBundle/Controller/ResultController.php:210-284 @7.x]

B105. API create/edit: fields without `id` are new; aliases are cleaned and must be unique in the request (400); each field and action is validated through its form type (400); `PUT` removes fields/actions absent from the payload, `PATCH` keeps them; unknown field id → 404. [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:132-326 @7.x]

B105a. Fixed in 7.2.3 (and in 7.3.0): a field of a plugin type registered through `FORM_ON_BUILD` and created through the API gets its template and form type from the server-side registry. Client-supplied `isCustom` and `customParameters` are ignored and overwritten on every create or update (`isCustom=false`, `customParameters=[]` for a core type), which also repairs malformed metadata. Before this, such a field was saved as a plain field, rendering failed with a Twig loader error, and retries created duplicate fields. [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:229-251 @7.x] [PR #18163]

B105b. Since 7.2.3 the API refuses a field whose `type` is neither `button`, a `FormFieldHelper` type nor a registered plugin field: 400 with "Form field type "<type>" is not registered." For a new form the explicit types of new fields are checked before the form is saved, so no form row is left behind. [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:147-161,235-237,374-390 @7.x] [code: app/bundles/FormBundle/Model/FormModel.php:671-674 @7.x] [PR #18163]

B106. The submissions API is read-only (list, by id, by contact). Results are flattened to `alias => value`. Permission is checked on the parent form. There is no API endpoint for posting a submission; clients POST to `/form/submit`. [code: app/bundles/FormBundle/Controller/Api/SubmissionApiController.php:60-143 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst]

B107. `DELETE /forms/{id}/fields/delete` and `/actions/delete` require `editown|editother`. [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:73-128 @7.x]

B108. `form_results_data_sources=true` turns each results table into a report source. [code: app/bundles/FormBundle/EventListener/ReportSubscriber.php:132-171 @7.x]

B108a. The forms list accepts the search commands `is:published`, `is:unpublished`, `is:uncategorized`, `is:mine`, `is:expired`, `is:pending`, `has:results`, `category:`, `name:` and `project:`. `has:actions` (forms with at least one submit action, an `EXISTS` subquery) is new in 7.3.0 and is also a quick filter ("With actions"). [code: app/bundles/FormBundle/Entity/FormRepository.php:270-287 @7.x] [code: app/bundles/FormBundle/Entity/FormRepository.php:155-166 @7.x] [PR #18077]

## L. Landing pages, tokens and A/B

B109. `{form=ID}` in a landing page becomes the form HTML with hidden `mauticform[mauticpage]` (published), an "unpublished" notice for users who may view it, or nothing. [code: app/bundles/FormBundle/EventListener/PageSubscriber.php:65-102 @7.x] [code: app/bundles/FormBundle/Helper/TokenHelper.php:18-54 @7.x]

B110. Submission rate is an A/B winner criterion (`form.submissions`) for pages and emails. [code: app/bundles/FormBundle/EventListener/DetermineWinnerSubscriber.php:30-120 @7.x]

B111. Unpublished forms are hidden from JS embeds; manually copied HTML still renders but submissions are refused. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form] [code: app/bundles/FormBundle/Controller/PublicController.php:200-252 @7.x]

## M. Known performance and race behaviour

B112. The submission-limit check reads `submission_count` without a lock, so concurrent submissions can exceed the limit by one or more. [code: app/bundles/FormBundle/Controller/PublicController.php:263-271 @7.x]

B113. `setFieldValues(..., fetchSocialProfiles=true)` can call integration profile lookups during the public request. [code: app/bundles/LeadBundle/Model/LeadModel.php:553-569 @7.x]

B114. Progressive-profiling forms bypass the cache and query up to 200 submissions per render; the timeline listener loads entities per row (N+1). [code: app/bundles/FormBundle/Model/FormModel.php:375-405 @7.x] [code: app/bundles/FormBundle/EventListener/LeadSubscriber.php:58-62 @7.x]

B115. `getCustomComponents()` caches in a `static` for the process lifetime; long-running workers miss later-enabled plugins until restart. [code: app/bundles/FormBundle/Model/FormModel.php:645-669 @7.x]

B116. `createTableSchema` only adds columns; a direct DB rename of a form or field alias orphans tables/columns (hence the cleanup commands). [code: app/bundles/FormBundle/Model/FormModel.php:538-563 @7.x]

B117. `FormBuilderEvent::addValidator` checks key collisions against `$this->fields`, so duplicate validator keys silently overwrite; `getValidators()` keeps one validator per field type. [code: app/bundles/FormBundle/Event/FormBuilderEvent.php:160 @7.x] [code: app/bundles/FormBundle/Event/FormBuilderEvent.php:195-215 @7.x]

B118. Plugin objects collected through `ON_OBJECT_COLLECT` are not applied by `SubmissionModel`; only `contact`/`company` values are, so a plugin must consume results itself. [code: app/bundles/FormBundle/Model/SubmissionModel.php:286 @7.x]
