---
name: mautic-pages-and-tracking
description: "Mautic Landing Pages, the website tracking script and Dynamic Web Content: landing pages (slug, publishing and redirects, A/B variants, translations, preference-centre pages, page tokens), the tracking script mtc.js and the mt() API, the tracking pixel mtracking.gif, cookies (mautic_device_id, mtc_id), consent, Do Not Track, bot and IP filtering, the page-hit pipeline (page_hits, dwell time, unique hits), clickthrough identification (ct), redirects and trackable links (/r/{id}), UTM capture, 'Visits a page' URL matching, and Dynamic Web Content (DWC slots, {dwc=slot}). Use whenever a task mentions landing pages, page hits, visits a page, tracking code, tracking script, tracking pixel, mtc.js, cookies, anonymous visitors, clickthrough, tracked links, redirects, UTM on page visits, A/B test pages, dynamic content, PageModel::hitPage or TrackableModel, or touches app/bundles/PageBundle/ or app/bundles/DynamicContentBundle/."
---
# Mautic landing pages, tracking and dynamic web content

## Scope
This skill covers Landing Pages (`app/bundles/PageBundle/`), visitor tracking (the generated tracking script, pixel, hit pipeline, cookies, clickthrough identification, redirects/trackables used by every channel for click tracking) and Dynamic Web Content (`app/bundles/DynamicContentBundle/`). Contact identity rules, merging and the UTM tag entity live in mautic-contacts; email click statistics in mautic-emails; Focus Items in mautic-channels; theme templates in mautic-theme-development.

Terms used here: a **Contact** is a person record (code: `Lead`); a **Visitor** is an anonymous Contact created by tracking; a **hit** is one row in `page_hits` (a page view, a tracked-link click, or a 404); a **clickthrough** (`ct`) is an encoded array appended to tracked URLs that identifies the channel, message and Contact; **DWC** is Dynamic Web Content, a block of content chosen per Contact and injected into a "slot" on a web page. [code: app/bundles/PageBundle/Entity/Hit.php:17 @7.x] [code: app/bundles/CoreBundle/Helper/ClickthroughHelper.php:12-15 @7.x]

## Expected behaviour (essentials)

Tracking script
- `/mtc.js`, `/mautic-essential.js` and `/mautic-tracking.js` are generated per request from `BUILD_MAUTIC_JS` subscribers; the script request itself never creates a Contact. [code: app/bundles/CoreBundle/Controller/JsController.php:37-53 @7.x]
- `/mtc.js` = all scopes; `/mautic-essential.js` = RUNTIME + ESSENTIAL (no tracking, no identity); `/mautic-tracking.js` = TRACKING only. `appendJs()` without a scope means TRACKING. [code: app/bundles/CoreBundle/Event/BuildJsEvent.php:38-41 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/mauticjs_api/tracking_script.rst#generated-scripts-and-endpoints]
- The recommended embed is the two-script consent snippet: essential first, tracking (and `mt('send','pageview')`) only after consent. Essential alone makes no tracking request and does not read `mtc_id`. Since 7.3.0 Tracking Settings shows the snippets as copyable code blocks titled "Before consent" and "After consent" [PR #18201]. [code: app/bundles/PageBundle/Resources/views/FormTheme/Config/_config_trackingconfig_widget.html.twig:22-90 @7.x] [code: tests/acceptance/MauticScriptSplitCest.php:48-121 @7.x]
- `mt('send','pageview', {extra}, {onload,onerror})` sends `page_title`, `page_language`, `page_referrer`, `page_url`, `counter`, `timezone_offset`, `timezone`, `resolution`, `platform`, `do_not_track` plus any extra keys (contact fields, `tags`, `utm_*`, `company`). [code: app/bundles/PageBundle/EventListener/BuildJsSubscriber.php:131-189 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#tracking-of-custom-parameters]
- Delivery is a CORS POST to `/mtc/event`; on failure it falls back to an `<img>` request to `/mtracking.gif`. DWC slots are filled before the first pageview is posted. [code: app/bundles/PageBundle/EventListener/BuildJsSubscriber.php:76-128 @7.x] [code: app/bundles/DynamicContentBundle/EventListener/BuildJsSubscriber.php:35-148 @7.x]
- New in 7.3.0: when the tracking scope has loaded it dispatches the DOM event `mautic:tracking-enabled` once per page. Focus Items wait for it before they track or write their cookies, so a Focus Item on a page without the tracking script shows but records nothing. [code: app/bundles/PageBundle/EventListener/BuildJsSubscriber.php:191-194 @7.x] [code: plugins/MauticFocusBundle/Resources/views/Builder/generate.js.twig:1023-1026 @7.x] [PR #18057] [PR #18109]
- `/mtc/event` returns `{"success":1,"id","sid","device_id","events"}`; it returns `{"success":0}` for logged-in Mautic users, for an undecodable `ct` and when no Contact resolves (for example while `Blocked-Tracking` is set; this was a 500 before [PR #18028]). An untrackable request (DNT, GPC, bot, excluded IP) gets `{"id":null,"sid":null,"device_id":null,"events":[]}`, with no `success` key and no Contact lookup [PR #18013]. Both changes are new in 7.3.0. [code: app/bundles/PageBundle/Controller/PublicController.php:402-460 @7.x]

When a hit is (not) recorded
- No hit is recorded for logged-in Mautic users, when the `Blocked-Tracking` cookie is present, when the request is untrackable, when `ct` points to an email stat flagged as a bot click, or when no Contact with an id resolves. [code: app/bundles/PageBundle/Model/PageModel.php:416-422,433-439,466-469 @7.x]
- Untrackable = `HEAD`, `Purpose`/`Sec-Purpose: prefetch|prerender`, `Sec-GPC: 1`, `DNT: 1`, IP in `do_not_track_ips`/`do_not_track_internal_ips`, UA in `do_not_track_bots`, or DeviceDetector `isBot()`. The JS `do_not_track` parameter is only stored, never acted on. [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:270-302,348-374,399-422 @7.x]
- Private-network IPs are not tracked unless `track_private_ip_ranges` is true. [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:71 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#website-monitoring]
- With `anonymize_ip` on, every hit stores the IP `*.*.*.*` and no geo lookup happens. [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:124-138 @7.x]

Identification and cookies
- Contact resolution for a hit: `ct` clickthrough (email/SMS stat) first, then publicly-updatable unique-identifier fields in the query, then the tracked device cookie; an identified Contact absorbs (merges) the anonymous tracked one. [code: app/bundles/LeadBundle/Helper/ContactRequestHelper.php:45-200 @7.x]
- Without any identifier, a new anonymous Contact is created for every untracked browser; `track_contact_by_ip` (default off) reuses the newest Contact with the same IP. [code: app/bundles/LeadBundle/Tracker/ContactTracker.php:191-301 @7.x] [code: app/bundles/PageBundle/Config/config.php:93-110 @7.x]
- Server cookies: `mautic_device_id` (device tracking id, 1 year, SameSite=None), `mtc_id` (Contact id, session), `mautic_referer_id` (last hit id, 1800 s), `mautic_page_{parentId}` (A/B variant, 14 days), `Blocked-Tracking` (15 s, from `/r/{id}`). `cookie_secure` defaults to true. [code: app/bundles/LeadBundle/Tracker/Service/DeviceTrackingService/DeviceTrackingService.php:119-136 @7.x] [code: app/bundles/PageBundle/Model/PageModel.php:488-494 @7.x] [code: app/bundles/PageBundle/Controller/PublicController.php:212-216,577-580 @7.x]
- Query values update only publicly-updatable fields; `tags=A,-B` adds A and removes B (sanitised). [code: app/bundles/LeadBundle/Helper/ContactRequestHelper.php:45-200 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#tags]
- A `company`/`companyname` value in the hit query can attach the Contact to a Company and make it primary. [code: app/bundles/PageBundle/Model/PageModel.php:445-463 @7.x]

Hit pipeline
- A bare hit row is flushed immediately, then `PageHitNotification` goes to Messenger transport `hit` (default DSN `sync://`, so processing is synchronous unless an async DSN is configured); enrichment, UTM, points, campaigns and webhooks run in `processPageHit`. [code: app/bundles/PageBundle/Model/PageModel.php:471-513 @7.x] [code: app/config/config.php:124 @7.x] [code: app/bundles/MessengerBundle/Config/config.php:8 @7.x]
- `page_url` comes from the explicit param, else the Redirect URL, else (pixel/CORS) `HTTP_REFERER`; query parameters inside `page_url` are merged into the hit query. [code: app/bundles/PageBundle/Model/PageModel.php:1174-1261 @7.x]
- UTM capture is automatic on every recorded hit: if any query key contains `utm_` (request or `page_url` query string), a `lead_utmtags` row is written for the hit's Contact, anonymous or known. No form action is needed. [code: app/bundles/PageBundle/Model/PageModel.php:678,1105-1147 @7.x]
- Dwell time: the next hit sets the previous hit's `date_left` from the `mautic_referer_id` cookie. A hit is unique per Contact (or tracking id) per page/redirect. [code: app/bundles/PageBundle/Model/PageModel.php:610-634 @7.x] [code: app/bundles/PageBundle/Entity/HitRepository.php:25-57 @7.x]
- `PAGE_ON_HIT` fires after the enriched hit is saved and may run inside the Messenger worker; it drives "Visits a page" and "Device visit" campaign decisions, `page.hit`/`url.hit` point actions and the `mautic.page_on_hit` webhook. [code: app/bundles/PageBundle/Model/PageModel.php:707-710 @7.x] [code: app/bundles/PageBundle/EventListener/PointSubscriber.php:58-67 @7.x]

Clickthrough, redirects, trackables
- `ct` = `urlencode(base64(serialize(array)))`; decoding rejects anything that is not a serialized array. [code: app/bundles/CoreBundle/Helper/ClickthroughHelper.php:12-52 @7.x]
- `/r/{redirectId}`: 404 if missing or unpublished; forwards every query param except `ct`; records a hit against the Redirect; dispatches `UrlTokenReplaceEvent` for `{contactfield=...}` in the destination; 302 with `Blocked-Tracking` for 15 s when the hit was not trackable. An invalid `ct` is logged and dropped, not fatal. [code: app/bundles/PageBundle/Controller/PublicController.php:465-583 @7.x]
- New in 7.3.0: a click is handled as tracked only when `isRequestTrackable()` is true (so a DNT/GPC, HEAD or prefetch request no longer gets the Contact looked up) and `track_link_clicks` is on. Otherwise the Contact is not looked up, no hit, cookie or IP is stored, Contact tokens in the destination fall back to their default or to nothing, and the link still redirects. Such a click with a decodable `ct` is still counted, without a Contact, in `page_redirects.hits` and the channel's trackable `hits` (never as unique), unless it comes from a bot, an excluded IP, a prefetch, a logged-in user, or `aggregate_analytics` is off. [code: app/bundles/PageBundle/Controller/PublicController.php:506-580 @7.x] [code: app/bundles/PageBundle/Model/PageModel.php:735-758 @7.x] [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:304-346 @7.x] [PR #17991] [PR #17995]
- New in 7.3.0: `aggregate_analytics` off also stops the redirect and trackable click counters for tracked clicks; the `page_hits` row is still written. [code: app/bundles/PageBundle/Model/PageModel.php:635-658 @7.x] [PR #17991]
- Channels rewrite links with `TrackableModel::parseContentForTrackables`; only `<a href>` and `<area href>` in HTML are rewritten; `data-mautic-disable-tracking="true"`, unsubscribe/webview tokens and non-http(s)/ftp/mailto URLs are skipped. [code: app/bundles/PageBundle/Model/TrackableModel.php:246-272,556-570,764-773 @7.x]

Landing pages
- Public URL is `/{[lang/][category/]alias}`; variants always use the parent's URL; visiting a variant's own alias 301-redirects to the parent. [code: app/bundles/PageBundle/Model/PageModel.php:338-384 @7.x] [code: app/bundles/PageBundle/Controller/PublicController.php:122-127 @7.x]
- Unpublished pages: users with view permission see them; others get the configured redirect (301/302/303/307/308) or a 401/404. Preference-centre pages are never served on `/{slug}`. [code: app/bundles/PageBundle/Controller/PublicController.php:69-88 @7.x]
- A/B selection picks the variant with the largest weight deficit and pins it in `mautic_page_{parentId}` for 14 days. Editing a published variant resets `variant_hits` and `variant_start_date` for the whole set. [code: app/bundles/PageBundle/Controller/PublicController.php:130-225 @7.x] [code: app/bundles/PageBundle/Model/PageModel.php:209-214 @7.x]
- Translations: a visitor without a language slug is 302-redirected to the translation matching `preferred_locale` then `Accept-Language`, unless `?ntrd=1`. [code: app/bundles/PageBundle/Controller/PublicController.php:228-244 @7.x]
- Preview `/page/preview/{id}[/draft]` records no hit; anonymous preview requires the page published and `publicPreview` true. [code: app/bundles/PageBundle/Controller/PublicController.php:317-393 @7.x]
- New in 7.3.0: preference-centre pages accept the `{trackingpreference}` token ("Tracking choice"), a Yes/No choice that lets a Contact stop the recording of their email opens. [code: app/bundles/PageBundle/EventListener/BuilderSubscriber.php:46,179,252-271,345-356 @7.x] [code: app/bundles/CoreBundle/Resources/views/Slots/trackingpreference.html.twig @7.x] [PR #18009]
- Drafts (`page_draft_enabled`): one draft per page; only content (HTML/template) is drafted. [code: app/bundles/PageBundle/EventListener/PageSubscriber.php:136-176 @7.x] [code: app/bundles/PageBundle/Model/PageDraftModel.php:24-56 @7.x]

Visits-a-page matching
- "Visits a page" (`page.pagehit`) with nothing configured matches any hit; otherwise parent page id, or any comma-separated URL/referer pattern. Patterns are scheme- and trailing-slash-insensitive, `*`/`?`/`[` use `fnmatch`, and every pattern also matches as a case-insensitive substring. [code: app/bundles/PageBundle/EventListener/CampaignSubscriber.php:156-222 @7.x] [code: app/bundles/EmailBundle/Helper/UrlMatcher.php:10-64 @7.x]

Dynamic Web Content
- Two kinds: campaign-based (default; chosen by the "Request dynamic content" decision and "Push dynamic content" action) and filter-based (`is_campaign_based=0`, needs a slot name and at least one filter). [code: app/bundles/DynamicContentBundle/Entity/DynamicContent.php:242-272 @7.x]
- Slot resolution: (1) real-time campaign decision for that slot, (2) last DWC stored for Contact+slot, (3) filter-based DWC for the slot whose filters match the Contact (evaluated in PHP), else empty (page default stays). [code: app/bundles/DynamicContentBundle/Helper/DynamicContentHelper.php:42-91 @7.x]
- `GET /dwc/{slot}` returns 204 with no content or `{content,id,sid,device_id}`; POST/PUT give 403. Pushed campaign content has `<script>` blocks stripped. [code: app/bundles/DynamicContentBundle/Controller/DynamicContentApiController.php:27-68 @7.x] [code: app/bundles/DynamicContentBundle/EventListener/CampaignSubscriber.php:115-148 @7.x]
- DWC content may not contain `{dwc=...}` tokens; a slot name cannot be reused with a different type (`html`/`text`). [code: app/bundles/DynamicContentBundle/Validator/Constraints/NoNestingValidator.php:28-31 @7.x]

## Where it lives

| Concern | Path |
|---|---|
| Entities / tables | `PageBundle/Entity/{Page,PageDraft,Hit,Redirect,Trackable,VideoHit}.php` → `pages`, `pages_draft`, `page_hits`, `page_redirects`, `channel_url_trackables`, `video_hits`; `DynamicContentBundle/Entity/{DynamicContent,Stat,DynamicContentLeadData}.php` → `dynamic_content`, `dynamic_content_stats`, `dynamic_content_lead_data` |
| Hit pipeline | `PageBundle/Model/PageModel.php` (`hitPage`, `processPageHit`, `getHitQuery`), `MessengerBundle/MessageHandler/PageHitNotificationHandler.php` |
| Identity | `LeadBundle/Helper/ContactRequestHelper.php`, `LeadBundle/Tracker/{ContactTracker,DeviceTracker}.php`, `.../Service/DeviceTrackingService/` |
| Request filters | `CoreBundle/Helper/{IpLookupHelper,ClickthroughHelper,CookieHelper,TrackingPixelHelper}.php` |
| Tracking JS | `CoreBundle/Controller/JsController.php`, `CoreBundle/Event/{BuildJsEvent,BuildJsScope}.php`, `{Core,Page,DynamicContent,Notification}Bundle/EventListener/BuildJsSubscriber.php` |
| Click tracking | `PageBundle/Model/{TrackableModel,RedirectModel}.php`, `PublicController::redirectAction` |
| Public routes | `/{slug}`, `/mtracking.gif`, `/mtc/event`, `/mtc`, `/r/{id}`, `/page/preview/{id}`, `/mtc.js`, `/dwc/{slot}` |
| Events | `PageBundle/PageEvents.php`, `DynamicContentBundle/DynamicContentEvents.php` |
| Config | `PageBundle/Config/config.php:93-110`; cookie/IP params in `CoreBundle/Config/config.php:297-703` |
| Permissions | `page:pages:*`, `page:preference_center:*`, `page:categories:*`, `dynamiccontent:dynamiccontents:*` |
| Tests | `PageBundle/Tests/`, `DynamicContentBundle/Tests/`, `tests/acceptance/MauticScriptSplitCest.php` |

All paths under `app/bundles/` unless absolute. Full detail: references/code-map.md. [code: app/bundles/PageBundle/Config/config.php @7.x] [code: app/bundles/DynamicContentBundle/Config/config.php:23-52 @7.x]

## How to change or extend it
- Add tracking JS through a `BUILD_MAUTIC_JS` subscriber with `appendJsForScope($js, BuildJsScope::ESSENTIAL|TRACKING, $section)`; scope is the 2nd argument. Use priority above -255 (page-event delivery must stay last); write native JS, no jQuery. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/mauticjs_api/tracking_script.rst#script-scopes-and-split-scripts] [code: app/bundles/PageBundle/EventListener/BuildJsSubscriber.php:24-29 @7.x]
- Anything that must work before consent goes in ESSENTIAL and must not read identity cookies or call `/mtc/event`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/mauticjs_api/tracking_script.rst#script-scopes-and-split-scripts]
- JS that should start only once tracking is allowed listens for `mautic:tracking-enabled` on `document` (7.3.0), and checks `MauticJS.trackingEnabled` first in case the event has already fired. [code: app/bundles/PageBundle/EventListener/BuildJsSubscriber.php:191-194 @7.x] [code: app/bundles/CoreBundle/EventListener/BuildJsSubscriber.php:204-207 @7.x] [PR #18057]
- A feature that records totals not linked to a Contact checks `AggregateAnalyticsHelper::isEnabled()` first, and uses `IpLookupHelper::isRequestCountable()` (bots, excluded IPs, HEAD and prefetch out; DNT/GPC in) instead of `isRequestTrackable()` (7.3.0). [code: app/bundles/PageBundle/Helper/AggregateAnalyticsHelper.php:13-23 @7.x] [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:304-346 @7.x] [PR #17965] [PR #17982]
- Return per-pageview data to the browser via `PageEvents::ON_CONTACT_TRACKED` → `$event->getResponse()->set()`; it arrives in `detail.response.events`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/mauticjs_api/tracking_script.rst#hooking-into-the-tracking-process-and-returning-custom-responses]
- React to hits with `PAGE_ON_HIT`, assuming it may run in a Messenger worker with no live request (`activeRequest=false`, system contact set). [code: app/bundles/MessengerBundle/MessageHandler/PageHitNotificationHandler.php:35-95 @7.x] [code: app/bundles/PageBundle/Model/PageModel.php:605-608 @7.x]
- Add page tokens / A/B criteria on `PAGE_ON_BUILD`; replace tokens on `PAGE_ON_DISPLAY` (priority >254 runs before token decoding, < -255 after asset injection). [code: app/bundles/PageBundle/Model/PageModel.php:820-821 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/landing_pages.rst]
- Click tracking hooks: `REDIRECT_DO_NOT_TRACK` (skip URLs), `ON_REDIRECT_GENERATE` (add to `ct`), `UrlTokenReplaceEvent::class` (rewrite destination per Contact), `LeadEvents::ON_CLICKTHROUGH_IDENTIFICATION` (identify from custom `ct` keys). A new channel calls `parseContentForTrackables($content, $tokens, 'mychannel', $id)`. [code: app/bundles/PageBundle/Model/TrackableModel.php:227-230 @7.x] [code: app/bundles/PageBundle/Model/RedirectModel.php:70-73 @7.x]
- DWC custom filter matching: `DynamicContentEvents::ON_CONTACTS_FILTER_EVALUATE`. [code: app/bundles/DynamicContentBundle/Helper/DynamicContentHelper.php:241-250 @7.x]
- Changing `pages`/`page_hits` columns needs entity metadata + a migration in `app/migrations/` + API serializer groups (`page:read|write`) together; `page_hits` is large, so index changes need care. [code: app/bundles/PageBundle/Entity/Page.php:36-54 @7.x]
- Write code that also works in 8.x: key subscribers on event classes where 8.x requires it (see Version notes) and use `data-mautic-disable-tracking`. [code: app/bundles/PageBundle/Model/TrackableModel.php:763 @7.x]

## How to test it
- Functional tests extend `Mautic\CoreBundle\Test\MauticMysqlTestCase`; unit tests use `PHPUnit\Framework\TestCase`; `Mautic\PageBundle\Tests\PageTestAbstract` builds a mocked `PageModel`. Fixtures: `LoadPageData`, `LoadPageHitData`, `LoadPageCategoryData`. [code: app/bundles/PageBundle/Tests @7.x]
- Copy from:
  - `app/bundles/PageBundle/Tests/Functional/Model/PageModelTest.php` (hits with field values, bot filtering, redirects)
  - `app/bundles/PageBundle/Tests/Controller/PublicControllerFunctionalTest.php` (pixel, tags XSS, company)
  - `app/bundles/PageBundle/Tests/Controller/PublicControllerRedirectTest.php` (`/r/{id}`)
  - `app/bundles/PageBundle/Tests/Model/TrackableModelTest.php` (link rewriting)
  - `app/bundles/PageBundle/Tests/EventListener/CampaignSubscriberTest.php` (URL matching)
  - `app/bundles/DynamicContentBundle/Tests/Controller/DynamicContentApiControllerFunctionalTest.php` (`/dwc/{slot}`)
- `/mtracking.gif` returns an empty 200 in the `test` env; assert on `page_hits` rows, not the GIF body. [code: app/bundles/PageBundle/Controller/PublicController.php:395-400 @7.x]
- A good regression test drives the public endpoint, then asserts the `page_hits` row (url, source, lead), Contact field/tag changes, `lead_utmtags`, and the cookies set on the response. Detail: references/test-patterns.md.

## Version notes
- 7.2 split the script into `/mautic-essential.js` and `/mautic-tracking.js` with `BuildJsScope`; `/mtc.js` is unchanged. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/mauticjs_api/tracking_script.rst#generated-scripts-and-endpoints]
- 7.2 added programmatic preference-centre slot labels via `PAGE_ON_DISPLAY` params. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/landing_pages.rst#customizing-preference-center]
- 7.x deprecated `mautic:disable-tracking`, positional `$shortenUrl/$utmTags` in `generateRedirectUrl`, and service `mautic.form.type.dwc_entry_filters` (7.2). [code: app/bundles/PageBundle/Model/RedirectModel.php:60-68 @7.x] [code: app/bundles/DynamicContentBundle/Config/services.php:29-30 @7.x]
- 8.x: `BuildJsEvent`, `TrackingEvent`, `PageBuilderEvent`, `PageDisplayEvent`, `PageHitEvent`, `UntrackableUrlsEvent`, `RedirectGenerationEvent`, `VideoHitEvent`, `TokenReplacementEvent`, `ContactFiltersEvaluateEvent` are dispatched by class; `CoreEvents` is deleted; `PAGE_ON_HIT` and friends still exist but never fire under their string. `PAGE_ON_TOGGLE_PUBLISH` is removed: listen to `EntityTogglePublishEvent` and check the entity [PR #18137]. The page and DWC save and delete constants and `PageEvent` are removed too: listen to `EntityPreSave`/`EntityPostSave`/`EntityPreDelete`/`EntityPostDelete` [PR #18347]. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/mauticjs_api/tracking_script.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/landing_pages.rst] [code: app/bundles/PageBundle/PageEvents.php:8-81 @8.x]
- 8.x removes `mautic:disable-tracking` (links get tracked), the v1 theme `content` fallback for landing pages, and moves `tracking.pixel.send`/`dwc.push_content` to batch campaign actions. [PR #17078] [PR #17691]
- 5.0 removed `index_dev.php` (use `APP_ENV`/`APP_DEBUG` in `.env.local`). [PR #12206]
- 5.1 moved `TrackingHelper` and campaign-DWC state from the PHP session to the cache; turning on Anonymize IP now also anonymises existing IP rows, irreversibly. [PR #13459] [PR #13464] [PR #10116]
- 5.2 renders the custom 404 page at the requested URL with status 404 instead of redirecting. [PR #14286]
- 6.0 added the email bot-ratio settings (`bot_helper_*`), refuses a redirect type without a URL, and removed gated video (removing PR not identified). [PR #14593] [PR #14551] [code: app/bundles/CoreBundle/Command/GenerateProductionAssetsCommand.php:118,194 @7.x]
- 7.0 removed "Identify visitor by tracking URL" (`track_by_tracking_url`) and added page drafts and the public-preview toggle; 7.1 added `data-mautic-disable-tracking`. [PR #14974] [PR #13937] [PR #14766] [PR #15713]
- 7.2.2: any published variant of a started A/B test can be made the winner by hand, not only the statistical leader [PR #17303]; `{dwc=slot}` in `href`/`src`/`action` is replaced with stripped, escaped text on newer libxml too [PR #17913].
- 7.2.3 and 7.2.4 changed nothing in PageBundle or DynamicContentBundle. [code: app/bundles/PageBundle @7.2.4] [code: app/bundles/DynamicContentBundle @7.2.4]
- 7.3.0 (tagged 2026-12-09): untracked visitors get null ids from `/mtc` and `/mtc/event` [PR #18013]; `/mtc/event` returns `{"success":0}` instead of a 500 when no Contact resolves [PR #18028]; a disabled-tracking link keeps its `href` when a tracked URL is its prefix [PR #16354]; trackability checks no longer save new `ip_addresses` rows for bots and excluded IPs [PR #17868].
- 7.3.0 privacy settings in Tracking Settings, all default on: `aggregate_analytics` (gates form submission totals, link click counters and asset download counts) [PR #17965] [PR #17966] [PR #17991] [PR #17982], `track_link_clicks` [PR #17995] and `track_asset_downloads` (the starting value of each Asset's own "Track downloads" option, see mautic-assets-categories-projects) [PR #17983] [PR #17987]. Untracked link clicks are counted without a Contact [PR #17991].
- 7.3.0 also adds the `mautic:tracking-enabled` event with consent-aware Focus Items [PR #18057] [PR #18109], the `{trackingpreference}` preference-centre token [PR #18009], and a percentage slider for A/B variant weights [PR #18417].
- Full detail: references/version-notes.md.

## Pitfalls
- The UTM docs conflict: manage_contacts says UTM is recorded only by the "Record UTM Tags" form action; code records UTM on every tracked hit (landing page, script, pixel, redirect) for anonymous and known Contacts. Code wins. [code: app/bundles/PageBundle/Model/PageModel.php:678,1105-1147 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#utm-code] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/utm_tags/utm_tags_landing_pages.rst]
- Testing while logged in to Mautic records nothing: use a private window. [code: app/bundles/PageBundle/Model/PageModel.php:416-418 @7.x]
- A browser sending `DNT: 1` or `Sec-GPC: 1` is never tracked, even if the script loads fine. Since 7.3.0 `/mtc` and `/mtc/event` also stop recognising such a browser from an old `mautic_device_id` cookie and return null ids; in 7.2.x they still return the old Contact id [PR #18013]. A tracked-link click from such a browser is counted but not linked to the Contact, and `{contactfield=…}` in the destination is not filled [PR #17991]. [code: app/bundles/CoreBundle/Helper/IpLookupHelper.php:270-302 @7.x] [code: app/bundles/PageBundle/Controller/PublicController.php:426-435,626-632 @7.x]
- `/mtc/event` needs CORS to allow the embedding origin, or the script falls back to the third-party-cookie pixel. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#local-contact-cookie-first-party-cookie] [code: app/bundles/PageBundle/EventListener/BuildJsSubscriber.php:76-128 @7.x]
- With `track_link_clicks` off (7.3.0) the "Clicks email" campaign decision and the `page.hit`/`url.hit` point actions never fire from link clicks, because no hit is recorded; the click totals still rise. [code: app/bundles/PageBundle/Controller/PublicController.php:510-545 @7.x] [PR #17995]
- With `aggregate_analytics` off (7.3.0) email and SMS link click totals stop rising even for tracked Contacts, while each Contact's timeline still shows the click. [code: app/bundles/PageBundle/Model/PageModel.php:635-658 @7.x] [PR #17991]
- With an async `hit` transport, campaign decisions, points and UTM rows appear only after `messenger:consume` runs. [code: app/bundles/PageBundle/Model/PageModel.php:471-513 @7.x]
- URL patterns in "Visits a page" also match as substrings: `example.com/a` matches `example.com/about`. [code: app/bundles/EmailBundle/Helper/UrlMatcher.php:10-64 @7.x]
- Unrelated query parameters on the page URL reach the Contact if their key equals a publicly-updatable field alias. [code: app/bundles/PageBundle/Model/PageModel.php:1174-1261 @7.x]
- Server-written `mautic_device_id` lasts a year but the JS-written copy is a session cookie; the docs' "cookies last 1 year" applies only to the server cookie. [code: app/bundles/CoreBundle/EventListener/BuildJsSubscriber.php:42-231 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/contacts/manage_contacts.rst#tracking-script-javascript]
- The landing-page URL-mismatch 301 never fires when a query string is present (`$requestUri` built from `$url`). [code: app/bundles/PageBundle/Controller/PublicController.php:104-115 @7.x]
- A/B total-hits uses the last child's hits instead of the parent's (`$variants[$id]` after the loop). [code: app/bundles/PageBundle/Controller/PublicController.php:185 @7.x]
- Browser-language weights (`;q=`) are never stripped (`strpos` argument order). [code: app/bundles/PageBundle/Model/PageModel.php:685 @7.x]
- DynamicContentBundle depends on the Focus plugin's `TokenHelper`; removing the plugin breaks DWC token replacement. [code: app/bundles/DynamicContentBundle/EventListener/DynamicContentSubscriber.php:26,38 @7.x]
- `PublicController::hitVideoAction` is not referenced by any route or JS in `app/` or `plugins/`, so `video_hits` is never written by core in 7.x. [code: app/bundles/PageBundle/Controller/PublicController.php:604-618 @7.x]
- Landing-page draft docs mention "Subject" and "selected Segment", which do not exist on pages; only HTML/template are drafted. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/landing_pages.rst#creating-a-draft-landing-page] [code: app/bundles/PageBundle/EventListener/PageSubscriber.php:136-176 @7.x]
- Devdocs still describe a `mautic_session_id` cookie with a 30-minute session; 7.x only reads it for migration and never writes it. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/contacts.rst#contact-tracking] [code: app/bundles/LeadBundle/Tracker/Service/ContactTrackingService/ContactTrackingService.php:29-75 @7.x]
- An unpublished page with a redirect type still redirects; this is deliberate. A legacy page with a type but no URL returns 404. [PR #10152] [PR #14551]
- The custom 404 page (`404_page`) is used only if it is published and has custom HTML; it is rendered at the missing URL with status 404. [PR #14286] [code: app/bundles/CoreBundle/Controller/CommonController.php:569-586 @7.x]
- New DWC items default to campaign-based on purpose: switching to filter-based was reverted as a BC break that failed the API-library tests. [PR #14678] [PR #14790] [code: app/bundles/DynamicContentBundle/Entity/DynamicContent.php:130 @7.x]
- Gated video (`data-gate-time`, `data-form-id`) no longer exists in 7.x, so nothing reads those attributes. The froogaloop asset is a leftover. [PR #12051] [code: app/bundles/CoreBundle/Command/GenerateProductionAssetsCommand.php:118,194 @7.x]
- Since 7.0, identification from links uses only `ct` through `ON_CLICKTHROUGH_IDENTIFICATION` (email and SMS stats); a custom `ct` with just a `lead` key may not identify anyone [unverified]. [PR #14974]

## Related skills
- mautic-contacts: identity rules, merging, publicly-updatable fields, `lead_utmtags` entity and UTM REST endpoints.
- mautic-campaigns: how "Visits a page", "Request dynamic content" and real-time decisions are executed.
- mautic-emails: email click tracking, `{pagelink}` in emails, bot-ratio, preference centre from the unsubscribe flow.
- mautic-forms: "Record UTM Tags" action, forms embedded in pages, `mautic-form.js`.
- mautic-points-and-stages: `page.hit` / `url.hit` point actions beyond the matching rules here.
- mautic-theme-development: `page.html.twig`, builder slots, Twig sandbox.
- mautic-channels: Focus Items (`focus_item` events, `{focus=}`), notifications in `mtc.js`.
- mautic-cron-and-queues: the `hit` Messenger transport and `messenger:consume`.
- mautic-rest-api: `/api/pages`, `/api/dynamiccontents`.
- mautic-testing: test base classes and running the suite.
- mautic-upgrades-and-versions: the 8.x event-class migration across bundles.

## Reference files
- references/behaviour.md — full numbered behaviour specification (script, pipeline, identity, cookies, redirects, pages, DWC), every item cited.
- references/code-map.md — entities/columns, services, events with listeners, routes, config parameters, permissions, test locations.
- references/docs-digest.md — what docs.mautic.org and devdocs say, with URLs, procedures and doc/code discrepancies.
- references/test-patterns.md — base classes, fixtures, representative tests and skeletons for hits, redirects and DWC.
- references/version-notes.md — 5.x/6.x history, 7.x minors and the 8.x delta for this area.
- references/pr-history.md — why and when from merged PRs: decisions, regression catalogue, feature timeline, removals, norms and conflicts with behaviour.md.
