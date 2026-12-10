# Mautic Emails - docs digest

What docs.mautic.org (7.2 and 8.0), devdocs.mautic.org and kb.mautic.org say about Emails. Statements are the docs'
claims; where the 7.x code differs, see "Discrepancies" at the end and references/behaviour.md section 16.

Main pages:
- User docs, Emails: https://docs.mautic.org/en/7.2/channels/emails.html (8.0: https://docs.mautic.org/en/8.0/channels/emails.html)
- Settings: https://docs.mautic.org/en/7.2/configuration/settings.html
- Cron jobs: https://docs.mautic.org/en/7.2/configuration/cron_jobs.html
- Variables: https://docs.mautic.org/en/7.2/configuration/variables.html
- S/MIME: https://docs.mautic.org/en/7.2/configuration/smime_email_signing.html
- Message queue: https://docs.mautic.org/en/7.2/queue/message_queue.html
- Devdocs, email extensions: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html (8.0: https://devdocs.mautic.org/en/8.0/plugin_extensions/emails.html)
- REST API, Emails: https://devdocs.mautic.org/en/7.2/rest_api/emails.html

## Contents
1. Terminology
2. Email types and sending
3. A/B testing
4. Details page, preview, drafts, translations, cloning, examples
5. Tokens and sender resolution
6. Tracking
7. Unsubscribe, Preference Centre, web view
8. Bounces, replies, monitored inbox
9. Transport, queue and cron settings
10. REST API
11. Developer contracts
12. Knowledge base
13. Procedures
14. 8.0 docs changes
15. Discrepancies with code
16. New in 7.3 (7.3 docs branch)

## 1. Terminology
- Use "Email", "Contact", "Segment", "Campaign", "Do Not Contact (DNC)", "Preference Center"; "Segment Email" = broadcast; "template Email" = triggered/transactional by default. UI status labels are Active/Unavailable. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#email-types]
- "Preference Center" (8.0) vs "preferences center"/"preference centre" (7.2) are used inconsistently. [docs: https://docs.mautic.org/en/8.0/channels/emails.html#unsubscribing]

## 2. Email types and sending
- Two types: template and Segment (broadcast). [docs: https://docs.mautic.org/en/7.2/channels/emails.html#email-types]
- Template Emails are transactional by default, used by Campaigns, Form actions and Point Triggers, and can be sent many times to a Contact. A direct send from a Contact clones the content, so stats are not tracked against the template. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#template-emails]
- Segment Emails are marketing by default; each Contact receives one once; an "excluding Segments" field removes members of other Segments. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#segment-broadcast-emails] [docs: https://docs.mautic.org/en/7.2/channels/emails.html#excluding-segments]
- Segment Email sending is started by the "Send Scheduled Broadcasts" cron (`mautic:broadcasts:send`). [docs: https://docs.mautic.org/en/7.2/channels/emails.html#excluding-segments]
- "Send to unsubscribed contacts" (Advanced tab) sends to unsubscribed Contacts, is for transactional messages only, needs the matching Role permission, and exempts the email from frequency rules. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#send-to-unsubscribed-contacts] [docs: https://docs.mautic.org/en/7.2/channels/emails.html#frequency-rules-behavior]

## 3. A/B testing
- Only a Segment Email with zero sends can be converted; settings: How to pick the winner (Read rate, Clickthrough rate...), Wait before picking winner (24 h default), Test audience size (10% default, split evenly). [docs: https://docs.mautic.org/en/7.2/channels/emails.html#converting-an-email-to-an-a-b-test]
- The original counts as a variant; at least two variants are needed; the header Send button is hidden and sending is scheduled from the A/B panel; after the wait, the winner gets a Winner badge and goes to the rest. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#scheduling-the-a-b-test] [docs: https://docs.mautic.org/en/7.2/channels/emails.html#sending-and-determining-the-winner]
- `mautic:email:sendwinner [--id]` picks the winner after the wait time and sends the rest through the broadcast command. [docs: https://docs.mautic.org/en/7.2/configuration/cron_jobs.html#determine-a-b-test-winner-cron-job]

## 4. Details page, preview, drafts, translations, cloning, examples
- Stat cards: Sent, Read, Queued (frequency rules), Pending (Segment Emails only). [docs: https://docs.mautic.org/en/7.2/channels/emails.html#segments-used]
- Drafts need `'email_draft_enabled' => 1` in `local.php`; one draft per email; drafts cover content only; preview with `/draft`. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#creating-a-draft-email]
- Translations: a Contact with a preferred language gets the matching translation, else the parent. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#translations]
- "Clone with translations and variants" creates Unavailable copies with `(copy)` appended. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#clone-with-translations-and-variants]
- "Send example" goes to Users; trackable links and unsubscribe behave differently. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#sending-an-example-email]

## 5. Tokens and sender resolution
- `{contactfield=alias}`, defaults after `|`, `|true` URL-encodes, `|datetime`/`|date`/`|time`, `|label`. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#tokens] [docs: https://docs.mautic.org/en/7.2/configuration/variables.html]
- Owner tokens `{ownerfield=firstname|lastname|email|position|signature}`; tokens in link URLs resolve at click time on tracked links only. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#tokens-in-link-urls]
- From priority: tokenized Advanced From (if valid), owner (Mailer is owner), plain Advanced From, system default. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#sender-resolution-hierarchy]
- Reply-To priority: email Reply-To, owner (Use owner as mailer), email From, global Reply-To, system From. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#reply-to-resolution-hierarchy]
- Signatures: default `Best regards,<br/>|FROM_NAME|.`; owner signature only when the email has Use owner as mailer and the Contact has an owner. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#signatures]
- Every owner domain needs SPF and DKIM when Mailer is owner is on. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#mail-send-settings]

## 6. Tracking
- A 1-pixel GIF is added before `</body>`; `{tracking_pixel}` relocates it; "Append tracking pixel" = No disables opens and open decisions. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#tracking-opened-emails] [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#message-settings]
- All links become redirect links; `data-mautic-disable-tracking="true"` disables one link; "Disable trackable URLs" disables all. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#tracking-links-in-emails]
- Link validation accepts `http`, `https`, `ftp`, `ftps`, `mailto`, `tel`, `sms`, anchors and Mautic tokens. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#link-validation]

## 7. Unsubscribe, Preference Centre, web view
- `{unsubscribe_text}`, `{unsubscribe_url}` (Preference Centre if active), `{resubscribe_url}`, `{dnc_url}`, `{webview_url}`. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#unsubscribing]
- "Disable unsubscribe link in header" = No adds RFC 8058 `List-Unsubscribe` and `List-Unsubscribe-Post` when "Send to unsubscribed contacts" is off. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#unsubscribe-settings]
- With "Show Contact preference settings" and no Preference Centre page, a default page is generated; the default Preference Centre page is resolved at unsubscribe time. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#unsubscribe-settings]
- Unsubscribe links do not work in test emails. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#unsubscribe-link-doesn-t-work]

## 8. Bounces, replies, monitored inbox
- IMAP monitoring uses `+bounce_<hash>` and `+unsubscribe_<hash>` addresses; providers that rewrite Return-Path (Gmail, Amazon SES) break it. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#bounce-management]
- Since Mautic 5 all transports use `https://mautic.example.com/mailer/callback`. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#webhook-bounce-management]
- Replies need PHP IMAP, an inbox other than Google/Yahoo, and `mautic:email:fetch`. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#contact-replies]
- Segment bounced Contacts with the filter "Bounced Email equals Yes". [docs: https://docs.mautic.org/en/7.2/channels/emails.html#create-a-segment-with-bounced-emails]

## 9. Transport, queue and cron settings
- Symfony Mailer since 5; SMTP default; DSN must be URL-encoded in `local.php`; ports 465/587. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#smtp-transport]
- Generic Symfony API transports do not batch and do not process bounce callbacks; Mautic transport plugins do. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#example-api-transport-installation]
- Queueing is off by default (`sync://`); transports Doctrine, Redis, AMQP, Beanstalkd, SQS; consume with `messenger:consume email` under Supervisor/systemd, or from cron with `--limit`/`--time-limit`/`--memory-limit`. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#how-to-enable-the-queuing] [docs: https://docs.mautic.org/en/7.2/configuration/cron_jobs.html#process-email-queue-cron-job]
- Retry defaults 3 / 1000 ms / x2 / no max; failed messages are discarded unless a failure queue is set. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#retry-strategy]
- `mautic:broadcasts:send`: email needs a publish-up date and be published; `--limit` default 100; `--min/max-contact-id` for parallel runs. [docs: https://docs.mautic.org/en/7.2/configuration/cron_jobs.html#send-scheduled-broadcasts-segment-emails-cron-job]
- `mautic:messages:send` processes messages held by frequency rules; queue priority High/Normal (broadcasts Normal). [docs: https://docs.mautic.org/en/7.2/queue/message_queue.html]
- Default frequency rule "Do Not Contact more than N each day/week/month"; "Send to unsubscribed contacts" emails do not count. [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#default-frequency-rule]
- S/MIME: SMTP only, signs only, `local.php` only; cert files named by From address. [docs: https://docs.mautic.org/en/7.2/configuration/smime_email_signing.html]

## 10. REST API
| Method | Path | Notes |
|---|---|---|
| GET | `/api/emails/ID` | Full entity incl. `emailType`, `sendToDnc`, `lists`, `dynamicContent`, `headers`, `settings` |
| GET | `/api/emails` | `search`, `start`, `limit` (30), `orderBy`, `orderByDir`, `publishedOnly`, `minimal` |
| POST | `/api/emails/new` | `name`, `subject`, `language`, `lists` documented as required |
| PUT/PATCH | `/api/emails/ID/edit` | PUT omitting `sendToDnc` resets it to false |
| DELETE | `/api/emails/ID/delete` | Returns deleted data |
| POST | `/api/emails/ID/contact/CONTACT_ID/send` | `tokens`; DNC Contacts skipped silently unless `sendToDnc` |
| POST | `/api/emails/ID/send` | Documented body `listIds` |
| POST | `/api/emails/reply/TRACKING_HASH` | 201 |

Source: [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/emails.html]. Setting `sendToDnc` needs `email:emails:sendtodnc`; otherwise ignored. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/emails.html#create-email]

## 11. Developer contracts
- Tokens: `EMAIL_ON_BUILD` (`addToken`) and `EMAIL_ON_SEND`/`EMAIL_ON_DISPLAY` (`addToken`, `getContent`/`setContent`). [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html#email-tokens]
- `settings` JSON column with `settings_<key>` magic properties. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html#email-settings]
- `BuilderTokenHelperFactory`; `BuilderEvent::addTokensFromHelper()`/`getTokensFromHelper()` deprecated in 7.2. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html#deprecated-methods]
- A/B criteria: `addAbTestWinnerCriteria` + `DetermineWinnerEvent::setAbTestResults`. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html#email-a-b-testing]
- Monitored inbox events `MONITORED_EMAIL_CONFIG`, `EMAIL_PRE_FETCH`, `EMAIL_PARSE`. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html#monitored-inbox-integration]
- Transport testing checklist: Test Connection, unicode, template and Segment emails with BCC, Reply-To, attachments, custom headers, report emails, forgot-password. [devdocs: https://devdocs.mautic.org/en/7.2/plugin_extensions/emails.html#testing-email-transports]

## 12. Knowledge base
Version status of KB articles: k-10things and k-sesrate describe the pre-5 spool (`mautic:emails:send`) and are outdated; k-doctrine (Messenger) and k-transact (5.0+) are current. [kb: https://kb.mautic.org/article/configuring-doctrine-for-email-queue-management-in-mautic-with-cron-jobs.html] [kb: https://kb.mautic.org/article/email-sending-doesn-039%3bt-work-here-are-10-things-to-check.html]
- Doctrine queue: messages in `messenger_messages`; worker `messenger:consume email --limit=60 --time-limit=480 --memory-limit=128M` every 10 minutes behind a lock file; watch table size. [kb: https://kb.mautic.org/article/configuring-doctrine-for-email-queue-management-in-mautic-with-cron-jobs.html]
- One email id is sent once per Contact on a real Segment send; duplicate the email to resend. [kb: https://kb.mautic.org/article/email-sending-doesn-039%3bt-work-here-are-10-things-to-check.html]
- A queued (postponed) email exceeded the frequency rule. Contacts stay in Segments after unsubscribing unless filters remove them. [kb: https://kb.mautic.org/article/email-sending-doesn-039%3bt-work-here-are-10-things-to-check.html]
- Test emails: links are not rewritten, unsubscribe does not work, opens/clicks are not tracked; test properly with a tagged test Segment and a real send. [kb: https://kb.mautic.org/article/how-to-test-emails-in-mautic.html]
- SendGrid: `composer require symfony/sendgrid-mailer`, DSN `sendgrid+api://KEY@default`; turn off SendGrid click/open tracking. [kb: https://kb.mautic.org/article/how-to-use-the-sendgrid-api-in-mautic-5-with-symfony-mailer.html]
- Amazon SES: Sandbox causes webhook payload errors; region must match. [kb: https://kb.mautic.org/article/mautic-and-amazon-ses-troubleshooting.html]
- A/B (4.x-era): variants created unpublished; trophy ends the test early. [kb: https://kb.mautic.org/article/how-to-create-an-a-b-test-for-emails-in-mautic.html]
- An API "success" means queued, not delivered. [kb: https://kb.mautic.org/article/how-to-migrate-from-hubspot-to-mautic.html]
- Bounces (crawl 2026-11-23): 4.x.x soft, 5.x.x hard; a 5.7.1 policy block points at the sender, so investigate rather than drop the Contacts; get bounces into Mautic by provider webhook (recommended, because Gmail and SES rewrite Return-Path) or a monitored inbox with `mautic:email:fetch` and the `+bounce_` Return-Path; test by mailing a non-existent address and checking for a bounced DNC. [kb: https://kb.mautic.org/article/how-to-handle-email-bounces-in-mautic.html]
- One-click unsubscribe: Gmail/Yahoo show the button only when DKIM covers `List-Unsubscribe` and `List-Unsubscribe-Post` and the URL is HTTPS; the click sets DNC for the whole email channel, not one newsletter; Gmail exempts transactional mail; a custom endpoint must accept POST `List-Unsubscribe=One-Click` without redirect or login. The article says every marketing email carries the headers; in code they need an unsubscribe token in the body (see section 15). [kb: https://kb.mautic.org/article/how-to-set-up-one-click-unsubscribe-in-mautic.html]
- Sender requirements (Gmail, Yahoo, Microsoft): SPF, DKIM and DMARC pass with DKIM aligned to your own domain, one-click unsubscribe, a visible unsubscribe link and postal address, and sunsetting inactive Contacts; related articles cover SPF, DKIM, DMARC, reading `Authentication-Results`, and a re-engage/sunset Campaign. [kb: https://kb.mautic.org/article/how-to-meet-gmail-yahoo-and-microsoft-sender-requirements-with-mautic.html] [kb: https://kb.mautic.org/article/how-to-check-your-email-authentication-in-message-headers.html] [kb: https://kb.mautic.org/article/how-to-re-engage-or-sunset-inactive-contacts-in-mautic.html]

## 13. Procedures
- Convert to A/B: unsent Segment Email -> Convert to A/B test -> criteria/wait/size -> Add variant -> Schedule sending. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#a-b-testing-for-segment-emails]
- Mailer as owner: Configuration -> Email Settings -> Mailer is owner = Yes; override per email. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#mailer-as-owner]
- Reply monitoring: copy sender addresses to one inbox -> IMAP config -> cron `mautic:email:fetch` -> "Contact replies" decision. [docs: https://docs.mautic.org/en/7.2/channels/emails.html#contact-replies]
- Troubleshoot sending: credentials/port, test email recipient, queue mode and consumer, `broadcasts:send`/`campaigns:trigger` crons, frequency rule, Segment counts, the once-per-email rule. [kb: https://kb.mautic.org/article/email-sending-doesn-039%3bt-work-here-are-10-things-to-check.html]

## 14. 8.0 docs changes
- Company preview selector, open/download preview HTML. [docs: https://docs.mautic.org/en/8.0/channels/emails.html#opening-and-downloading-the-email-preview]
- Unsubscribe/resubscribe confirm-address page and "Require email validation for unsubscribe" (on by default). [docs: https://docs.mautic.org/en/8.0/channels/emails.html#unsubscribing] [docs: https://docs.mautic.org/en/8.0/configuration/settings.html#unsubscribe-settings]
- `mautic:disable-tracking` removed in 8.0. [docs: https://docs.mautic.org/en/8.0/channels/emails.html#tracking-links-in-emails]
- Event classes `EmailOnBuildEvent`, `EmailSendEvent`, `EmailDisplayEvent`; `EMAIL_ON_BUILD`/`EMAIL_ON_DISPLAY` removed; `EMAIL_ON_SEND` kept but not dispatched; `PreFetchEmailEvent`; `EmailOnTogglePublishEvent`; custom search commands. [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/emails.html]
- Added by 2026-12-04: the 8.0 pages carry the same new sections as 7.3 (section 16): **Send tests to me**, the Preference Centre tracking choice and `{trackingpreference}`. The 8.0 docs already document both features; the code is not on the 8.x snapshot yet and arrives with the pending forward merge. [docs: https://docs.mautic.org/en/8.0/channels/emails.html] [docs: https://docs.mautic.org/en/8.0/contacts/preference_center.html] [code: app/bundles/EmailBundle/Controller/EmailController.php @8.x]
- Dev docs 8.0: to react to an Email being saved or deleted, subscribe to the generic entity events and return early unless the entity is an `Email` [PR #17824]. [devdocs: https://devdocs.mautic.org/en/8.0/plugin_extensions/emails.html]

## 15. Discrepancies with code
See references/behaviour.md section 16. Summary: `sendToDnc` vs bounced, transactional vs DNC (KB), `listIds` vs `lists`,
later Segment members and unpublish date, `mautic:disable:tracking` spelling, `/mailer/{transport}/callback`,
Swiftmailer-era transport docs, the legacy Queue page (`mautic:queue:process`, `mautic:email:send`), the 7.3.0
unsubscribe validation feature documented on the 8.0 and 7.3 branches only, the one-click KB article saying every marketing email
carries the List-Unsubscribe headers, and the 7.3 and 8.0 pages still saying the A/B test audience is split evenly although 7.3.0
honours each variant's Traffic Weight [PR #18417]. Not a discrepancy: the 8.0 pages already document **Send tests to me** and the
Preference Centre tracking choice, whose code is not on the 8.x snapshot yet (forward merge pending).

The 7.2 docs pages this digest cites were unchanged for Emails between `4ad1d85` and the 7.2 branch head on 2026-11-23 (only CORS,
Campaign reactivation wording and the Support menu item changed in settings.rst) [docs: https://docs.mautic.org/en/7.2/configuration/settings.html].
Between then and the 7.2 head of 2026-12-04 (`29d1700`) only the Assets page changed [docs: https://docs.mautic.org/en/7.2/components/assets.html].

## 16. New in 7.3 (7.3 docs branch)
These pages describe behaviour that is new in 7.3.0 and not in 7.2.x.
- "Segment Email sending status": **Ready to send** (no scheduled start date; use Send or Schedule) vs **Sending** (inside the scheduled period) ([PR #18011]). [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- Manual A/B winner: any Active variant shows a **Make winner** trophy once the test is sending; confirming makes it the main Email, turns off the others, stops the test and resets its stats, and does not send the winner to the remaining Contacts. [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst] An open docs PR drops 'resets its stats' (a winner conversion does not reset the variant counters, behaviour.md B3) after the 7.2.3 confirmation-text fix [PR #18194], not merged by 2026-12-10 [docs PR: mautic/user-documentation#1189, open] (7.3) [docs PR: mautic/user-documentation#1190, open] (8.0); the 7.2 page does not describe **Make winner** although 7.2.2 has it [PR #17303], and an open docs PR adds it there [docs PR: mautic/user-documentation#967, open] (7.2).
- "Opening and downloading the Email preview": Contact and Company pickers, **Download HTML** with all tokens replaced; Company data needs Contacts View Own (owner, or creator when unowned) or View Others; anonymous Preview URL visitors always see sample Company data ([PR #17549] [PR #18129]). [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- Unsubscribing: `{unsubscribe_url}`, `{unsubscribe_text}` and `{resubscribe_url}` lead to a "Confirm your email address" page; links from older sends redirect there when the stat exists, otherwise "Record not found." (unsubscribe) or 404 (resubscribe); setting **Require email validation for unsubscribe** (default Yes) ([PR #16870]). [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst] [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst]
- MJML builder: copy and paste sections between Emails through browser local storage. [docs: github.com/mautic/user-documentation/blob/7.3/docs/builders/email_landing_page.rst]
- Developer docs: custom Email list search commands through `SearchCommandEvent`, `SearchQueryEvent` and `SearchHelpEvent` with `checkContext('email')`; the email-validation step precedes the theme unsubscribe page. [docs: github.com/mautic/developer-documentation-new/blob/7.3/docs/plugin_extensions/emails.rst] [docs: github.com/mautic/developer-documentation-new/blob/7.3/docs/themes/getting_started.rst] 7.3.0 declares `SearchHelpEvent` but nothing dispatches it since the grouped quick filters [PR #18069], and the 8.x snapshot has no such class [code: app/bundles/CoreBundle/Event/SearchHelpEvent.php:10 @7.x]; open devdocs PRs drop it from the page, not merged by 2026-12-10 [devdocs PR: mautic/developer-documentation-new#898, open] (7.3) [devdocs PR: mautic/developer-documentation-new#934, open] (8.0).
- "Sending test Emails to yourself" (added by 2026-12-04): select Emails in the listing, open **Options**, choose **Send tests to me**, confirm the destination address; one test of each goes to the User's address with sample Contact details and `[TEST]` in the subject, not counted in statistics; an Email the Role cannot view or that cannot be found is reported and the others still send; available only from the listing ([PR #16845]). Matches the code (behaviour.md B92a). [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- "Contact's tracking choice" (Preference Center page): **Record when I open your emails**, Yes by default; No stops recording opens (no read, history entry, IP, device or **Opens Email** decision) while clicks and page visits are still recorded; the choice is saved only when it changes; on a merge No wins; the default Preference Center always shows it, a Landing Page needs `{trackingpreference}` (builder name **Tracking choice**, label parameter `trackingpreference['label-text']`) ([PR #18009] [PR #18006]). Matches the code (behaviour.md B67c, B59a). [docs: github.com/mautic/user-documentation/blob/7.3/docs/contacts/preference_center.rst] [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/variables.rst]
- Search: `is:segment` and `is:triggered` for Emails, with Type quick filters ([PR #18073]). [docs: github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]
- **Code differs:** the A/B testing section still says the test audience is "split evenly between variants" and that Mautic "divides the test audience evenly between all Active variants"; 7.3.0 uses each variant's Traffic Weight (behaviour.md B85a) [PR #18417]. [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst] An open docs PR documents the Traffic Weight split, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1255, open] (7.3) [docs PR: mautic/user-documentation#1256, open] (8.0).
- Not documented on the 7.3 branch: the **Track link clicks** setting [PR #17995]; the Tracking settings section documents **Track asset downloads** only. [docs: github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst] An open docs PR documents this, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1096, open] (7.3) [docs PR: mautic/user-documentation#1251, open] (8.0).
- Not documented on the 7.3 or 8.0 branch: that clicks from Do Not Track or Global Privacy Control visitors still count toward the link's clicks without being tied to a Contact (behaviour.md B61a) [PR #17991] [docs: github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]. An open docs PR documents this, not merged by 2026-12-10 [docs PR: mautic/user-documentation#1094, open] (7.3).
