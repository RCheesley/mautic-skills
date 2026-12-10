# Segments — version notes

## History (5.x / 6.x)
- 5.0: `mautic:segments:update` no longer updates Campaign members. Schedule `mautic:campaigns:update` as well [code: UPGRADE-5.0.md:55 @7.x].
- Since Mautic 4, deleting or deactivating a Segment checks whether another Segment uses it as a filter [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#deleting-or-deactivating-a-segment].
- 5.0:
  - `mautic:segments:update -i` exits non-zero when that Segment fails or does not exist. A failure in one Segment does not stop a full run [PR #11439].
  - `last_built_time` is stored and a slow-build warning uses `segment_build_time_warning` (default 30 s) [PR #11917].
  - Leading Segment-membership filters keep their stored glue, and two membership filters joined by OR give the union [PR #12214] [PR #12530].
  - Orphan removal uses `NOT IN` on `lead_lists_leads`, and batch limiters reach inner subqueries [PR #11583] [PR #11283].
  - The rebuild writes "added to segment" timeline entries again [PR #12249].
  - The Campaign condition "Is a member of segment" treats manually removed Contacts as non-members [PR #11782].
- 5.1:
  - OR-ed `=` filters on one field merge into one `IN` [PR #11007].
  - `--exclude` skips Segment IDs on `mautic:segments:update` [PR #13383].
  - `first day of` and `last day of` are relative values [PR #10822].
  - Multiselect "exclude" also matches NULL and empty values [PR #12906].
  - `anniversary` works on datetime fields (5.1.1) [PR #13871].
  - Contact search `segment:{alias}` uses an `EXISTS` subquery [PR #9944].
- 5.2.3: an empty `default_timezone` falls back to UTC for date filters [PR #14549].
- 6.0:
  - The list shows "Building", "No Contacts", "X Contacts" and "Building (X Contacts)" from `needsRebuild()`. Unpublished and filterless Segments never show "Building" [PR #14431] [PR #14706].
  - With `today`/`yesterday`/`tomorrow` on datetime fields, `>` and `<=` use 23:59:59 and `>=` and `<` use 00:00:00 [PR #14552].
  - Numeric and boolean filter values are no longer cast to float [PR #14555].
  - `mautic:segments:stat` reports where Segments are used [PR #14575].
- Before 5.0 the main changes were `last_built_date` with the stale warning (4.2.0), `EXISTS` subqueries and async list counts (4.3), and the 2.14 builder rewrite. See pr-history.md [PR #10772] [PR #10903] [PR #11071] [PR #5755].

## 7.x
- 7.0: `SegmentReferenceFilterQueryBuilder` was removed. The `leadlist` filter now uses `ForeignValueFilterQueryBuilder` against `lead_lists_leads` with `manually_removed = 0` [code: UPGRADE-7.0.md:62 @7.x] [code: app/bundles/LeadBundle/Services/ContactSegmentFilterDictionary.php:142-147 @7.x].
- Added in 7.x:
  - "Any associated company" filters (`company_all`), alongside primary-company `company` filters; new in 7.3.0, not in 7.2.x [PR #15800] [code: app/bundles/LeadBundle/EventListener/FilterOperatorSubscriber.php:122-126 @7.x];
  - (already in 7.2.0) `--max-contacts` partial-rebuild completion tracking, where an incomplete run keeps the Segment "Building" [code: app/bundles/LeadBundle/Model/ListModel.php:591-633 @7.x].
- From PR history:
  - 7.0.0: "including any of", "including all of", "excluding any of" and "excluding all of" replace "including"/"excluding". Stored `in`/`!in` now mean "any of" [PR #15344] [PR #15473].
  - 7.0.0: membership filters read stored rows, and the command rebuilds referenced Segments first [PR #15031].
  - 7.0.0: counts are cached in the cache provider, and `update_segment_contact_count_in_background` moves recounts to `lead:list:count-cache-update` [PR #15554] [PR #14911].
  - 7.0.1: date filters are never merged into `IN` [PR #15702].
  - 7.0.2: the webhook subscriber releases entities it loaded during a rebuild [PR #15881].
  - 7.1.0: `delete_segment_in_background` and `mautic:segment:delete` [PR #15755].
  - 7.1.1: "all of" operators only on multiselect fields [PR #16012].
  - 7.1.3: "Read any email (date)" uses the latest read date [PR #16224].
  - 7.2.0: `inLast`/`inNext`, hour-level relative dates on datetime fields, and preference-centre order by public name [PR #16574] [PR #16135] [PR #15850].
  - 7.2.3 (2026-11-25; also in 7.3.0): the Segment dependency tree returns 403 for a root Segment the user may not view and omits child Segments, with their descendants, that the user may not view; `SegmentDependencyTreeFactory` gains a required `CorePermissions` constructor argument [PR #17924] [code: app/bundles/LeadBundle/Services/SegmentDependencyTreeFactory.php:22-27 @7.x] [code: app/bundles/LeadBundle/Controller/AjaxController.php:869-875 @7.x].
  - 7.2.4 (2026-12-09): no Segment change; `git diff 7.2.3 7.2.4 -- app/bundles/LeadBundle` is empty [PR #18556].
  - 7.3.0 (tagged 2026-12-09): a Campaign add sets `manually_added = 1` even after an automatic add [PR #16474].
  - 7.3.0, merged 2026-11: detail stat cards loaded by `segmentStats` (Total, Active, Manually added, Filter added) [PR #16350]; Active excludes only email DNC [PR #18059]; Contacts tab and `mautic_segment_contacts` route removed [PR #18216]; `is:dynamic`, `is:static`, `is:preference` Segment-list search [PR #18073] [PR #18071] [code: app/bundles/LeadBundle/Entity/LeadListRepository.php:607-624 @7.x].
  - 7.3.0, merged 2026-11-25 to 2026-12-06: a fifth stat card, Manually removed contacts, with the contact search `segment_source:manually_removed` [PR #18214] and a fix for that search combined with email terms or an OR group [PR #18215] [code: app/bundles/LeadBundle/Entity/LeadListRepository.php:369-380 @7.x]; a sortable Category column on the Segment list [PR #18273] [code: app/bundles/LeadBundle/Resources/views/List/_list.html.twig:23-28 @7.x]; Campaign share shown as gauges, loaded when the tab opens, sorted by share, zero shares hidden [PR #18231] [code: app/bundles/LeadBundle/Assets/js/lead.js:1765-1837 @7.x]; "Search segments" search box with a clear control [PR #17916].
- The 7.2 user docs still describe primary company only. The 7.3 and 8.0 docs describe both groups [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/segments/manage_segments.rst#configuring-segment-filters] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/segments/manage_segments.rst].
- Deprecated in 7.x [code: app/bundles/LeadBundle/Segment/OperatorOptions.php:33-41 @7.x] [code: app/bundles/LeadBundle/Entity/OperatorListTrait.php:128-140 @7.x] [code: app/bundles/CoreBundle/Command/ModeratedCommand.php:24-27 @7.x]:
  - `OperatorOptions::IN`/`NOT_IN`;
  - `OperatorListTrait::getFilterExpressionFunctions()`;
  - `LeadList::addLegacyParams`;
  - `ModeratedCommand::MODE_LOCK` (`file_lock` → `flock`).

## 8.x delta: 8.x (snapshot pinned in SOURCES.md)
- **Branch topology**: 7.2.2 and the 7.x work up to 2026-11-16 are in 8.x through the squash merge [PR #18236], so `git rev-list 8.x..7.x` still lists 7.x commits; compare trees, not ancestry. "Any associated company" (`company_all`) filters are on 8.x [PR #15800] [code: app/bundles/LeadBundle/Segment/ContactSegmentFilterCrate.php:11 @8.x]. No 8.x-based Segment PRs were merged between 2026-10-15 and 2026-11-23.
- **Since the 2026-11-22 snapshot (8.x head of 2026-12-09).** Not on the 8.x snapshot yet (forward merge pending since [PR #18236]; all of it will be ported, so treat it as part of 8.x): the Contacts-tab removal, `is:dynamic`/`is:static`/`is:preference`, the Manually removed card, the Category column, the Campaign share gauges and the 7.2.3 dependency-tree permission fix [code: app/bundles/LeadBundle/Controller/ListController.php:955 @8.x] [code: app/bundles/LeadBundle/Services/SegmentDependencyTreeFactory.php @8.x]. The 8.x-based PRs that touched Segment code in this period are test speed-ups (bulk inserts in `SegmentStressTest`, no real sleeps in the segment count tests) and type or style sweeps, with no behaviour change [PR #18309] [PR #18318] [PR #18304] [PR #18306]. Segment lifecycle events were not moved to the generic `EntityPreSave`/`EntityPostSave` events introduced for other entities; `ListModel` keeps its own `dispatchEvent()` and the `List*Event` classes in the table below [PR #17824] [code: app/bundles/LeadBundle/Model/ListModel.php:260 @8.x].
- **Event dispatch by class.** Segment events are dispatched by class name. The string constants below were removed, so subscribe to the class [PR #17077] [PR #17218] [PR #17545] [PR #17625]:

  | Removed constant | Event class |
  |---|---|
  | `LIST_PRE_SAVE` | `ListPreSaveEvent` |
  | `LIST_POST_SAVE` | `ListPostSaveEvent` |
  | `LIST_PRE_DELETE` | `ListPreDeleteEvent` |
  | `ON_LIST_DELETE` | `ListDeleteEvent` |
  | `LIST_POST_DELETE` | `ListPostDeleteEvent` |
  | `LIST_PRE_UNPUBLISH` | `ListPreUnpublishEvent` |
  | `LEAD_LIST_BATCH_CHANGE` | `ListBatchChangeEvent` |
  | `LIST_FILTERS_CHOICES_ON_GENERATE` | `LeadListFiltersChoicesEvent` |
  | `LIST_FILTERS_ON_FILTERING` | `LeadListFilteringEvent` |
  | `LIST_PRE_PROCESS_LIST` | `ListPreProcessListEvent` |
  | `SEGMENT_DICTIONARY_ON_GENERATE` | `SegmentDictionaryGenerationEvent` |

- **Constants kept but not dispatched under their string.** A listener keyed on these strings loads but never fires on 8.x: `SEGMENT_ON_DECORATOR_DELEGATE`, `LIST_FILTERS_MERGE`, `LIST_FILTERS_OPERATORS_ON_GENERATE`, `LIST_FILTERS_OPERATOR_QUERYBUILDER_ON_GENERATE`, `LIST_FILTERS_QUERYBUILDER_GENERATED`, `COLLECT_OPERATORS_FOR_FIELD_TYPE`, `COLLECT_OPERATORS_FOR_FIELD`, `COLLECT_FILTER_CHOICES_FOR_LIST_FIELD_TYPE` and `ADJUST_FILTER_FORM_TYPE_FOR_FIELD`. Key them on their classes [PR #17218] [PR #17545]:
  - `LeadListFiltersDecoratorDelegateEvent`
  - `LeadListMergeFiltersEvent`
  - `LeadListFiltersOperatorsEvent`
  - `SegmentOperatorQueryBuilderEvent`
  - `LeadListQueryBuilderGeneratedEvent`
  - `TypeOperatorsEvent`
  - `FieldOperatorsEvent`
  - `ListFieldChoicesEvent`
  - `FormAdjustmentEvent`
- **Webhook type id.** `LEAD_LIST_CHANGE` is kept as a webhook type id. The event is dispatched as `ListChangeEvent`.
- **Event classes.** `LeadListEvent` is `abstract`, with one concrete subclass per name. Type-hinting the parent in a listener method still works. `ListChangeEvent` is no longer `final`. Devdocs list these classes as `final`; the code is authoritative.
- **`LeadListFiltersOperatorsEvent`.** Its constructor lost `$operators`. The event starts empty; call `addOperator()`.
- **Removed API:**
  - `OperatorOptions::IN`/`NOT_IN` (use `INCLUDING_ANY`/`EXCLUDING_ANY`);
  - `OperatorListTrait::getFilterExpressionFunctions()` (use `Provider\TypeOperatorProvider`);
  - `LeadListRepository`/`LeadRepository` no longer use `OperatorListTrait`;
  - `LeadListRepository::autowireLeadListRepository()`;
  - `Segment\Exception\InvalidUseException`.
- **`Segment\Query\QueryBuilder`.** It now extends `CoreBundle\Doctrine\Query\QueryBuilder`, and `setParameter()` rejects `:`-prefixed keys.
- **`ModeratedCommand`.** `MODE_LOCK` was removed, and `--lock_mode=file_lock` errors with "Unknown locking method specified."
- **Docs.** No Segment REST docs change for 8.0.

## Writing code for both 7.x and 8.x
Register both keys in `getSubscribedEvents()`. Guard the string constant with `defined()`, and subscribe to the event class where it exists on 7.x. Most Segment event classes already exist on 7.x [PR #17625].

The list of pull requests in 7.3.0: see [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
