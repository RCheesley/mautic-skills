# Forms — what the official docs say

URL abbreviations, used only in this paragraph: F = https://docs.mautic.org/en/7.2/components/forms.html. Every
citation below spells out the full URL.

## 1. User docs (docs.mautic.org, Components > Forms)

Form-level options
- Create at Components > Forms > New; set details and the submit action, add fields, add actions, save. [docs: https://docs.mautic.org/en/7.2/components/forms.html#creating-a-new-form]
- All Forms can trigger Campaigns, can use every Form action, and can be a Campaign Contact source. [docs: https://docs.mautic.org/en/7.2/components/forms.html#creating-a-new-form]
- Unpublished Forms are invisible when embedded with JavaScript. Manually copied HTML stays visible, but submissions are refused with an error. Publish at/Unpublish at bound the submission window. [docs: https://docs.mautic.org/en/7.2/components/forms.html#creating-a-new-form]
- Disable search indexing = Yes sends a `noindex` header. [docs: https://docs.mautic.org/en/7.2/components/forms.html#creating-a-new-form]
- Kiosk mode = Yes: no cookies, no IP association ("data entry mode") for shared devices at events. [docs: https://docs.mautic.org/en/7.2/components/forms.html#creating-a-new-form]
- Forms on a website outside Mautic need that site's domain in CORS **Valid Domains**, even when Restrict Domains is No. Mautic returns the visitor only to a relative URL, a URL on the Mautic site or a Valid Domains URL. Otherwise it ignores the return URL and records only the browser's referrer. A "Remain at Form" form submitted without Mautic's JavaScript then shows a Mautic "Thank you!" page. Redirect URL actions are unaffected. Added to the 7.2 docs for [PR #16507]. [docs: https://docs.mautic.org/en/7.2/components/forms.html#adding-forms-to-pages]
- New in 7.3 (7.3 docs branch): the Kiosk Mode toggle reads **Protect visitor privacy** / **Track visitor data**. With protection on, Mautic sets no tracking cookies and stores no IP address or device, so the Results IP column stays empty. A form with no Contact-mapped fields then has no Contact, so Contact actions, Campaigns and Point Actions are skipped. An email that matches an existing Contact updates that Contact (no longer "always creates a new Contact"). [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst]
- New in 7.3 (7.3 docs branch, added 2026-12-04): a section "Finding Forms with Form actions". The Forms list **Quick filters** funnel has **With actions** under **Others**; applying it puts `has:actions` in the search box, and the command can be typed and combined with `is:expired`, `is:pending`, `has:results` and the others. The search page lists `has:actions` as "Forms with at least one Form action". This matches the code [PR #18077]. [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [docs: github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [code: app/bundles/FormBundle/Entity/FormRepository.php:155-166 @7.x]
- Use Theme style (also called Render style) = Yes applies Theme or Attributes-tab styling; Theme selects one with Form styling (check the Features column). [docs: https://docs.mautic.org/en/7.2/components/forms.html#creating-a-new-form]
- Submissions limit: Maximum submissions (blank = unlimited) and Limit reached message; at the limit the owner is notified; deleting submissions reopens the Form. [docs: https://docs.mautic.org/en/7.2/components/forms.html#submission-limits]
- Successful Submit Action: Remain at Form, Redirect URL, Display message. Placeholders `{contactfield=ALIAS}`, `{formfield=ALIAS}` and `{pagelink=ID}` are replaced at submission. [docs: https://docs.mautic.org/en/7.2/components/forms.html#details]

Fields
- Types: CAPTCHA, Checkbox Group, Date, Date/time, Description, Email, File, HTML area, Hidden, Select: Country, Page break, Number, Password, Phone, Radio group, Rating, Select, Slider, Social login, Text: Short answer, Text: Paragraph, URL. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]
- CAPTCHA is a question/answer or a hidden honeypot. It is recommended on every Form. reCAPTCHA comes only through third-party Plugins. Default error: `The answer to "{label}" is incorrect. Please try again`. [docs: https://docs.mautic.org/en/7.2/components/forms.html#captcha]
- Checkbox group can be a single consent checkbox; maps to boolean and select-multiple Contact fields, not select. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]
- Email is the default Contact identifier; include at least one Email field. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]
- File: limit of 1,000 submissions with the same filename; files can be attached in "Send Form results"; properties allowed extensions, max size, public link, set as profile image. [docs: https://docs.mautic.org/en/7.2/components/forms.html#file]
- Password must not be mapped to the Contact profile; it is for posting to another system. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]
- Phone maps to the Phone field and validates international format with a country code. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]
- Rating: 1–10 symbols (default 5), symbol choice, colours `#f5b301`/`#cccccc`, no default value. [docs: https://docs.mautic.org/en/7.2/components/forms.html#rating]
- Text: Short answer = 255 characters; Paragraph up to 65,535. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]
- Field tabs: General, Mapped field, Validation, Properties, Attributes, Behavior. Save result = No keeps data out of the submissions table but still updates a mapped Contact field. [docs: https://docs.mautic.org/en/7.2/components/forms.html#general]
- Without a mapping, data is not saved to the Contact. [docs: https://docs.mautic.org/en/7.2/components/forms.html#mapped-field]
- Attributes (HTML name, label/input/container attributes) are ignored when Render style is No. [docs: https://docs.mautic.org/en/7.2/components/forms.html#attributes]
- Behavior: Show when value exists (default Yes), Show after X submissions (1–200), Auto-fill data, Read only. Auto-fill only appears when the global "Enable form field auto-fill from contact data" is on. [docs: https://docs.mautic.org/en/7.2/components/forms.html#behavior]

Progressive profiling
- Keep an Email field and the submit button always visible. [docs: https://docs.mautic.org/en/7.2/components/forms.html#configuration-of-progressive-profiling]
- Enabling it disables HTML caching; at most 200 previous submissions are searched; it works on preview, public pages, JS embeds and iframes, not static HTML; kiosk mode turns it off. [docs: https://docs.mautic.org/en/7.2/components/forms.html#limits-of-progressive-profiling]
- "Maximum fields displayed at a time" caps visible fields. [docs: https://docs.mautic.org/en/7.2/components/forms.html#fields]

Actions
- Add to Company's Score; Adjust Contact's Points; Modify Contact's Segments (meant for static Segments); Modify Contact's Tags; Record UTM Tags (of the hosting page); Remove Contact from DNC; Download an Asset (Asset or newest in Category); POST results to another Form (URL, failure emails, auth header, alias mapping); Push Contact to Integration; Send Email to Contact; Send Email to User (tokens resolve with Contact data); Send Form results (To required; tokens available only after fields exist). [docs: https://docs.mautic.org/en/7.2/components/forms.html#form-actions]

Embedding and maintenance
- Shortcodes: Landing Page `{form=ID}`, WordPress `[mautic type="form" id=ID]`, Joomla `{mauticform ID}`, Drupal 7 `{mauticform id=ID width=300px height=300px}`. [docs: https://docs.mautic.org/en/7.2/components/forms.html#shortcodes]
- Embedded (JavaScript, recommended; IFrame needs width/height) stays in sync. Self-hosted = JS once per page + HTML, not updated until re-copied. Snippets use the configured Site URL. [docs: https://docs.mautic.org/en/7.2/components/forms.html#embedded] [docs: https://docs.mautic.org/en/7.2/components/forms.html#self-hosted]
- Conditional fields: parent Select, Select-Multiple or Boolean; child with including/excluding values or Any value. [docs: https://docs.mautic.org/en/7.2/components/forms.html#adding-conditional-fields-to-a-mautic-form]
- Blocked domains in Configuration > Forms (one per line, `*domain` wildcard), applied per Email field by Validation > Domain name submission filter. [docs: https://docs.mautic.org/en/7.2/components/forms.html#blocking-form-submissions-from-specified-domains]
- Cleanup commands `mautic:forms:delete-results-table` and `mautic:forms:delete-orphan-form-submission-records-from-form-results-table` (batches of 5,000). [docs: https://docs.mautic.org/en/7.2/components/forms.html#deleting-orphan-form-results-tables] [docs: https://docs.mautic.org/en/7.2/components/forms.html#deleting-orphan-form-submission-records]

Docs gaps for 7.3.0 (checked on the 7.3 docs branch at `eae56fb`, 2026-12-04; code wins)
- **Track submitters on form submission** is not in the Form settings list, which still has only the domain block list and the auto-fill switch. The code has the setting, on for upgrades and off for new installs. Docs PRs mautic/user-documentation#1068 (7.3) and #1069 (8.0) are named in the core PR but are not on the branches; both were still open, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1068, open] (7.3) [docs PR: mautic/user-documentation#1069, open] (8.0). [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] [code: app/bundles/FormBundle/Form/Type/ConfigFormType.php:32-41 @7.x] [PR #17908]
- The **Submissions recorded** card and the totals-based chart are not described (docs PR mautic/user-documentation#1081 is named in the core PR). The only mention of totals is under **Record aggregate analytics**, which gives "the number of submissions a Form receives" as its example. [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] [code: app/bundles/FormBundle/Resources/views/Form/details.html.twig:178-183 @7.x] [PR #17966] An open docs PR documents this for 7.3 only, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1081, open] (7.3); no 8.0 docs PR was open.
- `mautic:forms:delete-submissions-of-deleted-contacts` is missing from the cleanup-commands section, which lists the two older commands only (docs PRs mautic/user-documentation#1209 and #1210 are named in the core PR). [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:24-51 @7.x] [PR #18232] Both docs PRs were still open, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1209, open] (7.3) [docs PR: mautic/user-documentation#1210, open] (8.0); the draft follow-ups mautic/user-documentation#1245 and #1246 also say `mautic:maintenance:cleanup --gdpr` records the deleted Contacts in their submissions, which describes unmerged core work, while the 7.3.0 command help says the submissions of Contacts that `--gdpr` deletes are kept [docs PR: mautic/user-documentation#1245, open, draft] [docs PR: mautic/user-documentation#1246, open, draft] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:27-35 @7.x].
- **Country-specific validation** on the Phone field is not described, and the Phone bullet still says the field "validates numbers using the international format" and "requires a country code". In code both checks are optional and off by default, and the country check accepts national format (docs PR mautic/user-documentation#1284 is named in the core PR). [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:115-180 @7.x] [PR #15419] An open docs PR documents this for 7.3 only, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1284, open] (7.3); no 8.0 docs PR was open.
- How Forms handle submissions from visitors Mautic does not track (DNT, GPC, bot) is not described; the settings page only lists the general tracking filter [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] [PR #17868]. An open docs PR documents them, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1062, open] (7.3) [docs PR: mautic/user-documentation#1063, open] (8.0); it says Mautic removes the whole query string from the referrer, but in 7.3.0 the referrer keeps its `utm_*` campaign tags [code: app/bundles/FormBundle/Model/SubmissionModel.php:1292-1304 @7.x] [PR #17908].

## 2. Theme docs

- `form.html.twig` renders `/form/ID`, Landing Page embeds and iframes, and outputs `message`, `header`, `content`. [devdocs: https://devdocs.mautic.org/en/7.2/themes/getting_started.html#twig-files]
- Form styling overrides: `html/MauticFormBundle/Builder/_style.html.twig`, `form.html.twig`, `Field/` templates; point `@MauticForm` includes at `@themes/MyTheme/...`. [devdocs: https://devdocs.mautic.org/en/7.2/themes/forms.html]
- `config.json` `features` may include `form`, which requires `html/form.html.twig`. [devdocs: https://devdocs.mautic.org/en/7.2/themes/getting_started.html#configuration-file]
- Uploaded theme templates run in a Twig sandbox: only `get*`/`is*`/`has*` methods on Mautic and Plugin objects, no setters or `__toString`. Form templates may also call `showForContact`, `increaseDisplayedFields`, `generateFormName`, `setCustomParameters`, `setType` and `convertToArray`. A theme form override that calls anything else throws `SecurityNotAllowedMethodError`. [devdocs: https://devdocs.mautic.org/en/7.2/themes/getting_started.html#template-sandbox-restrictions]

## 3. Developer docs — Form JS hooks

- Hooks work for manual or automatic embeds, not iframes. Declare `MauticFormCallback` once in the head, then set `MauticFormCallback['<formName>']` before the Form loads. The name is the `data-mautic-form` value. [devdocs: https://devdocs.mautic.org/en/7.2/form_hooks/getting_started.html]
- General hooks: `onSubmitButtonEnable`/`onSubmitButtonDisable` (true skips default), `onShowNextPage`/`onShowPreviousPage(pageNumber)`, `onMessageSet({message,type})`. [devdocs: https://devdocs.mautic.org/en/7.2/form_hooks/general_hooks.html]
- Validation hooks: `onValidate` (true = skip and submit, false = block, null = default), `onValidateStart`, `onValidateEnd(isFormValid)`, `onErrorMark({containerId, valid, validationMessage})`, `onErrorClear(containerId)`. [devdocs: https://devdocs.mautic.org/en/7.2/form_hooks/validation_hooks.html]
- Response hooks: `onResponse(response)` with `download`, `redirect`, `validationErrors`, `errorMessage`, `success`, `successMessage`; `onResponseStart`, `onResponseEnd`. [devdocs: https://devdocs.mautic.org/en/7.2/form_hooks/response_hooks.html]

## 4. Developer docs — plugin extension

- Listen to `FormEvents::FORM_ON_BUILD` (`FormBuilderEvent`). [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/forms.html]
- `addFormField($id, [...])`: required `label`, `formType`, `template`; optional `help`, `formTypeOptions`, `formTypeCleanMasks`, `formTypeTheme`, `valueFilter`, `valueConstraints`, `builderOptions`. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/forms.html#form-fields]
- `addSubmitAction($id, [...])`: required `label`, `eventName`; optional `description`, `formType`, `formTypeOptions`, `formTypeCleanMasks`, `formTypeTheme`, `template`, `group`. Use `setPostSubmitCallbackResponse()` or `setPostSubmitCallback()` to act after all actions. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/forms.html#form-submit-actions]
- `addValidator($id, [...])`: required `eventName`; optional `fieldType`, `formType`; listeners get `ValidationEvent` and call `failedValidation()`. `ON_FORM_VALIDATE` runs for all fields. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/forms.html#form-validations]
- Symfony form types in plugins: sanitize with `CleanFormSubscriber`; validate with `loadValidatorMetadata`, attributes or `constraints`; 8.0 requires named-argument constraints. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/forms_advanced.html#data-validation] [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/forms_advanced.html#data-validation]

## 5. REST API docs

| Method | Path | Notes |
|---|---|---|
| GET | `/api/forms/ID` | form with fields and actions |
| GET | `/api/forms` | `searchFilter` (over HTTP the code reads `search` and `published`, not `publishedOnly` [code: app/bundles/ApiBundle/Controller/FetchCommonApiController.php:167,205 @7.x]), `start`, `limit` (30), `orderBy`, `orderByDir`, `publishedOnly`, `minimal` |
| POST | `/api/forms/new` | `name`, `postActionProperty`, `fields`, `actions`; `postAction` (`return`, `redirect`, `message`) |
| PUT/PATCH | `/api/forms/ID/edit` | include field `id` to update; omit to add |
| DELETE | `/api/forms/ID/delete` | |
| DELETE | `/api/forms/ID/fields/delete`, `/api/forms/ID/actions/delete` | arrays of ids |
| GET | `/api/forms/ID/submissions`, `/api/forms/ID/submissions/SID`, `/api/forms/ID/submissions/contact/CID` | read-only |

Source for the table: [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html]
- Field types, field properties and action properties are listed (mirrored in code-map.md). [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html#form-field-types] [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html#form-action-types]
- Map with `mappedObject` + `mappedField`; `leadField` still accepted. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html#mapped-fields]
- Creating a Form via API: include a `button` field. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html#create-form]
- 8.0: `formType` removed from responses and ignored on input. [devdocs: https://devdocs.mautic.org/en/8.0/rest_api/forms.html#form-properties]
- Not documented on any branch: since 7.2.3 an unregistered field `type` is answered with 400, and `isCustom`/`customParameters` sent by the client are ignored. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html#form-field-properties] [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:229-251,374-390 @7.x] [PR #18163]
- Not documented: posting a submission through the API, permissions per endpoint, error formats. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/forms.html]

## 5a. Knowledge base

- "How to capture email addresses using a form and assets" still asks the reader to choose between a Campaign form and a Standalone form. Form types were deprecated in 7.1, the builder no longer offers the choice, and every form can be a campaign source. It also points to Google reCAPTCHA, which core does not ship. [kb: https://kb.mautic.org/article/how-to-capture-email-addresses-using-a-form-and-assets.html] [code: app/bundles/FormBundle/Entity/Form.php:778-800 @7.x]
- "How to validate email addresses in a Mautic form using JavaScript" adds a regex check in page JavaScript. Core has no regex validator, so this check runs only in the browser and can be bypassed by a direct POST. [kb: https://kb.mautic.org/article/how-to-validate-email-addresses-in-a-mautic-form-using-javascript.html] [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:37-228 @7.x]

## 6. Terminology

Use: Form, Form Field, Form action, Successful Submit Action, Kiosk mode, Progressive profiling, Landing Page, Contact,
Company, Segment, Campaign, Theme, Plugin. Embed modes are named Shortcodes, Embedded (Via JavaScript, Via IFrame),
Self-hosted. [docs: https://docs.mautic.org/en/7.2/components/forms.html]

## 7. Documentation gaps

The user docs do not cover form types (now removed), results storage, export, permissions, page-break behaviour, the
JS SDK internals, or Number/Slider settings. The devdocs plugin page has no lifecycle events, Twig guidance or
conditional fields, and was not updated for 8.0 class-name dispatch. [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/forms.html]
The 8.0 event-listener page does cover the 8.x move of form and form-field save and delete events to the generic
`EntityPreSave`/`EntityPostSave`/`EntityPreDelete`/`EntityPostDelete` events (docs updated 2026-12-09). [devdocs: https://devdocs.mautic.org/en/8.0/plugins/event_listeners.html#entity-save-and-delete-events]
The 8.0 user docs drop the Social login field from the field list. [docs: github.com/mautic/user-documentation/blob/8.0/docs/components/forms.rst]
