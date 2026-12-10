# Webhooks — what the official docs say

Sources: developer docs 7.2 (`webhooks/*`, `rest_api/webhooks`, `plugin_extensions/webhooks`). The webhook pages carry the banner "The content for this page requires a major update" — treat them as partially authoritative and prefer code (`behaviour.md`). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst]

## Concepts

- Webhooks send data about Contacts and their activity to a third party, either in real time or queued and sent in batches by a cron job. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst]
- Envelope: `{"WebhookEventType": [ {WebhookEventPayload} ]}`; queued mode aggregates several types and payloads into one body. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst#background-workflow]
- Real-time workflow: save → find Webhooks with the event → sign raw body → deliver. Background workflow: save → queue in DB → cron aggregates, signs, delivers. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst#real-time-workflow]
- Nearly every payload item carries `timestamp` (ISO 8601). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/index.rst]

## Procedures

- **Configure delivery mode**: cog → Configuration → Webhook Settings; choose `Queue Mode` ("Process Events Immediately" / "Queue Events Only - Process Via CLI Command") and "Order of the queued events" (Chronological / Reverse Chronological); Save & Close or Apply. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst#configuring-webhooks]
- **Create**: cog → Webhooks → New; enter Name, Webhook POST URL, Events; keep or customise the randomly generated secret; Apply. Use one Webhook per consuming app. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst#creating-a-webhook]
- **Test**: point at a request bin; Edit → Send Test Payload, or trigger a real workflow. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst#testing-a-webhook]
- **Verify**: read the raw body before parsing; compute base64(HMAC-SHA256(raw, secret)); compare with `Webhook-Signature`; ignore mismatches. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst#securing-a-webhook]
- PHP sample: `base64_encode(hash_hmac('sha256', $rawData, $secret, true))` over `php://input`. Node sample: `crypto.createHmac('sha256', SECRET).update(rawBody).digest('base64')`, header read as lower-case `webhook-signature`. Both compare with `===`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/example_scripts.rst]

## Documented event types

The index lists 14: `lead_post_save_new`, `lead_post_save_update`, `lead_points_change`, `lead_post_delete`, `lead_channel_subscription_changed`, `lead_company_change`, `company_post_save`, `company_soft_delete`, `company_post_delete`, `email_on_send`, `email_on_open`, `form_on_submit`, `page_on_hit`, `sms_on_send`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/index.rst]

Code differs: `company_soft_delete` is not a webhook type and `lead_list_change` is missing from the docs (see `behaviour.md` §10). Per-event pages:

| Event | Page |
|---|---|
| `mautic.lead_post_save_new` (Contact object reference) | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_save_new.rst |
| `mautic.lead_post_save_update` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_save_update.rst |
| `mautic.lead_points_change` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_points_change.rst |
| `mautic.lead_post_delete` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_delete.rst |
| `mautic.lead_channel_subscription_changed` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_channel_subscription_changed.rst |
| `mautic.lead_company_change` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_company_change.rst |
| `mautic.company_post_save` (Company object reference) | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/company_post_save.rst |
| `mautic.company_post_delete` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/company_post_delete.rst |
| `company_soft_delete` (Plugin-only event) | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/company_soft_delete.rst |
| `mautic.email_on_send` (Email, Category, Asset, Segment, Form object references) | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/email_on_send.rst |
| `mautic.email_on_open` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/email_on_open.rst |
| `mautic.form_on_submit` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/form_on_submit.rst |
| `mautic.page_on_hit` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/page_on_hit.rst |
| `mautic.sms_on_send` | https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/sms_on_send.rst |

Object reference highlights:
- Contact: `points` is "also known as a Behavior Score"; `frequencyRules` and `utmtags` are not populated for webhooks; `stage` is not fully populated. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_save_new.rst#contact-properties]
- Custom field types: boolean, date, datetime, email, country, locale, number, tel, region, select, multiselect, text, textarea, time, timezone, url. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_save_new.rst#custom-field-properties]
- DNC `reason`: 1 unsubscribed by Contact, 2 bounced, 3 manually unsubscribed. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_save_new.rst#channel-subscription-properties]
- Channel status values: `contactable`, `bounced`, `manual`, `unsubscribed`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_channel_subscription_changed.rst]
- Email `emailType`: `template` or `list` (Segment/broadcast). Email `source`: `[component, id]`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/email_on_send.rst#email-properties]
- Form `formType` is deprecated since 7.1 ("all Forms function identically"); removal scheduled for 8.0. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/email_on_send.rst#unsubscribe-form-properties]
- Opens "may not be a reliable metric" (proxies, bots). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/email_on_open.rst]

## REST API (`hooks`)

- `GET /hooks/ID` → `hook` with isPublished, audit fields, id, name, description, webhookUrl, secret, eventsOrderbyDir (`asc`|`desc`|null), category, triggers. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/webhooks.rst#get-webhook]
- `GET /hooks` → `total`, `hooks` keyed by ID; params searchFilter, start (0), limit (30), orderBy (snake_case), orderByDir, publishedOnly, minimal. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/webhooks.rst#list-webhooks]
- `POST /hooks/new` → 201; required name, webhookUrl, triggers; optional description, secret, isPublished, eventsOrderbyDir, category. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/webhooks.rst#create-webhook]
- `PUT /hooks/ID/edit` creates if missing; `PATCH` 404 if missing; `DELETE /hooks/ID/delete` returns the deleted Webhook. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/webhooks.rst#edit-webhook]
- Stats API exposes table `webhook_logs` (runtime, status_code). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/stats.rst#get-stat-tables]

## New in 7.3 (7.3 docs branch)

- The user docs gain "Filter Webhooks by event type": settings wheel → Webhooks → **Quick filters** → **Event type** → **Apply selected**. The list then shows Webhooks subscribed to at least one event of that type. Company covers Company Create/Update, Company Deleted and Contact Company Subscription Change; Contact covers Identified, Updated, Points Changed, Deleted, Channel Subscription Change and Segment Membership Change; Email covers Send and Open; Form, Page and Text message cover one event each. This matches the code (behaviour 2.14). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]
- Each event type adds an `event:` search filter; selecting several shows Webhooks subscribed to all of them; `event:email,form` means any of them; `!event:email` excludes. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]
- The "Webhooks search filters" list is now `ids:`, `is:published`, `is:unpublished`, `is:mine`, `is:uncategorized`, `name:*`, `category:`, `event:company`, `event:lead (or event:contact)`, `event:email`, `event:form`, `event:page`, `event:text-message`; the wrong `is:prefcenter` and `lang:` entries were removed. The docs do not list the plural aliases or the literal-type form (behaviour 2.15). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]
- The 8.0 user docs already carry the same section; the code is not on the 8.x snapshot yet and arrives with the pending forward merge (behaviour 2.18). [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/search/search_operators.rst#filter-webhooks-by-event-type]
- The 7.2 user docs and the developer docs' Webhooks pages (7.2, 7.3 and 8.0 branches) did not change between the 2026-11-23 and 2026-12 docs snapshots. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst]
- 8.0 developer docs, event-listeners page (snapshot 2026-12-09): the note that `WebhookEvent` "still dispatches by its `WebhookEvents` constants" for the save, delete and kill events was replaced. It now says to subscribe to the generic entity events for Webhook saves and deletes and that `WebhookKillEvent` is dispatched by class name; `Webhook` is in the list of entities that use the generic events. Matches the 8.x code (version-notes.md). [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/event_listeners.rst] [PR #17824]

## Plugin extension docs

- `plugin_extensions/webhooks` is a stub (banner only) in 7.2 and 8.0; how to register a webhook event type is undocumented. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/webhooks.rst]

## Gaps (use code instead)

No documentation of: success codes, timeouts, retries, logs, auto-unpublish, notifications, the command name and options, headers other than `Webhook-Signature`, per-Webhook order, log retention. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/getting_started.rst]

## Terminology

Capitalise product nouns: Contact, Company, Segment, Form, Landing Page, Email, Text Message, Campaign, Channel, Webhook, Plugin. Code identifiers keep `lead`, `lists`, `doNotContact`. "Channel subscription" = DNC. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/webhooks/events/lead_post_save_new.rst]
