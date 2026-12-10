# Reports and Dashboard: what the official docs say

Sources:
- User docs Reports: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst (8.0: https://github.com/mautic/user-documentation/blob/8.0/docs/reports/reports.rst, changed)
- User docs Dashboard: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst (8.0 identical)
- Roles: https://github.com/mautic/user-documentation/blob/7.2/docs/users_roles/managing_roles.rst
- Devdocs Reports extension: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst (8.0 changed)
- REST API: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst, https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/stats.rst (8.0 identical)

Where the docs disagree with 7.x code, the disagreement is flagged with **Code differs** and the code reference.

## 1. Reports (user docs)
- Open Reports from the left menu; create one with **+New**. The tabs are Details, Data, Graphs and Schedule; the buttons are **Save & Close** and **Apply** [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#schedule].
- The Details tab has Name, Data source, Description, Published, Visible for all logged-in users, Owner, and Dynamic filters settings (Opened by default, Hide date range) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data-sources].
- Published = Yes makes the Report active, "ready to send when scheduled" [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data-sources]. The code agrees: the scheduler skips unpublished Reports [code: app/bundles/ReportBundle/Model/ReportExporter.php:67-68 @7.x].
- Visible for all logged-in users = No limits the Report to its owner and Users who can view others' Reports [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data-sources]. **Code differs**: the `system` flag is not read; visibility depends only on `viewother` and the owner [code: app/bundles/ReportBundle/Controller/ReportController.php:68-70 @7.x].
- Data sources are shown as "<Parent> <Child>". The parent gives a summary; the child gives granular Contact behaviour including Custom Fields [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data-sources].
- Emails columns [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#email-report-columns]:
  - Sent count, Read count, Read ratio.
  - Click-through count (unique Contacts who clicked any link), Click-through rate, Click-to-open rate.
  - Unsubscribed, Unsubscribed ratio, Unsubscribe-to-Open ratio.
  - Bounced, Bounced ratio.
  - Clicks (total), Clicks ratio, Unique clicks (sum of per-link unique clicks), Unique clicks ratio.
  - DNC Preferences.
  - For unique clickers, use Click-through count, not Unique clicks.
- Data tab:
  - Click a column to add or remove it. Including ID is recommended.
  - Order supports multiple rows, and "the last one in the Order list is applied first". **Code differs (open question)**: see behaviour.md §14.1.
  - Filters need not be displayed columns.
  - Dynamic = Yes lets viewers change the filter from the Filters panel.
  - Group by gives one row per group.
  - Calculated columns (count, avg, sum, min, max) exist only with a group-by.

  [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data]
- "Exports do not include the totals row" [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data]. **Code differs**: CSV and XLSX write totals after the last row [code: app/bundles/ReportBundle/Model/CsvExporter.php:39-46 @7.x].
- Graphs depend on the source and can be used in Dashboard widgets [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#graphs].
- Schedule [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#schedule]:
  - Email Report = Yes; To is comma-separated.
  - Every can be: now (once, when saved); day (midnight in your time zone); week (chosen weekday, midnight); month (first/last + weekday, or Weekdays).
  - Since 5.1 a paper-aeroplane icon marks scheduled Reports.
- Cron: `php bin/console mautic:reports:scheduler [--report=ID] [--cleanup-only]` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#cron-job-to-schedule-reports]. The docs do not state the retention period; the code keeps permanent zips for 7 days [code: app/bundles/ReportBundle/Model/ReportCleanup.php:9 @7.x].
- List options: Edit, Clone, **Export & Send** (emails a CSV link to your profile email), Delete [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#report-options].
- Quick filters: Today, Yesterday, Last 7/30/90 days [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#quick-filters].
- Export to CSV, Excel or HTML from the view dropdown. To download immediately, the docs suggest setting Schedule = No or now, saving, exporting, then resetting. Data is also available through the API [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#exporting-reports].
- Export requires the Reports **Export** permission [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/users_roles/managing_roles.rst#explaining-the-permission-options].

### 8.0 additions, also on the 7.3 docs branch (behaviour new in 7.3.0; [PR #17256] [PR #17449])
- Relative date filters [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/reports/reports.rst#relative-date-filters]:
  - Expressions: `today`/`tomorrow`/`yesterday`; `this|last|next week|month|year`; signed intervals (`+1 week`, `-3 months 2 days`, `-2 days 12:34:56`); `N unit ago`; `first day of next month`; `birthday`, `anniversary`, `birthday +2 days`.
  - Not applied with Contains, Doesn't contain, Starts with, Ends with or In list.
  - Is equal to matches a whole period; Is not equal to matches outside it or empty.
  - Greater than and Less than or equal use the period end; Greater than or equal and Less than use the period start.
  - Expressions resolve in `default_timezone`.
  - Expressions are stored as typed.
  - For rolling windows, use Greater than or equal with `-7 days` or `first day of this month`.

  The code matches [code: app/bundles/ReportBundle/Helper/RelativeDateHelper.php:11-93 @7.x] [code: app/bundles/CoreBundle/Helper/DateTimeHelper.php:386-391 @7.x].
- The **Has scheduled Reports** filter and the `is:scheduled` search [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/reports/reports.rst#schedule] [code: app/bundles/ReportBundle/Entity/ReportRepository.php:65-69 @7.x].
- New in 7.3 (7.3 docs branch): the 7.3 Reports page carries the same relative-date section and `is:scheduled` filter, plus **Clone** in the Report view's actions menu (needs create permission) [PR #17450] and "deleting a Report with scheduled Emails also stops those sends" [PR #17446] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/reports/reports.rst].
- New in 7.3 (7.3 docs branch; the 8.0 page has the same section): "Filter the Reports list by data source". **Quick filters** > **Data source** offers Contacts, Campaigns, Assets, Emails, Forms, Segment activity log, Do Not Contact, Landing pages, and Focus Stats only when the Focus Plugin is available. Each option matches one data source exactly, one can be selected at a time, and it combines with other quick filters such as **Has scheduled reports**. Mautic adds `source:{data source}` to the search box (for example `source:leads`); choosing another source replaces it and **Reset** removes it. The search-operators page lists `source:{data source}` under Reports. This matches behaviour.md R10 and R10a [PR #18070] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/reports/reports.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/reports/reports.rst#filter-the-reports-list-by-data-source].
- The 8.0 user page already documents the Data source filter [PR #18070] and the 8.0 devdocs already document `ReportFilterConditionEvent` [PR #18233]; the code is not on the 8.x snapshot yet and arrives with the pending forward merge [code: app/bundles/ReportBundle/Entity/ReportRepository.php:42-90 @8.x] [code: app/bundles/ReportBundle/Event/ @8.x].
- Not documented: the 7.3.0 fix for dynamic multiselect filters [PR #18252]; the 7.2 docs do not mention that such filters fail on 7.2.x.

## 2. Dashboard (user docs)
- Each User composes their own Dashboard [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst].
- A global date range applies to all widgets, defaulting to 30 days ago to today. **Code**: `default_daterange_filter` = `-1 month` [code: app/bundles/CoreBundle/Config/config.php:709 @7.x]. *Upcoming Emails* and *Recent activity* ignore the range [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#date-range-filter].
- Line chart unit: 1 day → hours; 1–31 days → days; 32–100 → weeks; 101–1000 → months; more → years [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#date-range-filter].
- Add widget form: Name (defaults to the type), Type, Width 25/50/75/100% (default 100%; line charts are best at 100%, tables at 50%, pies at 25%), Height (5 presets). Too many widgets slow the page [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#widgets].
- Reorder widgets by dragging the widget name [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#widget-ordering].
- Export writes configuration only, with no data. Import is on the Dashboard Import page. "3 predefined dashboards" exist, and `default.json` is imported automatically when there are no widgets. Preview loads real data without saving; Apply deletes the current widgets [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#dashboard-import]. **Code**: 6 global files ship in `app/assets/dashboards/`.
- Widget cache expiry defaults to 10 minutes. The config key is not named; it is `cached_data_timeout` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#widget-cache] [code: app/bundles/CoreBundle/Config/config.php:698 @7.x].
- Permissions:
  - Without view own/others for a bundle, a User cannot create widgets for it. Existing widgets show a no-permission message.
  - With view own only, widgets show own data.

  [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#dashboard-permissions] **Code differs**: listing types requires all of the bundle's permissions [code: app/bundles/DashboardBundle/Event/WidgetTypeListEvent.php:60-68 @7.x].

## 3. Developer docs: Reports extension
- 7.2: listen to `ReportEvents::REPORT_ON_BUILD`, `REPORT_ON_GENERATE`, `REPORT_ON_GRAPH_GENERATE`. 8.0: key on `ReportBuilderEvent`, `ReportGeneratorEvent`, `ReportGraphEvent` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/reports.rst].
- New in 7.3 (7.3 devdocs branch; the 8.0 page has the same section): "Providing custom filter conditions". Subscribe to `ReportFilterConditionEvent::class`; use `checkContext()`, `getFilter()` (keys `column`, `condition`, `value`, `glue`), `getFilterDefinition()`, `getQueryBuilder()` and `setCondition()` (a SQL string or `CompositeExpression`; it replaces the default condition and stops propagation). The condition is combined by the filter's `glue`. The event also fires for `tag` and `dnc_preferences`, and not for a filter without a value unless the operator is `empty`, `notEmpty` or `neq`. Bind values with `createNamedParameter()`. A filter-only entry can be registered in `REPORT_ON_BUILD` for the listener to handle. This matches the 7.3.0 code [PR #18233] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/plugin_extensions/reports.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/reports.rst] [code: app/bundles/ReportBundle/Builder/MauticReportBuilder.php:613-620 @7.x].
- Build: `checkContext`, `getStandardColumns($prefix)`, `getCategoryColumns()`, `addTable(context, [display_name, columns, filters])`, `addGraph(context, type, name)`. Filters default to the columns [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst#defining-a-report].
- Column keys: `label` and `type` (required), `alias`, `formula`, `link` (a route taking `objectAction`/`objectId`), `prefix`, `suffix`. Put `%` in `suffix`, not in `CONCAT`, or values sort as text (1%, 27%, 3%) [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst#column-definition].
- Filter keys: `list` (for `select`) and `operators` (see `MauticReportBuilder::OPERATORS`) [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst#filter-definition].
- Generate: a DBAL QueryBuilder plus join helpers [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst#generating-the-querybuilder].
- Graphs: check the context, clone the QueryBuilder per graph, use `ChartQuery`/`LineChart`, `getRequestedGraphs()`, `getOptions($graph)`, `setGraph()` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst#generating-graphs].
- Channels can declare `ReportModel::CHANNEL_FEATURE => ['table' => 'emails']` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/channels.rst#listening-for-channel-features].
- Known example defects: the example uses the removed `CommonSubscriber`, and has mismatched aliases (`w` vs `v`) and graph ids [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/reports.rst].

## 4. REST API: Reports and Stats
- `GET /api/reports/ID?dateFrom&dateTo&limit&page`:
  - Response: `totalResults` (the default range is 30 days ago to now), `data` (keyed by alias such as `email1`), `dataColumns`, `limit`, `page`, `dateFrom`, `dateTo`.
  - PHP library: `get($id, $limit, $page, $dateFrom, $dateTo)`.
  - No default `limit` is documented. Code: without `page`/`limit`, all rows are returned [code: app/bundles/ReportBundle/Controller/Api/ReportApiController.php:112-135 @7.x].

  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst#get-report]
- `GET /api/reports` returns `total` and `reports`. The docs say "Contact Reports available to the User" and "This list isn't filterable", and they describe `system` as all Users vs creator only [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst#list-reports].
- `POST /api/reports/new` returns 201 (example: source `email.stats`, columns `es.date_sent`, filters `{column, condition, value}`, graph `mautic.email.graph.line.stats`). `PATCH /api/reports/ID/edit` returns 200 or 404. `PUT` returns 200 or 201 and clears data first. `DELETE /api/reports/ID/delete` returns 200 [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst#create-report].
- The docs say "API won't return graphs" for `graphs`, yet the create/edit examples include `graphs` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst#list-reports]. Code removes `graphs` only from the data response of `GET /{id}` [code: app/bundles/ReportBundle/Controller/Api/ReportApiController.php:64-101 @7.x].
- Stats API:
  - `GET /api/stats` lists 32 tables and their columns.
  - `GET /api/stats/TABLE` takes `start` (0), `limit` (30), `order[n][col|dir]` and `where[n][col|expr|val]`.
  - `expr` values: eq, neq, lt, lte, gt, gte, isNull, isNotNull, like, notLike, in, notIn, between.
  - "Tables require appropriate User permissions"; the mapping is not documented.

  [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/stats.rst] This endpoint is not part of StatsBundle (see mautic-rest-api).

## 5. Procedures
- **Create a Report**: Reports > +New; fill in Details, then Data (columns, order, filters, group by, calculated columns), Graphs and Schedule; then Save & Close or Apply [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst].
- **Schedule a Report**: on the Schedule tab set Email Report = Yes, fill in To and Every, and make sure cron runs `mautic:reports:scheduler` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#schedule].
- **Rolling-date filter**: use a date column with Greater than or equal and `-7 days` [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/reports/reports.rst#relative-date-filters].
- **Dashboard export/import**: export first, because Apply deletes the current widgets [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#dashboard-import].
- **Fetch report data**: `GET /api/reports/ID?dateFrom=YYYY-MM-DD&dateTo=YYYY-MM-DD&limit=N&page=P` [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/reports.rst#get-report].

## 6. Terminology
- Capitalise product nouns: Report, Contact, Segment, Campaign, Email, Landing Page, Form, Asset, Focus Item, User, Role [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/users_roles/managing_roles.rst].
- "Data source" (UI) = context / `source` (code). "Calculated columns" (UI) = aggregators (code). "Email Report" (UI) = `isScheduled` [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst#data].
- "Identified" vs "anonymous" Contacts in widget options [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst#widgets].

## 7. Gaps in the docs
- The docs have no per-source column lists (except Emails), no operator list, no scheduler file paths, size limits or email template, and no full Report permission matrix [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/reports/reports.rst].
- The Dashboard docs have no full widget type list (see code-map.md §5) and do not name the cache config key [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/dashboard/dashboard.rst].
