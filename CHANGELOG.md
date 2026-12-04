# Changelog

Notable changes to zs-identity. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning follows
[SemVer](https://semver.org/). On release, `## Unreleased` is renamed to
`## <version> - <date>`.

## 1.8.1 - 2026-12-04

### Changed
- `UserAccountService#findAllById` takes accounts that are in the second-level
  cache from there and queries only the rest, in one statement. Before, every
  new set of ids was a statement of its own, though each account was cached; an
  application whose page parts ask for different accounts saved three
  statements per page. Without a second-level cache it stays the one query.
  The result now follows the order of the ids asked for, without duplicates.
- Spring Boot 4.1.2 -> 4.1.3, Vaadin 25.3.5 -> 25.3.7.

### Build
- Gradle wrapper 9.9.3. Spring Boot 4.2.0 and Karibu Testing 2.8.0 wait for a
  release of their own.

## 1.8.0 - 2026-11-19

### Added
- `UserAccountDto.lastLoginAt()`: the last successful sign-in, `null` for an
  account that never signed in. The building block recorded it all along but
  kept it inside; an administrator's list of accounts had to read the table
  for it. The shape without it stays as a constructor.

### Changed
- Vaadin 25.3.4 -> 25.3.5.

### Build
- **Dependencies updated**: Gradle wrapper 9.9.1, Error Prone 2.53.0, NullAway
  0.14.4, Sonar plugin 7.6.0. In the workflow action-junit-report 6.7.1,
  action-gh-release 3.0.4 and setup-gradle 6.4.1 (CodeQL). The OpenRewrite
  plugin stays on 7.39.0 for the reason given under 1.5.1 (rechecked
  2026-11-19).
- The integration tests run against PostgreSQL 18.7 instead of 17.11; the
  schema uses nothing specific to either version.
- Sonar findings closed: the mail health component keeps its last probe in an
  `AtomicReference`, three loops became streams, a constant in `AccountSearch`
  no longer shadows a record component. The dynamic SQL in `AccountSearch`
  (only the validated collation name) and the size of `IdentityBeans` (the
  explicit wiring) are documented exceptions in the Sonar configuration.
- Tests for what a CRAP and PIT run found unchecked: the scoped role queries,
  `lockedAt` and `localeOr` of `UserAccountDto`, starting an impersonation
  without a signed-in account, and GitHub's address list behind a user-info
  address with a trailing slash or none at all.

## 1.7.1 - 2026-11-05

### Fixed
- Parallel sign-ins of one account no longer end in an error page. A phone
  waking up sends several requests at once, each signs in again through
  remember-me, and `LoginRecorder` wrote the sign-in time with the optimistic
  lock alone, so all but the first failed with
  `ObjectOptimisticLockingFailureException`. It now locks the row like the
  count of failed sign-ins. `LoginRecorderIT` shows it. Reported from `orgaapp`
  production, four times in two weeks.

## 1.7.0 - 2026-11-05

### Added
- Accounts can come from Hibernate's second-level and query cache: `UserAccount`
  (with its role assignments), `RoleAssignment` and `Role` (with its
  authorities) are `@Cacheable`, and `UserAccountService#findById` and
  `#findAllById` run cacheable queries. Without a cache in the application
  nothing changes. `SecondLevelCacheIT` shows a repeated lookup without a
  statement and changes through the building block visible at once. Reported
  from `orgaapp`, whose overall overview loaded the same accounts 16 times.

## 1.6.1 - 2026-11-02

### Fixed
- `IdentityMailHealthIndicator.DEGRADED` no longer carries a description. Spring
  Boot prints it in the health response for every caller, so an open endpoint
  told the public that the mail server was the problem. The status stays; the
  reason remains in the details for authorized callers.

## 1.6.0 - 2026-11-02

### Added
- Optional health component `mail` (`zs.identity.mail-health.enabled`, off by
  default): a dead mail server reports `DEGRADED` instead of `DOWN`, and a health
  request never logs in at the mail server. Nothing changes without the setting.
- `MailDeliveryListener` hears of each delivery of the default transport, and an
  application's own transport may call it as well.

## 1.5.1 - 2026-10-31

### Changed
- Vaadin 25.3.0 -> 25.3.4.
- Spring Boot 4.1.1 -> 4.1.2 (Spring Security 7.1.2).
- `PasskeyAuthentication.equals` no longer repeats the principal comparison
  of its base class, which never decided anything.
- `RegistrationView.submit` and `ExternalIdentityClaims.accountName` are split
  up; their behaviour is unchanged.

### Security
- Spring Boot 4.1.2 raises what `identity-vaadin` pulls in past published
  advisories: Tomcat 11.0.24 -> 11.0.27 (GHSA-f525-44xv-f2qj,
  GHSA-9xv2-5v5q-p794, GHSA-gcx9-497g-6cp6, GHSA-h3x4-894j-xpx5) and Jackson
  3.1.5 -> 3.1.7 (GHSA-cxp5-3px4-pw24, GHSA-wv8q-qhhj-9h54,
  GHSA-gx83-3vf8-gh7j, GHSA-q4xh-88c3-wmh7, GHSA-wjgm-6hv5-3cvf).

### Build
- **Dependencies updated**: SpotBugs plugin 6.5.13 (SpotBugs 4.10.5), NullAway
  plugin 3.3.0, NullAway 0.14.3, Error Prone 2.51.0, Error Prone plugin 5.2.0,
  JaCoCo 0.8.16, ben-manes 0.67.0, Gradle wrapper 9.8.2, PostgreSQL test image
  17.11. In the workflow gradle/actions 6.4.1 (fixes GHSA-chpw-2mqm-95cc in
  `dependency-submission`, which this build does not use) and
  action-junit-report 6.6.2. The OpenRewrite plugin stays on 7.39.0 and the
  recipe BOM on 3.37.0: their successors still point at a rewrite-bom 8.91.0
  that is not in Maven Central (as of 2026-10-31).
- `dependencyUpdates` no longer reads `Task.project` at execution time, which
  Gradle 10 turns into an error.
- Tests for what had none: the `default` methods of `RegistrationService`,
  `PasskeyAuthentication` and `AbstractAuthEntity` equality, conflicting role
  catalogs, registration without address confirmation, invitations meeting an
  existing link, and the move of installations stopped at 1.1, 1.2 and 1.4.

## 1.5.0 - 2026-10-02

### Added
- **Registration only with an invitation code**:
  `zs.identity.registration-mode` (`OPEN` | `CODE` | `CLOSED`, enum
  `RegistrationMode`). With `CODE` the application decides which codes are
  valid through a `RegistrationGate` bean (`boolean admits(String code)`);
  without one the application does not start. The registration view asks for
  the code first and takes it from `/register?code=...`
  (`IdentityRoutes.CODE_PARAMETER`); an unknown code is marked on its field
  (`INVITATION_CODE_INVALID`, `INVITATION_CODE_REQUIRED`) before any account
  exists, and it is checked before the address. New on
  `RegistrationService`: `registrationMode()` and
  `register(email, password, name, locale, code)`, both `default` methods.
  Invitations need no code in any mode.
- **`AccountRegistered(userId, email, code)`**, published once per
  self-registration when the account first becomes usable: the confirmed
  address, or right away without verification; a password reset through the
  mailed link, a provider vouching for the address and an administrator
  enabling the account count as well. `code` is the admitted invitation code,
  `null` without one. Until then the code waits on the account (migration
  `V1_9`: `auth_user.registration_pending`, `auth_user.registration_code`);
  it is forgotten once handed over. Registrations still waiting for their
  confirmation when `V1_9` runs publish nothing.
- **Acting as a managed account**: `ImpersonationService` (`start`, `stop`,
  `current`, `currentImpersonator`, `verify`) switches the session of an
  administrator to a managed account and back; the application decides who
  may through an `ImpersonationPolicy` bean (without one nobody may). Only
  managed accounts qualify, never oneself, never nested. The impersonation
  ends at the next check once the account is claimed, deleted or disabled or
  the policy says no; the shipped views check on every navigation
  (`ImpersonationGuard`). Meanwhile the password, passkey and linked-provider
  views are locked, and `changePassword`, `requirePasswordChange`,
  `deleteAccount`, `inviteToClaim`, deleting a passkey and unlinking a
  provider are turned down for the account (`IMPERSONATION_RESTRICTED`); no
  passkey and no provider link can come about. The principal is an
  `ImpersonatedUser` (an `IdentityUserDetails` with the target's id and
  roles, username `managed:<id>`). Events `ImpersonationStarted` and
  `ImpersonationEnded`.

### Changed
- Registering with an address an invitation was sent to answers
  `INVITATION_PENDING` instead of `EMAIL_ALREADY_REGISTERED`; still no second
  account.
- `oauth2.create-accounts`, when not set, creates accounts only with
  `registration-mode: OPEN`: a provider brings no invitation code.
- Releases go to Maven Central and are released there by the pipeline
  (`publishAndReleaseToMavenCentral`); no click in the Central Portal any
  more.

## 1.4.1 - 2026-10-01

### Fixed
- Loading one account fetched its roles one by one (N+1): `findById`,
  `rolesOf`, `scopesOf` and every change that answers with a
  `UserAccountDto` (`grantRole`, `revokeRole`, ...) ran one
  `select ... from identity.auth_role where id=?` per role, and an
  application asking for the current account on every request paid that on
  every page. They load the account with its roles in one statement now.
  Every other path -- the account behind a token or a passkey handle, an
  application's own access to the entities -- fetches the missing roles,
  their authorities and the assignments in one batch each instead of one
  statement per row (`@BatchSize`).

## 1.4.0 - 2026-09-30

### Added
- `AccountQuery.pending` with `withPending(Boolean)`: `true` finds the accounts
  somebody is still waiting for -- invitation open **or** confirmation
  outstanding --, `false` everything else, `null` lifts the restriction. It is
  the one OR in the query; towards the other fields it combines with AND like
  any of them. An application no longer has to ask twice and hand the united
  ids in through `userIds`. The component is appended to the record and the
  seven-argument constructor of 1.3.0 stays, so existing callers compile
  unchanged.

### Changed
- Vaadin 25.2.8 -> 25.3.0.

## 1.3.0 - 2026-09-30

### Added
- **Paged account search**: `UserAccountService#search(AccountQuery, offset,
  limit)` returns an `AccountPage(items, total)`, `count(AccountQuery)` the
  number of matches -- search, filters, sorting and counting in the database
  instead of `findAll()` and work in the application. `AccountQuery` (all
  fields optional, combined with AND): `text` (part of display name, first
  name, last name or email, ignoring case, `%` and `_` literal), `managed`,
  `invitationOpen`, `awaitingConfirmation`, `roleCode` (global roles only),
  `userIds` (**empty means nobody**, not everybody) and `excludeUserIds`,
  for filters that live in the application's own database. The order is
  fixed: last name, first name, id, with the display name standing in for a
  missing name part. The roles come with a second statement over the ids of
  the page, so the number of statements does not grow with the page and
  Hibernate never cuts a page in memory. Like `findAll()`, it checks no role
  and hands out email addresses. `findAll()` is unchanged. Both new methods
  are `default` methods that throw for a custom `UserAccountService`, as
  `changeLocale` does.
- `zs.identity.search.collation` (`SearchSettings`): the PostgreSQL collation
  the search sorts and compares names with. Defaults to `C` (byte order, where
  `Ärztin` sorts behind `Zander`); applications with German names set
  `de-DE-x-icu`. Blank means the collation of the database. The name is
  checked (`[A-Za-z0-9_.@-]+`) because it goes into the statement.
- `IdentityUsers.current(AuthenticationContext)` in `identity-vaadin`: the
  signed-in `IdentityUserDetails`, or empty when nobody is signed in or the
  principal is a foreign one (HTTP Basic, actuator). Vaadin's
  `getAuthenticatedUser(IdentityUserDetails.class)` throws a
  `ClassCastException` there instead of answering empty; use this helper
  in application views.

### Fixed
- `ChangePasswordView`, `PasskeyView` and `LinkedAccountsView` failed for a
  principal that is not an `IdentityUserDetails`; they use `IdentityUsers` now.
- A locked account answered a sign-in with the English "Bad credentials" while
  a wrong password got the translated text, so the two differed in any other
  locale. Both come from the same message source now.

## 1.2.0 - 2026-09-26
**Sign-in through external identity providers** implemented

### Added
- **Sign-in through external identity providers** (#1): Google, GitHub, a
  company's Keycloak or Entra ID, next to the password or instead of it. Off
  by default; an application takes
  `spring-boot-starter-security-oauth2-client`, adds
  `http.with(IdentityOAuth2Configurer.oauth2Login(), ..)` and sets
  `zs.identity.oauth2.enabled=true`. The providers stay Spring Boot's
  `spring.security.oauth2.client.*`; `zs.identity.oauth2.*` holds
  `registrations`, `create-accounts` (defaults to
  `self-registration-enabled`) and `link-by-email` (on).
  - Identities are linked by the provider's subject in the new table
    `identity.auth_external_identity` (migration V1_8), never by address.
    On the first sign-in only an address the provider vouches for counts
    (`email_verified`; GitHub's verified primary address from
    `/user/emails`): it joins an existing account, redeems an open
    invitation, or creates an account without a password.
  - Joining an account whose address was never confirmed drops the password
    set at its registration, and voids its open links: someone may have
    registered with another person's address to wait for them. Published as
    `PasswordChanged`.
  - Invitations can be redeemed through a provider; the account never needs
    a password. The token waits in the HTTP session during the round trip,
    never in the address, so that a link with somebody else's invitation
    cannot tie a stranger's identity to that account.
  - The session holds Spring's `OAuth2AuthenticationToken` with an
    `ExternalSignInUser` as principal, which is an `IdentityUserDetails`.
    A sign-in through a provider records the time and lifts a temporary
    lock, like a passkey.
  - `ExternalIdentityService` (list, unlink -- never the last way in),
    `ExternalProviders` (what the sign-in page offers), events
    `ExternalIdentityLinked` / `ExternalIdentityUnlinked` (an unlink discards
    the remember-me tokens). A bean of `ExternalClaimsReader` adapts a
    provider that answers differently.
  - Views: a button per provider on the sign-in page and on the invitation
    view, the reason a provider sign-in was turned down, and the new view
    `IdentityRoutes.LINKED_ACCOUNTS` to link and unlink providers.
- `UserAccountDto.hasPassword()`; the constructor without it stays.

### Changed
- **Accounts without a password are regular ones.** `IdentityUserDetailsService`
  hands out every claimed account, with `getPassword()` `null` for one that
  signs in through a provider only; `IdentityUserDetails` is no longer final
  and takes a `null` password. The password form of the building block turns
  such an account down like an unknown address, in the same time.
  `UserAccount#isClaimed()` counts linked identities; `UserAccountDto.claimed()`
  follows.
- `UserAccountService#requirePasswordChange` refuses an account without a
  password (`ACCOUNT_WITHOUT_PASSWORD`).
- `LoginView` and `ClaimAccountView` take `ExternalProviders` in their
  Spring constructor; the constructors without it stay.

## 1.1.0 - 2026-09-25
**Protection against password guessing** implemented

### Added
- **Protection against password guessing** (#2), on by default
  (`zs.identity.login-protection.*`). Three wrong passwords in a row lock the
  account for 15 minutes, every further lock twice as long up to 24 hours;
  from the first failure each sign-in waits before its password is checked
  (1 s doubling up to 8 s), per sign-in name and per client address, in
  memory and bounded, with a cap on how many may wait at once. Unknown
  address, locked account and wrong password give the same answer after the
  same time. A lock is never permanent: it runs out, and "forgot password",
  any new password, `UserAccountService#unlock(userId)` and a passkey
  sign-in lift it. A locked account may still sign in with a passkey, and
  failed passkey sign-ins are not counted.
  - The building block now declares an `AuthenticationProvider` bean that
    wraps Spring's `DaoAuthenticationProvider`; it steps back when the
    application declares one of its own.
  - `UserAccountDto.lockedUntil()` and `lockedAt(now)`; the constructor
    without it stays.
  - `AccountTemporarilyLocked` event and a WARN log line per lock. Not part
    of the sealed `IdentityAccountEvent`, so exhaustive switches keep
    compiling and remember-me tokens stay.
  - Lock notice mail (`IdentityMailType.ACCOUNT_TEMPORARILY_LOCKED`,
    `IdentityMailSender#sendAccountTemporarilyLocked`, a `default` method
    that sends nothing in an application's own sender).
  - Migration `V1_7` adds `failed_login_count`, `last_failed_login_at` and
    `locked_until` to `auth_user`.

### Changed
- The sign-in page's error text mentions the temporary lock and the way out
  through "Forgot your password?".

## 1.0.0 - 2026-09-25

The first release on **Maven Central** (`de.zettsystems:identity-core`,
`de.zettsystems:identity-vaadin`), and the point from which SemVer is a
promise: the public API -- the services, the records in `values`, the
properties under `zs.identity`, the routes and CSS hooks -- only breaks with a
major version. Upgrading from 0.14.x needs no change in an application.

### Changed
- **Published to Maven Central.** No extra repository and no credentials are
  needed any more; `mavenCentral()` is enough. The build publishes through
  `com.vanniktech.maven.publish`: the POM carries a readable name per module,
  a description, the licence, the developer, SCM and the issue tracker, and
  every release artefact is signed. GitHub Packages keeps receiving each
  release alongside, so an application can switch over at its own pace.
  - Release artefacts on GitHub Packages carry `.asc` signatures from now on.
- **A fresh database takes one baseline script instead of six**
  (`B1_6__identity_schema.sql`, commented in English). Existing installations
  never run it and keep applying the `V` scripts above their version, which
  therefore stay in the artefact; a test checks that the baseline and the
  chain produce the same schema. From here on the scripts are only ever
  added to, never merged again.

### Security
- **The passkey sign-in follows only a same-origin target after sign-in.**
  The page to go to comes from the server's answer; the script now ignores
  anything outside the current origin and goes to the context path instead.
  Spring's saved request is always one of ours, so nothing changes in normal
  use -- it closes the door an open redirect would come through (found by
  SonarQube Cloud, `jssecurity:S6105`).
- The passkey scripts reject with `Error` objects instead of bare strings.
  The view reads the code inside the message as before, so an application
  sees no difference.

## 0.14.1 - 2026-09-25

### Fixed
- **The footer links on the sign-in page look like links, not like grey
  boxes.** `LUMO_TERTIARY_INLINE` does not take the surface off a button in
  Vaadin 25; it comes from the custom properties `--vaadin-button-background`,
  `--vaadin-button-border-color`, `--vaadin-button-padding` and
  `--vaadin-button-height`, which the links now set (transparent, `0`,
  `auto`). Seen independently in two applications. This removes a decoration
  and chooses no colour: size and colour stay with the application through
  `identity-view__footer-link`.
- **No stray `·` at the end of a line on a narrow screen.** The separator
  between the footer links stayed behind once the second link wrapped (around
  390 px). It is gone; the gap of the row separates the links at any width.
  The CSS hook `identity-view__footer-separator` goes with it -- a rule that
  targeted it now matches nothing, which is harmless.

## 0.14.0 - 2026-09-22

### Changed
- **The sign-in page has a ranking instead of four equally loud elements.**
  Asked for by `terminplanung-halle` after a look at the installed PWA on a
  phone: under the submit button stood "Forgot password?" (a text link from
  Vaadin's form), "Sign in with passkey" (borderless), "No account yet?" and
  "Didn't get the mail?" (both full-width boxes) -- three shapes, one heap.
  Now: the submit button stays primary; "No account yet?" keeps its frame and
  the full width, because it is the one thing that carries someone without an
  account; "Forgot password?" and "Didn't get the mail?" move together into a
  small, quiet footer, side by side with a separator, wrapping on a narrow
  screen. **Not** behind a disclosure -- they are the ways out, rarely wanted
  and then wanted at once.
  - **This changes the look of every application's sign-in page**, not only
    the one that asked. It is a change of default on purpose: four boxes of
    equal weight are poor regardless of the application, and a setting for
    "which layout" would be the start of a collection the building block does
    not want.
  - The footer links are still buttons -- the shape Vaadin's own `LoginForm`
    uses for "Forgot password?" -- and carry
    `identity-view__footer-link`. They are the one exception to "every button
    fills the column"; the rule in `IdentityViewLayoutTest` now names it.
  - New CSS hooks: `identity-view__footer`, `identity-view__footer-link`,
    `identity-view__footer-separator`. The element ids of the two links
    changed from `...-button` to `...-link`.

### Added
- **`zs.identity.passkeys.login-button`** (default `true`) takes the button
  "Sign in with passkey" off the sign-in page for an application that finds
  the offer in the username field enough. The offer stays -- that is the
  point of switching the button off.
  - Deliberately a setting, not something worked out in the browser. Hiding
    the button wherever `isConditionalMediationAvailable()` is true was
    considered and rejected: that a browser *can* do conditional mediation
    says nothing about whether this person has a passkey here or whether the
    list turns it up, the offer only appears once the field is touched, and a
    button that comes and goes is one nobody can be told to press.
  - `PasskeySettings` gained the flag as its last component; the
    four-argument shape stays as a constructor, so an application that builds
    the record by hand goes on compiling. That second constructor is also why
    the canonical one now carries `@ConstructorBinding` -- with more than one,
    Spring cannot tell which one binds, and the whole `zs.identity` tree fails
    to bind at startup. `IdentityPropertiesTest` pins both down.

## 0.13.0 - 2026-09-22

### Added
- **The sign-in page offers the passkey by itself** (WebAuthn conditional
  mediation). Asked for by `terminplanung-halle` on the day passkeys went
  live there: three steps -- open, tap "Sign in with passkey", choose, then
  the fingerprint -- felt sluggish next to what other apps do. Now the
  browser shows what it has for this domain right in the username field, and
  whoever has a passkey is one touch away. Nothing to configure, and nothing
  changes on the server: same endpoints, same filter chain, same ceremony --
  only the browser's part of it is different.
  - **It offers, it does not ask.** Deliberately not the ceremony on page
    load: that would push a system prompt at everyone who opens the page,
    including whoever wants the password or is only passing through. So every
    outcome in which nobody took the offer up ends quietly -- no browser
    support, no conditional mediation, no passkey on the device, the offer
    ignored, the password chosen instead. Only a passkey the person really
    picked can still report a failure, and then with the same text as before.
  - **The button stays.** It is the way in for an older browser, for one
    without conditional mediation, and for anyone whose passkey the offer does
    not turn up. Pressing it ends a waiting offer first: a browser turns down a
    second `navigator.credentials.get` while one is pending, so without that
    the button would fail for exactly the people who need it.
  - Reaching the username field needs no trickery: `vaadin-login-form` renders
    its form into its own light DOM, and `autocomplete` is delegated to the
    native input, so the field can be told it takes passkeys without touching
    a shadow root (checked against `@vaadin/login` 25.2.6).

## 0.12.1 - 2026-09-22

### Fixed
- **Registering a passkey failed in every Vaadin application**, and said
  nothing while doing it. `POST /webauthn/register/options` answered `400`
  with an empty body and no log line, so the browser never got as far as
  asking the authenticator: the person saw "the passkey could not be set up"
  and nothing else. Found by `terminplanung-halle` on 2026-09-22, its first
  production run with passkeys switched on; passkeys are off there again
  until this is released.
  - The cause is a gap in Spring Security. Three of the four WebAuthn filters
    can be told which `SecurityContextHolderStrategy` to read;
    `PublicKeyCredentialCreationOptionsFilter` takes the static one in its
    constructor and has no setter for it -- not in 7.1.1 and not on its main
    branch. Vaadin replaces the strategy from a `SmartInitializingSingleton`,
    which runs *after* the filter chain has been built, and its
    `VaadinAwareSecurityContextHolderStrategy` keeps the context in a
    `ThreadLocal` of its own. The filter was left reading a strategy nobody
    writes to, found no authentication, and failed its own `authenticated()`
    check -- which answers `400`, not `401`, and logs nothing.
  - `IdentityPasskeyConfigurer` now builds that one filter while the strategy
    it should read is the one `SecurityContextHolder` hands out, and puts the
    previous one back. `IdentityPasskeyConfigurerReplacedStrategyIT` holds it
    down: the chain of `IdentityPasskeyConfigurerIT` with a strategy bean of
    the application's, which is the one thing no test here had ever done --
    without it every filter shares the one static strategy and the two cannot
    be told apart.
- **A turned-down WebAuthn request kept its status to itself.** Both browser
  scripts rejected with a bare `failed`, so the status of the request -- the
  only thing there is to go on when the endpoints answer with an empty body
  -- was gone before it reached the server. They now append it (`failed HTTP
  400`), the views log it, and the text on the screen is the one it always
  was: the code is still read out of the message.

## 0.12.0 - 2026-09-21

### Added
- **Events for four things that happen to an account**, and with them the end
  of a remember-me cookie that outlives the password it was issued under.
  Asked for by `terminplanung-halle`, which keeps its members signed in for 30
  days: whoever loses a phone changes their password and expects that phone to
  be out -- but until now the building block kept a password change to itself,
  and the cookie on the lost device stayed valid, because a cookie never asks
  for a password.
  - **`IdentityAccountEvent`** (sealed) with `PasswordChanged`, `EmailChanged`,
    `AccountLocked` and `AccountDeleted` in
    `de.zettsystems.identity.values`. Published inside the transaction that
    makes the change; an application listens with
    `@TransactionalEventListener` if it must not act on a change that is rolled
    back, and with `@EventListener` if it only wants to be told. Useful well
    beyond remember-me: push subscriptions, sessions in a `SessionRegistry`,
    caches per account.
  - **`RememberMeTokenCleaner`**: the building block cleans up by itself.
    Wherever a password is set (`UserAccountService#changePassword`,
    `PasswordResetService#resetPassword`, a redeemed invitation), an account is
    locked (`setEnabled(id, false)`) or deleted, or an address is put on an
    account, the `PersistentTokenRepository` of the application loses the
    tokens of that account -- all devices, `AFTER_COMMIT`. An application with
    "keep me signed in" needs no line for it; one without such a bean notices
    nothing; `zs.identity.remember-me-cleanup.enabled=false` switches it off
    for an application that would rather act on the events itself. The session
    of whoever makes the change stays -- it hangs off the HTTP session, not off
    the cookie.

## 0.11.0 - 2026-09-21

### Added
- **Sign-in with passkeys** (WebAuthn: Face ID, Touch ID, the device lock),
  as an option per person next to the password, never instead of it. Asked
  for by `terminplanung-halle`, whose members use the application as an
  installed PWA on the phone. Off by default: a passkey is bound to the
  domain it was created on, so an application switches it on per environment
  under `zs.identity.passkeys.*` (`enabled`, `rp-id`, `rp-name`,
  `allowed-origins`) once its domain is settled.
  - **`IdentityPasskeyConfigurer.passkeys()`** for the security filter chain:
    `http.with(IdentityPasskeyConfigurer.passkeys(), Customizer.withDefaults())`.
    Opens Spring Security's WebAuthn endpoints -- signing in to everyone,
    registering only to a *fresh* sign-in (`fullyAuthenticated()`, which a
    remember-me session does not satisfy) -- and wires the sign-in filter
    with what Spring's own `http.webAuthn(..)` leaves out: the application's
    `RememberMeServices` (a passkey sign-in sets the remember-me cookie like
    the form login), the session strategy, the shared `AuthenticationManager`
    (so the `LoginRecorder` sees the sign-in), and JSON answers for a page
    that calls the endpoints through `fetch`. Does nothing while
    `zs.identity.passkeys.enabled` is `false`. The access rules take effect
    where the `with(..)` call sits: before an `anyRequest()` of the
    application's own, anywhere in relation to a Vaadin configurer.
  - **`PasskeyAuthentication`**: the session token after a passkey sign-in,
    with the account's `UserDetails` as principal -- the same
    `IdentityUserDetails` a password sign-in leaves, so that guards, views
    and applications see no difference. Spring's own token would carry the
    WebAuthn user entity instead. A disabled account fails with
    `DisabledException`, and the sign-in page says so.
  - **Persistence in the `identity` schema** (V1_6): table `auth_passkey`,
    hanging off `auth_user` with `ON DELETE CASCADE`, so `deleteAccount(..)`
    takes the passkeys along; column `auth_user.passkey_user_handle` for the
    opaque id WebAuthn knows the account by. The building block's own JPA
    stores stand in for Spring's `JdbcUserCredentialRepository` and
    `JdbcPublicKeyCredentialUserEntityRepository`; both are beans under
    `@ConditionalOnMissingBean`.
  - **`PasskeyService`** (`findAllOf`, `countFor`, `hasPasskey`,
    `accountsWithPasskeys`, `delete`) with **`PasskeyDto`** (`id`, `label`,
    `createdAt`, `lastUsedAt`), for settings pages and member lists. Deleting
    checks the owner.
  - `identity-vaadin`: a button **"Sign in with passkey"** on the sign-in
    page (`login-passkey-button`), shown only when passkeys are on, and the
    view **`PasskeyView`** under `IdentityRoutes.PASSKEYS` (`passkeys`) to
    add, list and remove passkeys -- for signed-in accounts, linked from an
    application's settings. The one view of the building block that lives
    inside the application's `@Layout`. A remember-me session sees the list
    but is sent to sign in with the password before it may add one. Element
    ids for end-to-end tests: `passkeys-register-button`,
    `passkeys-sign-in-again-button`, `passkeys-delete-button-<id>`,
    `passkeys-list`, `passkeys-empty`. The browser side runs through two
    small scripts via `executeJs`, no frontend build involved.
  - `IdentityPaths.PASSKEYS` and the four endpoint constants
    (`PASSKEY_AUTHENTICATION_OPTIONS`, `PASSKEY_LOGIN`,
    `PASSKEY_REGISTRATION_OPTIONS`, `PASSKEY_REGISTRATION`);
    `IdentityMessageKeys.PASSKEY_NOT_FOUND`; texts in both languages.
- `spring-security-webauthn` hangs `compileOnly` off `identity-core`, like
  the mail library: an application that offers passkeys takes it itself,
  every other one stays without webauthn4j. `IdentityBeansPasskeyTest` holds
  that with a `FilteredClassLoader`.

### Changed
- `IdentityProperties` gains a last component `passkeys`. The shape up to
  0.10.x stays as a constructor, as does the shape before 0.8.0;
  `withPasskeys(..)` next to the other `with` methods.

## 0.10.0 - 2026-09-18

### Added
- **`UserAccountDto.claimed()`**: whether the account belongs to a person who
  can sign in with it -- registered, or an invitation redeemed. `false` for
  managed accounts and for invitations still open, so an application can
  offer "invite again" only where `resendInvitation(..)` will not refuse
  with `ACCOUNT_ALREADY_CLAIMED`. Deliberately not "has a password": with
  sign-in through external providers (issue #1) there will be claimed
  accounts without one. Asked for by `terminplanung-halle`.

  The record gains a last component. The shape up to 0.9.x (nine
  components, ending in `locale`) stays as a constructor and derives
  `claimed` from the address, so records built by hand keep compiling.

## 0.9.1 - 2026-09-18

### Added
- **A head above the forms: `IdentityViewHeader`** (`identity-vaadin`). An
  application provides a bean with `Component create(String viewName)` and
  every shipped view places the component as its first element above the
  form -- a club's logo, say; on the sign-in page inside the centred column,
  so that it shares the column's width with the form. The building block
  gives it the full column width and the class `identity-view__header`, and
  nothing else: no colours, no sizes, no markup of its own. Without the bean
  nothing changes. `viewName` is the identifier already used in the CSS
  class (`login`, `claim-account`, ...), so the head may differ per view. A
  bean rather than a `logo-url` property, because a logo per tenant stays
  possible and the building block need not know how images are served.
  Asked for by `tennistournament`, whose old sign-in page showed the club's
  logo.

## 0.9.0 - 2026-09-18

### Added
- **A seam for delivery alone: `IdentityMailTransport`.** Until now an
  application that wanted to send the building block's mails through a mail
  account of its own choosing had to replace the whole `IdentityMailSender`
  -- and with it rebuild every text. Now the building block renders subject,
  text and HTML part itself (language of the account, link, validity, HTML
  escaping) into the new record **`IdentityMail`** (`type`, `to`, `subject`,
  `text`, `html`) and hands it to the transport together with the
  `UserAccountDto`. An application implements `send(mail, user)`, reads what
  it needs about the account from its own tables and picks server and sender
  address -- one SMTP account per club, another per tournament, with a
  sender the relay accepts. **`IdentityMailType`** (`EMAIL_VERIFICATION`,
  `PASSWORD_RESET`, `INVITATION`) is part of the record so that a transport
  can route by it. Found while embedding into `tennistournament`.

  The defaults are unchanged in behaviour: `JavaMailSender` with the sender
  from `zs.identity.from-address`/`from-name` (`JavaMailFactory.transport`),
  or the log (`IdentityMailFactory.logOnlyTransport`). A failure in a
  transport is caught by the sender and logged, so a registration never rolls
  back over a mail. An application's own `IdentityMailSender` bean keeps
  working as before; the log fallback is not created next to it.

### Changed
- `IdentityMailFactory.logOnly()` now takes `(IdentityProperties,
  IdentityMessages)`: the log fallback renders the real texts too, so the
  link in the log is the one the mail would carry. `JavaMailFactory.javaMail(..)`
  is unchanged.

## 0.8.0 - 2026-09-18

> 0.8.0: the building block's tables move to a schema of their own. One
> restart does the move; what an application has to change is listed below.

### Changed
- **Own database schema `identity`, own Flyway history.** Until now the
  building block's migrations were appended to the application's Flyway run
  and shared its history under a reserved version space (V1_x here, V2_x
  upwards in the application). That broke the moment an application drew a
  baseline over its own history: with a `B20` in the application, V1_1 to V1_5
  are `BELOW_BASELINE` and never run -- on a fresh database as on an existing
  one, `out-of-order` or not (found while embedding into `tennistournament`,
  spike on 2026-09-18). Two independently growing products cannot share one
  linear version line.

  Now `IdentityMigrations` runs the scripts under `classpath:db/identity`
  itself: schema `identity`, history `identity.flyway_schema_history`,
  **before** the application's Flyway and against the same data source. The
  hook is still a `FlywayConfigurationCustomizer`, so the application does
  nothing for it. Entities are mapped with `schema = IdentitySchema.NAME`.

  **What changes for an application:**
  - `spring.flyway.out-of-order: true` is no longer needed; remove it.
  - The database user must be allowed to create a schema (the owner of the
    database is).
  - Own migrations may reference `identity.auth_user` -- for a foreign key, or
    to copy existing accounts over -- because the identity schema is always
    migrated first.
  - An application that runs Flyway by hand sets
    `zs.identity.migrations.enabled: false` and calls
    `IdentityMigrations#migrate(dataSource)` itself; the bean is
    `@ConditionalOnMissingBean` and can be replaced.
  - An application that still lists `classpath:db/identity` in
    `spring.flyway.locations` may leave it: the customizer strips it.

  **Existing installations** (layout before 0.8.0: tables in the
  application's schema, versions 1.1 to 1.5 in its history) are moved
  **once, at the first start**: `ALTER TABLE ... SET SCHEMA identity` for the
  five tables and four sequences (data, indexes and foreign keys from
  application tables stay intact), our rows leave the application's history
  (its validation would otherwise stop on "applied migration not resolved
  locally"), and our own history begins with a baseline at the version the
  tables actually have -- read off the columns, so an installation that
  stopped at 1.3 gets 1.4 and 1.5 right after the move. The move runs in one
  transaction; if it fails, nothing has changed and the application does not
  start. Take a backup before the first start with 0.8.0 all the same.
- **`IdentityProperties` has a new component `migrations`**
  (`MigrationSettings`, `zs.identity.migrations.enabled`, default `true`). The
  twelve-argument constructor stays as an overload, `withMigrations(..)` comes
  alongside `withLocale(..)`/`withUi(..)`.

### Added
- **`IdentitySchema`** with the schema name (`NAME`) and the qualified user
  table (`USER_TABLE`), for SQL and mappings in applications.
- **Two rehearsal tests for the move**, skipped unless `PROBE_JDBC_URL` names
  a copy of a real database: `LegacyLayoutRehearsalIT` (the migrator alone,
  then the application's Flyway validates the cleaned history) and
  `LegacyLayoutFirstStartIT` (the whole Spring Boot start, twice). Run them
  against a copy before the first start with 0.8.0; both passed against a
  production dump of `terminplanung-halle`.

## 0.7.2 - 2026-09-18

### Fixed
- **Sign-in page: the fields were narrower than the buttons below them.**
  Found at phone width (430 px) in `terminplanung-halle` after the move to
  0.7.1: three edges, two widths. `LoginForm` has no `HasSize`, so the
  full-width rule never reached it, and inside its shadow DOM Vaadin's
  `vaadin-login-form-wrapper` keeps a width of its own (`360px`) plus a
  padding all around. `LoginView` now sets the element's width and the
  component's public custom properties `--vaadin-login-form-width` and
  `--vaadin-login-form-padding`. Measured afterwards at 430 px and 1280 px:
  fields, submit button and the two navigation buttons share the same two
  edges. No stylesheet of the building block is involved, so an application's
  theme stays untouched.

## 0.7.1 - 2026-09-17

### Fixed
- **Granting the same role a second time created a second assignment** and
  broke at commit time with
  `duplicate key value violates unique constraint "ux_auth_user_role"`.
  Reported from `terminplanung-halle` while moving to 0.7.0 (10 failing
  integration tests). Up to 0.6.0 such a call simply had no effect; only the
  unique index from V1_5 makes it visible.

  The cause was `AbstractAuthEntity.equals`: it compared types through
  `getClass()`. Since V1_5, `RoleAssignment.role` is mapped LAZY, so
  `getRole()` returns a Hibernate proxy, and a proxy delegates `equals` to its
  target -- what got compared was `Role` against `Role$HibernateProxy`. So
  `UserAccount.hasRole` took the very same row for a different one, and the
  supposedly idempotent `grant` added another. It now uses
  `Hibernate.getClass(..)` on both sides: the type check remains -- every
  entity has its own sequence, so ids do collide across types -- it just sees
  through the proxy.

  **The bug only shows** when the same account was loaded earlier in the
  *same* transaction; the assignment and its proxy are then already in the
  session. That is exactly why `ScopedRolesIT` did not reveal it.
  `UserAccountServiceIT.grantingAgainAfterTheAccountWasLoadedChangesNothing`
  now pins that sequence down.

### Added
- **`LICENSE` (Apache-2.0).** Until now the building block was formally "all
  rights reserved" -- nobody was allowed to use it, and Maven Central would not
  have accepted it. Apache-2.0 allows use in commercial applications too and
  contains the patent clause that MIT lacks.
- **`SECURITY.md`** with the reporting route for security flaws: privately
  through the security tab, never as a public issue. For a building block that
  manages sign-in and permissions, an issue publishes the flaw before a fix
  exists.
- **`CONTRIBUTING.md`** -- how to build, and the non-negotiable rules of the
  building block, for contributions from outside.
- **Issue templates** under `.github/ISSUE_TEMPLATE/` for bugs and feature
  requests; blank issues are switched off and the security route is linked.
- **Analysis through SonarQube Cloud** in CI, next to the local instance. The
  build picks between them by the organization (`SONAR_ORGANIZATION`); the step
  stays dormant until `SONAR_TOKEN` exists, so a fork's pull request does not
  fail on a missing secret.

### Changed
- **Comments and Javadoc are now English** throughout both modules, as are
  README, CHANGELOG, the build scripts and the CI workflow. The message bundles
  stay bilingual -- that is their purpose. The one exception is the comments
  inside the Flyway migration scripts: Flyway checksums the whole file, so
  editing an applied migration would make every existing installation fail
  validation.

## 0.7.0 - 2026-09-17

> The language on the account, the UI rules and roles with a scope grew
> together, without a release in between.

### Added
- **Roles with a scope** (migration **V1_5**). A role can now apply to one area
  instead of everywhere: "admin **of club 17**". The background is several
  embedding applications becoming multi-tenant; without the scope each of them
  rebuilds the same mapping table.
  - **`Scope(type, id)`** (`club:17`) as a value. The building block never
    **interprets** it -- it stores, returns and compares. Forbidden are `@`,
    `:` and whitespace: role and scope are combined into an authority name, and
    an identifier containing those characters could invent a permission.
  - **`grantRole(userId, code, scope)`** / **`revokeRole(..)`**,
    **`rolesOf(userId, scope)`**, **`scopesOf(userId, type)`** -- all as
    `default` methods, so custom services keep compiling unchanged. A global
    role survives a revoke within a scope; it is a different assignment.
  - **`UserAccountDto.roleAssignments()`** with `hasRole(code, scope)`,
    `rolesIn(scope)` and `scopesOf(type)`. Global roles count everywhere.
  - **Authorities are qualified**: `ROLE_ADMIN@club:17`, and fine-grained
    permissions likewise (`season:read@club:17`).
  - **`ActiveScopeService`**: the scope the person is currently working in. Its
    roles additionally apply **without** the suffix -- only that keeps
    `@RolesAllowed("ADMIN")` meaning something readable, namely "here". At
    sign-in time no scope is active; which one it should be is known only to
    the application.
  - `auth_user_role` is therefore an entity of its own (`RoleAssignment`)
    rather than a `@ManyToMany` table. Existing assignments move to the empty
    scope and behave unchanged.
- **The language on the account** (`auth_user.locale`, migration **V1_4**).
  Until now every mail went out in `zs.identity.locale`, even to accounts that
  had registered in another language -- at delivery time there is no browser to
  ask. Now the language of the account decides, and only without a choice of
  its own (`null`) does the application's language apply again.
  New for this: `UserAccountDto.locale()` and `localeOr(fallback)`,
  `UserAccountService#changeLocale(userId, locale)` -- the route an application
  puts behind its account settings -- plus the overloads
  `RegistrationService#register(email, password, name, locale)`,
  `InvitationService#inviteNewAccount(email, name, locale)` and
  `InvitationService#claim(token, password, locale)`. All three are `default`
  methods: an application's own service keeps compiling unchanged.
  `RegistrationView` and `ClaimAccountView` pass their language through by
  themselves. The building block brings no **view** for the language
  selection -- where it belongs is known only to the application.
- **UI rules for `identity-vaadin`** (`IdentityFormView`). Every view of the
  building block now inherits a shared shape: a centred column with a maximum
  width, `border-box`, no fixed pixel widths, every field and every button
  across the full column width. The lower bound is "usable on a phone and on a
  desktop, no horizontal scrolling at 375 px", and a test pins it down for
  every view. Alongside that, fixed CSS classes for styling along:
  `identity-view`, `identity-view--<name>` per view, and
  `identity-view__column` inside the sign-in page.
- **`zs.identity.ui.*`**: `max-width` (default `28rem`), `class-names` (your
  own CSS classes on every view -- the hook for the application's theme) and
  `notification-duration` (default `5s`, `0` leaves notifications standing).
- **`IdentityProperties#withLocale(..)` and `#withUi(..)`**: so that a test
  wanting to change a single setting does not have to copy out the whole
  record.
- **`ForgotPasswordView`/`ResendVerificationView`** mark their address field as
  `autocomplete="username"`, so the password manager offers the address instead
  of making it be typed.

### Build
- **Dependencies updated**: Vaadin 25.2.8, Karibu-Testing 2.7.3, NullAway
  0.14.1 (plugin 3.2.0), ErrorProne plugin 5.1.1, SpotBugs plugin 6.5.11,
  ben-manes 0.64.0, Sonar plugin 7.5.0, Gradle wrapper 9.7.1.
- **OpenRewrite wired in** (`org.openrewrite.rewrite`, on demand only): our own
  recipes from `de.zettsystems:zettsystems-recipes:1.0.0` plus
  `staticanalysis.CodeCleanup` and `RemoveUnusedImports` from the
  `rewrite-recipe-bom`. Run once across the codebase: import blocks unified,
  qualified class names replaced by imports, `x.equals("literal")` flipped
  around, one dead import removed. Which recipe groups were checked and
  deliberately rejected is written down in the `rewrite` block of
  `build.gradle`.
- **Boot 4 test dependency modularised**: `spring-security-test` ->
  `org.springframework.boot:spring-boot-starter-security-test` (a finding from
  `spring.boot4.MigrateToModularStarters`).
- **`spring-boot-starter-validation` removed.** The building block uses not a
  single Bean Validation annotation; it forced Hibernate Validator on every
  embedding application. Whoever needs it takes it directly.
- **`Automatic-Module-Name` in both artifacts**: `de.zettsystems.identity` and
  `de.zettsystems.identity.ui`. Applications using JPMS get a stable module
  name instead of one derived from the file name. A `module-info.java` stays
  out on purpose -- the reasoning is in the README.

### Changed
- **`spring-boot-starter-mail` has become optional** (`compileOnly`).
  **Applications that send mails take it themselves** -- one line in the build.
  Without it the building block still starts and falls back to delivery through
  the log; an application with its own `IdentityMailSender` no longer pays for
  jakarta.mail at all. For this the mail auto-configuration is split in two
  (`@ConditionalOnClass`), and `IdentityMailFactory.javaMail(..)` has moved to
  `JavaMailFactory.javaMail(..)`: in an application without a mail library, no
  reachable signature may name a mail type.
  `IdentityMailAutoConfigurationTest` checks this with a `FilteredClassLoader`
  that hides the library.
- **`IdentityProperties` has one more component** (`ui`, in last position).
  Whoever builds the record by hand -- common in tests -- adjusts the call or
  uses `IdentityProperties.defaults().withLocale(..)` from now on. The reason
  for the minor bump, as with 0.6.0 before it.
- **`UserAccountDto` has two more components** (`locale`; `roleCodes` has
  become `roleAssignments`). The constructors taking plain role codes remain --
  their roles are then global -- and `roleCodes()` still answers, now with the
  global roles. Applications without tenants notice none of it.
- **`UserAccount#getRoles()`** returns the **global** roles; every assignment
  is available through `getRoleAssignments()`. `replaceRoles(..)` replaces the
  global ones only -- scoped ones stay, because the call says nothing about
  tenants. (An entity; it never leaves the module.)

## 0.6.0 - 2026-09-16

### Added
- **Invitations** (`InvitationService`). One mechanism for two cases.
  **Claiming a managed account** -- `inviteToClaim(userId, email)` adds the
  address to an account without credentials and sends the link; the `userId`
  stays stable and the application's domain data stays attached to it. And
  **invitation-only registration** -- `inviteNewAccount(email, name)` creates
  an account **without a password** and invites it; together with
  `zs.identity.self-registration-enabled=false` only those who were invited get
  in. Nobody has to transmit an initial password any more.
  Along with it: `AuthTokenType.INVITATION`, the view `ClaimAccountView` under
  `IdentityRoutes.CLAIM_ACCOUNT` (`invitation`), `resendInvitation(userId)`
  (which voids the previous invitation) and `findInvitee(token)`, which the
  view uses to show the name of the invited account.
- **`zs.identity.invitation-validity`** (default `7d`): a deadline of its own
  for invitations. Nobody asked for one -- it sits in the inbox until someone
  has time, and must not expire overnight like a reset link. The mail now
  states whole deadlines above a day in days
  (`identity.mail.validity.days`); `24h` still reads as "24 hours".
- **`IdentityMailSender#sendInvitation`** as a `default` method that fails
  rather than silently doing nothing. Applications with their own delivery path
  keep compiling unchanged and implement it once they want to invite.

### Changed
- **`IdentityProperties` has one more component** (`invitationValidity`, in
  fourth position). Whoever builds the record by hand -- common in tests --
  adjusts the call. A second constructor would have been the more convenient
  route but makes the binding of `@ConfigurationProperties` ambiguous ("No
  default constructor found"). Hence the minor bump to 0.6.0.

### New message keys
`identity.error.accountAlreadyClaimed`, `identity.mail.invitation.subject`,
`identity.mail.invitation.body`, `identity.mail.invitation.body.html`,
`identity.mail.validity.days`, `identity.claim.*` (the view). Whoever sets the
texts themselves adds them.

## 0.5.1 - 2026-09-09

### Fixed
- **A clickable link in the verification and reset mails.** Both mails now go
  out as `multipart/alternative`: the same text as before, and next to it an
  HTML part with a real `<a href>`. In plain-text messages Outlook wraps long
  lines and turned the link -- always longer than 76 characters with its
  43-character token -- into one that could no longer be clicked. New keys
  `identity.mail.verification.body.html` and `identity.mail.reset.body.html`;
  whoever sets the texts themselves adds them.

## 0.5.0 - 2026-08-30

### Added
- **Bulk lookup.** `UserAccountService#findAllById(Collection<Long>)` loads
  several accounts including their roles in one query -- for member lists,
  instead of one `findById` per row.
- **Token cleanup run.** `TokenCleanupScheduler` deletes redeemed tokens and
  those expired for more than 7 days every day at 03:15
  (`AuthTokenRepository#deleteObsolete`). It runs only when the application
  sets `@EnableScheduling`; it can be switched off with
  `zs.identity.token-cleanup.enabled=false`.

## 0.4.0 - 2026-08-30

### Added
- **Deleting an account.** `UserAccountService#deleteAccount(userId)` removes
  an account for good, along with its role assignments and tokens (foreign keys
  with `ON DELETE CASCADE`). The application clears up its own data for that id
  beforehand. Intended for administration, for accounts created twice for
  example.

## 0.3.0 - 2026-08-29

### Added
- **Forced password change.** `UserAccountService#requirePasswordChange(userId)`
  sets the `must_change_password` flag (migration `V1_3`); setting any new
  password -- `changePassword` as well as the reset through "forgot password"
  -- clears it. `UserAccountDto` and `IdentityUserDetails` carry
  `mustChangePassword()`. In `identity-vaadin`, `PasswordChangeGuard` (attached
  through a `VaadinServiceInitListener` via the ServiceLoader) sends every
  route to the new `ChangePasswordView` (`IdentityRoutes.CHANGE_PASSWORD` =
  `password/change`, `@PermitAll`, without a layout, with a sign-out button)
  until the password has been changed. After the change the building block
  refreshes the running session.
- New texts `identity.change.*` in both message bundles.

### Changed
- `UserAccountDto` has the new component `mustChangePassword` at the end; the
  previous constructor remains as an overload (with the value `false`), so
  applications need to change nothing.
- `IdentityUserDetails` has a public constructor with the new parameter
  `mustChangePassword` -- for the tests of embedding applications.
- The view needs Vaadin's `AuthenticationContext`; the bean comes from
  `vaadin-spring` by itself.


## 0.2.0 - 2026-08-28

### Added
- All texts -- views, mails, the messages behind `IdentityMessageKeys` -- come
  from shipped message bundles in **German and English**. Resolution goes
  through the new port `IdentityMessages`; a bean of your own replaces
  individual texts or all of them (`IdentityMessages.resourceBundles()` as the
  fallback).
- The setting `zs.identity.locale` (default `de`): the language of the mails
  and the fallback language of the views. If the application brings an
  `I18NProvider`, the views follow the language of the `UI` instead.
- Browserless tests for `identity-vaadin` with Karibu; the coverage threshold
  raised to 78 % line / 80 % branch, and the views are no longer excluded.

### Changed
- **Breaking:** `IdentityProperties` has the component `locale`, and the view
  constructors and `IdentityMailFactory.javaMail(...)` each have one more
  parameter, `IdentityMessages`. Applications that embed through the
  auto-configuration alone notice nothing.
- Page titles through `HasDynamicTitle` instead of `@PageTitle` -- an
  annotation cannot translate.
- Unknown message keys show the generic text instead of the raw key
  (`IdentityMessageKeys.UNEXPECTED`).

## 0.1.0 - 2026-08-28

### Added
- First release: user accounts, self-registration with email verification,
  sign-in, password reset, roles and permissions, as `identity-core` (without
  UI) and `identity-vaadin`.
- Flyway migrations in the version space `V1_x`, auto-configuration without a
  component scan, publishing to GitHub Packages through the pipeline.
