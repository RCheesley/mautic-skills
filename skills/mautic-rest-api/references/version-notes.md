# REST API framework: version notes

Authoritative behaviour is 7.x (the 7.x snapshot pinned in SOURCES.md). 8.x is unreleased development (its `release_metadata.json` says
7.2.2, minimum PHP 8.4.0). [code: app/release_metadata.json:2-4 @8.x]

## History that explains current behaviour

- `Mautic-Version` response header exists since 2.4.0.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#mautic-version-verification]
- Before Mautic 5, `local.php` lived in `app/config/local.php`; from 5 it is `config/local.php`.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst]
- Older releases stored token lifetimes in seconds (3600 and 1209600); the 7.x configuration form rewrites those legacy
  values to 60 minutes and 14 days for display. [code: app/bundles/ConfigBundle/Form/Type/ConfigType.php:27-37 @7.x]
- Before Mautic 7 an API rate limiter existed, configured with `api_rate_limiter_cache` (`file_system` default, memcached
  alternative). It is not available in 7 or later and 7.x has no rate limiting code.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/getting_started.rst#api-rate-limiter-cache]
  [code: app/config/security.php:118-121 @7.x]

## Mautic 5.x and 6.x

- 5.0: the OAuth server fork moved to a Twig branch reset on upstream master (bc-break, an event listener was renamed),
  and the API Credentials UI moved to Twig. [PR #12091] [PR #11853]
- 5.0.3: API output works with `jms/serializer-bundle` ^5.4 on Composer installs without a lock file. [PR #13272]
- 5.1: `ApiSerializationContextEvent` lets plugins change serializer groups and exclusion strategies; `ClientController`
  extends `AbstractStandardFormController`. [PR #12734] [PR #13296]
- 5.2: the API Credentials list paginates and sorts by name. 5.2.7: a batch edit can change one entity more than once.
  [PR #14167] [PR #14928]
- 6.0: `where[...][val]` values are no longer HTML-entity encoded. [PR #14550]
- No other 5.x or 6.x API-framework differences were found in the 158 harvested API and webhooks PRs. [PR #14550]

## Mautic 7.x

- 7.0: API Platform v2 at `/api/v2` (new in Mautic 7 per the code analysis), with the Mautic permission voter, ownership
  collection extension, PUT processor and write subscriber. The devdocs v2 page gives no introduction version.
  [code: app/config/routing.php:10-12 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/api_v2.rst]
- 7.0: Point Insights and their `/api/points/insights` endpoints were introduced.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_insights.rst]
- 7.0: the rate limiter and `noxlogic/ratelimit-bundle` were removed (bc-break, UPGRADE-7.0.md); no replacement exists
  on the 7.x head. The OAuth server bundle is `klapaudius/oauth-server-bundle` 5.1.3. [PR #14876] [PR #15436]
- 7.1.0: opt-in 409 API locking (`ApiLockAwareInterface`, Emails only). [PR #15299]
- 7.1.2: security release adding v2 ownership scoping (`OwnershipScopedCollectionExtension`, owner-aware voter, metadata
  meta-test). 7.1.3: User-bound OAuth bearer tokens work on `/api/v2`. [PR #16175] [PR #16245]
- 7.2.0: `PreAuthorizationEventListener` subscribes itself; the voter takes the nullable `$vote` argument; the v2
  permission-context event was added. [PR #16879] [PR #16566] [PR #16837]
- 7.1: the Form `formType` field was deprecated. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/forms.rst#form-properties]
- 7.2: the `mautic.api.oauth.event_listener` service alias is deprecated; use `PreAuthorizationEventListener::class`.
  [code: app/bundles/ApiBundle/Config/services.php:29-31 @7.x]
- 7.2: the 7.2 plugin docs document `ApiEvents::API_PLATFORM_PERMISSION_CONTEXT` for placeholder permissions.
  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/api.rst#api-permission-context-event]
- 7.2.3 (2026-11-25; every item is also in 7.3.0): the `^/api` access rule is anchored to a path boundary so
  `/api-keys` and similar public paths no longer get 401 [PR #18058]; `oAuth2\Client` declares `deletedId`, removing a
  PHP 8.2 deprecation when a client is deleted [PR #18085]; `processForm()` stops on an error array returned by
  `preSaveEntity()`, and a failed batch item is removed from the returned entity list; the Forms API rejects unregistered
  field types with 400 and sets `isCustom`/`customParameters` from the server registry [PR #18163]. Contact AJAX actions
  (UI, not `/api`) now check Contact edit permission [PR #18090].
  [code: app/config/security.php:171 @7.x] [code: app/bundles/ApiBundle/Controller/CommonApiController.php:446-452,563-571 @7.x]
- 7.2.4 (2026-12-09): no API, OAuth or permission change (path helper, Point Groups toolbar, dependency and workflow
  updates only). [code: app/bundles/ApiBundle/Controller/CommonApiController.php @7.2.4]
- 7.3.0 (tagged 2026-12-09): `POST /api/companies/batch/addcontacts` exists (documented in the 8.0 docs and the 7.3 docs
  branch) [PR #16512]; legacy `/api/projects` CRUD is added [PR #15569] (`/api/v2/projects` already ships in 7.2.x).
  The API firewalls name `user_provider` explicitly and `ApiUserSubscriber` moves to priority 2560 as part of OpenID Connect [PR #17527].
  Assets gain `trackDownloads`; a create or `PUT` that omits it keeps the entity's value [PR #17987]
  [code: app/bundles/AssetBundle/Controller/Api/AssetApiController.php:104-107 @7.x]. The API Credentials list gets a search
  placeholder and a lead-space banner (UI only) [PR #17916] [PR #15094]. No `/api` route, API controller action or API
  Platform resource was added or removed between the previous 7.x snapshot and 7.3.0.
  [code: app/bundles/LeadBundle/Controller/Api/CompanyApiController.php:122-124 @7.x]
- Component versions on 7.2.1 (not re-checked for 7.3.0): API Platform core `^4.1.0`, FOSRestBundle `^3.8`, OAuth server bundle 5.1.3, Symfony
  `~7.4.0`, PHP 8.2. [PR #17355] [PR #17350] [PR #17342]

## Mautic 8.x delta (8.x snapshot pinned in SOURCES.md)

Branch topology: 7.2.2 and the 7.x work up to mid-November 2026 are merged into 8.x, so `POST /api/companies/batch/addcontacts` (now a
`#[Route]` attribute) and the legacy `/api/projects` routes exist on 8.x. [PR #18036] [PR #18236]
[code: app/bundles/LeadBundle/Controller/Api/CompanyApiController.php:127-129 @8.x] [code: app/bundles/ProjectBundle/Config/config.php:11-12 @8.x]
Releases 7.2.3, 7.2.4 and 7.3.0 are part of 8.x but not on the 8.x snapshot yet (forward merge pending; the Project Lead
confirmed on 2026-12-10 that all of this work will be ported), so treat the anchored `^/api(?:/|$)` access rule, the batch
`preSaveEntity` fix, the declared `oAuth2\Client::$deletedId`, the Forms field-type check and Asset `trackDownloads` handling
as 8.x behaviour. At the snapshot itself the 8.x checkout still carries `^/api`, and its `processForm()` stops only on a
`Response` from `preSaveEntity()`. [PR #18058] [PR #18163] [PR #18085] [PR #17987] [code: app/config/security.php:177 @8.x]
[code: app/bundles/ApiBundle/Controller/CommonApiController.php:547-551 @8.x]

Between the two 8.x snapshots (2026-11-22 to 2026-12-09) no `#[Route]` attribute on an API controller and no API Platform
resource changed; the ApiBundle and API-controller changes are typing and style only, and `Oauth2Test` isolates only the
methods that make authenticated calls. [PR #18303] [PR #18419]
[code: app/bundles/ApiBundle/Controller/CommonApiController.php:381 @8.x]

| Change | Impact on API code | Source |
|---|---|---|
| `Mautic\ApiBundle\ApiEvents` class deleted. Subscribe by event class: `PreSaveApiEntityEvent`, `PostSaveApiEntityEvent`, `PreSerializationContextEvent`, `PostSerializationContextEvent`, `ApiPlatformPermissionContextEvent`, `ClientPostSaveEvent`, `ClientPostDeleteEvent`. `CLIENT_PRE_SAVE` and `BUILD_ROUTE` removed without replacement. A subscriber keyed on the old string receives nothing. | Referencing the class fatals (`Class "Mautic\ApiBundle\ApiEvents" not found`). | [PR #17217] [PR #17654] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst#upgrade-api-event-subscribers-to-mautic-8] |
| `ApiEntityEvent`, `ClientEvent`, `ApiSerializationContextEvent` become abstract bases. | Code that does `new ApiEntityEvent(...)` must use the concrete subclass; type-hints on the base still work. | [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst#upgrade-api-event-subscribers-to-mautic-8] |
| API entity save events are dispatched only when a listener subscribes. | No behaviour change for callers. | [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst#api-entity-save-events] |
| `CommonApiController::prePopulateForm()`, `preSaveEntity()` take `array $parameters`; `processForm(?array)`, `processBatchForm(?array)`; `FetchCommonApiController::getBatchEntities(array)`; `getNewEntity()`, `getCurrentRequest()`, `postActionRedirect()` become `protected`; `accessDenied()`, `badRequest()`, `notFound()` return `Response`; `checkEntityAccess(): bool|Response`; `returnError(): Response|array`; `validateBatchPayload(): Response|array|true`. | Plugin controllers overriding these must copy the new signatures exactly; callers from outside the controller break. | [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst] |
| `oAuth2\Client::getRole(): ?Role`. | Typed return. | [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugins/update_m7_to_m8.rst] |
| Core bundle routes, including `/api/...`, move from `Config/config.php` to `#[Route]` attributes with full paths; attribute routes are sorted by specificity. Plugins keep `config.php` `routes` (including `routes.api`). | Paths unchanged, match order may differ. | [PR #17169] [PR #17222] [PR #17231] [code: app/bundles/CoreBundle/Loader/RouteLoader.php @8.x] |
| Controller service argument in the plugin API example becomes `CorePermissions::class`; the `mautic.security` service id is removed. | Update plugin service definitions. | [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/api.rst] [PR #16875] |
| API Platform core `^4.3.0`, FOSRestBundle `^3.9`, OAuth server bundle 6.0.0 (oauth2-php 2.0, "no BC breaks for Mautic"), Symfony `~8.1.0`, PHP 8.4. | Re-run v2 and OAuth tests after upgrading. | [PR #17355] [PR #17350] [PR #17342] [PR #17392] [PR #16993] |
| Form `formType` removed from API responses and ignored on input; column dropped. | Clients must not rely on `formType`. | [PR #17082] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/forms.rst#form-properties] |
| PHPUnit 13 and `dg/bypass-finals`; many classes become `final`. | API tests mocking finals need the bootstrap. | [PR #17004] |

No 8.x change to the v1 URL scheme, response envelopes, `api_*` parameters, the token endpoints or the 409 lock contract
is recorded in the inputs. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/rest_api/getting_started.rst]

The list of pull requests in 7.3.0: see [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
