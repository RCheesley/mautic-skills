# Contacts docs digest (docs.mautic.org 7.2, devdocs 7.2)

What the official documentation says about contacts, companies, custom fields, import, tags, UTM tags, preferences
and the contact-related REST API. Where code disagrees, behaviour.md section 16 records it.

## Table of contents
1. Terminology
2. Contact types and tracking
3. Custom fields
4. Import
5. Managing contacts, duplicates and merge
6. Tags, UTM tags
7. Preferences, DNC and frequency rules
8. Companies
9. Search filters for contacts
10. REST API (contacts, companies, fields, notes)
11. Procedures
12. 8.0 docs changes
13. New in 7.3 (7.3 docs branch)

## 1. Terminology

- Use "Contact", "Company", "Segment", "Campaign", "Custom Field", "Tag", "Channel", "Preference Center" capitalised as product nouns. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst]
- "Visitor" or "anonymous Contact" replaces "anonymous lead"; "lead" survives only in code, table and command names. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/contacts_overview.rst]
- "Do Not Contact (DNC)" for channel opt-out; "Manual Unsubscription" for DNC from import or manual action. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#faq]
- "Unique identifier" for de-duplication fields; "primary Company" for the main company link. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst]
- UTM groups: "inbound capture", "outbound tagging", "targeting", "display". [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_overview.rst#feature-groups]

## 2. Contact types and tracking

- Two types: Visitors (unidentified) and Standard Contacts (identified via a form or another source). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/contacts_overview.rst#contact-types]
- `is:anonymous` in the Contacts search shows only visitors. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/contacts_overview.rst#visitors-formerly-anonymous-leads]
- Bot, monitoring and privacy opt-out traffic creates no anonymous contacts. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/contacts_overview.rst#visitors-formerly-anonymous-leads]
- The docs say anonymous data is not available for segmentation or reporting until identified. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/contacts_overview.rst#visitors-formerly-anonymous-leads]
- "Do Not Track 404 error for anonymous Contacts" (Tracking Settings) skips 404 hits. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/contacts_overview.rst#visitors-formerly-anonymous-leads]
- Logged-in Mautic users are not tracked; private network traffic is not tracked unless `track_private_ip_ranges` is true. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#website-monitoring]
- JS tracking (`mtc.js`, `mt('send','pageview')`) is the primary method. Cookies last 1 year; returning visitors are identified by cookie only. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#tracking-script-javascript]
- With CORS configured, a first-party `mtc_id` cookie (contact id) is set; it is not used for tracking. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#local-contact-cookie-first-party-cookie]
- Pageview custom parameters: contact fields, `tags`, UTM fields; company by `company` or `companyname` plus company fields. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#tracking-of-custom-parameters]
- Pixel `mtracking.gif` params: `page_url`, `referrer`, `language`, `page_title` (`url`/`title` deprecated); `d=` base64 serialised array from PHP. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#page-information]
- Fields update from pixel/script only when publicly editable; values must be URL-encoded. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#updating-contact-fields]
- Script tracking stores device id in local storage and a first-party cookie, falling back to Mautic-domain cookies. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#how-are-contacts-tracked-with-the-tracking-script]
- Mobile apps: email as publicly editable unique identifier, POST to `/form/submit?formId=<id>`, reuse the cookie or contacts from the same IP may merge. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#mobile-monitoring]
- Cookie table: `mautic_device_id` (1 year, used), `mtc_id` (session, deprecated 2.13 as third-party), `mautic_referer_id`, `mtc_sid` (deprecated), `mautic_session_id` (removed in 3). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#cookies-used-by-mautic]

## 3. Custom fields

- Managed under Settings (cogwheel) > Custom Fields; object dropdown switches between Contact and Company. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#custom-fields] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#company-custom-fields]
- Icons: lock = core, cannot be removed; list = segment filter; asterisk = required; globe = publicly updatable. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#custom-fields]
- Since Mautic 5, default values of identifying fields cannot be edited. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#custom-fields]
- Field versus Tag decision helper: fields for personalisation and unique data; tags for behaviours and bulk labels. Custom fields have server capacity limits; tags do not. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#deciding-between-a-custom-field-and-a-tag]
- Creating a field adds a column; on large instances this locks the table and may time out, leaving the UI saying the column exists while updates fail. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#creating-custom-fields-via-a-command]
- `create_custom_field_in_background` (since Mautic 3) defers creation to `mautic:custom-field:create-column` and deletion to `mautic:custom-field:delete-column`; run daily off-peak. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#creating-custom-fields-via-a-command]
- `mautic:fields:analyse` (since 5.1, `-t` tabular) helps optimise VARCHAR sizes. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#analyzing-custom-fields-to-optimize-tables]
- `countries.json` and `regions.json` in `upload_dir` override country/region lists (since 5.1). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#locally-defined-countries-and-regions]
- Gap: the docs do not list field types or explain required, short-form, index or unique options in detail. Use code-map.md.

## 4. Import

- CSV must be UTF-8; booleans `true`, `1`, `on`, `yes` are true; tags separated by `|`; ISO 8601 dates recommended. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#import-file-requirements]
- Headers matching field aliases auto-map; an option skips fields that already have a value. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#tips]
- Browser import needs the window open; background import (100 rows per batch) resumes from the last row and needs `mautic:import` in cron. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#background-import]
- Threshold in Configuration > Contact settings chooses browser versus background; 0 shows both buttons. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#automatic-import-type-configuration]
- `parallel_import_limit` default 1. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#parallel-imports]
- Statuses: Queued, In Progress, Imported, Failed (missing file or more than 2 hours unresponsive), Stopped, Manual, Delayed. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#import-job-status]
- "Create new Contacts?" No = update only; unmatched rows are ignored and listed. Same for companies. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#create-new-contacts-or-update-only]
- Stopping a background import takes effect after the current batch; cancelling a browser import removes the CSV and notifies the creator. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#how-to-stop-a-background-import] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#how-to-cancel-an-import]
- Imported DNC is stored as a Manual Unsubscription. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#faq]
- The timeline shows an "Imported" event (since 2.9). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst]

## 5. Managing contacts, duplicates and merge

- Quick Add shows fields marked available on short forms. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#quick-add]
- Export to CSV emails a link to the user (max one million contacts); Excel downloads directly. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#exporting-contact-lists]
- During tracking, contacts are auto-merged by unique identifiers and cookie; a form email merges into the contact with that email. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#managing-duplicates]
- The UI can create duplicates; since 2.1.0 it warns. The docs claim AND is the default duplicate operator (code: OR). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#managing-duplicates]
- Batch actions: delete, export, change campaigns, categories, channels, owner, segments, stages, tags, find and replace, set DNC (email channel). Docs recommend a campaign for more than a few hundred contacts. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#batch-changes]
- Find and Replace is case sensitive and matches the stored value exactly. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#batch-changes]
- Manually adding or removing a contact to a segment stops filters applying to that contact in that segment. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#batch-changes]
- Merge: open the contact to keep > Merge > pick the duplicate, which is deleted. Docs rules: values fill only empty fields (code differs), owner inherited if empty, points combine, tags combine, primary company kept or inherited. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#merge-two-contacts]
- Added to the 7.2 docs after 2026-10-15: a main contact without a stage inherits the merged contact's stage; if both have one, the main contact keeps its own. This documents [PR #17573], released in 7.2.3 and 7.3.0; 7.2.2 and earlier do not inherit the stage (behaviour.md B6.5a, C5a). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#merge-two-contacts]
- Timeline event types include Contact Created/Identified (By Source), Do Not Contact, Imported, Message Queue, UTM Tags Recorded and others; plugins add more. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#history]
- Notes: types General, Email, Call, Meeting; permissions based on note creator. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#note-permissions]

## 6. Tags, UTM tags

- Tags are created on first use; added manually, by batch, by tracking params, by campaign or form action "Modify Contact's Tags". [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/tags.rst#adding-tags-to-contacts]
- Search `tag:name`, `!tag:name`, `tag:"tag name"`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/tags.rst#searching-contacts-by-tags]
- Tracking `tags` param: comma-separated, `-` prefix removes. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#tags]
- Five UTM params; inbound capture reads only what is in the URL. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_overview.rst#understanding-utm-parameters]
- Record UTM Tags form action falls back to the referrer; forms also store URL, referrer, user agent and raw query. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_forms.rst]
- Asset-download UTM data is separate and not segmentable; form-triggered downloads never carry UTM. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_asset_downloads.rst#how-asset-download-utm-works]
- Segment UTM filters match any recorded value; campaign field-value conditions have a UTM group. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_segment_filters.rst#create-segment-filters] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_campaign_conditions.rst#configure-conditions]
- REST: `POST /contacts/{id}/utm/add`, `POST /contacts/{id}/utm/{utmid}/remove`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_overview.rst#rest-api]

## 7. Preferences, DNC and frequency rules

- Contact > Preferences has tabs Channels and Frequency, Categories, Segments; unchecking a channel sets DNC for it. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/preference_center.rst#manage-contact-preferences]
- Per channel: frequency, pause period, one preferred channel; marketing messages send only the preferred channel's version. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/preference_center.rst#preferred-channels-and-frequency]
- Frequency rules exist for Email and SMS; contact rules override global ones; "Send to unsubscribed contacts" = Yes emails do not count. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/frequency_rules.rst]
- Preference Center landing pages, slot labels and unsubscribe behaviour are covered by mautic-emails and mautic-pages-and-tracking. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/preference_center.rst]

## 8. Companies

- Company name is the default unique identifier; any company field can become one; Company Settings choose AND/OR. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#company-duplicates]
- Docs say companies are identified strictly by name, city and country or state; forms need name, city and country fields. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#identifying-companies] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#through-a-form]
- Deleting a company: docs say the most recently attached company becomes primary. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#deleting-companies]
- Renaming updates only contacts where it is primary; `update_company_mapping_data_in_background` defers rename/delete to commands. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#processing-company-updates-in-the-background]
- The latest assigned company becomes primary in the contact profile. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#contact-profile]
- Company merge moves contacts and removes the merged company. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#merging-companies]

## 9. Search filters for contacts

`is:anonymous`, `is:unowned`, `is:mine`, `email:`, `segment:{alias}`, `name:`, `company:`, `owner:`, `ip:`, `ids:1,2`, `common:{alias} + {alias}`, `tag:`, `stage:`, `form:{alias}`, `email_sent:ID`, `email_read:ID`, `email_queued:ID`, `email_pending:ID`; operators `+`, `!`, quotes, parentheses, `OR`, `%`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/search/search_operators.rst#contacts-search-filters] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/search/search_operators.rst#search-operators]

## 10. REST API (contacts, companies, fields, notes)

Cross-cutting: API off by default (`api_enabled`); `limit` default 30; `orderBy` in snake_case; PUT creates if missing and replaces data, PATCH updates and 404s if missing; create 201; `Mautic-Version` header. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/companies.rst#edit-company]

Contacts: get, list (`where`, `order`, `select`), new, batch new, edit, batch edit, delete, batch delete, DNC add/remove (reason 1/2/3, default 3, channel default `email`), UTM add/remove, points plus/minus, point groups, list owners/fields, notes, segments, campaigns, activity, companies, devices. `overwriteWithBlank` defaults false. `events` is deprecated in favour of `activity`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/contacts.rst]

Companies: get, list (`total` is a string), new (`companyname` required), batch new (200 for duplicates), edit, delete, add/remove contact. The 8.0 and 7.3 docs add `POST /companies/batch/addcontacts` (new in 7.3.0; [PR #16512]). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/companies.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/companies.rst#batch-add-contacts-to-companies]

Fields: `/fields/contact` and `/fields/company`; `isPubliclyUpdatable`, `isUniqueIdentifier`; delete returns 409 if a segment uses the field. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/fields.rst]

Notes: `/notes`; `lead` and `text` required; type default `general`; own/other by note creator; create also needs contact view permission. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/notes.rst]

Docs gaps: no statement of duplicate/merge behaviour on create, `company` field behaviour, or general batch limits. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/contacts.rst]

## 11. Procedures

- Create a custom field: Settings > Custom Fields > New; choose object, type, group; save. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/custom_fields.rst#adding-a-new-custom-field]
- Start an import: Contacts > actions > Import (`/s/contacts/import/new`); upload; set owner, segment, tags, create-new; map; import. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/import_contacts.rst#how-to-start-an-import]
- Merge two contacts: open the contact to keep > Merge > select duplicate. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#merge-two-contacts]
- Export the change log: contact dropdown > export. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#exporting-the-change-log]
- Background company updates: set the parameter and schedule both company commands. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/companies/companies_overview.rst#processing-company-updates-in-the-background]

## 12. 8.0 docs changes

The 8.0 docs branch mostly documents features released in 7.3.0 (see `mautic-upgrades-and-versions/references/7.3.0-prs.md`, the list of pull requests in 7.3.0): custom-field quick filters `is:indexed`/`is:unique`, Quick Add "Save & New", "No owner" in Change Owner, email confirmation before the Preference Center, "Contact's primary company" versus "Any associated company" segment filter groups, `POST /companies/batch/addcontacts`, and default email UTM values. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/contacts/custom_fields.rst#filtering-custom-fields-with-quick-filters] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/contacts/manage_contacts.rst#quick-add] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/companies/companies_overview.rst#company-segments]

Between 2026-11-23 and 2026-12-04 the 8.0 branch received the same contact, preference-centre and search changes as the 7.3 branch (section 13): the diffs of `contacts/custom_fields.rst`, `contacts/manage_contacts.rst`, `contacts/preference_center.rst` and `search/search_operators.rst` are the same size on both. That includes the tracking choice and `is:unsegmented`, which are not on the 8.x code snapshot yet (forward merge pending; version-notes.md). The Points card on the contact page [PR #18412] had an open 8.0 docs PR and is not in the branch at the snapshot. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/contacts/preference_center.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/contacts/manage_contacts.rst]

## 13. New in 7.3 (7.3 docs branch)

Changes on the `7.3` branches of both docs repositories, compared with `7.2`, checked 2026-11-23 and again at the 2026-12-04 (user docs) and 2026-12-07 (developer docs) snapshots. They describe behaviour released in 7.3.0. The 7.2 branch contact pages did not change in that period.
- Custom Fields Quick filters (`is:indexed`, `is:unique`), Quick Add "Save & New", "No owner" in bulk Change Owner, and Gravatar images only when "Load profile images from Gravatar" is on in the Privacy Centre settings. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/custom_fields.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/manage_contacts.rst]
- The Preference Center link first asks the contact to confirm the email address. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/preference_center.rst]
- Companies: remove up to 1,000 contacts from a company (needs company view and contact edit permission; a removed primary is replaced as on company delete), the `is:unowned` Quick filter, and "primary" versus "any associated company" Segment filters. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/companies/companies_overview.rst]
- Search operators: `segment_source:manually_added|filter_added` (only with `segment:`), Custom Fields `is:indexed`/`is:unique`, company `is:unowned`. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]
- Developer docs: customizing the primary identifier with `Lead::setPrimaryIdentifierOrder()` from a `postLoad` listener; timeline listeners for the `leadIds` filter (`getLeadId()` may be null, `getLeadIds()`, `contactId`, `$leadIdColumn`); `filters[leadIds][]` on `GET /contacts/activity`; the `POST /companies/batch/addcontacts` reference; Company and import `customContent()` contexts (`company.tabs`, `company.tabs.content` and others) [PR #18106]. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/plugin_extensions/contacts.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/plugin_extensions/ui.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/rest_api/contacts.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/rest_api/companies.rst]
- Added by 2026-12-04, Custom Fields: the **Origin** quick-filter group with **System default** (`is:systemdefault`, fields Mautic provides during installation) and **User-created** (`is:usercreated`); only one Origin option can be selected at a time. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/custom_fields.rst] Matches the code [PR #18072].
- Added by 2026-12-04, Contacts list "Filtering Contacts with Quick filters": **My items** (`is:mine`), **Unowned** (`is:unowned`), **Unsegmented** (`is:unsegmented`; manually removed Contacts do not count as members; `!is:unsegmented` lists Contacts in at least one Segment) and **Do Not Contact** (`dnc:any`). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/manage_contacts.rst] Matches behaviour.md B14.12 [PR #18076].
- Added by 2026-12-04, Preference Center "Contact's tracking choice": **Record when I open your emails** with Yes and No below the Segments and Categories; it covers email opens only (clicks and Landing Page visits are still recorded); No stops the read mark, history entry, IP, device and the **Opens Email** decision while the email still displays; the choice starts on Yes, is saved only when it changes, and a merged Contact keeps No if either had it. The default Preference Center always shows it when **Show Contact Preference Settings** is on; a Preference Center Landing Page needs the `{trackingpreference}` token (**Tracking choice** in the Builder), and without the token saving keeps the existing choice. Theme label parameter: `trackingpreference['label-text']`. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/preference_center.rst] Matches behaviour.md B3.12b and B3.12c [PR #18006] [PR #18009].
- Added by 2026-12-04, search operators: Contacts `is:unsegmented`, `segment_source:manually_removed` (with `segment:`; "they aren't Segment members, so `segment:newsletter` alone doesn't return them") and `stage_id:STAGE_ID`; Custom Fields `is:systemdefault` and `is:usercreated`. The page intro now points to the filter dropdown and the **Quick filters** button instead of the question-mark help button. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] Matches behaviour.md B14.12a [PR #18214].
- Not on the 7.3 or 8.0 docs branch at the snapshot: the **Data** label of the Contacts and Companies options menu (the import and export steps still describe the old menu; a docs PR was open) [PR #15915], the "Track submitters on form submission" setting (no match for it in `docs/components/forms.rst` or `docs/configuration/settings.rst` on the 7.3 branch; its docs PRs were open) [PR #17908], and the developer docs have no page for the tracking preference table or helper [PR #18006].
- Developer docs between 2026-11-23 and 2026-12-07 changed nothing for contacts, companies or fields; the changes are design-template pages (gauge, progress bar), the reports extension page and the roles API. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/design_templates/gauge.rst]
