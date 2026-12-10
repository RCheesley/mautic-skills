# Channels: what the official docs say (7.2)

User docs pages are unchanged between 7.2 and 8.0 for SMS, web notifications, push notifications and Focus Items
(apart from an anchor); the 8.0 branch has dropped Social Monitoring and the Tweets channel (see the 8.0 section below)
[docs: https://docs.mautic.org/en/7.2/channels/sms.html]. Code wins
where the docs differ; each difference is marked **Code differs** with the behaviour.md item.

## Terminology (docs usage)
- UI names: "Text Messages" (SMS), "Web Notifications" / "Browser Notification", "Mobile Notifications", "Marketing Messages", "Focus Items", "Social Monitoring". Capitalised product nouns: Contact, Segment, Campaign, Text Message, Focus Item, Social Monitor, Channel, Do Not Contact (DNC) [docs: https://docs.mautic.org/en/7.2/channels/marketing_messages.html].
- "Template" Text Message = triggered by Campaigns/Forms/Point Triggers; "Segment" Text Message = broadcast [docs: https://docs.mautic.org/en/7.2/channels/sms.html#template-text-messages].

## Text Messages (SMS)
- SMS needs a transport such as the Twilio plugin [docs: https://docs.mautic.org/en/7.2/channels/sms.html].
- Template messages can't be sent manually to a list. Segment messages can't be edited once sent, keep going to new Segment members, reach each Contact once, and need the "Send Scheduled Broadcasts" cron job [docs: https://docs.mautic.org/en/7.2/channels/sms.html#segment-text-messages].
- Fields: Internal name, Text Message (character counter, `{contactfield=alias}`), Category, Language, Published. Segment type adds Contact Segment, Publish at and Unpublish at [docs: https://docs.mautic.org/en/7.2/channels/sms.html#template-text-message-fields].
- Messages created from the Campaign Builder are Template type [docs: https://docs.mautic.org/en/7.2/channels/sms.html#creating-text-messages-from-campaign-builder].
- MMS: the **Is MMS** toggle, media from Assets or a URL, `.gif/.png/.jpg/.jpeg`, max 10 images, 5 MB total, external URLs not validated, US/CA/AU only (link elsewhere, which the revised Twilio page contradicts; see below), `[MMS]` prefix in the builder [docs: https://docs.mautic.org/en/7.2/channels/sms.html#sending-multimedia-messages-mms]. An open docs PR replaces the link claim with a pointer to the Twilio page, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1040, open] (8.0).
- Unsubscribe: STOP, STOPALL, UNSUBSCRIBE, CANCEL, END and QUIT set DNC until manual resubscribe [docs: https://docs.mautic.org/en/7.2/channels/sms.html#managing-unsubscribes]. **Code differs:** only `stop` (behaviour.md S29). An open docs PR documents STOP alone, in any letter case, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1040, open] (8.0); none is open for 7.2 or 7.3.
- The reply decision matches against "Pattern the reply should match" and does not require a prior send [docs: https://docs.mautic.org/en/7.2/channels/sms.html#working-with-replies-to-text-messages].
- Numbers must be `+XXXXXXX` in the Mobile field [docs: https://docs.mautic.org/en/7.2/channels/sms.html#important-notes]. Code also falls back to `phone` (behaviour.md S14).

## Twilio plugin
- Account SID and Auth Token go on the Enabled/Auth tab, the Messaging Service SID on the Features tab. Set Request URL, Fallback URL and Delivery Status Callback to `https://<host>/sms/twilio/callback`. Configure SMS frequency rules and publish [docs: https://docs.mautic.org/en/7.2/plugins/twilio.html#mautic-twilio-plugin]. **Code differs:** the frequency fields on the Twilio form are not read (behaviour.md S16).
- MMS (revised on the 7.2 docs branch after 2026-10-15): there is no MMS toggle in the Messaging Service; it needs an MMS-capable Twilio number in its **Sender Pool** (a US or Canadian number for US/CA Contacts, an Australian number for AU Contacts). Twilio delivers MMS only to US, CA and AU numbers; Mautic sends the same message to every Contact, and elsewhere (or on carriers without MMS) Twilio sends an SMS with a link only if **MMS Converter** is on under Content Settings, otherwise it does not deliver. Earlier text said to turn MMS on in the Messaging Service and that Mautic sends a link outside those regions [docs: https://docs.mautic.org/en/7.2/plugins/twilio.html#enabling-multimedia-messaging-mms]. Alphanumeric Sender ID needs a paid account, and recipients can't reply [docs: https://docs.mautic.org/en/7.2/plugins/twilio.html#alphanumeric-sender-id].

## Marketing Messages
- One message across Email, SMS, Browser Notification, Mobile Notification, Tweets and custom channels, sent through the "Send Marketing Message" campaign action [docs: https://docs.mautic.org/en/7.2/channels/marketing_messages.html#what-are-marketing-messages].
- Delivery uses the preferred channel, defaulting to Email. An exceeded frequency limit moves the send to another channel, and Contacts can pause channels [docs: https://docs.mautic.org/en/7.2/channels/marketing_messages.html#what-are-marketing-messages]. **Code differs** for SMS (behaviour.md M9).
- Channels appear only once configured [docs: https://docs.mautic.org/en/7.2/channels/marketing_messages.html#creating-a-marketing-message].

## Web and mobile notifications
- Enable the OneSignal plugin. Create a OneSignal app (Website Push, Typical Site), upload the SDK files to the Mautic root, enter the keys from Settings > Keys & IDs, and choose features (mobile, Landing Pages, tracked pages, welcome notification, subdomain) [docs: https://docs.mautic.org/en/7.2/channels/web_notifications.html#configuration].
- Editing (added to the 7.2 docs after 2026-10-15): the editor shows a live preview beside **Heading**, **Message** and **Action Button Text**; an empty Heading shows 'Notification', an empty Message 'You have a new message', and an empty button text hides the button [docs: https://docs.mautic.org/en/7.2/channels/web_notifications.html#editing-a-notification].
- Sent by a Campaign action or a Marketing Message [docs: https://docs.mautic.org/en/7.2/channels/web_notifications.html#sending-notifications].
- Mobile apps POST `{"email","push_id","enabled"}` to `/notification/appcallback`, optionally with `stat` [docs: https://docs.mautic.org/en/7.2/channels/push_notifications.html#notification-statistics]. The iOS sample is old (Swift 3.1) [docs: https://docs.mautic.org/en/7.2/channels/push_notifications.html#ios-code-for-onesignal-integration].

## Focus Items
- Types: Collect Data, Display a Notice, Emphasize a link [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#types-of-focus-item].
- Engagement: upon arrival, slight scroll, middle, bottom, exit intent; timeout; frequency every page / once per session / 2 min / 15 min / hour / day; stop after conversion or close; animate [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#engagement-options]. **Code differs:** "once" is permanent (behaviour.md F7).
- Styles: Bar (hide, push down, sticky, top/bottom, Large/Regular), Modal, Notification, Full page [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#styles].
- Colours default to the site snapshot palette [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#colors]. Content modes Basic/Editor/HTML; switching clears data [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#content].
- The preview needs SSL and no `x-frame-options: SAMEORIGIN` [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#using-the-focus-item-builder].
- Deploy with the embed snippet and allow the domain in CORS settings; the campaign route ("Visits a Page" → "Show Focus Item") is "sometimes unreliable" [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#deploying-to-a-website] [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#deploying-through-a-campaign].
- **Code differs (7.3.0):** none of the 7.2, 7.3 or 8.0 Focus Items pages says that an item tracks views, clicks and submissions only once the Mautic tracking script is running on the page, or that its cookies are written only then; the 7.3 page still presents the embed snippet as sufficient (behaviour.md F18 to F20) [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/focus_items.rst] [PR #18057] [PR #18109]. Open docs PRs document the tracking consent and the deferred cookies, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1135, open] [docs PR: mautic/user-documentation#1165, open] (both 7.3); none is open for 8.0.
- UTM tags are applied to links and submissions; "Emphasize a link" reports unique clicks [docs: https://docs.mautic.org/en/7.2/channels/focus_items.html#measuring-success].

## Social Monitoring
- Needs the Twitter plugin and the social monitoring cron job. Monitors are Twitter mention or hashtag, with Match Contact names, Active dates and a Contact Segment [docs: https://docs.mautic.org/en/7.2/channels/social_monitoring.html#requirements] [docs: https://docs.mautic.org/en/7.2/channels/social_monitoring.html#creating-a-social-monitor].
- The Twitter plugin page has a title only [docs: https://docs.mautic.org/en/7.2/plugins/twitter.html]. Social Login (X/Twitter, Facebook, LinkedIn) pre-fills forms [docs: https://docs.mautic.org/en/7.2/plugins/social_login.html].

## Developer docs
- SMS transports: `TransportInterface::sendSms(Lead, $content)` returns true or an error string. `BulkTransportInterface::sendBatchSms(RecipientCollection, string)` and `MMSTransportInterface::sendMms(Lead, string, array)` are optional. Tag the service `mautic.sms_transport` explicitly; the `integrationAlias` tag argument names the integration. Callbacks use `mautic.sms_callback_handler` [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/sms.html#transport-interfaces] [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/sms.html#registering-the-transport].
- `RecipientCollection` iterates `SmsRecipientDTO` (`getLead`, `getFinalMessage`, `getSubstitutionData`, `setResult`) [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/sms.html#bulk-sending-and-recipient-data].
- Three filter events in order: DNC, queue, generic [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/sms.html#contact-filtering-events]. Campaign SMS actions use `ON_CAMPAIGN_TRIGGER_BATCH_ACTION` [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/sms.html#batch-action-event].
- Channels: `ADD_CHANNEL` with features; broadcasts through `CHANNEL_BROADCAST` (prose says `CoreEvents`, the example `ChannelEvents`; code: `ChannelEvents`). The page is flagged outdated [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/channels.html#extending-broadcasts]. An open devdocs PR corrects the prose, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#806, open] (7.2) [devdocs PR: mautic/developer-documentation-new#809, open] (7.3).

## REST API docs
- `/api/notifications`: GET one or list, `POST /new`, `PATCH|PUT /ID/edit`, `DELETE /ID/delete`. Fields include heading, message, url, language, readCount and sentCount. The page is flagged outdated [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/notifications.html].
- `/api/smses`: CRUD, plus `GET /smses/ID/contact/CID/send` returning `{"success":1,"status":"Delivered"}`. The page is flagged outdated [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/text_messages.html#send-sms-to-contact]. The code accepts any method (behaviour.md S20).
- `/api/tweets`: CRUD; `name` and `text` (≤280) are required; needs Twitter active [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/tweets.html].
- `/api/focus` and `/api/messages` pages are stubs with no endpoints, so rely on code [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/focus.html] [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/messages.html]. Open devdocs PRs port full pages, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#568, open] [devdocs PR: mautic/developer-documentation-new#571, open] (both 7.2).

## New in 7.3 (7.3 docs branch)
- Marketing Messages: when an Email channel's Email is selected, a **Yes**/**No** indicator shows whether that Email sends to unsubscribed Contacts (its **Send to unsubscribed contacts** setting) [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/marketing_messages.rst] [PR #17388].
- Focus Items: the search page lists `style:bar`, `style:modal`, `style:notification` and `style:fullpage` and the matching **Quick filters** on the Focus Items list; the Focus Items page gained only a `focus items styles` anchor for that link [docs: github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst] [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/focus_items.rst] [PR #15370]. This matches the code (behaviour.md F21).

## 8.0 devdocs changes
- SMS: filter events are keyed by class (`DncEvent`, `QueueEvent`, `FilterEvent`) and replies by `ReplyEvent`. For SMS saves and deletes the page now tells plugins to subscribe to the generic `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete` and `EntityPostDelete` and to return early unless `getEntity()` is an `Sms`; the earlier text about `SmsPreSaveEvent` to `SmsPostDeleteEvent` and the abstract `SmsEvent` is gone, matching the 8.x code. The remaining constants are `TOKEN_REPLACEMENT`, `SMS_ON_SEND`, `ON_CAMPAIGN_TRIGGER_BATCH_ACTION` and `ON_CAMPAIGN_REPLY` [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/sms.html#sms-lifecycle-and-reply-events] [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/sms.html#sms-event-constants] [PR #18346].
- Channels: subscribe to `ChannelEvent::class` and `ChannelBroadcastEvent::class` [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/channels.html#extending-broadcasts].

## 8.0 user docs changes
- The Social Monitoring, Social Login and Twitter plugin pages, the Social settings section and the social monitoring cron job were removed from the 8.0 branch, and Marketing Messages no longer lists Tweets, in line with the removal of MauticSocialBundle [docs: https://docs.mautic.org/en/8.0/channels/marketing_messages.html#what-are-marketing-messages] [docs: https://docs.mautic.org/en/8.0/configuration/cron_jobs.html] [PR #17473].
- The 8.0 search page already documents the focus `style:` filters [PR #15370]; the code is not on the 8.x snapshot yet and arrives with the pending forward merge [docs: https://docs.mautic.org/en/8.0/search/search_operators.html] [code: plugins/MauticFocusBundle/Entity/FocusRepository.php @8.x].

## Documentation gaps
No docs cover Twilio character encoding or segment counting, resubscribing an SMS Contact, the web notification UI and stats, the mobile push stat JSON schema, the Focus snippet format, or the full custom-channel contract (preference and Marketing Message hookup) [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/channels.html].

The 7.3 and 8.0 devdocs do not describe the `mautic:tracking-enabled` document event that Focus Items wait for (behaviour.md F19) [PR #18057] [devdocs: https://devdocs.mautic.org/en/8.0/mauticjs_api/tracking_script.html]. An open devdocs PR documents it, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#897, open] (7.3).
