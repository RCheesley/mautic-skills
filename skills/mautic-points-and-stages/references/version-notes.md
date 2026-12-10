# Points and stages - version notes

## 5.x / 6.x
- 5.0.0 introduced Point Groups: group scores, group-targeted actions and triggers, a campaign condition and action, a segment filter and the "Group points" report [PR #11891].
- 5.0.0 moved Point and Stage templates from PHP to Twig. The migration lost trigger events on clone until 5.2 [PR #11565] [PR #11968] [PR #14177].
- 5.0.0 fixed several crossed thresholds: every trigger now met runs [PR #12867].
- 5.0.0 to 5.2.1 delete a trigger's events from `point_trigger_events` after its first execution; 5.2.2 restores them persisting [PR #12353] [PR #14448].
- 5.0.2 fixed the `GroupContactScore` mapping [PR #13231].
- 5.1.0 added the Point Groups REST API under `/api/points/groups` and `/api/contacts/{id}/points/groups` [PR #13517]. The action type label became "Action taken by contact" [PR #13495] [PR #13658].
- 5.2 stopped adding `GenericPointSettingsType` to custom Point Actions; their top-level delta is awarded [PR #14218].
- 6.0.0 removes the `GenericPointSettingsType` class and `MauticFactory::getEntityManager()` (UPGRADE-6.0.md), and adds `customContent()` hooks to the point, trigger and stage lists [PR #13904] [PR #14611] [PR #14488].
- 6.0.3 no longer errors when a Contact is saved without a points log [PR #14714].
- Older KB articles (4.x/5.x era) describe stages with a "colour" field and a forward-only rule [kb: https://kb.mautic.org/article/working-with-stages-in-mautic.html]. 7.2.1 has no stage colour column; colour belongs to triggers [code: app/bundles/StageBundle/Entity/Stage.php:60-117 @7.x] [code: app/bundles/PointBundle/Entity/Trigger.php:70 @7.x].
- The docs "now triggers" wording for URL matching implies a recent change to `url.hit` matching. The version is not identified in the inputs [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points_troubleshooting.rst#page-visits-not-recognized].

## 7.x
- Point Insights are new in Mautic 7: entity `PointInsight`, table `point_insights` created by migration `Version20260616075543`, `/api/points/insights`, the `point:insights` permission and the menu item "Insights". No feature flag was found [code: app/migrations/Version20260616075543.php:21-59 @7.x] [code: app/bundles/PointBundle/Security/Permissions/PointPermissions.php:19-33 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_insights.rst].
- Point, Trigger and Stage carry `ProjectTrait`; Projects are a 7.x feature. The xref tables are `point_projects_xref`, `point_trigger_projects_xref` and `stage_projects_xref` [code: app/bundles/PointBundle/Entity/Point.php:172 @7.x] [code: app/bundles/StageBundle/Entity/Stage.php:109 @7.x].
- 7.0.0 adds Projects to Point Actions, triggers and stages, and fixes trigger events that stayed visible after delete and Apply [PR #15409] [PR #15186].
- 7.2.0 adds Point Insights, stage merge, server-side unique stage weights and the trigger event `lead.changestage`; none of these exist in 7.1 [PR #15359] [PR #15399] [PR #15404] [PR #17041].
- 7.2.3 (tagged 2026-11-25; merged into 7.3.0): migration `Version20260616075543` creates `point_insights.category_id` signed or unsigned to match `categories.id`, and when the table already exists without its category foreign key it clears orphaned category ids, fixes the column type and adds the key instead of skipping. Before the fix the `CREATE TABLE` always used `INT UNSIGNED` for `category_id`, whatever the type of `categories.id` (the failure on a signed `categories.id` is inferred from the fix, not reproduced) [PR #17907] [code: app/migrations/Version20260616075543.php:12-33,37 @7.x]. A contact merge gives a winner without a stage the loser's stage [PR #17573] [code: app/bundles/LeadBundle/Deduplicate/ContactMerger.php:209-229 @7.x].
- 7.2.4 (tagged 2026-12-09; merged into 7.3.0): the Point Groups list returns only the table or the empty state on AJAX refreshes, so the search field and page actions no longer appear twice after a live search. It is the Point Groups follow-up to the same fix for the Tags list [PR #18461] [code: app/bundles/PointBundle/Resources/views/Group/list.html.twig:9-33,126-130 @7.x].
- 7.3.0 (tagged 2026-12-09): deleting a trigger or a Point Group warns that it is permanent [PR #17442] [PR #17447]; the 7.3 user docs carry the same warnings [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/points/points.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/points/point_groups.rst].
- 7.3.0: Stages list Contacts column and **View Contacts** action, the Contacts search command `stage_id:<id>`, and correct Stages list pagination [PR #15403]; Point Actions list search commands `type:gain`, `type:loss`, `is:repeatable` with a "Point change" quick-filter group [PR #18078]; the Point, Trigger and Stage lists group their quick filters and drop the search-command help text [PR #18069].
- 7.3.0: no IP is stored on points change-log and trigger-log rows caused by an untracked form submitter (kiosk mode, DNT, Global Privacy Control, bot, prefetch), and the `form.submit` point action and the "Adjust contact's points" form action are skipped when the submission has no Contact [PR #17847] [PR #17868].
- 7.3.0: a funnel chart above the Stages list shows every published stage in weight order with its current Contact count and the percentage of the previous stage. It needs `lead:leads:viewother` and at least two published stages, ignores the list's search and paging, and is drawn on full page loads only (behaviour item 56b) [PR #18190] [code: app/bundles/StageBundle/Controller/StageController.php:104-107 @7.x] [code: app/bundles/StageBundle/Entity/StageRepository.php:46-63 @7.x].
- 7.3.0, UI only: point delta, trigger threshold, stage weight and the campaign and form points fields are number inputs with minus and plus buttons [PR #18191]; list search boxes carry a placeholder ("Search point actions", "Search stages" and so on) and a clear button [PR #17916]; the empty-list introductions moved to `List/introduction.html.twig` templates with unchanged content [PR #18484] [code: app/bundles/PointBundle/Form/Type/PointType.php:74-90 @7.x] [code: app/bundles/PointBundle/Translations/en_US/messages.ini:138-141 @7.x].
- Point Groups have entity export and import keyed by UUID [code: app/bundles/PointBundle/EventListener/GroupImportExportSubscriber.php:45-157 @7.x].
- API Platform `#[ApiResource]` attributes exist on `Point`, `Trigger`, `TriggerEvent` and `Stage`, next to the legacy `/api/*` controllers [code: app/bundles/PointBundle/Entity/Point.php:28-36 @7.x] [code: app/bundles/StageBundle/Entity/Stage.php:26-44 @7.x].

## 8.x delta: 8.x (snapshot pinned in SOURCES.md)
Event dispatch by class. Subscribers must use the class as the key; the string constants still exist but are never dispatched:
- `PointBuilderEvent` is dispatched by class [code: app/bundles/PointBundle/Model/PointModel.php:119 @8.x].
- `TriggerBuilderEvent` is dispatched by class [code: app/bundles/PointBundle/Model/TriggerModel.php:233 @8.x].
- `PointActionEvent` (formerly `POINT_ON_ACTION`) and `GroupScoreChangeEvent` (formerly `SCORE_CHANGE`) are dispatched by class [code: app/bundles/PointBundle/Model/PointGroupModel.php:120 @8.x].
- `StageBuilderEvent` (formerly `STAGE_ON_BUILD`) is dispatched by class.
- The LeadBundle events the PointBundle listens to are now keyed by class through `#[AsEventListener]` attributes (`LeadSubscriber` no longer implements `EventSubscriberInterface`): `PointsChangeEvent`, `LeadPostMergeEvent` and `LeadTimelineEvent` [PR #17988]. The new-Contact listener, which the 2026-11-22 snapshot keyed on `LeadPostSaveEvent`, now takes the generic `Mautic\CoreBundle\Event\EntityPostSave` at priority −1 and returns unless the entity is a `Lead` [PR #18416] [code: app/bundles/PointBundle/EventListener/LeadSubscriber.php:32-35,43-56,61-64,107-110 @8.x].
- The constants `POINT_ON_BUILD`, `TRIGGER_ON_BUILD` and `STAGE_ON_BUILD` remain, which makes this a trap: a listener on the string loads but never fires [code: app/bundles/PointBundle/PointEvents.php:17,31 @8.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/points.rst].

Still dispatched by string:
- Trigger events registered with `eventName`, such as `TRIGGER_ON_EVENT_EXECUTE` and `TRIGGER_ON_LEAD_SEGMENTS_CHANGE` [code: app/bundles/PointBundle/Model/TriggerModel.php:300 @8.x].
- `LEAD_POINTS_CHANGE` stays as a webhook type id, but listeners must key on `PointsChangeEvent` [code: UPGRADE-8.0.md:207 @8.x]. UPGRADE-8.0.md:1132 contradicts this (lists `LEAD_POINTS_CHANGE` among constants that are "unchanged"); the 8.x subscriber code follows line 207 [code: app/bundles/PointBundle/EventListener/LeadSubscriber.php:32-35 @8.x].

Removed:
- The CRUD pre/post save and delete events of `PointModel`, `TriggerModel`, `PointGroupModel` and `StageModel`. The 2026-11-22 snapshot still dispatched them by string; since 2026-11-26 the constants `PointEvents::POINT_PRE_SAVE` / `POINT_POST_SAVE` / `POINT_PRE_DELETE` / `POINT_POST_DELETE`, the same four for `TRIGGER_*`, `PointGroupEvents::GROUP_*` and `StageEvents::STAGE_*`, and the classes `PointEvent`, `TriggerEvent` (the event, not the `Entity\TriggerEvent`), `GroupEvent` and `StageEvent` are gone. The models use the default `FormModel::dispatchEvent()`, which emits `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete` and `EntityPostDelete`; a listener checks `getEntity() instanceof Point` (or `Trigger`, `Group`, `Stage`). The removed `setPoint()`, `setTrigger()`, `setGroup()` and `setStage()` have no replacement, so a pre-save listener changes the entity in place. A pre-delete listener can still block deletion with `addDependencyError()` [PR #18347] [code: app/bundles/CoreBundle/Event/AbstractEntityEvent.php:7-9 @8.x] [code: UPGRADE-8.0.md:736-755 @8.x] [code: app/bundles/PointBundle/EventListener/PointSubscriber.php:26-32,96-102 @8.x] [code: app/bundles/StageBundle/EventListener/StageSubscriber.php:25-31 @8.x].
- The class `Mautic\PointBundle\PointGroupEvents` as a whole, including `SCORE_CHANGE`; subscribe to `GroupScoreChangeEvent::class` [PR #18347] [code: UPGRADE-8.0.md:755 @8.x] [code: app/bundles/PointBundle/Model/PointGroupModel.php:120 @8.x].
- `StageEvents::ON_CAMPAIGN_TRIGGER_ACTION`; use `ON_CAMPAIGN_BATCH_ACTION` with a `PendingEvent` listener [code: app/bundles/StageBundle/StageEvents.php:10-32 @8.x] [PR #17059].
- `StageBundle\Helper\EventHelper` (only `StageSearchScopeProvider` remains in `Helper/`) [code: app/bundles/StageBundle/Helper/StageSearchScopeProvider.php @8.x].
- PluginBundle's `ON_CAMPAIGN_TRIGGER_ACTION`, replaced by `ON_CAMPAIGN_BATCH_ACTION`. This concerns the campaign `plugin.leadpush` action, not the trigger event [code: app/bundles/PluginBundle/PluginEvents.php:36 @8.x].

Typing:
- `Point::getProperties(): array` and `TriggerEvent::getProperties(): array` [code: app/bundles/PointBundle/Entity/Point.php:208 @8.x] [code: app/bundles/PointBundle/Entity/TriggerEvent.php:188 @8.x].
- `TriggerModel::getColorForLeadPoints(int $points)` [code: app/bundles/PointBundle/Model/TriggerModel.php:385 @8.x].
- `PointBuilderEvent` and `TriggerExecutedEvent` are `final` [code: app/bundles/PointBundle/Event/PointBuilderEvent.php:9 @8.x] [code: app/bundles/PointBundle/Event/TriggerExecutedEvent.php:9 @8.x]. Custom code that extended them breaks.
- The point-group score primary-key order is preserved under the attribute mapping driver [PR #17454].

Unchanged:
- `campaign.changecampaign` still registers the missing `CampaignEventHelper::addRemoveLead` [code: app/bundles/CampaignBundle/EventListener/PointSubscriber.php:22 @8.x].
- The user docs for points and stages are identical on the 7.3 and 8.0 branches, and both differ from 7.2 (Point Actions quick filters, the "Viewing Contacts in a Stage" section, the deletion warnings); the REST pages are identical in 8.0 [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/stages/stages.rst] [devdocs: https://github.com/mautic/developer-documentation-new/tree/8.0/docs/rest_api].

CSS: `point.css` is cut from 46 to 22 lines (dead trigger-event and colour-column rules); no intended visual change [PR #18291].

Branch topology: 7.2.2 and the 7.x work up to 2026-11-16 are in 8.x through the squash merge [PR #18236]; compare trees, not ancestry. The stage list Contacts column is on 8.x [PR #15403] [code: app/bundles/StageBundle/Model/StageModel.php:183 @8.x]. The later 7.x work is part of 8.x but not on the 8.x snapshot yet (forward merge pending): the Point Actions `type:gain`/`type:loss`/`is:repeatable` search [PR #18078] [code: app/bundles/PointBundle/Entity/PointRepository.php @8.x], the Stages funnel chart [PR #18190] [code: app/bundles/StageBundle/Resources/views/Stage/list.html.twig @8.x], the 7.2.3 insights migration fix [PR #17907] [code: app/migrations/Version20260616075543.php @8.x] and the 7.2.4 Point Groups toolbar fix [PR #18461] [code: app/bundles/PointBundle/Resources/views/Group/list.html.twig @8.x]. The 8.0 user docs already document the Point Actions quick filters (docs-digest.md section 4a).

8.x only, in LeadBundle: the contact page gets one Points card with the Contact's total (captioned "Individual"), every Point Group with its score and a bar showing how the positive group scores split [PR #18412] [code: app/bundles/LeadBundle/Translations/en_US/messages.ini:854-856 @8.x].

### Porting a 7.x points plugin to 8.x
```diff
 public static function getSubscribedEvents(): array
 {
     return [
-        PointEvents::POINT_ON_BUILD   => ['onPointBuild', 0],
-        PointEvents::TRIGGER_ON_BUILD => ['onTriggerBuild', 0],
+        PointBuilderEvent::class      => ['onPointBuild', 0],
+        TriggerBuilderEvent::class    => ['onTriggerBuild', 0],
         // unchanged: your own trigger 'eventName' string still dispatches by name
     ];
 }
```
