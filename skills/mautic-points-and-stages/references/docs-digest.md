# Points and stages - docs digest

These sources are summarised here; the claims below are what the docs say. Where code disagrees, behaviour.md wins. Divergences are listed at the end.

Sources:
- User docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst, https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_groups.rst, https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_insights.rst, https://github.com/mautic/user-documentation/blob/7.2/docs/points/points_troubleshooting.rst, https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst and the points-trigger part of https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst. The 7.3 and 8.0 versions of these pages are identical to each other; what they add to 7.2 is listed in section 4a.
- Developer docs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/points.rst (changed in 8.0) and the REST pages https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_groups.rst, point_insights.html and stages.html. The point_actions.html and point_triggers.html pages are stubs.
- KB: https://kb.mautic.org/article/lead-scoring-best-practices-with-mautic.html and https://kb.mautic.org/article/working-with-stages-in-mautic.html.

## 1. Points (user docs)

Point Actions:
- Points weigh Contacts. Points have actions and triggers [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst].
- A Point Action changes a Contact's total, up or down, when the Contact does the chosen action. Create one at **Points > Manage Actions > New** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#point-actions].
- Action fields [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#point-actions]:
  - **Change Points (+/-)**: no `+` needed; use `-` to subtract.
  - **Action taken by Contact**.
  - **Point Group**: empty means the overall total.
  - **Category**: organisation only.
  - **Active** and **Activate/Deactivate at**: define the period in which points are awarded.
  - **Is repeatable**: Yes awards every time; No (default) awards only the first time. The 7.3 and 8.0 pages name the toggle positions instead: **Allow multiple scores** and **One-time scoring only** (the default), which are the labels in the code [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/points/points.rst#point-actions] [code: app/bundles/PointBundle/Translations/en_US/messages.ini:24-25 @7.x].

Point Triggers:
- Point Triggers fire events once a Contact reaches a total. Create one at **Points > Manage Triggers > New**. Trigger fields [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#point-triggers]:
  - **Minimum number of Points**.
  - **Contact color**.
  - **Trigger for existing applicable Contacts upon saving**.
  - One or more events on the **Events** tab.
- Trigger events:
  - Campaign: **Modify Contact's Campaigns** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#campaign-triggers].
  - Contact: **Modify Contact's Segments**, **Modify Contact's tags** (it can create new tags) and **Change contact's stage** (or **Remove existing stage**). The stage event only moves forward by weight. It does nothing when the Contact is already in the stage, and it records a "Stage changed" timeline entry [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#contact-triggers].
  - Add-on: **Push Contact to Integration**. It needs the integration's "Triggered action push Contacts to Integration" option and is not supported with Salesforce [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#add-on-triggers].
  - Email: **Send an Email** (a template email) and **Send an Email to User** (User and/or owner; to, cc and bcc are comma-separated; one email when the owner is missing or is the selected User) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst#email-triggers].
- "Trigger for existing": No (default) affects only Contacts who reach the threshold later; Yes affects all existing Contacts at or above it. A trigger with **Modify Contact's Segments** works like a dynamic segment on Points ≥ the minimum, except that it can be limited to Contacts who reach the value after the trigger is created [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#points-trigger].

## 2. Point Groups and Insights

Point Groups:
- Point Groups split a Contact's score into separate groups. Manage them at Points > **Manage Groups**; the fields are Name and Description [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_groups.rst#managing-point-groups].
- Groups can be used by Point Actions, Point Triggers, a campaign condition, a campaign action, the form action "Adjust Contact's Points", a segment filter per group, contact details and a Group Report [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_groups.rst#using-point-actions].
- Changing group points does not fire the "Contact Points Changed" webhook [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_groups.rst#webhooks].

Point Insights:
- Manage them at **Points > Point Insights**. Access is controlled by a separate **Insights** permission [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_insights.rst#managing-point-insights].
- Fields: Name, Description, Point Groups to Compare, Custom Field (published text fields only), Category and Active. Only active insights run [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_insights.rst#creating-a-point-insight].
- Insights re-evaluate automatically when a compared group changes. The winner is written as `ID (Name)`, for example `12 (Umbrellas)`. When every score is zero, nothing is written. On a tie the lower id wins, but an existing value is kept [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/point_insights.rst#how-point-insights-work].

## 3. Troubleshooting

- Activity from Mautic Administrators is ignored, so test logged out, in incognito or in another browser [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points_troubleshooting.rst#page-visits-not-recognized].
- Page-visit actions count once per Contact.
- A URL matches when the configured text is part of the visited URL. Matching is case-insensitive, and `*` wildcards work. For example, `https://example.com` matches `https://example.com/index.php?foo=bar` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points_troubleshooting.rst#page-visits-not-recognized].

## 4. Stages

- Create a stage at **Stages > +New**. Fields: Name, Description, **Weight**, Category and activation dates [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst#creating-stages].
- A higher weight is further along, and Contacts cannot move back. Weights must be unique; the form shows a table of existing weights. An inactive stage does not appear in segment filters, campaign conditions or the widget [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst#creating-stages].
- Contacts move by the campaign action **Change Contact's Stage** or the trigger event. A Contact is in one stage at a time. Weights are unique across all funnels [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst#moving-contacts-between-stages].
- **Merge Stage** (Options menu, needs edit and delete) moves Contacts and stage history into the target, then deletes the merged stage. This cannot be undone. The success message is "Stage 'name' was successfully merged into 'target'" [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst#merging-stages].
- Dashboard widgets: **Stages in time** and **Lifecycle** (Contacts per stage within segments) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst#lifecycle].

## 4a. New in 7.3 (7.3 docs branch; the 8.0 pages carry the same text)

- New in 7.3 (7.3 docs branch): the Points page warns that deleting a Point Trigger permanently deletes its event configuration and trigger history, and the Point Groups page that deleting a Point Group permanently deletes the Contact scores in that group, matching [PR #17442] [PR #17447] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/points/points.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/points/point_groups.rst]. The 7.3 "Searching Mautic" page adds a Category quick filter for list views including Point Actions, Point Triggers and Stages [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst].
- New in 7.3 (7.3 docs branch): "Filter Point Actions with Quick filters". At **Points > Manage Actions**, the **Quick filters** button next to the search box offers **Point gain** and **Point loss** under **Point change** (they add `type:gain` and `type:loss` to the search box and cannot be selected together) and **Repeatable** under **Others** (`is:repeatable`); **Apply selected** filters the list. Actions that change Points by `0` match neither gain nor loss. The commands can be typed, and `!is:repeatable` finds one-time actions. The "Searching Mautic" page lists the three commands under "Manage actions search filters" [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/points/points.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/points/points.rst#filter-point-actions-with-quick-filters] [PR #18078]. This matches behaviour item 39a. The 8.0 docs already document the feature; its code is not on the 8.x snapshot yet and arrives with the pending forward merge [code: app/bundles/PointBundle/Entity/PointRepository.php @8.x] (version-notes.md).
- New in 7.3 (7.3 docs branch): "Viewing Contacts in a Stage". The Stages list has a **# contacts** column with a label such as **View 3 Contacts** that opens the Contacts list filtered to that stage; a stage without Contacts shows 'No Contacts', which is not a link. The same list opens from the row's **Options** menu > **View Contacts**. The column appears only for a Role that can view other Users' Contacts and is hidden on small screens; **View Contacts** appears for a Role that can view own or other Users' Contacts. The filter is the Contacts search command `stage_id:STAGE_ID`, which can also be typed [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/stages/stages.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/stages/stages.rst#viewing-contacts-in-a-stage] [PR #15403]. This matches behaviour item 56a.
- Not documented on any docs branch at the docs snapshot: the Stages funnel chart of 7.3.0 [PR #18190] (docs PR mautic/user-documentation#1191 was opened for it) and the number-stepper fields [PR #18191]. The stage a Contact inherits on merge [PR #17573] is documented on the contacts page, not on the stages page (see mautic-contacts).

## 5. REST API (devdocs)

Point Groups (library key `pointGroups`):
- `GET /points/groups/ID` and `GET /points/groups`.
- `POST /points/groups/new` (name required).
- `PATCH /points/groups/ID/edit`.
- `DELETE /points/groups/ID/delete`.
- The page carries an "outdated" note [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_groups.rst].

Point Insights (Mautic 7+):
- The API library does not support them. They need the `point:insights` permission.
- `GET /points/insights/ID` returns `insight`. The list returns only id, name, category and description.
- `POST /points/insights/new`: `insightType` defaults to `compare_point_groups` and `insightAction` to `set_custom_field`.
- `customField` and `pointGroups` are not validated.
- PUT creates the insight when it is missing; PATCH returns 404 when it is missing.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_insights.rst]

Stages (library key `stages`):
- `GET /stages/ID` and `GET /stages`.
- `POST /stages/new` (name required).
- A duplicate weight gives 400 `weight: Another stage with this weight already exists.`
- PUT and PATCH edit; `DELETE /stages/ID/delete`.
- `POST /stages/ID/contact/CID/add` and `.../remove` return `{"success":1}`.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/stages.rst]

Point Actions and Point Triggers: the pages are stubs, so use code-map.md section 6 [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_actions.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/point_triggers.rst].

`/api/stats` tables include `lead_points_change_log`, `lead_stages_change_log`, `point_lead_action_log`, `point_lead_event_log` and `stage_lead_action_log` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/stats.rst#get-stat-tables].

## 6. Plugin extension (devdocs)

7.2:
- Subscribe to `PointEvents::POINT_ON_BUILD` and call `PointBuilderEvent::addAction($key, $def)`. The definition keys are `label` (required), `formType`, `formTypeOptions`, `formTypeCleanMasks`, `formTypeTheme`, `template` and `callback`.
- Fire the action with `triggerAction($key, $details)`, or pass a Contact as the fourth argument.
- Trigger events use `TRIGGER_ON_BUILD` and `addEvent()`.
[devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/points.rst#point-actions]

8.0: subscribe on `PointBuilderEvent::class` and `TriggerBuilderEvent::class`. The old constants receive nothing. Since the 2026-12-09 dev docs snapshot the page no longer says that `TRIGGER_POST_SAVE` and the other CRUD events are dispatched by string: when a Point Action or a Point Trigger is saved or deleted, Mautic dispatches the generic `EntityPreSave`, `EntityPostSave`, `EntityPreDelete` and `EntityPostDelete` from `Mautic\CoreBundle\Event`, and a listener returns early unless `getEntity()` is a `Point` or a `Trigger`. This matches the 8.x code [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/points.rst] [PR #18347].

## 7. KB guidance

Lead scoring (strategy guide, version-agnostic) [kb: https://kb.mautic.org/article/lead-scoring-best-practices-with-mautic.html]:
- Give low-value actions less than 10% of the threshold and high-value actions 20-100%.
- Use negative points for careers or investor pages and for unsubscribes.
- Use a suppression segment plus a reset campaign.
- Use decay of −10 every 7 days.
- Cap the score at 70.
- Start with an MQL threshold of 50-100.
- Score video views by matching "phantom" GTM page URLs.

Stages [kb: https://kb.mautic.org/article/working-with-stages-in-mautic.html]: stages have a name, description and weight. Movement is one direction only, and the campaign action moves Contacts.

## 8. Terminology

- Write Points, Point Actions, Point Triggers, Point Groups, Point Insights, Stages and Contacts as capitalised product nouns [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/points/points.rst].
- The trigger event label is **Change contact's stage** (lower case) and the campaign action label is **Change Contact's Stage** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/stages/stages.rst#moving-contacts-between-stages].

## 9. Where docs and code diverge

| Docs say | Code (7.2.1) | Source |
|---|---|---|
| Administrators are ignored | Every logged-in user is ignored, except for `email.send` | behaviour item 3 |
| Page visits count once per Contact | Only for non-repeatable actions | item 7 |
| "Contact color" highlights Contacts | Never applied; `setTriggerModel()` has no caller | item 39 |
| Contacts cannot move to a lower stage | Enforced only by the campaign action and the trigger event | item 49 |
| Same stage: "nothing changes" | The event is marked failed and retried at every evaluation | item 34 |
| Modify Contact's Campaigns and Push Contact to Integration work | Both look broken (missing or non-injectable callbacks) | code-map section 4 |
| Trigger callback `($config, $lead, MauticFactory $factory)` | Only `event`, `lead` and `config` are injected | item 31 |
| KB: campaigns reset scores to 0 or cap them | The campaign "Adjust contact points" action is delta-only and rejects 0 | item 24 |
| Point Groups edit: PATCH only | `standard_entity` route; PUT is presumably also available (unverified) | code-map section 6 |
| 8.0 dev docs name only Point Actions and Point Triggers for the generic save and delete events | Point Groups and Stages use them too [PR #18347] [code: UPGRADE-8.0.md:736-755 @8.x] | version-notes.md |
