# Users, roles, permissions and authentication — behaviour specification (Mautic 7.x)

Every item is an observable rule with a source tag. "User" means a back-office account (table `users`), never a
Contact. A "Role" is a named set of permissions assigned to a User; every User has exactly one Role. "Admin" means a
User whose Role has Full System Access (`is_admin = 1`).

## Table of contents
1. Login and sessions (B1–B18)
2. Password rules, reset and change notifications (B19–B29, B143)
3. User records and CRUD (B30–B44, B145)
4. Invitations (B45–B48)
5. Profile, preferences, timezone and locale (B49–B57, B144)
6. Roles (B58–B68, B146)
7. Permission evaluation framework (B69–B90)
8. API authentication and the Users/Roles API (B91–B104)
9. Plugin, SSO and SAML authentication (B105–B115)
9a. OpenID Connect, new in 7.3.0 (B128–B142)
10. Audit log of user actions (B116–B123)
11. Defaults, fixtures and CLI acting-as-user (B124–B127)

---

## 1. Login and sessions

B1. A User logs in with either the username or the email address; the provider query matches `username = :x OR email = :x` and only published Users. [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:39-56 @7.x] [code: app/bundles/UserBundle/Tests/Security/UserLoginTest.php:30-53 @7.x]

B2. The provider lookup is result-cached for 5 minutes; saving a User or Role invalidates the cache, direct DBAL writes (for example `last_login`) do not. [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:50 @7.x] [code: app/bundles/UserBundle/Entity/Role.php:302-308 @7.x]

B3. An unpublished ("inactive") User cannot authenticate; the login page shows "Invalid login". [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:46-55 @7.x] [code: app/bundles/UserBundle/Controller/SecurityController.php:80-82 @7.x]

B4. An existing session of a User who is then unpublished ends on the next token refresh, because `refreshUser()` reloads through the same published-only query. [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:66-74 @7.x]

B5. Changing a User's password invalidates that User's other sessions on refresh: session serialisation keeps id, username, password hash and `isPublished`, and `isEqualTo` compares id, identifier and hash. [code: app/bundles/UserBundle/Entity/User.php:400-425 @7.x] [code: app/bundles/UserBundle/Entity/User.php:709-719 @7.x]

B6. The login form is CSRF-protected (`enable_csrf: true`, token id `authenticate`, field `_csrf_token`). [code: app/config/security.php:96-102 @7.x] [code: app/bundles/UserBundle/Resources/views/Security/login.html.twig:53 @7.x]

B7. Login attempts are throttled to 3 attempts per 30 minutes (Symfony `login_throttling`). Whether Symfony's default limiter also limits per IP is inferred from Symfony defaults, not Mautic code. [code: app/config/security.php:118-121 @7.x] [unverified: per-IP limit]

B8. Login timing does not reveal whether a username exists: for an unknown identifier the authenticator verifies the submitted password against a fixed bcrypt hash before rethrowing `UserNotFoundException`. [code: app/bundles/UserBundle/Security/TimingSafeFormLoginAuthenticator.php:69-84 @7.x] [code: app/bundles/UserBundle/Config/services.php:142-151 @7.x]

B9. A correct login whose presented password scores below zxcvbn 3 is rejected with `WeakPasswordException`; the login page flashes "Your password is too weak. Please reset it." and forwards to the password-reset form. [code: app/bundles/UserBundle/EventListener/PasswordSubscriber.php:28-47 @7.x] [code: app/bundles/UserBundle/Controller/SecurityController.php:75-79 @7.x] [code: app/bundles/UserBundle/Tests/EventListener/PasswordSubscriberTest.php @7.x]

B10. An empty presented password is rejected with `BadCredentialsException`. [code: app/bundles/UserBundle/EventListener/PasswordSubscriber.php:21-47 @7.x]

B11. On every interactive login Mautic writes `last_login` and `last_active` (UTC) with DBAL, stores the User id in session key `mautic.user`, and sets session `_timezone` and `_locale` from the User, falling back to `default_timezone` and `locale`. Then it dispatches `mautic.user_login`. [code: app/bundles/CoreBundle/EventListener/CoreSubscriber.php:53-95 @7.x] [code: app/bundles/UserBundle/Entity/UserRepository.php:67-76 @7.x]

B12. For Users, `last_active` is written only at login, so it always equals `last_login`; `UserRepository::setLastActive()` has no caller. [code: app/bundles/UserBundle/Entity/UserRepository.php:67-76 @7.x]

B13. After login the User is redirected to the saved `_security.main.target_path` or the dashboard; a request with `format=json` gets `{"success":true}` instead. Failure stores the exception in session and redirects to `login`. [code: app/bundles/UserBundle/Security/Authentication/AuthenticationHandler.php:22-58 @7.x]

B14. Opening the login page while already authenticated (fully or via remember-me) redirects to the dashboard. The OIDC actions (`oidcLoginAction`, `oidcCheckAction`, `oidcRequiredAction`) are exempt from this redirect since 7.3.0. [code: app/bundles/UserBundle/Controller/SecurityController.php:41-65 @7.x] [PR #17527]

B15. Remember-me uses the `_remember_me` checkbox, secret `rememberme_key` (default `%mautic.secret_key%`), lifetime `rememberme_lifetime` (default 7776000 s = 90 days), path `rememberme_path`, domain `rememberme_domain`, SameSite=Lax. [code: app/config/security.php:107-113 @7.x] [code: app/bundles/CoreBundle/Config/config.php:281-284 @7.x] [code: app/bundles/UserBundle/Resources/views/Security/login.html.twig:46-50 @7.x]

B16. `/s/*` requires `IS_AUTHENTICATED` (remember-me suffices); `/api/*` requires `IS_AUTHENTICATED_FULLY`. Since 7.2.3 the API rule is `^/api(?:/|$)`, so it covers `/api` and `/api/...` only; before that the unanchored `^/api` also caught paths such as `/api-keys`. [code: app/config/security.php:171-172 @7.x] [PR #18058]

B17. An unauthenticated request to `/s/*` is redirected to `/s/login`, or to `/saml/discovery` when env `MAUTIC_SAML_ENABLED` is true and the route is not login/login_check. [code: app/bundles/UserBundle/Security/EntryPoint/MainEntryPoint.php:21-34 @7.x]

B18. Logout dispatches `mautic.user_logout`, clears the whole session, re-adds any items listeners kept with `setPostSessionItem()`, and sets `post_logout = true`, which the login page exposes as `AuthenticationContentEvent::isLogout()`. The session idle timeout follows php.ini; Mautic sets no `cookie_lifetime`/`gc_maxlifetime`. [code: app/bundles/UserBundle/EventListener/LogoutListener.php:21-38 @7.x] [code: app/bundles/UserBundle/Event/AuthenticationContentEvent.php:19-36 @7.x] [code: app/config/config.php:89-94 @7.x]

## 2. Password rules, reset and change notifications

B19. A password must be at least 6 characters and not "weak": zxcvbn score ≥ 3, with the extra dictionary `mautic,user,lead,bundle,campaign,company`. This applies to the User form, the reset-confirm form and the legacy API. [code: app/bundles/UserBundle/Entity/User.php:260-266 @7.x] [code: app/bundles/UserBundle/Form/Type/PasswordResetConfirmType.php:60-64 @7.x] [code: app/bundles/UserBundle/Model/PasswordStrengthEstimatorModel.php:14-44 @7.x] [code: app/bundles/UserBundle/Form/Validator/Constraints/NotWeakValidator.php:19-32 @7.x]

B20. On the legacy API `aaa`, `qwerty` and `qwerty123` are rejected with 400 and `Qwertee@123` is accepted with 201. [code: app/bundles/UserBundle/Tests/Controller/Api/UserApiControllerFunctionalTest.php:130-156 @7.x]

B21. Plugins can override the strength verdict by listening to `mautic.user_password_strength_validation` and setting `$event->isValid`. There is no configuration parameter for the minimum score. [code: app/bundles/UserBundle/Model/PasswordStrengthEstimatorModel.php:40-41 @7.x] [code: app/bundles/UserBundle/Event/PasswordStrengthValidateEvent.php @7.x]

B22. Passwords are hashed with bcrypt cost 12 (prod) and md5 in the `test` environment. [code: app/config/security.php:145-153 @7.x] [code: app/config/security_test.php:14-25 @7.x]

B23. Leaving the password field empty on edit keeps the existing hash: `checkNewPassword()` returns the existing hash when nothing is submitted and throws for fewer than 6 characters when validating. [code: app/bundles/UserBundle/Model/UserModel.php:110-124 @7.x] [code: app/bundles/UserBundle/Controller/UserController.php:376-385 @7.x]

B24. Password reset request (`/passwordreset`): the identifier is matched by username or email; a token is created and emailed only if the User exists, but the same success flash appears either way and the response is padded to at least 1 s. [code: app/bundles/UserBundle/Controller/PublicController.php:44-75 @7.x] [code: app/bundles/UserBundle/Tests/Functional/Controller/PublicControllerTest.php:59-89 @7.x]

B25. The reset token is a 64-character random secret with authorizator `reset-password`; it expires after 24 hours and is one-time-only. The email links to `/passwordresetconfirm?token=…`. A DB error while saving the token becomes `PasswordResetTokenCreationFailedException` and an error flash. [code: app/bundles/UserBundle/Model/UserModel.php:247-256 @7.x] [code: app/bundles/UserBundle/Model/UserModel.php:276-304 @7.x] [code: app/bundles/UserBundle/Enum/UserTokenAuthorizator.php:9 @7.x]

B26. The reset-confirm page stores the `token` query parameter in session `resetToken`; the POST needs the identifier and the session token; a valid unexpired token is deleted on first use; unknown identifiers still get the success flash. [code: app/bundles/UserBundle/Controller/PublicController.php:93-139 @7.x] [code: app/bundles/UserBundle/Entity/UserTokenRepository.php:26-47 @7.x]

B27. Expired reset tokens are deleted by `mautic:maintenance:cleanup` (dry-run aware). [code: app/bundles/CoreBundle/EventListener/MaintenanceSubscriber.php:29-36 @7.x] [code: app/bundles/UserBundle/Entity/UserTokenRepository.php:49-64 @7.x]

B28. When someone changes another User's password in the edit form, that User gets a "password changed" email; when the email address changes, a notice goes to the old address. [code: app/bundles/UserBundle/Controller/UserController.php:386-392 @7.x] [code: app/bundles/UserBundle/Model/UserModel.php:309-342 @7.x]

B29. Mautic never emails a generated password; the translation `mautic.user.user.passwordreset.body` with `%password%` is unused. [code: app/bundles/UserBundle/Translations/en_US/messages.ini:108 @7.x] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_users.html]

B143. New in 7.3.0: the first password field of the User form, the invite registration form and the reset-confirm form carries `data-password-strength`, and the form theme renders a strength meter under it: four bar segments, a label ("Too weak", "Fair", "Good", "Strong"), a screen-reader status line and four criteria ("At least 6 characters", "One uppercase letter", "One number", "One symbol"). The script scores one point per satisfied criterion (0 or 1 point reads "Too weak"). The confirmation field has no meter. Nothing is sent to the server and no validation rule changed: B19–B21 still decide acceptance, so the meter and the zxcvbn verdict can disagree. [code: app/bundles/UserBundle/Form/Type/UserType.php:133-139 @7.x] [code: app/bundles/UserBundle/Form/Type/UserInviteRegistrationType.php:73-78 @7.x] [code: app/bundles/UserBundle/Form/Type/PasswordResetConfirmType.php:51-57 @7.x] [code: app/bundles/CoreBundle/Resources/views/Components/password-strength.html.twig:1-32 @7.x] [code: app/bundles/CoreBundle/Assets/password-strength.js:1-6,89-104 @7.x] [code: app/bundles/UserBundle/Tests/Functional/Controller/PublicControllerTest.php:49-57 @7.x] [PR #18470]

## 3. User records and CRUD

B30. Username and email must each be unique across both the `username` and the `email` columns, so a username cannot equal another User's email. [code: app/bundles/UserBundle/Entity/UserRepository.php:90-105 @7.x] [code: app/bundles/UserBundle/Entity/User.php:236,252 @7.x]

B31. Required fields: username, first name, last name, email (valid format) and role. Position is optional (max 191). Timezone and locale are not validated as required. [code: app/bundles/UserBundle/Entity/User.php:230-267 @7.x]

B32. A new User needs a password; an existing User needs one only when changing it (validation groups `CheckPasswordNotBlank` / `CheckPassword`). [code: app/bundles/UserBundle/Entity/User.php:269-285 @7.x] [code: app/bundles/UserBundle/Tests/Functional/Controller/UserControllerFunctionalTest.php:252-351 @7.x]

B33. Only published Roles are offered in the Role dropdown of the User form and invite form. The dropdown has no placeholder and is ordered by name. [code: app/bundles/UserBundle/Form/Type/UserType.php:223-241 @7.x] [code: app/bundles/UserBundle/Form/Type/UserInviteType.php:52-54 @7.x]

B34. The User edit form locks the record (checkout) while open; a locked User cannot be edited or deleted by someone else until cancel/save. [code: app/bundles/UserBundle/Controller/UserController.php:358-361,429-439,497-499 @7.x]

B35. A User cannot delete their own account (single or batch); flash `mautic.user.user.error.cannotdeleteself`. [code: app/bundles/UserBundle/Controller/UserController.php:488-516,670-675 @7.x]

B36. Deleting a User cascades its `user_tokens`. Content the User created keeps the plain `created_by` id (no FK) and `created_by_user` name. Contacts owned by the User become unowned (`owner_id` FK `SET NULL`). Audit-log rows are untouched. [code: app/bundles/UserBundle/Entity/UserToken.php:52 @7.x] [code: app/bundles/CoreBundle/Entity/FormEntity.php:146-153 @7.x] [code: app/bundles/LeadBundle/Entity/Lead.php:317-319 @7.x]

B37. When the current session is a SAML session, the password fields are removed from the User edit form and from the profile. [code: app/bundles/UserBundle/Controller/UserController.php:366-369 @7.x] [code: app/bundles/UserBundle/Controller/ProfileController.php:235-238 @7.x] [docs: https://docs.mautic.org/en/7.2/authentication/authentication.html#managing-passwords-for-saml-authenticated-users]

B38. The "contact user" action emails the target User from the current User's address and writes an audit-log entry with action `communication`. [code: app/bundles/UserBundle/Controller/UserController.php:556-601 @7.x]

B39. User list search commands: `is:admin`, `is:never_logged_in`, `is:published`/`is:unpublished`, `email:`, `name:`, `position:`, `role:`, `username:`, `ids:`. Default order is last name, first name, username. [code: app/bundles/UserBundle/Entity/UserRepository.php:261-365 @7.x] [code: app/bundles/UserBundle/Tests/Functional/Controller/UserControllerFunctionalTest.php:191-231 @7.x]

B40. User pickers (owner lists, `UserListType`) return only published Users; `getUserList` can be limited to Users whose Role has a given `bundle:level` row or is admin. [code: app/bundles/UserBundle/Entity/UserRepository.php:162-182,195-213 @7.x] [code: app/bundles/UserBundle/Form/Type/UserListType.php:52-64 @7.x]

B41. `UserModel::getSystemAdministrator()` returns the first published User of the first admin Role; other bundles use it as a default sender or owner. [code: app/bundles/UserBundle/Model/UserModel.php:159-169 @7.x]

B42. `UserModel::getEntity($id)` always attaches the Role's permission array as `activePermissions`. [code: app/bundles/UserBundle/Model/UserModel.php:138-154 @7.x]

B43. Admin status is a Role flag: `User::isAdmin()` delegates to the Role, and `getRoles()` returns `ROLE_ADMIN` or `ROLE_USER` (plus `ROLE_API` on API requests). [code: app/bundles/UserBundle/Entity/User.php:375-390,624-631 @7.x]

B44. The Users menu entries need `user:users:view`; Roles needs `user:roles:view`; the parent menu shows with either. [code: app/bundles/UserBundle/Config/config.php:6-26 @7.x]

B145. The User edit page lists the User's recent audit activity and resolves Role entries against plain `Role` entities loaded with `RoleRepository::getEntitiesForRecentActivity()`. Up to 7.2.2 it used `getEntities()`, whose rows are `[Role, user_count]`, and the page returned 500 as soon as the activity contained a Role create or update entry. Fixed in 7.2.3 and 7.3.0. [code: app/bundles/UserBundle/Controller/UserController.php:338-340 @7.x] [code: app/bundles/UserBundle/Entity/RoleRepository.php:20-45 @7.x] [code: app/bundles/UserBundle/Tests/Functional/Controller/UserControllerFunctionalTest.php:35-62 @7.x] [PR #17855]

## 4. Invitations (added in 7.2.0)

B45. Inviting needs `user:users:create`. It stores a `UserInvite` with a 16-byte hex selector, a `password_hash` of a 32-byte hex verifier and a 48-hour expiry, revokes every unused invite for the same email, and emails `/invite/{selector}.{verifier}` without queueing. [code: app/bundles/UserBundle/Model/UserModel.php:416-441,487-497 @7.x] [code: app/bundles/UserBundle/Controller/UserController.php:148 @7.x] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_users.html#inviting-a-user-by-email]

B46. An invite link is rejected (warning logged, flash `mautic.user.invite.invalid`, redirect to login) when the token format is wrong, the selector is unknown, the invite is used or expired, or the verifier does not match. [code: app/bundles/UserBundle/Model/UserModel.php:443-475 @7.x] [code: app/bundles/UserBundle/Tests/Model/UserModelTest.php:308-398 @7.x]

B47. Registration through an invite pre-fills email and Role (not editable), asks for username, first and last name, password and optional locale, refuses if a User with that email exists, and marks the invite used before saving the User. [code: app/bundles/UserBundle/Controller/PublicController.php:154-216 @7.x] [code: app/bundles/UserBundle/Tests/Functional/Controller/PublicControllerTest.php:91-126 @7.x]

B48. Deleting a Role deletes its pending invites (`user_invites.role_id` ON DELETE CASCADE). [code: app/bundles/UserBundle/Entity/UserInvite.php:38,63-65 @7.x]

## 5. Profile, preferences, timezone and locale

B49. On the profile page (`/s/account`) name, username, position and email are editable only with `user:profile:editname|editusername|editposition|editemail` (or `full`); other fields are rendered disabled and the stored values override what is submitted. Role and active status are never editable there. [code: app/bundles/UserBundle/Controller/ProfileController.php:40-152,165-168 @7.x] [code: app/bundles/UserBundle/Form/Type/UserType.php:223-243,303-312 @7.x]

B50. The profile's API-credentials tab needs `api_enabled` and `api:access:full`. [code: app/bundles/UserBundle/Controller/ProfileController.php:42-43 @7.x]

B51. The profile POST is guarded by a session flag `formProcessed` against double submission. [code: app/bundles/UserBundle/Controller/ProfileController.php:155-157,233 @7.x]

B52. Timezone precedence per request is User → system: the request listener calls `date_default_timezone_set()` with session `_timezone` or `default_timezone` (default `UTC`), and since 7.2.2 also `DateTimeHelper::setLocalTimezone()` with the same value, so dates rendered "local" follow the session timezone after it changes. [code: app/bundles/CoreBundle/EventListener/EnvironmentSubscriber.php:31-42 @7.x] [PR #17627] [code: app/bundles/CoreBundle/Config/config.php:286 @7.x]

B53. Locale precedence is User → system `locale` (default `en_US`); the Twig language helper also prefers the User locale. [code: app/bundles/CoreBundle/EventListener/EnvironmentSubscriber.php:47-63 @7.x] [code: app/bundles/CoreBundle/Twig/Extension/LanguageExtension.php:52-53 @7.x]

B54. Saving the profile resets session `_timezone` and `_locale` at once; an admin editing another User's timezone/locale takes effect for that User at their next login. [code: app/bundles/UserBundle/Controller/ProfileController.php:198-209 @7.x] [code: app/bundles/CoreBundle/EventListener/CoreSubscriber.php:66-84 @7.x]

B55. Choosing a locale whose language pack is missing triggers a download on save; on failure the User's locale is reset to `null` (system default) with a flash. [code: app/bundles/UserBundle/Controller/ProfileController.php:173-196 @7.x] [code: app/bundles/UserBundle/Controller/UserController.php:280-296,395-417 @7.x]

B56. UI preferences (`theme`, `reduce_transparency`, `reduce_motion`, `contrast_borders`, `enable_underlines`) are stored per User in the serialized `preferences` column; dismissed onboarding elements are not — they live in browser `localStorage['dismissedElements']`. [code: app/bundles/UserBundle/Form/Type/UserPreferencesType.php @7.x] [code: app/bundles/UserBundle/Model/UserModel.php:376-401 @7.x] [code: app/bundles/CoreBundle/Assets/js/1.core.js:132-149 @7.x]

B57. The User `signature` defaults to the translated default signature with `|FROM_NAME|`; when an email is sent as the Contact owner ("Mailer is owner"), `{signature}` is the owner's signature with `|FROM_NAME|` → "First Last" and `|USER_<COLUMN>|` → that User column. Signature HTML is purified on input. [code: app/bundles/UserBundle/Form/Type/UserType.php:55,201-221 @7.x] [code: app/bundles/EmailBundle/Helper/FromEmailHelper.php:115-137 @7.x] [code: app/bundles/EmailBundle/EventListener/BuilderSubscriber.php:213-222 @7.x]

B144. New in 7.3.0: "Restart all dismissed tips" on the account page is a hold-to-confirm button. A short click does nothing; pressing and holding (mouse, or Space/Enter with the keyboard) until the ring completes runs `resetDismissedElements` and shows "Tips restarted". Before 7.3.0 a single click ran it. [code: app/bundles/UserBundle/Resources/views/Profile/index.html.twig:90-99 @7.x] [code: app/bundles/UserBundle/Translations/en_US/messages.ini:151-152 @7.x] [PR #18202]

## 6. Roles

B58. A Role with Full System Access (`is_admin = 1`) stores no `permissions` rows; the raw array is still saved in `readable_permissions`. Admin Users pass every permission check. [code: app/bundles/UserBundle/Model/RoleModel.php:77-93 @7.x] [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:220-222 @7.x] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_roles.html#full-system-access]

B59. Saving an existing Role deletes all its permission rows and recreates them from the submitted raw array, then invalidates the `Role` and `User` result caches. [code: app/bundles/UserBundle/Model/RoleModel.php:56-70 @7.x] [code: app/bundles/UserBundle/Entity/PermissionRepository.php:18-27 @7.x] [code: app/bundles/UserBundle/Entity/Role.php:302-308 @7.x]

B60. The raw permission array is keyed `bundle:name => [level, …]`, for example `['lead:leads' => ['full'], 'user:profile' => ['editname']]`. This is also the `rawPermissions` format of the Roles API. [code: app/bundles/UserBundle/DataFixtures/ORM/LoadRoleData.php:42-46 @7.x] [code: app/bundles/UserBundle/Controller/Api/RoleApiController.php:60-65 @7.x]

B61. An unknown level in the raw array throws `InvalidArgumentException("<perm> does not exist for <bundle>:<name>")` at save. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:149-171 @7.x]

B62. Implied levels are added to the stored bits at save but are not added to `readable_permissions`, so API consumers reading `rawPermissions` do not see them (see B79). [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:214-255 @7.x] [code: app/bundles/UserBundle/Model/RoleModel.php:92 @7.x]

B63. A Role that still has Users cannot be deleted (single or batch); flash "%name% cannot be deleted because it still has users assigned to it". The `users.role_id` FK has no ON DELETE. Deleting an empty Role cascades its permission rows and invites. [code: app/bundles/UserBundle/Model/RoleModel.php:98-110 @7.x] [code: app/bundles/UserBundle/Controller/RoleController.php:547-552,590-603 @7.x] [code: app/bundles/UserBundle/Entity/User.php:197-201 @7.x]

B64. Cloning a Role opens the form pre-filled with "Clone of %name%", the description, the admin flag and the raw permissions; nothing is stored until saved. Cloning needs `user:roles:create` and `user:roles:view`. [code: app/bundles/UserBundle/Model/RoleModel.php:134-145 @7.x] [code: app/bundles/UserBundle/Controller/RoleController.php:20-26,213-341 @7.x] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_roles.html#cloning-a-role]

B65. In the Role form, ticking `full` unticks the other levels of that permission and ticking any other level unticks `full`; each tab shows `granted / total`, where `full` counts as all other levels. With Full System Access = Yes the matrix is hidden. [code: app/bundles/UserBundle/Assets/js/user.js:79-147 @7.x] [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:262-294 @7.x] [code: app/bundles/UserBundle/Resources/views/Role/form.html.twig:47-99 @7.x]

B66. The Role list shows a per-Role User count, sortable as `user_count`. [code: app/bundles/UserBundle/Entity/RoleRepository.php:20-35 @7.x] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_roles.html#sorting-roles-by-the-number-of-users]

B67. Role search commands: `is:admin`, `name:`. [code: app/bundles/UserBundle/Entity/RoleRepository.php:107-139,185-193 @7.x]

B68. On upgrade to 7.2.0, migration `Version20260501090000` gives every non-admin Role that has `lead:leads` levels but no `lead:notes` entry a mapped `lead:notes` set, so Notes access matches Contact access. [code: app/migrations/Version20260501090000.php @7.x] [docs: https://docs.mautic.org/en/7.2/users_roles/managing_roles.html#contact-permissions]

B146. New in 7.3.0: the file manager (elFinder, opened from the text editor's image and file browser, the builders' media manager and the "Upload" button for MMS media on a Text Message) needs the Core permission "File Manager - User has access to" (`core:file_manager`, a single `full` level, bit 1024). Every request to an elFinder controller (`/elfinder`, `/efconnect`, `/elfinder.main.js`) from a User without it gets HTTP 403; admins pass as usual. Before 7.3.0 any logged-in User could open it. On upgrade, migration `Version20261015121426` grants `core:file_manager:full` to every non-admin Role that has `create`, `editown`, `editother` or `full` on Emails, Landing Pages, Assets or Dynamic Content, and leaves other Roles without it. Roles created after the upgrade must be given it by hand. It writes through the ORM in `postUp()` and returns early under `--dry-run`. The same permission and migration are on 8.x. [code: app/bundles/CoreBundle/Security/Permissions/SystemPermissions.php:13-29 @7.x] [code: app/bundles/CoreBundle/EventListener/ElFinderSubscriber.php:30-50 @7.x] [code: app/migrations/Version20261015121426.php:17-64 @7.x] [code: app/bundles/CoreBundle/Assets/js/11.editor.js:8,412 @7.x] [code: app/bundles/CoreBundle/Assets/js/4.builder.js:63-68 @7.x] [code: app/bundles/SmsBundle/Resources/views/Sms/form.html.twig:39 @7.x] [code: app/bundles/CoreBundle/Translations/en_US/messages.ini:733 @7.x] [code: app/bundles/CoreBundle/Tests/Functional/Controller/ElFinderControllerTest.php:23-56 @7.x] [PR #17870]

## 7. Permission evaluation framework

B69. A permission string is `bundle:name:level` (for example `lead:leads:viewother`). `isGranted()` accepts 3 or 4 colon parts but only uses the first three; any other count throws `PermissionBadFormatException` (code 403). `bundle` is the permission class's `getName()`, not the Symfony bundle name. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:215-218,227-245 @7.x] [code: app/bundles/CoreBundle/Security/Exception/PermissionException.php:9 @7.x]

B70. Admin bypass: for an admin User every well-formed string is granted without consulting permission classes, even for levels that do not exist. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:220-222 @7.x]

B71. For non-admins, an unsupported `name:level` throws `PermissionNotFoundException` unless `$allowUnknown = true`, which returns false. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:227-235 @7.x]

B72. A non-admin with no stored row for the bundle is denied every permission of that bundle. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:241-243 @7.x]

B73. Grant test: if the permission name has a `full` level and the stored bits include the `full` bit, every level is granted; otherwise the result is `(levelBit & storedBits) != 0`. `full` is a superset flag, not the OR of the other bits. [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:190-207 @7.x]

B74. Bit values. Standard set: view 4, edit 16, create 32, delete 128, publish 512 (optional), full 1024. Extended set: viewown 2, viewother 4, editown 8, editother 16, create 32, deleteown 64, deleteother 128, publishown 256, publishother 512 (publish optional), full 1024. Manage set: manage 1024. A Role's stored `bitwise` is the sum of the ticked bits. [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:334-352,408-419,455-477 @7.x] [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:149-169 @7.x]

B75. Synonyms: on an extended permission, asking for `view`/`edit`/`delete`/`publish` tests `viewown`/`editown`/`deleteown`/`publishown`; on a standard permission, asking for `viewown` or `viewother` tests `view` (same for edit/delete/publish). [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:144-181 @7.x]

B76. Consequence of B75: `user:users` and `user:roles` are standard, so there is no "own users only" level — `user:users:edit` lets a User edit any User, including admins. [code: app/bundles/UserBundle/Security/Permissions/UserPermissions.php:26-27 @7.x] [code: app/bundles/UserBundle/Controller/UserController.php:131-132,320 @7.x]

B77. Own/other resolution for a record (`hasEntityAccess(own, other, ownerId)`): guest → false; owner id 0 or null → the "other" permission decides; owner is the current User → the "own" permission decides; any other owner → the "other" permission decides. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:335-379 @7.x]

B78. Publish access (`hasPublishAccessForEntity`): a new record needs the own-publish permission; an existing record compares the current User with `getPermissionUser()` if defined, else `getCreatedBy()`. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:300-326 @7.x]

B79. Implied levels added at Role save (`analyzePermissions`): edit*/publish* ⇒ viewother + viewown; delete* ⇒ editother + viewother + viewown; viewother, editown, deleteown, publishown, create ⇒ viewown; any view level ⇒ `categories:view` when the class defines `categories`. Only levels the permission supports are added. [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:214-255 @7.x]

B80. `LeadPermissions` adds `lead:leads:viewown` when Segments, Notes or Custom Fields access is granted and Contacts view access is not already complete. [code: app/bundles/LeadBundle/Security/Permissions/LeadPermissions.php:88-101 @7.x]

B81. A permission class may return `true` from `analyzePermissions()` to request a second pass after every class has been analysed. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:137-146 @7.x]

B82. `isGranted()` with an array: `MATCH_ALL` (default) needs every string granted; `MATCH_ONE` needs one; `RETURN_ARRAY` returns a map; any other mode throws `PermissionNotFoundException`. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:252-263 @7.x] [devdocs: https://devdocs.mautic.org/en/7.2/plugins/permissions.html#using-permissions]

B83. Results are memoised per permission string for the life of the `CorePermissions` service, regardless of the `$userEntity` argument; `reset()` does not clear them. Checking a second User's permission in the same request returns the first User's result. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:39-42,210-213,249 @7.x]

B84. A permission class implementing `VirtualPermissions` is answered by `isVirtuallyGranted()` before any stored bits are examined. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:239-240 @7.x] [code: app/bundles/CoreBundle/Tests/Functional/Security/Permissions/CorePermissionsTest.php:27-40 @7.x]

B85. `checkPermissionExists()` accepts exactly 3 parts and never throws for unknown bundles. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:287-293 @7.x]

B86. `definePermissions()` runs every time the class is fetched and only when `isEnabled()` is true; disabled classes (for example Marketplace when disabled) disappear from the Role form, and stored bits for missing permissions are dropped when the form is rebuilt. [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:100-102 @7.x] [code: app/bundles/CoreBundle/Security/Permissions/AbstractPermissions.php:63-66,101-134 @7.x]

B87. Permission classes are found by the `mautic.permissions` service tag or, deprecated, by scanning `Security/Permissions/*Permissions.php` in every core bundle and plugin. [code: app/bundles/CoreBundle/DependencyInjection/Compiler/PermissionsPass.php:12-20 @7.x] [code: app/bundles/CoreBundle/DependencyInjection/Builder/Metadata/PermissionClassMetadata.php:20-51 @7.x] [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:446-462,482-495 @7.x]

B88. The guest User returned by `UserHelper::getUser()` when no one is logged in has no permissions and `isAdmin()` false; anonymous access is denied by the "no bundle row" branch. [code: app/bundles/CoreBundle/Helper/UserHelper.php:20-38 @7.x] [code: app/bundles/CoreBundle/Security/Permissions/CorePermissions.php:236-243 @7.x]

B89. Configuration and System Info are admin-only (not permission-based). [code: app/bundles/ConfigBundle/Controller/ConfigController.php:41,207,242 @7.x] [code: app/bundles/ConfigBundle/Controller/SysinfoController.php:23 @7.x]

B90. The audit-log stats table (`/api/stats/audit_log`) and the audit-log report are admin-only; the report excludes the `config` object because it may contain passwords. [code: app/bundles/CoreBundle/EventListener/CommonStatsSubscriber.php:60-97 @7.x] [code: app/bundles/CoreBundle/EventListener/ReportSubscriber.php:84,179-183 @7.x]

## 8. API authentication and the Users/Roles API

B91. On the `api` firewall OAuth2 bearer, HTTP Basic and plugin authenticators all resolve to the same `User` entity, and the token's User gets `activePermissions` attached. API permissions are therefore the User's Role permissions. Both API firewalls name `user_provider` explicitly since 7.3.0, and `ApiUserSubscriber` runs on `CheckPassportEvent` at priority 2560 so its user loader is set before Symfony's per-firewall `UserProviderListener` (2048); a bearer token with no User leaves the token User unchanged. [code: app/config/security.php:62-79 @7.x] [code: app/bundles/UserBundle/EventListener/ApiUserSubscriber.php:93-112 @7.x] [PR #17527] [code: app/bundles/UserBundle/Security/Authentication/Token/Permissions/TokenPermissions.php:30-63 @7.x]

B92. OAuth2 client-credentials tokens (no User) get a pseudo-User whose Role is the API client's Role, named `"<client name> [<client id>]"`; `MAUTIC_AUDITLOG_USER` is defined with that name so audit rows and `created_by_user` show the client. [code: app/bundles/UserBundle/Security/Authentication/Token/Permissions/TokenPermissions.php:68-95 @7.x] [code: app/bundles/UserBundle/EventListener/ApiUserSubscriber.php:50-71 @7.x]

B93. Weak-password rejection also applies to HTTP Basic API logins and returns 401. [code: app/bundles/UserBundle/Tests/Controller/Api/UserApiControllerFunctionalTest.php:109-128 @7.x]

B94. Legacy Users API: `GET /api/users`, `GET /api/users/{id}`, `POST /api/users/new`, `POST /api/users/batch/new`, `PUT|PATCH /api/users/{id}/edit`, `PUT|PATCH /api/users/batch/edit`, `DELETE /api/users/{id}/delete`, `DELETE /api/users/batch/delete`. Roles have the same set on `/api/roles`. [code: app/bundles/UserBundle/Config/config.php:78-104 @7.x] [code: app/bundles/CoreBundle/EventListener/CoreSubscriber.php:123-200 @7.x]

B95. `GET /api/users/self` returns the authenticated User (unwrapped, with Role and `rawPermissions`). [code: app/bundles/UserBundle/Controller/Api/UserApiController.php:64-70 @7.x] [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/users.html#get-current-user]

B96. `POST /api/users/{id}/permissioncheck` with `permissions` (string or array) returns a map evaluated for that User (admin bypass applies). [code: app/bundles/UserBundle/Controller/Api/UserApiController.php:173-193 @7.x] [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/users.html#verify-user-permissions]

B97. `GET /api/users/list/roles` needs `user:users:create` or `user:users:edit`. [code: app/bundles/UserBundle/Controller/Api/UserApiController.php:198-217 @7.x]

B98. `POST /api/users/new` needs `user:users:create`; edits need `user:users:edit`; `PUT` on a missing id also needs `create`. [code: app/bundles/UserBundle/Controller/Api/UserApiController.php:79,106-112 @7.x]

B99. On an existing User the legacy API silently ignores password changes (`plainPassword` dropped) and username changes (dropped on PATCH, replaced with the stored value on PUT); PUT also preserves the Role. [code: app/bundles/UserBundle/Controller/Api/UserApiController.php:122-139 @7.x]

B100. Validation failures (missing fields, weak password, duplicate username) return 400; permission failures 403; unknown id 404. [devdocs: https://devdocs.mautic.org/en/7.2/rest_api/users.html#common-error-responses] [code: app/bundles/UserBundle/Tests/Controller/Api/UserApiControllerFunctionalTest.php:130-156 @7.x]

B101. `POST /api/roles/new` accepts `rawPermissions` in the B60 format and converts it with `setRolePermissions`. [code: app/bundles/UserBundle/Controller/Api/RoleApiController.php:60-65 @7.x]

B102. API Platform v2: `/api/v2/users`, `/api/v2/roles`, `/api/v2/permissions`. Collection GET needs `…:viewown`, POST needs `…:create`, item GET/PUT/PATCH/DELETE use `viewown`/`editown`/`editother`/`deleteown` evaluated against the object. [code: app/bundles/UserBundle/Entity/User.php:28-46 @7.x] [code: app/bundles/UserBundle/Entity/Role.php:26-44 @7.x]

B103. API Platform `POST /api/v2/users` hashes `plainPassword` in `UserProcessor`; `password` is never in the read group. [code: app/bundles/UserBundle/ApiPlatform/UserProcessor.php:23-32 @7.x] [code: app/bundles/UserBundle/Entity/User.php:54-149 @7.x]

B104. The API Platform voter maps any `…own`/`…other` attribute with an object subject onto `hasEntityAccess`, resolving the owner via `getPermissionUser()` → `getCreatedBy()` → `getOwner()`; `mautic.api_platform_permission_context` can rewrite the permission or subject first. [code: app/bundles/ApiBundle/Security/Voter/ApiPermissionVoter.php:30-60,93-115 @7.x]

## 9. Plugin, SSO and SAML authentication

B105. A login POST that includes an `integration` field is handled by `SsoAuthenticator` (runs before form login) which dispatches `mautic.user_form_authentication`; listeners may call `setIsAuthenticated()` (optionally creating the User) or `setIsFailedAuthentication()` with a message to block local password login. [code: app/bundles/UserBundle/Security/Authenticator/SsoAuthenticator.php:71-164 @7.x] [code: app/bundles/UserBundle/Event/AuthenticationEvent.php:150-230 @7.x]

B106. Requests on the `sso_login`, `api` and `v2api` firewalls run `PluginAuthenticator`, which dispatches `mautic.user_pre_authentication` unless a bearer token is present. With no listener result on the API firewalls it returns `null` so the next authenticator runs. [code: app/bundles/UserBundle/Security/Authenticator/PluginAuthenticator.php:48-52,66-79,112-120,189-200 @7.x] [code: app/config/security.php:32-38,62-79 @7.x]

B107. `/s/sso_login/{integration}` is public; the login check sets `isLoginCheck()` on the event, and an empty JSON response is returned if nothing authenticated. The login page lists `sso_service` integrations as links. [code: app/bundles/UserBundle/Security/Authenticator/PluginAuthenticator.php:69-78,106-109 @7.x] [code: app/bundles/UserBundle/Controller/SecurityController.php:96-97,116-128 @7.x]

B108. Users created by SSO plugins (`UserProvider::saveUser`) are first resolved against existing Users by username or email; they must have role, username, email, first and last name; a missing password gets a random one; `USER_PRE_SAVE`/`USER_POST_SAVE` always fire. Since 7.3.0 `UserProvider::createUser()` applies the same checks without the username/email lookup and inserts through `UserRepository::saveNewUser()`, which locks matching rows in a transaction and throws `identity_taken` on any username/email collision (used by OIDC registration). [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:90-159 @7.x] [code: app/bundles/UserBundle/Entity/UserRepository.php:23-51 @7.x] [PR #18117]

B109. SAML is "enabled" when `saml_idp_metadata` (base64 IdP XML) is non-empty. [code: app/bundles/UserBundle/Security/SAML/Helper.php:18-27 @7.x] [docs: https://docs.mautic.org/en/7.2/authentication/authentication.html#turning-on-saml]

B110. A SAML assertion is mapped to a User (email as username unless a username attribute is configured). A matching User (by username or email) is logged in; otherwise a User is created with `saml_idp_default_role`, or login fails "User does not exist." when no default Role is set. [code: app/bundles/UserBundle/Security/SAML/User/UserMapper.php:38-59 @7.x] [code: app/bundles/UserBundle/Security/SAML/User/UserCreator.php:34-67 @7.x] [docs: https://docs.mautic.org/en/7.2/configuration/settings.html#saml-sso-settings]

B111. The SP endpoints are `/saml/metadata.xml`, `/saml/discovery`, `/s/saml/login` and ACS `/s/saml/login_check`. [code: app/bundles/UserBundle/Config/config.php:28-143 @7.x] [docs: https://docs.mautic.org/en/7.2/authentication/authentication.html#configuring-the-idp]

B112. SAML request state lives in the cache for 2 minutes; `/saml/login_retry` invalidates the session and offers a retry link when SAML is enabled, else redirects to login. [code: app/bundles/UserBundle/Security/SAML/Store/Request/RequestStateStore.php:23-34 @7.x] [code: app/bundles/UserBundle/Controller/SecurityController.php:131-151 @7.x] [docs: https://docs.mautic.org/en/7.2/authentication/authentication.html#recovering-from-a-login-error]

B113. With an own certificate configured, AuthnRequests and assertions are signed and encrypted; without one a self-signed dummy cert is generated in `cache_path` and nothing is signed. [code: app/bundles/UserBundle/Security/SAML/Store/TrustOptionsStore.php:39-54 @7.x] [code: app/bundles/UserBundle/Security/SAML/Store/CredentialsStore.php:36-87 @7.x]

B114. Uploaded IdP metadata is validated as XML and the cert/key pair validated on config save; a blank key password keeps the stored one. [code: app/bundles/UserBundle/EventListener/ConfigSubscriber.php:110,122-148 @7.x]

B115. When env `MAUTIC_SAML_ENABLED` is not true, `SAMLSubscriber` is removed from the container; when present it redirects any `/saml/*` or `lightsaml*` route to `login`. `/s/login` stays reachable directly. [code: app/bundles/UserBundle/EventListener/SAMLSubscriber.php:31-48 @7.x] [code: app/bundles/UserBundle/DependencyInjection/MauticUserExtension.php:23-26 @7.x] [docs: https://docs.mautic.org/en/7.2/authentication/authentication.html#logging-in]

## 9a. OpenID Connect (new in 7.3.0)

Added by [PR #17527] with follow-up fixes [PR #18117], [PR #18148] and [PR #18162]; all four shipped in 7.3.0 (tagged 2026-12-09). None of it is in 7.2.x.

B128. Settings (Configuration → User/Authentication Settings, above SAML): `open_id_is_enabled` (0), `open_id_is_required` (0), `open_id_is_user_registration_allowed` (0), `open_id_registered_user_role` (2), `open_id_client_id`, `open_id_client_secret`, `open_id_client_url` (all `''`) and `open_id_mapping_field` (`sub`). The other fields are disabled while Enable is No; Client URL, Client ID, Identifier field and Is required are required when enabled, and Role for new users when registration is allowed. [code: app/bundles/UserBundle/Config/config.php:156-164 @7.x] [code: app/bundles/UserBundle/Form/Type/ConfigType.php:195-345 @7.x]

B129. The client secret is never shown again: the field renders a `*` placeholder and an empty submission keeps the stored secret. [code: app/bundles/UserBundle/Form/Type/ConfigType.php:331-356 @7.x]

B130. Saving with OIDC enabled fetches the provider's `authorization_endpoint` from its discovery document; if that fails the save is refused with "OpenID Connect test connection failed. Please check your settings." Client ID, secret and redirect URL are not verified by this check. [code: app/bundles/UserBundle/EventListener/ConfigSubscriber.php:84-105 @7.x] [code: app/bundles/UserBundle/Security/OIDC/Client/OpenIDConnectBridge.php:89-104 @7.x] [docs: github.com/mautic/user-documentation/blob/7.3/docs/authentication/authentication.rst]

B131. Routes: `/s/open_id/login` (starts the flow, clearing previous OIDC state/nonce/code-verifier session keys), `/s/open_id/login_check` (callback; a direct GET without `code` and `state` is a 404) and `/s/open_id/required`. They sit on their own `open_id` firewall (shared `mautic` context) and are `PUBLIC_ACCESS`. With OIDC disabled every `/s/open_id/*` request redirects to `/s/login`. [code: app/bundles/UserBundle/Config/config.php:130-142 @7.x] [code: app/config/security.php:22-31,168-169 @7.x] [code: app/bundles/UserBundle/Controller/SecurityController.php:153-215 @7.x] [code: app/bundles/UserBundle/EventListener/OidcRequestSubscriber.php:56-65 @7.x]

B132. `OidcAuthenticator` handles the callback only when OIDC is enabled, the route is `mautic_oidc_check` or `mautic_oidc_login`, and both `code` and `state` are present. Success redirects to the dashboard; failure flashes the error and redirects to `/s/login`. It is an interactive authenticator, so an OIDC login writes `last_login`, session timezone/locale and the `user/security/login` audit row like a password login (B11, B116). [code: app/bundles/UserBundle/Security/OIDC/OidcAuthenticator.php:36-104 @7.x]

B133. Scopes requested are `openid`, `email`, `profile` (listeners of `RegisterScopesEvent` can add more). Claims read: `email`, `preferred_username`, `given_name`, `family_name` and the identifier claim; ID-token values win over userinfo values except where the token value is null. A missing identifier claim fails the login with "invalid mapping field". [code: app/bundles/UserBundle/EventListener/OidcScopesSubscriber.php:19-22 @7.x] [code: app/bundles/UserBundle/Security/OIDC/Factory/UserCredentialsFactory.php:24-61 @7.x]

B134. Resolution order on callback: (1) a User already linked to the subject logs in; if someone else is logged in and the subject belongs to another User, login fails "open_id_taken"; (2) otherwise, if a User is logged in (for example on the required page), the subject is linked to that User; (3) otherwise a new User is created and linked. [code: app/bundles/UserBundle/Security/OIDC/UserProvider.php:40-61 @7.x] [code: app/bundles/UserBundle/Security/OIDC/User/Linker.php:20-49 @7.x]

B135. Registration (step 3) fails with distinct messages when registration is off, the configured Role does not exist, the provider sends no email, or the email equals any existing User's email or username ("identity already taken"). The username is `preferred_username` unless it is empty or equals an existing username or email, then the email; first/last name fall back to the username. New Users are published, get a random password, and are inserted with `createUser()` (no "username OR email" lookup, row-locked against concurrent registrations). Before [PR #18117] a crafted `preferred_username` or email could make registration return and link an existing victim account. [code: app/bundles/UserBundle/Security/OIDC/User/UserFactory.php:24-70 @7.x] [code: app/bundles/UserBundle/Security/Provider/UserProvider.php:104-159 @7.x] [code: app/bundles/UserBundle/Entity/UserRepository.php:23-51 @7.x] [PR #18117]

B136. Links live in `open_id_identifiers` (`user_id` primary key with ON DELETE CASCADE, `subject_id` unique, collation `utf8mb4_bin`): one subject per User and one User per subject. Subject IDs compare case-sensitively; a database match that is not byte-identical is rejected. [code: app/bundles/UserBundle/Entity/OidcSubjectId.php:12-37 @7.x] [code: app/migrations/Version20261022064630.php:25-33 @7.x] [code: app/bundles/UserBundle/Security/OIDC/User/Linker.php:20-33 @7.x] [PR #18148]

B137. With OIDC enabled the User edit form shows an "OpenID Connect identifier" field: entering a value links the User (an identifier linked elsewhere is a field error and the User is not saved); clearing it unlinks. Unlinking does not end an active session. [code: app/bundles/UserBundle/Form/Type/UserType.php:245-300 @7.x] [code: app/bundles/UserBundle/Security/OIDC/User/Linker.php:51-77 @7.x] [docs: github.com/mautic/user-documentation/blob/7.3/docs/authentication/authentication.rst]

B138. Login page: with OIDC enabled a "Sign In with OpenID Connect" block follows the username/password form; with OIDC also required a notice precedes it. The password form stays usable. [code: app/bundles/UserBundle/Resources/views/Security/login.html.twig:24-26,79-81 @7.x] [code: app/bundles/UserBundle/EventListener/OidcTemplateSubscriber.php:26-34 @7.x]

B139. With `open_id_is_required`, any `main`-firewall request by a User whose token did not come from the `open_id` firewall redirects to `/s/open_id/required`, which offers Link Account / re-authenticate and Log out. An OIDC-authenticated User visiting `/s/login` or `/s/open_id/*` is redirected to the dashboard. A `PluginToken` flagged `isSupportUser` bypasses all these redirects; core never sets the flag (`AuthenticationEvent::setIsSupportUser()` exists for plugins). [code: app/bundles/UserBundle/EventListener/OidcRequestSubscriber.php:36-146 @7.x] [code: app/bundles/UserBundle/Security/Authentication/Token/PluginToken.php:24,53-56 @7.x] [code: app/bundles/UserBundle/Event/AuthenticationEvent.php:176-187 @7.x]

B140. Saving the settings with a changed Identifier field, or a Client URL that differs after trimming whitespace and trailing slashes and lower-casing scheme and host, deletes every row of `open_id_identifiers`. An unchanged save, or switching OIDC off and on, keeps them: empty Role/Client URL/Client ID/Identifier values (disabled fields are not submitted) are dropped so stored values survive. Edits to `config/local.php` never delete links. [code: app/bundles/UserBundle/EventListener/ConfigSubscriber.php:21-26,68-81,157-187 @7.x] [PR #18162]

B141. Before [PR #18162] (merged before 7.3.0 was tagged, so no release has this bug) every save read the old identifier field from the wrong key and deleted all links, and switching OIDC off blanked the provider settings. [PR #18162]

B142. User avatars (User list, profile menu, account page, global User search) are generated locally from the `dicebear/styles` "Line Face" style, seeded with `site_url` + User id, and returned as a data URI; nothing is requested from Gravatar for Users. If the style cannot load the default avatar is used. The Contact Gravatar setting does not apply to Users. New in 7.3.0. [code: app/bundles/UserBundle/Twig/Extension/AvatarExtension.php:35-77 @7.x] [PR #17862]

## 10. Audit log of user actions

B116. Every interactive login writes an audit row: bundle `user`, object `security`, action `login`, with username and IP. [code: app/bundles/UserBundle/EventListener/SecuritySubscriber.php:28-43 @7.x]

B117. User create/update/delete write rows with bundle `user`, object `user`, and the changed fields; Role changes on a User are logged as `"Name (id)"`. [code: app/bundles/UserBundle/EventListener/UserSubscriber.php:34-66 @7.x] [code: app/bundles/UserBundle/Entity/User.php:316-334 @7.x]

B118. Role create/update/delete write rows with object `role`; the change log includes `rawPermissions` diffs. [code: app/bundles/UserBundle/EventListener/UserSubscriber.php:71-102 @7.x] [code: app/bundles/UserBundle/Entity/Role.php:262-266 @7.x]

B119. Logout, failed logins and password resets are not audit-logged (no listener writes them). [code: app/bundles/UserBundle/EventListener/SecuritySubscriber.php:28-43 @7.x] [code: app/bundles/UserBundle/EventListener/LogoutListener.php:25-32 @7.x]

B120. Audit rows written under an OAuth2 client-credentials token carry the client name (B92). [code: app/bundles/UserBundle/Security/Authentication/Token/Permissions/TokenPermissions.php:68-95 @7.x]

B121. `mautic:maintenance:cleanup` purges `audit_log` rows older than `--days-old` in batches of 10,000 and writes its own row `core/maintenance/cleanup` by user `system` (id 0). [code: app/bundles/CoreBundle/EventListener/MaintenanceSubscriber.php:29-81 @7.x] [code: app/bundles/CoreBundle/Command/CleanupMaintenanceCommand.php:160-179 @7.x]

B122. `mautic:anonymize:ip` (requires `anonymize_ip`) anonymises IPs in `audit_log` as well as `ip_addresses`. [code: app/bundles/CoreBundle/Command/AnonymizeIpCommand.php:37-43 @7.x]

B123. The `recent.activity` dashboard widget reads the audit log. [code: app/bundles/CoreBundle/EventListener/DashboardSubscriber.php:52-106 @7.x]

## 11. Defaults, fixtures and CLI acting-as-user

B124. The installer creates the Role "Administrators" (`is_admin = 1`) and the admin User as id 1 from the install form. [code: app/bundles/InstallBundle/InstallFixtures/ORM/RoleData.php:24-38 @7.x] [code: app/bundles/InstallBundle/Install/InstallService.php:415-460 @7.x]

B125. Dev/test fixtures add Users `admin` and `sales` (password `Maut1cR0cks!`) and a "Sales Team" Role with `user:profile:editname` and `lead:leads:full`. [code: app/bundles/UserBundle/DataFixtures/ORM/LoadRoleData.php @7.x] [code: app/bundles/UserBundle/DataFixtures/ORM/LoadUserData.php @7.x]

B126. CLI or background code that must act as a User calls `UserTokenSetter::setUser($id)`; otherwise `UserHelper::getUser()` returns a guest with no permissions. [code: app/bundles/UserBundle/Security/UserTokenSetter.php:18-25 @7.x] [code: app/bundles/CoreBundle/Helper/UserHelper.php:20-38 @7.x]

B127. There is no two-factor authentication in core; `AuthenticationEvent::setIsFailedAuthentication()` is the hook a 2FA plugin would use. There are no `mautic:user:*` console commands. [code: app/bundles/UserBundle/Event/AuthenticationEvent.php:189-199 @7.x]
