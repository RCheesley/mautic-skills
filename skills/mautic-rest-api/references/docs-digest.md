# REST API: what the official docs say

Digest of the cross-cutting REST API pages in the developer docs (devdocs.mautic.org, 7.2 and 8.0 branches) and the API
Settings section of the user docs. Per-resource pages are digested in the owning area skills. Where the docs disagree with
7.x code, the code behaviour is in `behaviour.md` section 13.

## Contents
1. Pages and their status
2. Enabling the API and settings
3. Authentication procedures
4. Request and response conventions as documented
5. API v2 page
6. Plugin extension docs (custom endpoints, locking, events)
7. 8.0 docs changes
8. Terminology
9. Documentation gaps
10. Changes since the digest
11. New in 7.3 (7.3 docs branch)

## 1. Pages and their status

- The REST API section has 34 pages under `rest_api/`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst]
- Stub pages with no endpoint content: data, dynamic_content, files, focus, messages, pages, point_actions,
  point_triggers. The roles page was a stub until the December 2026 docs snapshot (section 10). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/data.rst]
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/pages.rst]
- Pages flagged "requires a major update / legacy page… potentially inaccurate" but with content: assets, campaigns,
  categories, contacts, fields, notifications, point_groups, reports, text_messages. Treat them as lower confidence.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/contacts.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst]
- Rewritten pages without the banner: companies, emails, forms, notes, plus the second-half pages segments, stages,
  stats, tags, themes, tweets, users, webhooks, point_insights. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/companies.rst]

## 2. Enabling the API and settings

- The REST API is off by default. Turn it on under Configuration > API Settings or with `'api_enabled' => 1` in
  `config/local.php` (`app/config/local.php` before Mautic 5). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst]
- "API enabled" must be Yes to pass data in or out through the API.
  [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#api-settings]
- HTTP Basic Auth can be enabled and is recommended only over HTTPS.
  [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#api-settings]
- Access token lifetime defaults to 60 minutes; refresh token lifetime defaults to 14 days; after the refresh token
  expires the integration must reauthorize. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#api-settings]
- Once the API is on, "API Credentials" appears in the admin menu, where you create a Client ID and Secret.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#oauth2]
- All responses are JSON; the base endpoint is `https://<mautic>/api`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#api-endpoints]
- The PHP client is installed with `composer require mautic/api-library`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#mautic-api-library]
- The API rate limiter cache (`api_rate_limiter_cache`, default `file_system`, alternative memcached) "is no longer
  available in Mautic version 7 or later". No current rate limit is documented.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#api-rate-limiter-cache]

## 3. Authentication procedures

P1. Basic Auth: enable it in API Settings (or `'api_enable_basic_auth' => true`), base64-encode `user:password` of a
Mautic User, and send `Authorization: Basic <b64>` on every request.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#basic-authentication]

P2. Authorization Code flow:
1. Redirect the browser to `/oauth/v2/authorize` with `client_id`, URL-encoded `redirect_uri`, `response_type=code` and
   a `state` value.
2. On the callback, compare `state` with the stored value.
3. POST the `code` immediately to `/oauth/v2/token` (`application/x-www-form-urlencoded`) with
   `grant_type=authorization_code`, `client_id`, `client_secret`, `redirect_uri`, `code`.
4. Store `access_token` and `refresh_token` and compute the expiry from `expires_in` (3600 in the examples).
5. Refresh with `grant_type=refresh_token` within the refresh lifetime; a refresh returns a new access token and a new
   refresh token. On `400 Bad Request` send the User back to step 1.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#authorization-code-flow]
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#refreshing-tokens]

P3. Client Credentials flow: POST `grant_type=client_credentials`, `client_id`, `client_secret` to `/oauth/v2/token`.
No refresh token is returned. Actions are recorded under the credential name, for example "Contact was identified by
Mautibot test [1]". The PHP API library does not support this flow yet.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#client-credentials-flow]
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#oauth2]

P4. Sending the token: prefer `Authorization: Bearer ACCESS_TOKEN`. The server must pass headers to PHP (FastCGI setups
may lack `apache_request_headers()`); the alternative is `access_token` in a form-encoded POST body. Avoid query-string
tokens because logs, history and Referer headers expose them.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#authenticating-the-api-request]

## 4. Request and response conventions as documented

| Topic | What the docs say | URL |
|---|---|---|
| Pagination | `start` default 0; `limit` default = system pagination (30); responses carry `total` (a string on Companies and campaign contacts) | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/contacts.rst#list-contacts] |
| Search | `search` (string or search command); some pages call it `searchFilter` | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/companies.rst#query-parameters] |
| Ordering | `orderBy` any response column converted to snake_case; `orderByDir` `asc`/`desc` | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#list-segments] |
| `where` | `where[n][col|expr|val]`, Doctrine expressions; documented only for Contacts (and Stats) | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/contacts.rst#advanced-filtering] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/stats.rst#the-expr-parameter-in-where-arrays] |
| `minimal` | returns entities "without additional lists in it" | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/assets.rst#list-assets] |
| `publishedOnly` | only currently published entities (Campaigns document `published`) | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/campaigns.rst#list-campaigns] |
| PUT vs PATCH | PUT creates if the id is missing (201), otherwise clears and replaces (200); PATCH updates supplied fields, 404 if missing; the PHP library's `edit($id, $data, $createIfNotFound = true)` uses PUT | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/companies.rst#edit-company] |
| Status codes | create 201; get, list, delete and actions 200; delete returns the deleted entity | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/emails.rst#delete-email] |
| Batch | `/contacts/batch/new`, `/contacts/batch/edit`, `/contacts/batch/delete?ids=`, `/companies/batch/new`; per-item `statusCodes`; duplicates return 200 | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/contacts.rst#create-batch-contact] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/companies.rst#create-batch-companies] |
| Errors | OAuth: `{"error","error_description"}`; system: `{"error":{"message","code"}}`; the Users page shows `{"errors":[{"code","message","details"}]}` | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#error-handling] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/users.rst#error-responses] |
| Version header | `Mautic-Version` on every response since 2.4.0, semver with optional suffix such as `-dev`; PHP library `$api->getMauticVersion()` | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#mautic-version-verification] |
| Categories | assign with `category: <ID>` on any entity that supports Categories | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/categories.rst#assign-a-category] |
| Envelope keys | single entity in a singular key, lists in a plural key; Segments use `list`/`lists`, Webhooks `hook`/`hooks` | [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#get-segment] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/webhooks.rst#list-webhooks] |

## 5. API v2 page

API v2 is built on API Platform at `/api/v2`. It needs authentication and documents itself: opening `/api/v2` in a
browser while logged in shows interactive docs that can run calls. It paginates by default and supports JSON-LD, JSON and
`text/html`. The page gives no introduction version, no resource list and no page size.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/api_v2.rst]

## 6. Plugin extension docs (custom endpoints, locking, events)

- Add custom endpoints under the `api` key of `routes` in the plugin `Config/config.php`; the route is placed behind
  `/api` and is "only accessible to authorized Users". Route keys: `path`, `controller`, `method`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst]
- The controller should extend `Mautic\ApiBundle\Controller\CommonApiController`, check permissions with
  `isGranted()`, return `$this->accessDenied()` on failure and `$this->handleView($this->view($data, 200))` on success.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst]
- API-aware locking: implement `ApiLockAwareInterface` and use `ApiEntityLockTrait` (override `isApiLocked()` if
  needed); the API then returns 409 with `{"errors":[{"message":"{Entity} is currently checked out by {User} (on {Date}
  at {Time}).","code":409,"details":{"checkedOutBy","checkedOut"}}]}`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst#enable-api-lock-for-a-model]
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst#error-message]
- Permission-context event (`ApiEvents::API_PLATFORM_PERMISSION_CONTEXT`, `mautic.api_platform_permission_context`,
  payload `ApiPlatformPermissionContextEvent`): fires before API Platform authorises; subscribers may `setPermission()` and
  `setRequestObject()`; intended for placeholder permissions such as Custom Objects'
  `custom_objects:[customObject]:viewown`; it is additive and non-breaking. `getRequest()` may be null and
  `getAttributes()` empty, so guard both.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst#api-permission-context-event]
- Campaign export/import is documented as `POST /api/campaigns/export/{id}` and `POST /api/campaigns/import`
  (code uses GET for export). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#exporting-via-api]

## 7. 8.0 docs changes

- `plugin_extensions/api`: the controller service argument becomes `CorePermissions::class` instead of `'mautic.security'`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst]
- New section "API entity save events": `PreSaveApiEntityEvent` (after validation, before save) and
  `PostSaveApiEntityEvent` (after save, before serialising), both extending abstract `ApiEntityEvent`
  (`getEntity()`, `getEntityRequestParameters()`, `getRequest()`); dispatched only when a listener subscribes; a throwing
  listener aborts with its message and code. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst#api-entity-save-events]
- New section "API client lifecycle events": `ClientPostSaveEvent`, `ClientPostDeleteEvent` (base `ClientEvent`,
  `getClient()`, `getApiMode()`). [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst#api-client-lifecycle-events]
- New section "Upgrade API event subscribers to Mautic 8": the whole `ApiEvents` class is removed; map each constant to
  its event class; `CLIENT_PRE_SAVE` and `BUILD_ROUTE` are removed; verify wiring with
  `bin/console debug:event-dispatcher '<EventClass>'`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst#upgrade-api-event-subscribers-to-mautic-8]
- `rest_api/companies`: documents `POST /companies/batch/addcontacts` (`assignments` array, batch limit
  `api_batch_max_limit` default 200, 200 with per-pair `results` and `summary`, 400 for bad payloads, 403 without
  `lead:leads:editown`/`editother`). [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/companies.rst#batch-add-contacts-to-companies]
- `rest_api/forms`: `formType` deprecated in 7.1, removed from API responses in 8.0 and ignored on input.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/forms.rst#form-properties]
- No other REST API page changed between 7.2 and 8.0. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/getting_started.rst]

## 8. Terminology

- Prose uses Contact, Segment, Webhook, Text Message; paths and payload keys keep `lead`, `list`/`lists`, `hooks`,
  `smses`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#get-segment]
- "User" is a Mautic administrator or marketer account; "Contact" is a tracked person.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst#api-aware-entity-locking]
- "Mautic API Library" is the PHP client. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#using-the-mautic-api-library]
- "API Credentials" is the UI name for OAuth2 clients. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#oauth2]

## 9. Documentation gaps

- No API-wide statement of the batch limit, maximum `limit`, or rate limits.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst]
- Validation error format, 403/404/409 shapes are documented only on scattered pages (Users, plugin locking).
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/users.rst#common-error-responses]
- No permission requirements per endpoint except Notes, Point Insights, the Emails `sendtodnc` flag, and the 8.0
  batch add-contacts endpoint. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/notes.rst#permissions]
- No list of v2 resources, filters or page size. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/api_v2.rst]
- No description of the client-credentials pseudo user's permissions (the creating admin's role).
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/authentication.rst#client-credentials-flow]

## 10. Changes since the digest

- 7.2 docs branch: the Forms page now warns that `formType` is deprecated since 7.1 and removed in 8 (property table and
  POST parameters). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/forms.rst]
- No other cross-cutting REST API page changed on the 7.2 docs branch. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst]
- Docs snapshot of 2026-12-07 (devdocs 7.2 `ad7e5d3`, 7.3 `5dca330`) and 2026-12-09 (8.0 `47a829f`): the only REST API page
  that changed is `rest_api/roles`, rewritten from a stub into a full reference on all three branches: the `user:roles`
  permission table, `GET /roles/ID`, `GET /roles` (parameters `search`, `start`, `limit`, `orderBy`, `orderByDir`,
  `published`, `minimal`), `POST /roles/new`, `POST /roles/batch/new`, `PUT|PATCH /roles/ID/edit`,
  `PUT|PATCH /roles/batch/edit`, `DELETE /roles/ID/delete` and `DELETE /roles/batch/delete?ids=`. It is the first devdocs
  page to say outright that `publishedOnly` is ignored and `published` is the working list filter (behaviour.md D1), and it
  documents per-item `statusCodes` and `errors` for batch calls, 428 on deleting a Role with Users, and the loss of
  permissions when an edit omits `rawPermissions`. Details and the code check are in mautic-users-and-permissions
  docs-digest.md section 5 and behaviour.md D15. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/roles.rst]
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/roles.rst]
- The 7.3 and 8.0 Roles pages add that a batch item failing validation still appears in `roles` with the request values.
  On 7.2.3 and 7.3.0 the v1 framework removes an item from the entity list when the error comes back as an error array
  (behaviour.md R58a); whether a plain form-validation failure in a batch also leaves the list was not tested here
  [unverified]. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/roles.rst#edit-batch-roles]
  [code: app/bundles/ApiBundle/Controller/CommonApiController.php:446-452 @7.x]
- No other REST API page changed in that snapshot: authentication, getting started, API v2, companies, contacts and the
  plugin API extension page are as digested above. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst]
- KB: "What is Mautic's API?" (crawled 2026-11-23) is outdated: it says OAuth 1a or 2 and links developer.mautic.org. Use
  OAuth2 or Basic Auth and the devdocs (behaviour.md D14). [kb: https://kb.mautic.org/article/what-is-mautic-039%3bs-api.html]

## 11. New in 7.3 (7.3 docs branch)

- New Projects page: v1 `GET /projects`, `GET /projects/ID`, `POST /projects/new`, `PUT|PATCH /projects/ID/edit`,
  `DELETE /projects/ID/delete`, `DELETE /projects/batch/delete?ids=`, linking entities through a `projects` array, and the
  `/api/v2/projects` resource. The permission table names `project:projects:*`; code uses `project:project:*` (behaviour.md D13).
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/rest_api/projects.rst]
- Companies page: "Batch add Contacts to Companies" (`POST /companies/batch/addcontacts`, `assignments` array, limit
  `api_batch_max_limit` default 200, per-pair `results`, 400/403 rules), the same text as the 8.0 docs.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/rest_api/companies.rst]
- Contacts page: `GET /contacts/activity` documents `filters[leadIds][]`, which also returns `lead.create`,
  `lead.identified`, `lead.ipadded` and `lead.apiadded` events that unfiltered requests omit.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/rest_api/contacts.rst]
