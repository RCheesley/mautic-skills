# Campaigns — docs digest

Sources: user docs 7.2, with the additions on the 7.3 and 8.0 branches (those two are identical to each other for campaigns) marked below, and dev docs 7.2 / 8.0.
- OV https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaigns_overview.rst
- CR https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/creating_campaigns.rst
- CB https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst
- MG https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst
- EX https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/exporting_campaigns.rst
- IM https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/importing_campaigns.rst
- TS https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/troubleshooting_campaigns.rst
- DEV https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst ; DEV8 https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/campaigns.rst
- API https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/campaigns.rst (carries a "legacy page, potentially inaccurate" banner)

## Concepts
- Campaign types: time driven, Contact driven, mixed [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaigns_overview.rst#campaign-types].
- Sources: Segments (public only) and Forms, or both [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#getting-started-with-campaign-builder].
- Event types: Decision ("Branch flow based on contact behavior"), Action ("Automatically execute tasks when triggered"), Condition ("Filter by known profile field values or submitted form data") [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#getting-started-with-campaign-builder].
- Green path = Contact acted (runs at action time); red path = non-action, timed by the following action's delay [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#green-paths] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#red-paths].

## Campaign properties
- Name, description, Category, "Allow Contacts to restart the Campaign", Campaign Reactivation (Republish) Behavior, Active toggle with optional scheduled (de)activation [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/creating_campaigns.rst#create-your-first-campaign].
- Restart disabled: exited Contacts cannot restart even if they re-qualify [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/creating_campaigns.rst#create-your-first-campaign].

## Actions (user docs list)
Add/Remove Do Not Contact, Add to Company's score, Add Company, Adjust Contact Points, Change Campaigns, Change Contact's Stage, Delete Contact (terminal), Jump to Event, Modify Contact's Segments, Modify Contact's tags, Push Contact to Integration, Send a Webhook, Send Email (Repeatable email toggle), Send Email to User, Send Marketing Message, Update Contact, Update Contact's primary Company, Update Contact owner [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#actions].

- New in 7.3 (7.3 docs branch): the Send Marketing Message action shows whether the message's Email sends to unsubscribed Contacts, which is the Email's **Send to unsubscribed contacts** (`sendToDnc`) setting, the only DNC bypass since 7.2 [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/campaigns/campaign_builder.rst].

## Decisions
Device visit, Downloads Asset, Request Dynamic Content, Submits Form, Visits a page; Opens/Clicks/Replies to Email only after a Send Email action [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#decisions].

## Conditions
Contact Campaigns, Contact device, Contact field value, Contact owner, Contact Segments, Contact Tags, Contact Points, Form Field value, Has active notification, Has valid Email address (syntax only), Prevent action after date [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#conditions]. Prevent action after date: Time Stamp = Campaign Start Date, operator less/greater than, interval in minutes–years [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#prevent-action-after-date-condition]. Code uses publish-up, or date added when no publish-up [code: app/bundles/LeadBundle/EventListener/CampaignSubscriber.php:719-761 @7.x].

## Scheduling
- Event timing options: immediately / relative time period / specific date-time / optimal for Contact; "Send from or between the hours of"; "Schedule only on selected days" (incl. Weekdays) — screenshot only [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#notes-on-campaign-actions].
- Condition delay is respected before a connected action's delay [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#notes-on-delayed-conditions-and-dates].
- Smart schedule: within 24 hours or within 7 days; for Send Email, Marketing Message, Push to Integration, Webhook [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#smart-event-schedule].

## Cron
- `mautic:campaigns:update` adds/removes Contacts in batch [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/creating_campaigns.rst#add-or-remove-contacts-in-batch].
- `mautic:campaigns:trigger` runs events; `--campaign-id=ID`, `--exclude=ID` (repeatable) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#triggering-campaign-events]. Frequency is not stated on these pages (see mautic-cron-and-queues).

## Reactivation (republish) behaviour
- Applies only to relative delays; global in Configuration > Campaign Settings, per campaign override. **Use global setting** exists only on a campaign; the global default is **Count delay regardless of activation state** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#configuring-reactivation-behavior].
- **Restart on reactivation** restarts the delay of pending events only; it does not restart the campaign or repeat executed events (use "Allow contacts to restart the campaign" for re-entry) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#configuring-reactivation-behavior].
- Scheduled activation and deactivation dates follow the same setting: **Count delay only while active** excludes time before publish-up and after publish-down, and **Restart on reactivation** starts the delay from the scheduled activation date [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#scheduled-activation-and-deactivation].
- Examples: count regardless (1 Jan + 10 d → 11 Jan); restart (reactivated 7 Jan → 17 Jan); only while active (4 days used, reactivated 10 Jan → 16 Jan) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#campaign-reactivation-behavior].
- Recalculation happens when the trigger cron reaches the log's original date while the campaign is active, not at reactivation; a future recalculated date reschedules the log. The activation confirmation shows the effective option (the global one for **Use global setting**), and deactivating also asks for confirmation [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#activating-and-deactivating-campaigns].
- Activating a campaign, including an imported one, does not run events at once: scheduled events wait for the next `mautic:campaigns:trigger`, and decisions run when the Contact acts [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/importing_campaigns.rst#activating-an-imported-campaign].
- "Last Activation Date" (shown next to the campaign's reactivation option in the Details drop-down; 'N/A' if never active) is the reference for restart. The 7.2 docs page was rewritten for the 7.2.2 wording [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#viewing-reactivation-details] [PR #17678].

## Procedures
- Create: Campaigns > New; properties; Launch Campaign Builder; add sources and ≥1 event; Save & Close [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/creating_campaigns.rst#create-your-first-campaign].
- Copy an event (5.1+): hover copy icon, click target anchor, click the cloned tile [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#cloning-campaign-events].
- Delete an event: dialog redirects scheduled Contacts to another event [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst#identifying-campaign-events].
- Delete campaigns: permanent; events, scheduled actions, history gone; Contact activity kept [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#deleting-a-campaign].
- Export UI: Export → Share screen → Download ZIP or Publish to Marketplace; CLI `mautic:entity:export`; API GET `/api/campaigns/export/{id}` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/exporting_campaigns.rst#using-mautic-instance].
- Import UI: Campaigns > Options > Import > ZIP > Update or Create new per entity > Proceed; imported campaign is inactive; CLI `mautic:entity:import --entity=campaign --file= --user=`; API POST `/api/campaigns/import` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/importing_campaigns.rst#using-mautic-instance].
- Filter the Campaigns list by contact source (new in 7.3; 7.3 and 8.0 docs branches, not in the 7.2 docs): **Quick filters** (funnel icon next to the search box) > **Source type** > **Contact segments** or **Forms** > **Apply selected**. Only one Source type option can be selected at a time; it combines with the other quick filters such as **Active**, **Expired** or **My items**. Mautic adds `source:segment` or `source:form` to the search box, and **Reset** in the Quick filters panel clears it. To find campaigns that use one specific Segment or Form, the page points to the Contact sources filter under **More** instead [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/campaigns/managing_campaigns.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/campaigns/managing_campaigns.rst#filtering-campaigns-by-contact-source] [PR #18075]. The 8.0 docs already document the feature; its code is not on the 8.x snapshot yet and arrives with the pending forward merge [code: app/bundles/CampaignBundle/Entity/CampaignRepository.php @8.x].
- Campaigns search filters listed on the 7.3 and 8.0 "Searching Mautic" page: `ids:`, `is:published`, `is:unpublished`, `is:expired`, `is:pending`, `is:mine`, `is:uncategorized`, `category:`, `source:segment`, `source:form` [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]. The list omits `project:`, which the code also accepts [code: app/bundles/CampaignBundle/Entity/CampaignRepository.php:322-331 @7.x].
- Troubleshoot Visits a page: test logged out, confirm membership in timeline, decisions fire once, check substring/wildcard URL [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/troubleshooting_campaigns.rst#page-visits-aren-t-recognized].

## Developer contract
- Subscribe to `CampaignEvents::CAMPAIGN_ON_BUILD` (7.2) / `CampaignBuilderEvent::class` (8.0) [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#registering-campaign-events] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/campaigns.rst#registering-campaign-events].
- Action: required `label`, `batchEventName`; Condition/Decision: `label`, `eventName`; optional `description`, `formType`, `formTypeOptions`, `formTypeCleanMasks`, `formTypeTheme`, `connectionRestrictions`, `timelineTemplate` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#campaign-action-definition].
- `connectionRestrictions.anchor` lists disallowed anchors like `decision.no`; `source`/`target` list allowed keys per type [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#campaign-action-definition].
- `PendingEvent` methods: `checkContext`, `fail`, `failAll`, `failLogs`, `failRemaining`, `findLogByContactId`, `getConfig`, `getContactIds`, `getContacts`, `getContactsKeyedById`, `getEvent`, `pass`, `passAll`, `passAllWithError`, `passLogs`, `passRemaining`, `passRemainingWithError`, `passWithError`, `setChannel` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#executing-a-campaign-action].
- Conditions: `ConditionEvent::pass()/fail()`; Decisions: `RealTimeExecutioner::execute()` then `DecisionEvent::setAsApplicable()`, `getPassthrough()` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#evaluating-a-campaign-decision].
- Campaign save and delete (dev docs 8.0, rewritten between the 2026-11-23 and 2026-12-09 snapshots): subscribe to the generic `EntityPreSave`, `EntityPostSave`, `EntityPreDelete` and `EntityPostDelete` from `Mautic\CoreBundle\Event` and return early when `getEntity()` is not a `Campaign`; `isNew()` tells a create from an update, `getChanges()` on post-save gives the changed fields, and a post-delete listener reads the former id from `deletedId`. The earlier 8.0 text named `CampaignPreSaveEvent` and its three siblings, and its note about the removed `CAMPAIGN_*` constants is gone from the page. This matches the 8.x code [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/campaigns.rst#campaign-save-and-delete-events] [PR #18346].

## REST API (dev docs)
Endpoints C1–C11 (get, list with `published`/`withContactCounts`, contacts, new, clone, edit, delete, export, import, add/remove contact); counts cached 12 h [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/campaigns.rst#list-campaigns]. Event payload schema for create/edit is not documented ("see the unit tests") [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/campaigns.rst#create-campaign].

## Terminology
"Contact" not "Lead"; "Segment" not "list"; Actions, Decisions, Conditions; green/red paths in user docs vs `yes`/`no` anchors in dev docs; since 7.2.2 the UI and the user docs both say "activate"/"reactivate"/"Reactivation Behaviour", while config keys and option values keep "publish"/"republish" [code: app/bundles/CampaignBundle/Translations/en_US/messages.ini:194-199 @7.x] [PR #17678] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/managing_campaigns.rst#configuring-reactivation-behavior].

## Knowledge base
- "How to re-engage or sunset inactive contacts" (2026-10-26) builds the flow from an Inactive Segment source with Send email, then "Lands on a page" decisions with a 7-day wait, ending in Add Do Not Contact or a sunset tag on the no path. It prefers page-landing decisions to open/click decisions because privacy proxies and scanners fake opens and clicks, and suggests turning on "Allow contacts to restart the campaign" so Contacts who lapse again re-enter [kb: https://kb.mautic.org/article/how-to-re-engage-or-sunset-inactive-contacts-in-mautic.html].

## Known doc errors
- Dev docs: export via POST (route is GET) [code: app/bundles/CampaignBundle/Config/config.php:131-135 @7.x] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#exporting-via-api].
- Dev docs: "Exporting via command line" shows the import command [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#exporting-via-command-line].
- Dev docs 7.2: decision example calls `addCondition()`; namespace written `Mautic\CampaignBundle\Events` (actual `Event`) [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#registering-a-campaign-decision].
- User docs Python import example has a stray `}` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/importing_campaigns.rst#using-mautic-api].
- Import content type: user docs `multipart/form-data`, dev docs `application/zip` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/campaigns.rst#importing-via-api].

## Gaps in the docs
Trigger options beyond `--campaign-id`/`--exclude`, restart mechanics (rotations), Jump to Event loops, inactive-path timing, timezone basis of delays, failure/retry counts, permissions [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/campaigns/campaign_builder.rst]. The code behaviour for each is in `behaviour.md`.
