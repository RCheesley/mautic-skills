# Mautic Emails - docs digest

What docs.mautic.org (7.2 and 8.0), devdocs.mautic.org and kb.mautic.org say about Emails. Statements are the docs'
claims; where the 7.x code differs, see "Discrepancies" at the end and references/behaviour.md section 16.

Main pages:
- User docs, Emails: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst (8.0: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst)
- Settings: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst
- Cron jobs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/cron_jobs.rst
- Variables: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/variables.rst
- S/MIME: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/smime_email_signing.rst
- Message queue: https://github.com/mautic/user-documentation/blob/7.2/docs/queue/message_queue.rst
- Devdocs, email extensions: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst (8.0: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/emails.rst)
- REST API, Emails: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/emails.rst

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
- Use "Email", "Contact", "Segment", "Campaign", "Do Not Contact (DNC)", "Preference Center"; "Segment Email" = broadcast; "template Email" = triggered/transactional by default. UI status labels are Active/Unavailable. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#email-types]
- "Preference Center" (8.0) vs "preferences center"/"preference centre" (7.2) are used inconsistently. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst#unsubscribing]

## 2. Email types and sending
- Two types: template and Segment (broadcast). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#email-types]
- Template Emails are transactional by default, used by Campaigns, Form actions and Point Triggers, and can be sent many times to a Contact. A direct send from a Contact clones the content, so stats are not tracked against the template. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#template-emails]
- Segment Emails are marketing by default; each Contact receives one once; an "excluding Segments" field removes members of other Segments. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#segment-broadcast-emails] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#excluding-segments]
- Segment Email sending is started by the "Send Scheduled Broadcasts" cron (`mautic:broadcasts:send`). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#excluding-segments]
- "Send to unsubscribed contacts" (Advanced tab) sends to unsubscribed Contacts, is for transactional messages only, needs the matching Role permission, and exempts the email from frequency rules. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#send-to-unsubscribed-contacts] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#frequency-rules-behavior]

## 3. A/B testing
- Only a Segment Email with zero sends can be converted; settings: How to pick the winner (Read rate, Clickthrough rate...), Wait before picking winner (24 h default), Test audience size (10% default, split evenly). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#converting-an-email-to-an-a-b-test]
- The original counts as a variant; at least two variants are needed; the header Send button is hidden and sending is scheduled from the A/B panel; after the wait, the winner gets a Winner badge and goes to the rest. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#scheduling-the-a-b-test] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#sending-and-determining-the-winner]
- `mautic:email:sendwinner [--id]` picks the winner after the wait time and sends the rest through the broadcast command. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/cron_jobs.rst#determine-a-b-test-winner-cron-job]

## 4. Details page, preview, drafts, translations, cloning, examples
- Stat cards: Sent, Read, Queued (frequency rules), Pending (Segment Emails only). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#segments-used]
- Drafts need `'email_draft_enabled' => 1` in `local.php`; one draft per email; drafts cover content only; preview with `/draft`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#creating-a-draft-email]
- Translations: a Contact with a preferred language gets the matching translation, else the parent. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#translations]
- "Clone with translations and variants" creates Unavailable copies with `(copy)` appended. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#clone-with-translations-and-variants]
- "Send example" goes to Users; trackable links and unsubscribe behave differently. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#sending-an-example-email]

## 5. Tokens and sender resolution
- `{contactfield=alias}`, defaults after `|`, `|true` URL-encodes, `|datetime`/`|date`/`|time`, `|label`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#tokens] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/variables.rst]
- Owner tokens `{ownerfield=firstname|lastname|email|position|signature}`; tokens in link URLs resolve at click time on tracked links only. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#tokens-in-link-urls]
- From priority: tokenized Advanced From (if valid), owner (Mailer is owner), plain Advanced From, system default. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#sender-resolution-hierarchy]
- Reply-To priority: email Reply-To, owner (Use owner as mailer), email From, global Reply-To, system From. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#reply-to-resolution-hierarchy]
- Signatures: default `Best regards,<br/>|FROM_NAME|.`; owner signature only when the email has Use owner as mailer and the Contact has an owner. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#signatures]
- Every owner domain needs SPF and DKIM when Mailer is owner is on. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#mail-send-settings]

## 6. Tracking
- A 1-pixel GIF is added before `</body>`; `{tracking_pixel}` relocates it; "Append tracking pixel" = No disables opens and open decisions. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#tracking-opened-emails] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#message-settings]
- All links become redirect links; `data-mautic-disable-tracking="true"` disables one link; "Disable trackable URLs" disables all. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#tracking-links-in-emails]
- Link validation accepts `http`, `https`, `ftp`, `ftps`, `mailto`, `tel`, `sms`, anchors and Mautic tokens. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#link-validation]

## 7. Unsubscribe, Preference Centre, web view
- `{unsubscribe_text}`, `{unsubscribe_url}` (Preference Centre if active), `{resubscribe_url}`, `{dnc_url}`, `{webview_url}`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#unsubscribing]
- "Disable unsubscribe link in header" = No adds RFC 8058 `List-Unsubscribe` and `List-Unsubscribe-Post` when "Send to unsubscribed contacts" is off. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#unsubscribe-settings]
- With "Show Contact preference settings" and no Preference Centre page, a default page is generated; the default Preference Centre page is resolved at unsubscribe time. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#unsubscribe-settings]
- Unsubscribe links do not work in test emails. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#unsubscribe-link-doesn-t-work]

## 8. Bounces, replies, monitored inbox
- IMAP monitoring uses `+bounce_<hash>` and `+unsubscribe_<hash>` addresses; providers that rewrite Return-Path (Gmail, Amazon SES) break it. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#bounce-management]
- Since Mautic 5 all transports use `https://mautic.example.com/mailer/callback`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#webhook-bounce-management]
- Replies need PHP IMAP, an inbox other than Google/Yahoo, and `mautic:email:fetch`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#contact-replies]
- Segment bounced Contacts with the filter "Bounced Email equals Yes". [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#create-a-segment-with-bounced-emails]

## 9. Transport, queue and cron settings
- Symfony Mailer since 5; SMTP default; DSN must be URL-encoded in `local.php`; ports 465/587. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#smtp-transport]
- Generic Symfony API transports do not batch and do not process bounce callbacks; Mautic transport plugins do. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#example-api-transport-installation]
- Queueing is off by default (`sync://`); transports Doctrine, Redis, AMQP, Beanstalkd, SQS; consume with `messenger:consume email` under Supervisor/systemd, or from cron with `--limit`/`--time-limit`/`--memory-limit`. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#how-to-enable-the-queuing] [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/cron_jobs.rst#process-email-queue-cron-job]
- Retry defaults 3 / 1000 ms / x2 / no max; failed messages are discarded unless a failure queue is set. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#retry-strategy]
- `mautic:broadcasts:send`: email needs a publish-up date and be published; `--limit` default 100; `--min/max-contact-id` for parallel runs. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/cron_jobs.rst#send-scheduled-broadcasts-segment-emails-cron-job]
- `mautic:messages:send` processes messages held by frequency rules; queue priority High/Normal (broadcasts Normal). [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/queue/message_queue.rst]
- Default frequency rule "Do Not Contact more than N each day/week/month"; "Send to unsubscribed contacts" emails do not count. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst#default-frequency-rule]
- S/MIME: SMTP only, signs only, `local.php` only; cert files named by From address. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/smime_email_signing.rst]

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

Source: [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/emails.rst]. Setting `sendToDnc` needs `email:emails:sendtodnc`; otherwise ignored. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/rest_api/emails.rst#create-email]

## 11. Developer contracts
- Tokens: `EMAIL_ON_BUILD` (`addToken`) and `EMAIL_ON_SEND`/`EMAIL_ON_DISPLAY` (`addToken`, `getContent`/`setContent`). [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst#email-tokens]
- `settings` JSON column with `settings_<key>` magic properties. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst#email-settings]
- `BuilderTokenHelperFactory`; `BuilderEvent::addTokensFromHelper()`/`getTokensFromHelper()` deprecated in 7.2. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst#deprecated-methods]
- A/B criteria: `addAbTestWinnerCriteria` + `DetermineWinnerEvent::setAbTestResults`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst#email-a-b-testing]
- Monitored inbox events `MONITORED_EMAIL_CONFIG`, `EMAIL_PRE_FETCH`, `EMAIL_PARSE`. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst#monitored-inbox-integration]
- Transport testing checklist: Test Connection, unicode, template and Segment emails with BCC, Reply-To, attachments, custom headers, report emails, forgot-password. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.2/docs/plugin_extensions/emails.rst#testing-email-transports]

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
- Convert to A/B: unsent Segment Email -> Convert to A/B test -> criteria/wait/size -> Add variant -> Schedule sending. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#a-b-testing-for-segment-emails]
- Mailer as owner: Configuration -> Email Settings -> Mailer is owner = Yes; override per email. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#mailer-as-owner]
- Reply monitoring: copy sender addresses to one inbox -> IMAP config -> cron `mautic:email:fetch` -> "Contact replies" decision. [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/channels/emails.rst#contact-replies]
- Troubleshoot sending: credentials/port, test email recipient, queue mode and consumer, `broadcasts:send`/`campaigns:trigger` crons, frequency rule, Segment counts, the once-per-email rule. [kb: https://kb.mautic.org/article/email-sending-doesn-039%3bt-work-here-are-10-things-to-check.html]

## 14. 8.0 docs changes
- Company preview selector, open/download preview HTML. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst#opening-and-downloading-the-email-preview]
- Unsubscribe/resubscribe confirm-address page and "Require email validation for unsubscribe" (on by default). [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst#unsubscribing] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/configuration/settings.rst#unsubscribe-settings]
- `mautic:disable-tracking` removed in 8.0. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst#tracking-links-in-emails]
- Event classes `EmailOnBuildEvent`, `EmailSendEvent`, `EmailDisplayEvent`; `EMAIL_ON_BUILD`/`EMAIL_ON_DISPLAY` removed; `EMAIL_ON_SEND` kept but not dispatched; `PreFetchEmailEvent`; `EmailOnTogglePublishEvent`; custom search commands. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/emails.rst]
- Added by 2026-12-04: the 8.0 pages carry the same new sections as 7.3 (section 16): **Send tests to me**, the Preference Centre tracking choice and `{trackingpreference}`. The 8.0 docs already document both features; the code is not on the 8.x snapshot yet and arrives with the pending forward merge. [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/channels/emails.rst] [docs: https://github.com/mautic/user-documentation/blob/8.0/docs/contacts/preference_center.rst] [code: app/bundles/EmailBundle/Controller/EmailController.php @8.x]
- Dev docs 8.0: to react to an Email being saved or deleted, subscribe to the generic entity events and return early unless the entity is an `Email` [PR #17824]. [devdocs: https://github.com/mautic/developer-documentation-new/blob/8.0/docs/plugin_extensions/emails.rst]

## 15. Discrepancies with code
See references/behaviour.md section 16. Summary: `sendToDnc` vs bounced, transactional vs DNC (KB), `listIds` vs `lists`,
later Segment members and unpublish date, `mautic:disable:tracking` spelling, `/mailer/{transport}/callback`,
Swiftmailer-era transport docs, the legacy Queue page (`mautic:queue:process`, `mautic:email:send`), the 7.3.0
unsubscribe validation feature documented on the 8.0 and 7.3 branches only, the one-click KB article saying every marketing email
carries the List-Unsubscribe headers, and the 7.3 and 8.0 pages still saying the A/B test audience is split evenly although 7.3.0
honours each variant's Traffic Weight [PR #18417]. Not a discrepancy: the 8.0 pages already document **Send tests to me** and the
Preference Centre tracking choice, whose code is not on the 8.x snapshot yet (forward merge pending).

The 7.2 docs pages this digest cites were unchanged for Emails between `4ad1d85` and the 7.2 branch head on 2026-11-23 (only CORS,
Campaign reactivation wording and the Support menu item changed in settings.rst) [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/configuration/settings.rst].
Between then and the 7.2 head of 2026-12-04 (`29d1700`) only the Assets page changed [docs: https://github.com/mautic/user-documentation/blob/7.2/docs/components/assets.rst].

## 16. New in 7.3 (7.3 docs branch)
These pages describe behaviour that is new in 7.3.0 and not in 7.2.x.
- "Segment Email sending status": **Ready to send** (no scheduled start date; use Send or Schedule) vs **Sending** (inside the scheduled period) ([PR #18011]). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- Manual A/B winner: any Active variant shows a **Make winner** trophy once the test is sending; confirming makes it the main Email, turns off the others, stops the test and resets its stats, and does not send the winner to the remaining Contacts. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- "Opening and downloading the Email preview": Contact and Company pickers, **Download HTML** with all tokens replaced; Company data needs Contacts View Own (owner, or creator when unowned) or View Others; anonymous Preview URL visitors always see sample Company data ([PR #17549] [PR #18129]). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- Unsubscribing: `{unsubscribe_url}`, `{unsubscribe_text}` and `{resubscribe_url}` lead to a "Confirm your email address" page; links from older sends redirect there when the stat exists, otherwise "Record not found." (unsubscribe) or 404 (resubscribe); setting **Require email validation for unsubscribe** (default Yes) ([PR #16870]). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst]
- MJML builder: copy and paste sections between Emails through browser local storage. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/builders/email_landing_page.rst]
- Developer docs: custom Email list search commands through `SearchCommandEvent`, `SearchQueryEvent` and `SearchHelpEvent` with `checkContext('email')`; the email-validation step precedes the theme unsubscribe page. [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/plugin_extensions/emails.rst] [devdocs: https://github.com/mautic/developer-documentation-new/blob/7.3/docs/themes/getting_started.rst]
- "Sending test Emails to yourself" (added by 2026-12-04): select Emails in the listing, open **Options**, choose **Send tests to me**, confirm the destination address; one test of each goes to the User's address with sample Contact details and `[TEST]` in the subject, not counted in statistics; an Email the Role cannot view or that cannot be found is reported and the others still send; available only from the listing ([PR #16845]). Matches the code (behaviour.md B92a). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- "Contact's tracking choice" (Preference Center page): **Record when I open your emails**, Yes by default; No stops recording opens (no read, history entry, IP, device or **Opens Email** decision) while clicks and page visits are still recorded; the choice is saved only when it changes; on a merge No wins; the default Preference Center always shows it, a Landing Page needs `{trackingpreference}` (builder name **Tracking choice**, label parameter `trackingpreference['label-text']`) ([PR #18009] [PR #18006]). Matches the code (behaviour.md B67c, B59a). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/contacts/preference_center.rst] [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/configuration/variables.rst]
- Search: `is:segment` and `is:triggered` for Emails, with Type quick filters ([PR #18073]). [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/search/search_operators.rst]
- **Code differs:** the A/B testing section still says the test audience is "split evenly between variants" and that Mautic "divides the test audience evenly between all Active variants"; 7.3.0 uses each variant's Traffic Weight (behaviour.md B85a) [PR #18417]. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/channels/emails.rst]
- Not documented on the 7.3 branch: the **Track link clicks** setting [PR #17995]; the Tracking settings section documents **Track asset downloads** only. [docs: https://github.com/mautic/user-documentation/blob/7.3/docs/configuration/settings.rst]
