# Users, roles, permissions — version notes

Authoritative behaviour is 7.x (the 7.x snapshot pinned in SOURCES.md). 8.x is unreleased development.

## 1. History that explains current behaviour (5.x / 6.x)

- 5.1.0: the zxcvbn password-strength model (`PasswordStrengthEstimatorModel`) was introduced; the install docs say a complex admin password is required "from version 5.1". Before 5.1 the only rule was the 6-character minimum. [code: app/bundles/UserBundle/Model/PasswordStrengthEstimatorModel.php @7.2.1 — file first added in the commit tagged 5.1.0] [docs: https://docs.mautic.org/en/7.2/getting_started/how_to_install_mautic.html#installing-with-command-line]
- DDEV default login was `mautic` before 5.1 and `Maut1cR0cks!` since. [docs: https://docs.mautic.org/en/7.2/getting_started/how_to_install_mautic.html#install-mautic-using-ddev]
- 5.0: form login moved to a Guard authenticator, effective only after a follow-up fix. [PR #11520] [PR #12855]
- 5.0: logout runs on Symfony's `LogoutEvent` and deletes the session; before this logout was broken on 5.x. [PR #11867]
- 5.0: `AdvancedUserInterface` removed from `User` (bc-break); `User` serialises with `__serialize()`/`__unserialize()`. [PR #11056] [PR #12434]
- 5.0: without configured SAML keys each instance generates its own key and certificate in the cache folder; `saml_idp_entity_id` can use `subdomain_url`. [PR #12212] [PR #12655]
- 5.0: the password-reset response is identical for existing and unknown Users, proven by a functional test. [PR #11417]
- 5.1: the User toggle reads "Active"; the User list shows last login, status and recent activity. [PR #13503] [PR #13074]
- 5.2: an admin changing a User's email or password triggers an email to that User; full-access Roles disable the Permissions tab; Accessibility preferences on the Account page. [PR #13925] [PR #14004] [PR #13887]
- 5.2.1: SAML request-state fix for IdPs such as Entra (InResponseTo error). [PR #14367]
- 5.2.5 / 5.2.6: User edit page tolerates activity entries for changed Users; "last login" column sorts by last login. [PR #14884] [PR #14982]
- 6.0: form login, SAML, OAuth2 and plugin SSO use Symfony's authenticator system (bc-break, UPGRADE-6.0.md). [PR #14219]
- 6.0: User UI preferences are stored in the database; accent colour is a global setting; Roles and permission rows get UUIDs. [PR #14398] [PR #14637] [PR #14751]
- 6.0.3: plugin SSO authenticators (for example Auth0) log the User in again. [PR #15020]

Full PR-derived history: pr-history.md.

## 2. 7.x minors

| Version | Change | Source |
|---|---|---|
| 7.0.0 | `TimingSafeFormLoginAuthenticator` (constant-time login for unknown users) added. | [code: app/bundles/UserBundle/Security/TimingSafeFormLoginAuthenticator.php @7.2.1 — first tagged 7.0.0] |
| 7.0.0 | `project:project` permission (Projects, with `associate` = 8) added. | [code: app/bundles/ProjectBundle/Security/Permissions/ProjectPermissions.php:32-35 @7.2.1 — first tagged 7.0.0] |
| 7.0.0 | "User management" admin-menu header shown only with `user:users:view` or `user:roles:view`. | [PR #14851] |
| 7.0.0 | SAML sessions hide password fields; SAML "Unknown Response" shows a retry page; SP metadata routes match the IdP regardless of `site_url`. | [PR #15508] |
| 7.0.0 | `UserRepository::getUserList()` deduplicated and includes email; JS globals `LoginUserName`/`LoginUserId`. | [PR #15504] |
| 7.1.0 | Sortable User count on the Roles list. | [PR #15414] |
| 7.1.0 | Position limited to 191 characters by validation. | [PR #15682] |
| 7.1.0 | Contact import fails only the row whose `ownerusername` matches no active User. | [PR #15877] |
| 7.1.3 | User-bound OAuth2 bearer tokens accepted on `/api/v2` as well as `/api`. | [PR #16245] |
| 7.2.0 | User invitations (`user_invites`, `/invite/{token}`, 48 h links). | [code: app/bundles/UserBundle/Entity/UserInvite.php @7.2.1 — first tagged 7.2.0] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_users.html#inviting-a-user-by-email] |
| 7.2.0 | `lead:notes` permission; migration `Version20260501090000` copies each non-admin Role's Contact levels to Notes. | [code: app/migrations/Version20260501090000.php @7.2.1 — first tagged 7.2.0] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_roles.html#contact-permissions] |
| 7.2.0 | Role cloning ("Clone of {name}"). | [PR #15402] |
| 7.2.0 | `UserModel::checkNewPassword()`/`resetPassword()` drop the hasher argument (constructor injection, no deprecation step). | [PR #16980] [code: app/bundles/UserBundle/Model/UserModel.php:110,236 @7.x] |
| 7.2.0 | Login and security pages skip CKEditor (`includeEditor`). | [PR #16987] |
| 7.2.0 | `mautic:maintenance:cleanup --dry-run` reports the real expired-token count. | [PR #16772] |
| 7.2 | Service aliases `mautic.security.logout_handler` and `mautic.security.user_token_setter` deprecated. | [code: app/bundles/UserBundle/Config/services.php:135-138 @7.x] |
| 7.2.2 | User edit page skips recent-activity entries that no longer resolve to a User or Role. | [PR #17609] |
| 7.2.2 | The per-request timezone is also applied to local-date rendering (`DateTimeHelper::setLocalTimezone()`). | [PR #17627] [code: app/bundles/CoreBundle/EventListener/EnvironmentSubscriber.php:38-41 @7.x] |
| 7.2.3 (2026-11-25; also in 7.3.0) | User edit no longer returns 500 when recent activity has Role create/update entries (`RoleRepository::getEntitiesForRecentActivity()`). | [PR #17855] [code: app/bundles/UserBundle/Entity/RoleRepository.php:42-45 @7.x] |
| 7.2.3 (also in 7.3.0) | The `/api` access rule is anchored to the path boundary (`/api` or `/api/...` only); public paths that merely start with `/api` (for example `/api-keys`) are no longer forced through full authentication. | [PR #18058] [code: app/config/security.php:171 @7.x] |
| 7.2.3 (also in 7.3.0) | Migration `Version20211209022550` (copies `lead:leads` levels to `lead:lists` on old installs) no longer fails on the `[Role, user_count]` rows that `RoleModel::getEntities()` returns. | [PR #17274] [code: app/migrations/Version20211209022550.php:35-41 @7.x] |
| 7.2.4 (2026-12-09) | No change in users, roles, permissions or authentication. | [code: app/bundles/UserBundle/Entity/RoleRepository.php @7.2.4] |
| 7.3.0 | Core permission `core:file_manager` ("File Manager - User has access to") gates the elFinder file manager (403 without it). Migration `Version20261015121426` grants it to non-admin Roles that can create or edit Emails, Landing Pages, Assets or Dynamic Content. Also on 8.x. | [PR #17870] [code: app/bundles/CoreBundle/EventListener/ElFinderSubscriber.php:30-50 @7.x] [code: app/migrations/Version20261015121426.php:17-64 @7.x] |
| 7.3.0 | Delete-User confirmation lists the consequences (translation strings only). | [PR #17444] |
| 7.3.0 | `is:never_logged_in` search command and "Never logged in" quick filter. | [code: app/bundles/UserBundle/Entity/UserRepository.php:286-287,348 @7.x] [docs: https://docs.mautic.org/en/8.0/users_roles/managing_users.html#filtering-users-who-have-never-logged-in] |
| 7.3.0 | OpenID Connect login: `open_id` firewall, `/s/open_id/*` routes, `open_id_*` settings, `open_id_identifiers` table (migration `Version20261022064630`), OIDC identifier field on the User form, "required" mode. OIDC logins are interactive (audit row, `last_login`). `ApiUserSubscriber` priority 2048 → 2560 and explicit `provider` on firewalls. | [PR #17527] [code: app/bundles/UserBundle/Security/OIDC/OidcAuthenticator.php:24-105 @7.x] |
| 7.3.0 | OIDC registration account-takeover fix: no username/email matching of existing Users; `UserProvider::createUser()` and locked `UserRepository::saveNewUser()`; generic `identity_taken` error. | [PR #18117] |
| 7.3.0 | OIDC subject IDs case-sensitive (`utf8mb4_bin`; the migration was amended in place before 7.3.0 was tagged). | [PR #18148] |
| 7.3.0 | Changing the OIDC Client URL or Identifier field in the UI deletes all links; unchanged saves and off/on toggles keep links and settings. | [PR #18162] |
| 7.3.0 | User avatars generated locally (DiceBear "Line Face"); no Gravatar requests for Users. | [PR #17862] |
| 7.3.0 | Login, reset and register pages get a card layout with a heading and help line (markup only). | [PR #13766] |
| 7.3.0 | Password strength meter and four criteria under the password field of the User form, invite registration and reset-confirm forms; display only, the accepted passwords are unchanged. | [PR #18470] [code: app/bundles/UserBundle/Form/Type/UserType.php:138 @7.x] |
| 7.3.0 | "Restart all dismissed tips" on the account page becomes a hold-to-confirm button. | [PR #18202] [code: app/bundles/UserBundle/Resources/views/Profile/index.html.twig:90-99 @7.x] |
| 7.3.0 | Users and Roles lists get their own search placeholders ("Search users", "Search roles"). | [PR #17916] [code: app/bundles/UserBundle/Translations/en_US/messages.ini:237-238 @7.x] |

7.3.0 was tagged on 2026-12-09 and contains every 7.2.3 and 7.2.4 fix.

## 3. 8.x delta (8.x snapshot pinned in SOURCES.md)

Branch topology: 7.2.2 and the 7.x work up to mid-November 2026 are merged into 8.x, so `is:never_logged_in` and OpenID Connect (`Security/OIDC/`, the `open_id_*` settings, migration `Version20261022064630`) are on 8.x too. Releases 7.2.3, 7.2.4 and 7.3.0 are part of 8.x but not on the 8.x snapshot yet (forward merge pending; the Project Lead confirmed on 2026-12-10 that all of this work will be ported), so treat the anchored `^/api(?:/|$)` access rule [PR #18058], the User edit activity-feed fix [PR #17855] and the password strength meter [PR #18470] as 8.x behaviour. At the snapshot itself the 8.x checkout still has the `^/api` rule, still loads Roles for the activity feed with `getEntities()`, and does not render the meter yet. [code: app/bundles/UserBundle/Controller/UserController.php:359 @8.x] [code: app/bundles/UserBundle/Form/Type/UserType.php:132-142 @8.x] [PR #18036] [PR #18236] [code: app/bundles/UserBundle/Entity/UserRepository.php:273-275,335 @8.x] [code: app/bundles/UserBundle/Config/config.php:88-90 @8.x] [code: app/migrations/Version20261022064630.php @8.x] [code: app/config/security.php:177 @8.x]

| Change | What to do | Source |
|---|---|---|
| `UserEvents` class deleted. Event classes: `LoginEvent` (final), `LogoutEvent`, `PreAuthenticationEvent`, `FormAuthenticationEvent`, `AuthenticationContentEvent`, `PasswordStrengthValidateEvent`. The save/delete classes `PreSaveUserEvent`/`PostSaveUserEvent`/`PreDeleteUserEvent`/`PostDeleteUserEvent` and `PreSaveRoleEvent`/`PostSaveRoleEvent`/`PreDeleteRoleEvent`/`PostDeleteRoleEvent` existed at the previous 8.x snapshot and are removed again (next row). `USER_FORM_POST_LOCAL_PASSWORD_AUTHENTICATION` has no replacement (never dispatched). | Subscribe by event class. For code that must run on 7.x and 8.x, guard with `class_exists()` and type-hint the shared parent (`AuthenticationEvent`). | [PR #17217] [PR #17510] [PR #17623] [PR #17654] [code: app/bundles/UserBundle @8.x] |
| User and Role save/delete events are generic (since the 2026-12-09 snapshot): `UserModel` and `RoleModel` no longer override `dispatchEvent()`, and `UserEvent`, `RoleEvent` and the eight `Pre/Post{Save,Delete}{User,Role}Event` classes are deleted. Saves and deletes dispatch `Mautic\CoreBundle\Event\EntityPreSave`, `EntityPostSave`, `EntityPreDelete`, `EntityPostDelete`; the core audit-log listener and `UserProvider::saveUser()` use them. | Subscribe to the generic event and return early unless `$event->getEntity()` is a `User` or `Role`. | [PR #17824] [code: app/bundles/UserBundle/EventListener/UserSubscriber.php:23-48 @8.x] [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:145-158 @8.x] [code: UPGRADE-8.0.md:209 @8.x] [code: UPGRADE-8.0.md:566-571 @8.x] UPGRADE-8.0.md's class table lists the four Role classes and the two User delete classes but not `PreSaveUserEvent`/`PostSaveUserEvent`, which are deleted as well. [code: app/bundles/UserBundle/Event @8.x] |
| `AuthenticationEvent` becomes `abstract`. | Dispatch or type-hint `PreAuthenticationEvent` / `FormAuthenticationEvent`. | [code: app/bundles/UserBundle/Event/AuthenticationEvent.php:19 @8.x] |
| `AuthenticationEvent` setters take `bool` params. | Pass real booleans. | [devdocs: https://devdocs.mautic.org/en/8.0/plugins/update_m7_to_m8.html] |
| `AbstractPermissions::definePermissions()` removed — define levels in the constructor; the `array $params` constructor argument is deprecated (params arrive via autowired `setCoreParametersHelper()` after construction, so not inside the constructor). Permission classes are services autoconfigured with `mautic.permissions`; `PermissionsPass` removed; `CorePermissions` receives them by `AutowireIterator`. Unregistered classes still work through a deprecated fallback. | Register the class in `Config/services.php`; move level definitions to the constructor. | [PR #17079] [PR #17121] [devdocs: https://devdocs.mautic.org/en/8.0/plugins/permissions.html#registering-the-permission-class-as-a-service] |
| Native types on `AbstractPermissions`: `getPermissions(): array`, `getSynonym(): array`, `getPermissionRatio(): array`, `isGranted(array $userPermissions, $name, $level): bool`, form helpers take `array $data`. | Copy parent signatures exactly in overrides. | [devdocs: https://devdocs.mautic.org/en/8.0/plugins/update_m7_to_m8.html] |
| Service ids removed: `mautic.security`, `mautic.user.provider` (and others). | Inject `CorePermissions::class` / the provider class. | [PR #16875] [PR #17124] [PR #17134] |
| `config.php` `services` groups (including `permissions`) no longer read. | Use `Config/services.php`. | [PR #17470] [PR #17116] [PR #17117] |
| SAML bundle swapped from `javer/sp-bundle ^2.0` to `lightsaml2/sp-bundle ^5.0` + `lightsaml2/symfony-bridge ^6.0` (+ pinned `lightsaml2/lightsaml`). Behaviour intended unchanged. | Re-test IdP login, metadata and ACS on 8.x. | [PR #17370] |
| `Role::getRawPermissions(): ?array`; `oAuth2\Client::getRole(): ?Role`. | Handle `null`. | [code: app/bundles/UserBundle/Entity/Role.php @8.x] [code: app/bundles/ApiBundle/Entity/oAuth2/Client.php @8.x] |
| Symfony 8 removes `UserInterface::eraseCredentials()` (7.x already marks `User::eraseCredentials()` deprecated and empty). | Do not call or override it. | [PR #17392] [code: app/bundles/UserBundle/Entity/User.php:392-395 @7.x] |
| `AbstractSsoFormIntegration` and `AbstractSsoServiceIntegration` removed. The plugin SSO hook is unchanged: `PluginAuthenticator`/`SsoAuthenticator` dispatch `PreAuthenticationEvent`/`FormAuthenticationEvent` for integrations offering `sso_service`/`sso_form`; `AuthenticationEvent` types integrations as `UnifiedIntegrationInterface`. | A plugin still extending `AbstractIntegration` reproduces the overrides UPGRADE-8.0.md lists (features, form settings, `mautic_sso_login_check` callback URL, not saving the User's token). | [PR #18118] [code: UPGRADE-8.0.md:507 @8.x] [code: app/bundles/UserBundle/Event/AuthenticationEvent.php:7,43 @8.x] |
| User docs 8.0 for users/roles are identical to 7.2 except the "Never logged in" section; devdocs 8.0 permissions page updated as above. | — | [docs: https://docs.mautic.org/en/8.0/users_roles/managing_roles.html] [devdocs: https://devdocs.mautic.org/en/8.0/plugins/permissions.html] |

## 4. Writing code that works on 7.x and 8.x

- Define permission levels in the constructor (works on both; 7.x calls `definePermissions()` only if you override it). Register the class as a service tagged `mautic.permissions`. [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:24-27 @7.x] [devdocs: https://devdocs.mautic.org/en/8.0/plugins/permissions.html#construct]
- Add native return types to every `AbstractPermissions` override now; PHP allows a child to add a return type the parent lacks. [devdocs: https://devdocs.mautic.org/en/8.0/plugins/update_m7_to_m8.html]
- Never reference `UserEvents::*` unguarded; use `defined()` checks. [devdocs: https://devdocs.mautic.org/en/8.0/plugins/update_m7_to_m8.html]

The list of pull requests in 7.3.0: see [7.3.0-prs.md](../../mautic-upgrades-and-versions/references/7.3.0-prs.md).
