# Docs digest — Assets, Categories, Projects

Sources:
- User docs, Assets: https://docs.mautic.org/en/7.2/components/assets.html (A)
- User docs, Categories: https://docs.mautic.org/en/7.2/categories/categories-overview.html (C)
- User docs, Projects: https://docs.mautic.org/en/7.2/projects/projects-overview.html (P)
- Developer docs, Assets API: https://devdocs.mautic.org/en/7.2/rest_api/assets.html
- Developer docs, Categories API: https://devdocs.mautic.org/en/7.2/rest_api/categories.html
- Form actions: https://docs.mautic.org/en/7.2/components/forms.html#form-actions

Docs snapshots: 7.2 `29d1700`, 7.3 `eae56fb`, 8.0 `3606b13` (2026-12-04). The 8.0 Assets page adds "Downloading multiple Assets" and, since December 2026, a note that **Browse Remote Files** shows only with an active cloud storage Plugin; the 8.0 Projects page adds the Quick filters section; the 8.0 Categories page lists Landing Pages and drops Social Monitoring. The devdocs Asset and Category API pages carry a "legacy page, potentially inaccurate" banner. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html]

## Terminology
- The docs capitalise product nouns: Asset, Category, Project, Contact, Form, Form action, Landing Page, Email, Campaign, Segment, Focus Item, Dynamic Web Content, Marketing Messages, Text messages, Stage, Points. [docs: https://docs.mautic.org/en/7.2/components/assets.html]
- "Local" vs "Remote" Assets; "Download an Asset" is the Form action; "Associate with other entities" is the Project permission. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#permissions]

## Assets (user docs)
1. Categories must exist and be published before you assign them; Assets cannot be assigned to unpublished Categories. [docs: https://docs.mautic.org/en/7.2/components/assets.html#working-with-assets]
2. Set up storage integrations (for example the Amazon S3 Plugin) before creating Assets. [docs: https://docs.mautic.org/en/7.2/components/assets.html#working-with-assets]
3. Assets are Local (upload, drag-drop, auto-upload on selection) or Remote (a URL, or browse integrated cloud storage). [docs: https://docs.mautic.org/en/7.2/components/assets.html#creating-a-new-asset]
4. Server settings limit the upload size, and warnings may show in the upload area. [docs: https://docs.mautic.org/en/7.2/components/assets.html#creating-a-new-asset]
5. Default allowed types are csv, doc, docx, epub, gif, jpg, jpeg, mpg, mpeg, mp3, odt, odp, ods, pdf, png, ppt, pptx, tif, tiff, txt, xls, xlsx and wav. Extra types, the maximum size and the Assets directory are set in Configuration > Asset Settings. [docs: https://docs.mautic.org/en/7.2/components/assets.html#uploading-an-asset]
6. Documented fields: Title, Description, Category, Projects (added in the November 2026 docs update; several allowed, needs the "Associate with other entities" Project permission; Alias was removed from the list, matching the code), Language, **Available for use**, **Available from** and **Unavailable from** (the December 2026 update of the 7.2 page replaced Published, Publish at and Unpublish at), and "Block search engines from indexing this file" (`X-Robots-Tag`). [docs: https://docs.mautic.org/en/7.2/components/assets.html#uploading-an-asset]
7. UTM parameters on the download URL appear in the Asset download Report. [docs: https://docs.mautic.org/en/7.2/components/assets.html#add-utm-codes-to-asset]
8. Setting `validate_remote_domains => true` in local.php restricts remote URLs to Configuration > System Settings > Miscellaneous > Allowed remote domains, plus the Mautic domain. [docs: https://docs.mautic.org/en/7.2/components/assets.html#using-remote-assets]
9. The download URL tracks which Contacts download. Append `?stream=1` to open the file in a new tab; the result depends on the browser. [docs: https://docs.mautic.org/en/7.2/components/assets.html#viewing-an-asset]
10. To gate an Asset, use the Form action "Download an Asset". For verified emails, attach the Asset to an Email sent through a Form action. [docs: https://docs.mautic.org/en/7.2/components/assets.html#viewing-an-asset]
11. Deleting an Asset cannot be undone and removes its download statistics. Points the Contact already earned remain. The docs recommend unpublishing instead. [docs: https://docs.mautic.org/en/7.2/components/assets.html#deleting-an-asset]
12. Default streamed extensions are gif, jpg, jpeg, mpg, mpeg, mp3, pdf, png and wav. Override them with a `streamed_extensions` array in local.php. [docs: https://docs.mautic.org/en/7.2/components/assets.html#display-assets-directly-in-the-browser]
13. The "Download an Asset" form action downloads a specific Asset, or the most recently published Asset in a Category. [docs: https://docs.mautic.org/en/7.2/components/forms.html#form-actions]
14. 8.0 docs: select Assets, open the three-dot menu and choose **Download selected assets** to get `assets-batch-{date}-{time}.zip`.
    - Limits: at most 100 Assets and 500 MB, local Assets only, and view permission on each.
    - Duplicate names get a ` (1)` suffix.
    - Any violation aborts the whole download.

    The code has this since 7.3.0 [PR #15609]. [docs: https://docs.mautic.org/en/8.0/components/assets.html#downloading-multiple-assets]

14a. New in 7.3 (7.3 docs branch): the 7.3 Assets page adds the same "Downloading multiple Assets" section; renames the fields to **Available for use**, **Available from** and **Unavailable from**; and its delete warning says a locally stored file is permanently deleted while a remote file (URL, Amazon S3) is left alone, matching [PR #17448] [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/assets.rst]. The 7.3 Categories page points to a Category filter on list views [docs: github.com/mautic/user-documentation/blob/7.3/docs/categories/categories-overview.rst].

14b. New in 7.3 (7.3 docs branch): the Assets page documents **Track downloads**. A new Asset starts with the value of **Track asset downloads** in the tracking settings and then keeps its own; changing the global setting later does not change existing Assets, and an Asset set to Yes tracks even when the global setting is No. With No, Mautic still serves the file but records nothing on a Contact. DNT and GPC visitors are never linked. On upgrade, existing Assets start from the global setting. Campaign and Marketplace exports do not carry the option. This matches the code [PR #17987] [code: app/bundles/AssetBundle/Model/AssetModel.php:140-150,364-370 @7.x] [docs: github.com/mautic/user-documentation/blob/7.3/docs/components/assets.rst].

14c. New in 7.3 (7.3 docs branch): the tracking-settings page documents **Record aggregate analytics** and **Track asset downloads**. With an Asset's option off, Mautic ignores the Email or Form link and the `mtc_id` and `mautic_device_id` cookies, sets no cookie, stores no IP address, and triggers neither the **Downloads asset** Campaign decision nor the Point Action; an Email attachment is not recorded on the Contact. Such downloads add to **Total downloads** but not **Unique downloads**; bots, addresses in "List of IPs not to track Contacts with", HEAD and speculative-loading requests are not counted. Download counts follow **Record aggregate analytics** [PR #17982] [PR #17983] [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst]. Open docs PRs add that an Email click on an Asset link still goes through link tracking [docs PR: mautic/user-documentation#1092, open] (7.3) and bring the setting and the per-Asset option to 8.0 [docs PR: mautic/user-documentation#1250, open] [docs PR: mautic/user-documentation#1271, open] (8.0), not merged by 2026-12-10; #1250 says **Track asset downloads** set to No stops linking downloads, which the 7.3.0 code contradicts, because the setting only seeds a new Asset's **Track downloads** and that option decides [code: app/bundles/AssetBundle/Model/AssetModel.php:142,369 @7.x].
    - Discrepancy: the "Automatic tracking filtering" section of the same page (7.3 and 8.0) still says Mautic does not record an Asset download for DNT and GPC requests; 7.3.0 code counts it in the total [code: app/bundles/AssetBundle/Model/AssetModel.php:140-150 @7.x]. An open docs PR adds to that section that such downloads still count toward the total, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1091, open] (7.3); none is open for 8.0.
    - Not documented on any branch: the `is:image`, `is:video`, `is:audio` and `is:document` search commands and the "Type" quick filters [PR #15369]; the 7.3 search-operators page lists only `ids:`, `is:mine`, `is:published`, `is:unpublished`, `name:`, `is:uncategorized` and `category:` for Assets [docs: github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]. An open docs PR documents them, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1132, open] (7.3); none is open for 8.0. The devdocs Assets API page does not mention `trackDownloads` on any branch [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html]. An open devdocs PR documents it, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#876, open] (7.3); none is open for 8.0.

14d. 8.0 docs: set **Storage Location** to **Remote**, then enter a **Remote URL** or select **Browse Remote Files**; that button shows only when a cloud storage Plugin such as Amazon S3 is active, which matches the 8.x code [PR #18328] [docs: https://docs.mautic.org/en/8.0/components/assets.html#using-remote-assets]. The 7.2 and 7.3 pages still describe a "Remote tab" [docs: https://docs.mautic.org/en/7.2/components/assets.html#using-remote-assets].

## Assets REST API (devdocs)
15. Legacy endpoints:

    | Endpoint | Purpose |
    |---|---|
    | `GET /api/assets/ID` | get one Asset |
    | `GET /api/assets` | list (`search`, `start`, `limit`, `orderBy`, `orderByDir`, `publishedOnly`, `minimal`) |
    | `POST /api/assets/new` | create (`title`, `storageLocation`, `file`) |
    | `PATCH` or `PUT /api/assets/ID/edit` | edit; PUT creates when missing (201) |
    | `DELETE /api/assets/ID/delete` | delete |

    [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html]
16. Response fields include `downloadCount`, `uniqueDownloadCount`, `revision`, `category`, `extension`, `mime`, `size` (bytes) and `downloadUrl`. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html]
17. To create a local Asset, first upload the file through the Files API with folder `assets`, then pass the returned name as `file` with `storageLocation=local`. For a remote Asset, `file` is the URL. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html#create-asset]
18. Deleting a local Asset through the API also deletes the file. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html#delete-asset]
19. Campaign export returns JSON, or a ZIP with the JSON plus the associated Assets. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/campaigns.html#export-campaign]
20. The Edit example passes `'type' => 'general'`, which is not an Asset field (probably a copy-paste error). [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/assets.html#edit-asset]

## Categories (user docs and devdocs)
21. Categories exist for Assets, Campaigns, Emails, Focus Items, Forms, Pages, Points, Social Monitoring and Stages. A Category is either element-specific or global. Code also registers Segments, Marketing Messages, Dynamic Content and SMS. [docs: https://docs.mautic.org/en/7.2/categories/categories-overview.html] The 8.0 page now says Assets, Campaigns, Emails, Focus Items, Forms, Landing Pages, Points and Stages; that fits the 8.x tree, which has no MauticSocialBundle, but 8.x code still registers the four extra types above. [code: app/bundles/LeadBundle/Config/config.php:102 @8.x] [code: app/bundles/SmsBundle/Config/config.php:38 @8.x] [docs: https://docs.mautic.org/en/8.0/categories/categories-overview.html]
22. Categories are created from the Settings menu > Categories. Fields: type, title, description, alias, color and published. [docs: https://docs.mautic.org/en/7.2/categories/categories-overview.html#creating-and-managing-categories] The 8.x hex-only colour rule [PR #18274] is not on the 8.0 docs branch; open docs PRs document it, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1283, open] [devdocs PR: mautic/developer-documentation-new#953, open] (8.0), and the user-docs text does not say that an empty colour is also accepted [code: app/bundles/CategoryBundle/Entity/Category.php:85 @8.x].
23. The docs say deleting a Category does not delete its items; they become uncategorized. Code instead refuses the delete while registered entities use the Category. [docs: https://docs.mautic.org/en/7.2/categories/categories-overview.html#deleting-categories]
24. Contacts get Categories through the Preference Center (Contact details > Preference). Contact Categories work in Segment and Dynamic Content filters. [docs: https://docs.mautic.org/en/7.2/categories/categories-overview.html#using-categories-for-contacts]
25. Category API endpoints: `GET /api/categories/ID`, `GET /api/categories`, `POST /api/categories/new` (`title`, `bundle`), `PATCH` or `PUT /api/categories/ID/edit`, and `DELETE /api/categories/ID/delete`. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/categories.html]
26. To assign a Category on any entity through the API, send `category: <ID>`. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/categories.html#assign-a-category]
27. The devdocs call the list "List Contact Categories" and say it "isn't filterable". The example shows bundle `point`, and code supports `?bundle=`. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/categories.html#list-contact-categories]
28. The docs do not describe Category permissions, global scoping in pickers, alias rules, or what an unpublished Category does to its entities. Use behaviour.md for those. [docs: https://docs.mautic.org/en/7.2/categories/categories-overview.html]

## Projects (user docs)
29. Projects group entities of many types for one initiative. Documented types: Assets, Campaigns, Companies, Dynamic Web Content, Emails, Focus Items, Forms, Landing Pages, Marketing Messages, Points, Segments, Stages and Text messages. Code adds Point Triggers. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html]
30. Projects appear in the left main menu with a count of assigned entities. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#managing-projects]
31. The name must be unique: "A project with this name already exists." The description is optional. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#creating-projects]
32. Delete a single Project from the three-dot menu, or several with checkboxes and the "Delete selected" banner. Assigned entities are not deleted. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#deleting-projects]
33. Assign from an entity's Projects field. Several Projects are allowed, and with create permission you can type a name and "Hit enter to create". [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#assigning-entities-to-a-project]
34. Assign from the Project: the button reads **Add new to project <Type>** when only one type is editable, and **Add Entities to Project** otherwise. Remove an entity with three-dot > **Remove from project**. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#assigning-entities-to-a-project] [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#deleting-entities-from-projects]
35. Project permissions are View, Edit, Create, Delete, Full and **Associate with other entities**. Associate is required to use the Projects field or to add and remove entities. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#permissions]
36. The docs do not state the version that introduced Projects, their API, or which lists filter by Project. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html]
37. New in 7.3 (7.3 docs branch): a new devdocs page documents the Projects REST API: v1 `GET /projects/ID`, `GET /projects` (list returns only `id` and `name`), `POST /projects/new`, `PUT|PATCH /projects/ID/edit`, `DELETE /projects/ID/delete`, `DELETE /projects/batch/delete?ids=`, linking by sending `projects: [ids]` on an entity edit, and API v2 `/api/v2/projects` (JSON-LD, `merge-patch+json` for PATCH, 403 without the Project permission). This matches behaviour.md 110 [PR #15569] [docs: github.com/mautic/developer-documentation-new/blob/7.3/docs/rest_api/projects.rst].

38. New in 7.3 (7.3 docs branch; the 8.0 page has the same section): "Filtering Projects with Quick filters". The **Quick filters** button beside the search box offers **Ownership** > **My items** (`is:mine`) and **Associated resources** > **With emails** (`has:emails`), **With campaigns** (`has:campaigns`), **With landing pages** (`has:pages`) and **With assets** (`has:assets`). Several filters must all match; `!` in front excludes (for example `!has:assets`); **Reset** clears them. This matches behaviour.md 108a [PR #18079] [docs: github.com/mautic/user-documentation/blob/7.3/docs/projects/projects-overview.rst] [docs: https://docs.mautic.org/en/8.0/projects/projects-overview.html].

## Procedures
- **Create an Asset:**
  1. Publish the Categories first.
  2. Go to Components > Assets > New.
  3. Choose Local upload or Remote.
  4. Fill in the fields and save.

  [docs: https://docs.mautic.org/en/7.2/components/assets.html#creating-a-new-asset]
- **Gate an Asset behind a Form:** add the Form action "Download an Asset" and choose an Asset or a Category. [docs: https://docs.mautic.org/en/7.2/components/forms.html#form-actions]
- **Create or delete a Category:** go to Settings > Categories, choose New, or delete with confirmation. [docs: https://docs.mautic.org/en/7.2/categories/categories-overview.html]
- **Create a Project and assign entities:** go to Projects > New, then use an entity's Projects field or the Project's Add button. [docs: https://docs.mautic.org/en/7.2/projects/projects-overview.html#managing-projects]
