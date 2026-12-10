# Segments — documentation digest

Sources:
- User docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst (SEG). The 8.0 and 7.3 branches add the company-filter groups, the stat cards and the Preference Center quick filter (see "New in 7.3").
- REST: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst (RA). Identical in 8.0.
- Search: https://github.com/mautic/user-documentation/blob/7.2/docs/search/search_operators.rst.

## Terminology
- Segment = code "lead list" / `LeadList`. Contact = code "lead".
- The REST payloads use `list`/`lists` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#get-segment].
- "static" Segments have no filters, and "dynamic" Segments have filters [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#static-segments].

## Details tab
The Details tab has these fields [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#creating-a-segment]:
- Name.
- Public name: shown in the Preference Center.
- Description.
- **Visible to other Users**: `isGlobal`.
- **Available in Preference Center**: needs the Segment List slot.
- **Active**: an inactive Segment cannot be used as a filter, a Campaign source or an action target.

## Getting Contacts into a Segment
Static Segments are filled by [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#static-segments]:
- contact-list batch **Change Segments**;
- the Contact **Preference → Segments** dialog;
- the Campaign action, Form action and Point Trigger **Modify Contact's Segments**;
- CSV import into a Segment.

The docs say the Campaign action needs "Public Segment = Yes". This is an unverified label; see SKILL.md Pitfalls [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#using-a-campaign-action].

Dynamic Segments [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#configuring-segment-filters]:
- Filters are on the Filters tab.
- An **Or** starts a new group.
- Rebuilds happen "as often as the Segment cron job fires".
- A failed-rebuild notification appears after a configurable period.

The rebuild adds matching Contacts and removes non-matching ones. Manually added Contacts remain [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#date-options].

"Building (X Contacts)" shows until the build completes [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#viewing-contact-segments].

## Operator labels (UI) → keys (code)
| Docs/UI label | Key |
|---|---|
| Is equal to / Is not equal to | `=` / `!=` |
| Greater than (dates: more recent than) … Less than or equal | `gt gte lt lte` |
| Is empty / Is not empty | `empty` / `!empty` |
| Contains / Doesn't contain | `like` / `!like` |
| In list | `contains` |
| Starts with / Ends with | `startsWith` / `endsWith` |
| Includes any of / Excludes any of | `in` / `!in` |
| Includes all of / Excludes all of | `in_all` / `!in_all` |
| Matches pattern / Does not match pattern | `regexp` / `!regexp` |
| In the last / In the next | `inLast` / `inNext` |

[code: app/bundles/LeadBundle/Translations/en_US/messages.ini:777-800 @7.x] [code: app/bundles/CoreBundle/Translations/en_US/messages.ini:503 @7.x] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#operators]

## Documented text matching
Documented behaviour [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#matching-part-of-a-string]:
- "contains" honours `%`.
- With no `%`, "contains" behaves like a substring match.
- A `%` in the middle of a value needs no escaping.
- "matches pattern" uses MySQL POSIX regex.

Include/exclude operators accept `|`-separated values [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#configuring-segment-filters].

## Documented select and multiselect operators
Single-select fields (Country, Timezone, Region, Locale, Select) offer [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#operators-for-select-fields]:
- equal / not equal;
- empty / not empty;
- pattern / not pattern;
- includes any / excludes any.

Multiselect offers [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#operators-for-select-fields]:
- includes any / excludes any;
- includes all / excludes all;
- empty / not empty.

## Documented relative dates
Accepted values [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#date-options]:
- Relative: `+1 hour`, `-2 days`, `3 weeks ago`, `+5 months`, `-2 years`.
- Hour units apply to datetime fields.
- Formulas: `birthday`/`anniversary` (with ± modifier), `today`, `tomorrow`, `yesterday`, `this|last|next week|month|year`, `first day of …`, `last day of …`.

"In the last/next X" [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#in-the-last-and-in-the-next]:
- Units: days, months or years.
- Boundaries are whole days.
- The interval must be an integer greater than 0.

Behavioural date filters use the most recent occurrence [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#configuring-segment-filters].

## Company filters
- 7.2 docs: only the primary company is evaluated [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#configuring-segment-filters].
- 8.0 docs: "Contact's primary company" and "Any associated company". Negatives on primary also match Contacts with no primary company. Any-company negatives need one non-matching company. Contacts with no company never match any-company filters [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/segments/manage_segments.rst#configuring-segment-filters].
- 7.3.0 implements the 8.0 description; 7.2.x does not [PR #15800] [code: app/bundles/LeadBundle/Segment/Query/Filter/AbstractCompanyRelationValueFilterQueryBuilder.php:15-86 @7.x].

## Deleting
- Deleting or deactivating a Segment that another Segment uses as a filter is blocked (since Mautic 4) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#deleting-or-deactivating-a-segment].
- To delete many Contacts, use a Campaign with the Segment as source and a Delete contact action [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#delete-all-contacts-in-a-segment].

## Search
- Segment list docs: `ids:`, `is:global`, `name:`, `category:` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/search/search_operators.rst#companies-search-filters].
- Contact list: `segment:{alias}` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/search/search_operators.rst#contacts-search-filters].
- Code also supports `is:published`, `is:unpublished`, `is:mine` and `filters_field:`, and since 7.3.0 `is:dynamic`, `is:static` and `is:preference`, which the 7.3 docs list [code: app/bundles/LeadBundle/Entity/LeadListRepository.php:607-624 @7.x] [PR #18073] [PR #18071].

## REST (summary)
- Envelope: `list` for one Segment, and `lists` keyed by id for many. List parameters: `search`, `start`, `limit` (30), `orderBy` (snake_case), `orderByDir`, `publishedOnly`, `minimal` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#list-segments].
- POST `/segments/new` requires `name`. PUT replaces the Segment or creates it. PATCH returns 404 if the Segment is missing [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#edit-segment].
- `POST /segments/ID/contacts/add`: the docs say `contactIds`, but the code reads `ids` [code: app/bundles/LeadBundle/Controller/Api/ListApiController.php:186 @7.x].
- Filter object fields: `object`, `glue`, `field`, `type`, `operator`, `properties.filter`. `inLast`/`inNext` take `{interval, unit}` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/segments.rst#filter-properties].

## Procedures
- Create a Segment: Segments → New → Details → Filters → Save [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#creating-a-segment].
- Export members: View X Contacts → Export to CSV/Excel [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#exporting-contacts-of-a-segment].
- Batch-add Contacts: Contacts list → select → Change Segments [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/segments/manage_segments.rst#batch-updating-contacts].

## New in 7.3 (7.3 docs branch)
Changes on the user-documentation `7.3` branch compared with `7.2`, checked 2026-11-23 and again at the 2026-12-04 snapshot. They describe behaviour released in 7.3.0. The 7.2 branch Segment pages did not change after 2026-10-15, and the 8.0 branch received the same Segment and search changes as 7.3 in this period.
- "Viewing a Segment's statistics": Total, Active (no email DNC), Manually added (UI, API, batch, Campaign, Form, Point Trigger or import adds), Filter added (only for Segments with filters) and, added by 2026-12-04, Manually removed ("removed from the Segment outside its filters, for example by a User, through the API, or by a Campaign action, a Form submit action, or a Point Trigger"; kept out even when they match, and not counted by the other cards) cards, shown only with permission to view Contacts [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/segments/manage_segments.rst]. Matches the 7.x code (behaviour.md 12.1a, 12.1b, 12.5) [PR #16350] [PR #18059] [PR #18214].
- Company filters: "Contact's primary company" and "Any associated company" groups, with the negative-operator rules of behaviour.md [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/segments/manage_segments.rst] [PR #15800].
- Deleting a Segment does not delete its Contacts [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/segments/manage_segments.rst].
- Category quick filter on list views, including Segments, adds `category:{alias}` [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst].
- Contact search `segment_source:manually_added|filter_added|manually_removed`, valid only with `segment:`; the docs note that manually removed Contacts are not members, so `segment:{alias}` alone does not return them [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [PR #18214].
- Added by 2026-12-04, "Finding Preference Center Segments": the **Preference Center** quick filter (group **Others**) adds `is:preference` and lists Segments with **Available in Preference Center** = Yes; `!is:preference` lists the rest. The filter also lists inactive Segments, although the Preference Center only displays active ones [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/segments/manage_segments.rst]. Matches behaviour.md 13.5 and 13.6 [PR #18071].
- Added by 2026-12-04, "Filter Segments and Emails by type": **Segment type** quick filters **Dynamic segment** (`is:dynamic`, Segments that have filters) and **Static segment** (`is:static`, Segments without filters), and the Segments search-filter list now includes `is:dynamic`, `is:static` and `is:preference` [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [PR #18073].
- Not in the 7.3 or 8.0 docs at the snapshot: removal of the Contacts tab (the export procedure still starts from the **View X Contacts** label on the list, which exists), the Category column of the Segment list, and the Campaign share gauges; the gauge has a developer-docs design-template page that describes how the Campaign share tab loads shares [PR #18216] [PR #18273] [PR #18231] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/design_templates/gauge.rst].

## Knowledge base
- "How to create a date-based segment": relative strings (`+1 day`, `-2 weeks`, `3 years ago`) are not translatable; text forms (`birthday`, `anniversary`, `today`, `this week` …) are translatable and must match the instance language [kb: https://kb.mautic.org/article/how-to-create-a-date-based-segment-in-mautic.html]. Its examples repeat the docs' discrepancy: "equals last week" with today 2018-03-02 is given as 2018-02-26 to 03-04, which is the current week (behaviour.md 17.9).
- "How to re-engage or sunset inactive contacts": an Engaged Segment of OR-ed activity filters (Date Last Active, which includes website visits, page hits, Date identified for new Contacts) and an Inactive Segment that excludes it by Segment Membership plus unsubscribe and bounce DNC; both depend on the Segment cron [kb: https://kb.mautic.org/article/how-to-re-engage-or-sunset-inactive-contacts-in-mautic.html].

