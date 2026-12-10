# Forms — what the official docs say

URL abbreviations, used only in this paragraph: F = https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst. Every
citation below spells out the full URL.

## 1. User docs (docs.mautic.org, Components > Forms)

Form-level options
- Create at Components > Forms > New; set details and the submit action, add fields, add actions, save. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]
- All Forms can trigger Campaigns, can use every Form action, and can be a Campaign Contact source. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]
- Unpublished Forms are invisible when embedded with JavaScript. Manually copied HTML stays visible, but submissions are refused with an error. Publish at/Unpublish at bound the submission window. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]
- Disable search indexing = Yes sends a `noindex` header. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]
- Kiosk mode = Yes: no cookies, no IP association ("data entry mode") for shared devices at events. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]
- Forms on a website outside Mautic need that site's domain in CORS **Valid Domains**, even when Restrict Domains is No. Mautic returns the visitor only to a relative URL, a URL on the Mautic site or a Valid Domains URL. Otherwise it ignores the return URL and records only the browser's referrer. A "Remain at Form" form submitted without Mautic's JavaScript then shows a Mautic "Thank you!" page. Redirect URL actions are unaffected. Added to the 7.2 docs for [PR #16507]. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#adding-forms-to-pages]
- New in 7.3 (7.3 docs branch): the Kiosk Mode toggle reads **Protect visitor privacy** / **Track visitor data**. With protection on, Mautic sets no tracking cookies and stores no IP address or device, so the Results IP column stays empty. A form with no Contact-mapped fields then has no Contact, so Contact actions, Campaigns and Point Actions are skipped. An email that matches an existing Contact updates that Contact (no longer "always creates a new Contact"). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst]
- New in 7.3 (7.3 docs branch, added 2026-12-04): a section "Finding Forms with Form actions". The Forms list **Quick filters** funnel has **With actions** under **Others**; applying it puts `has:actions` in the search box, and the command can be typed and combined with `is:expired`, `is:pending`, `has:results` and the others. The search page lists `has:actions` as "Forms with at least one Form action". This matches the code [PR #18077]. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [code: app/bundles/FormBundle/Entity/FormRepository.php:155-166 @7.x]
- Use Theme style (also called Render style) = Yes applies Theme or Attributes-tab styling; Theme selects one with Form styling (check the Features column). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#creating-a-new-form]
- Submissions limit: Maximum submissions (blank = unlimited) and Limit reached message; at the limit the owner is notified; deleting submissions reopens the Form. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#submission-limits]
- Successful Submit Action: Remain at Form, Redirect URL, Display message. Placeholders `{contactfield=ALIAS}`, `{formfield=ALIAS}` and `{pagelink=ID}` are replaced at submission. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#details]

Fields
- Types: CAPTCHA, Checkbox Group, Date, Date/time, Description, Email, File, HTML area, Hidden, Select: Country, Page break, Number, Password, Phone, Radio group, Rating, Select, Slider, Social login, Text: Short answer, Text: Paragraph, URL. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]
- CAPTCHA is a question/answer or a hidden honeypot. It is recommended on every Form. reCAPTCHA comes only through third-party Plugins. Default error: `The answer to "{label}" is incorrect. Please try again`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#captcha]
- Checkbox group can be a single consent checkbox; maps to boolean and select-multiple Contact fields, not select. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]
- Email is the default Contact identifier; include at least one Email field. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]
- File: limit of 1,000 submissions with the same filename; files can be attached in "Send Form results"; properties allowed extensions, max size, public link, set as profile image. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#file]
- Password must not be mapped to the Contact profile; it is for posting to another system. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]
- Phone maps to the Phone field and validates international format with a country code. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]
- Rating: 1–10 symbols (default 5), symbol choice, colours `#f5b301`/`#cccccc`, no default value. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#rating]
- Text: Short answer = 255 characters; Paragraph up to 65,535. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]
- Field tabs: General, Mapped field, Validation, Properties, Attributes, Behavior. Save result = No keeps data out of the submissions table but still updates a mapped Contact field. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#general]
- Without a mapping, data is not saved to the Contact. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#mapped-field]
- Attributes (HTML name, label/input/container attributes) are ignored when Render style is No. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#attributes]
- Behavior: Show when value exists (default Yes), Show after X submissions (1–200), Auto-fill data, Read only. Auto-fill only appears when the global "Enable form field auto-fill from contact data" is on. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#behavior]

Progressive profiling
- Keep an Email field and the submit button always visible. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#configuration-of-progressive-profiling]
- Enabling it disables HTML caching; at most 200 previous submissions are searched; it works on preview, public pages, JS embeds and iframes, not static HTML; kiosk mode turns it off. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#limits-of-progressive-profiling]
- "Maximum fields displayed at a time" caps visible fields. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#fields]

Actions
- Add to Company's Score; Adjust Contact's Points; Modify Contact's Segments (meant for static Segments); Modify Contact's Tags; Record UTM Tags (of the hosting page); Remove Contact from DNC; Download an Asset (Asset or newest in Category); POST results to another Form (URL, failure emails, auth header, alias mapping); Push Contact to Integration; Send Email to Contact; Send Email to User (tokens resolve with Contact data); Send Form results (To required; tokens available only after fields exist). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#form-actions]

Embedding and maintenance
- Shortcodes: Landing Page `{form=ID}`, WordPress `[mautic type="form" id=ID]`, Joomla `{mauticform ID}`, Drupal 7 `{mauticform id=ID width=300px height=300px}`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#shortcodes]
- Embedded (JavaScript, recommended; IFrame needs width/height) stays in sync. Self-hosted = JS once per page + HTML, not updated until re-copied. Snippets use the configured Site URL. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#embedded] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#self-hosted]
- Conditional fields: parent Select, Select-Multiple or Boolean; child with including/excluding values or Any value. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#adding-conditional-fields-to-a-mautic-form]
- Blocked domains in Configuration > Forms (one per line, `*domain` wildcard), applied per Email field by Validation > Domain name submission filter. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#blocking-form-submissions-from-specified-domains]
- Cleanup commands `mautic:forms:delete-results-table` and `mautic:forms:delete-orphan-form-submission-records-from-form-results-table` (batches of 5,000). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#deleting-orphan-form-results-tables] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst#deleting-orphan-form-submission-records]

Docs gaps for 7.3.0 (checked on the 7.3 docs branch at `eae56fb`, 2026-12-04; code wins)
- **Track submitters on form submission** is not in the Form settings list, which still has only the domain block list and the auto-fill switch. The code has the setting, on for upgrades and off for new installs. Docs PRs mautic/user-documentation#1068 (7.3) and #1069 (8.0) are named in the core PR but are not on the branches. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] [code: app/bundles/FormBundle/Form/Type/ConfigFormType.php:32-41 @7.x] [PR #17908]
- The **Submissions recorded** card and the totals-based chart are not described (docs PR mautic/user-documentation#1081 is named in the core PR). The only mention of totals is under **Record aggregate analytics**, which gives "the number of submissions a Form receives" as its example. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] [code: app/bundles/FormBundle/Resources/views/Form/details.html.twig:178-183 @7.x] [PR #17966]
- `mautic:forms:delete-submissions-of-deleted-contacts` is missing from the cleanup-commands section, which lists the two older commands only (docs PRs mautic/user-documentation#1209 and #1210 are named in the core PR). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [code: app/bundles/FormBundle/Command/DeleteSubmissionsOfDeletedContactsCommand.php:24-51 @7.x] [PR #18232]
- **Country-specific validation** on the Phone field is not described, and the Phone bullet still says the field "validates numbers using the international format" and "requires a country code". In code both checks are optional and off by default, and the country check accepts national format (docs PR mautic/user-documentation#1284 is named in the core PR). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/components/forms.rst] [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:115-180 @7.x] [PR #15419]

## 2. Theme docs

- `form.html.twig` renders `/form/ID`, Landing Page embeds and iframes, and outputs `message`, `header`, `content`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/themes/getting_started.rst#twig-files]
- Form styling overrides: `html/MauticFormBundle/Builder/_style.html.twig`, `form.html.twig`, `Field/` templates; point `@MauticForm` includes at `@themes/MyTheme/...`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/themes/forms.rst]
- `config.json` `features` may include `form`, which requires `html/form.html.twig`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/themes/getting_started.rst#configuration-file]
- Uploaded theme templates run in a Twig sandbox: only `get*`/`is*`/`has*` methods on Mautic and Plugin objects, no setters or `__toString`. Form templates may also call `showForContact`, `increaseDisplayedFields`, `generateFormName`, `setCustomParameters`, `setType` and `convertToArray`. A theme form override that calls anything else throws `SecurityNotAllowedMethodError`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/themes/getting_started.rst#template-sandbox-restrictions]

## 3. Developer docs — Form JS hooks

- Hooks work for manual or automatic embeds, not iframes. Declare `MauticFormCallback` once in the head, then set `MauticFormCallback['<formName>']` before the Form loads. The name is the `data-mautic-form` value. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/getting_started.rst]
- General hooks: `onSubmitButtonEnable`/`onSubmitButtonDisable` (true skips default), `onShowNextPage`/`onShowPreviousPage(pageNumber)`, `onMessageSet({message,type})`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/general_hooks.rst]
- Validation hooks: `onValidate` (true = skip and submit, false = block, null = default), `onValidateStart`, `onValidateEnd(isFormValid)`, `onErrorMark({containerId, valid, validationMessage})`, `onErrorClear(containerId)`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/validation_hooks.rst]
- Response hooks: `onResponse(response)` with `download`, `redirect`, `validationErrors`, `errorMessage`, `success`, `successMessage`; `onResponseStart`, `onResponseEnd`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/form_hooks/response_hooks.rst]

## 4. Developer docs — plugin extension

- Listen to `FormEvents::FORM_ON_BUILD` (`FormBuilderEvent`). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms.rst]
- `addFormField($id, [...])`: required `label`, `formType`, `template`; optional `help`, `formTypeOptions`, `formTypeCleanMasks`, `formTypeTheme`, `valueFilter`, `valueConstraints`, `builderOptions`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms.rst#form-fields]
- `addSubmitAction($id, [...])`: required `label`, `eventName`; optional `description`, `formType`, `formTypeOptions`, `formTypeCleanMasks`, `formTypeTheme`, `template`, `group`. Use `setPostSubmitCallbackResponse()` or `setPostSubmitCallback()` to act after all actions. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms.rst#form-submit-actions]
- `addValidator($id, [...])`: required `eventName`; optional `fieldType`, `formType`; listeners get `ValidationEvent` and call `failedValidation()`. `ON_FORM_VALIDATE` runs for all fields. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms.rst#form-validations]
- Symfony form types in plugins: sanitize with `CleanFormSubscriber`; validate with `loadValidatorMetadata`, attributes or `constraints`; 8.0 requires named-argument constraints. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/forms_advanced.rst#data-validation] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/forms_advanced.rst#data-validation]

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

Source for the table: [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst]
- Field types, field properties and action properties are listed (mirrored in code-map.md). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#form-field-types] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#form-action-types]
- Map with `mappedObject` + `mappedField`; `leadField` still accepted. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#mapped-fields]
- Creating a Form via API: include a `button` field. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#create-form]
- 8.0: `formType` removed from responses and ignored on input. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/forms.rst#form-properties]
- Not documented on any branch: since 7.2.3 an unregistered field `type` is answered with 400, and `isCustom`/`customParameters` sent by the client are ignored. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst#form-field-properties] [code: app/bundles/FormBundle/Controller/Api/FormApiController.php:229-251,374-390 @7.x] [PR #18163]
- Not documented: posting a submission through the API, permissions per endpoint, error formats. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst]

## 5a. Knowledge base

- "How to capture email addresses using a form and assets" still asks the reader to choose between a Campaign form and a Standalone form. Form types were deprecated in 7.1, the builder no longer offers the choice, and every form can be a campaign source. It also points to Google reCAPTCHA, which core does not ship. [kb: https://kb.mautic.org/article/how-to-capture-email-addresses-using-a-form-and-assets.html] [code: app/bundles/FormBundle/Entity/Form.php:778-800 @7.x]
- "How to validate email addresses in a Mautic form using JavaScript" adds a regex check in page JavaScript. Core has no regex validator, so this check runs only in the browser and can be bypassed by a direct POST. [kb: https://kb.mautic.org/article/how-to-validate-email-addresses-in-a-mautic-form-using-javascript.html] [code: app/bundles/FormBundle/EventListener/FormValidationSubscriber.php:37-228 @7.x]

## 6. Terminology

Use: Form, Form Field, Form action, Successful Submit Action, Kiosk mode, Progressive profiling, Landing Page, Contact,
Company, Segment, Campaign, Theme, Plugin. Embed modes are named Shortcodes, Embedded (Via JavaScript, Via IFrame),
Self-hosted. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/forms.rst]

## 7. Documentation gaps

The user docs do not cover form types (now removed), results storage, export, permissions, page-break behaviour, the
JS SDK internals, or Number/Slider settings. The devdocs plugin page has no lifecycle events, Twig guidance or
conditional fields, and was not updated for 8.0 class-name dispatch. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/forms.rst]
The 8.0 event-listener page does cover the 8.x move of form and form-field save and delete events to the generic
`EntityPreSave`/`EntityPostSave`/`EntityPreDelete`/`EntityPostDelete` events (docs updated 2026-12-09). [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst#entity-save-and-delete-events]
The 8.0 user docs drop the Social login field from the field list. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/components/forms.rst]
