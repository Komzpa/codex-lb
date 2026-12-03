## ADDED Requirements

### Requirement: Public routes render before the login branch

The auth gate SHALL dispatch public routes before choosing a session gate. The invite route `/invite/:token` renders the acceptance screen keyed by its token for both visitors and signed-in accounts. The pending identity and local login routes apply their own session and policy rules.

#### Scenario: Visitor opens an invite link

- **GIVEN** the session response says sign-in is required and the client has no session
- **WHEN** the app loads at `/invite/<token>`
- **THEN** the invite acceptance screen renders
- **AND** the login form is not rendered

#### Scenario: Signed-in account opens an invite link

- **GIVEN** an authenticated account session
- **WHEN** the app loads at `/invite/<token>`
- **THEN** the invite acceptance screen renders instead of the app
- **AND** it tells the person which account is signed in and offers a Logout button

### Requirement: Session request failure offers a retry

When the session request fails (network error, proxy 5xx) and the store therefore holds no authenticated session, the auth gate SHALL render the route-recovery error surface whose retry re-requests the session, instead of falling through to the router and its not-found page.

#### Scenario: Session endpoint answers 502

- **WHEN** `GET /api/dashboard-auth/session` fails on load
- **THEN** the error surface renders with a retry control
- **AND** activating it requests the session again

### Requirement: Invite acceptance screen

The invite screen SHALL look up the token before accepting it, apply the returned session through the auth store, then navigate to `/`. A signed-in account, including one pending TOTP, SHALL see its identity and a Logout action.

#### Scenario: Complete the invite form

- **WHEN** the invite lookup succeeds
- **THEN** the form shows the role, inviter, suggested username, optional display name, password and confirmation
- **AND** it uses the password setup rules and validates usernames against `^[a-z0-9._-]{1,64}$` case-insensitively
- **AND** a successful `POST /api/dashboard-auth/invite/accept` supplies the session without a redundant session fetch

#### Scenario: An invite cannot be accepted

- **WHEN** the server reports `username_taken` or `username_locked`
- **THEN** the form shows the username error in place
- **WHEN** the server reports `already_signed_in` and the account is unknown to the client
- **THEN** the client refreshes the session and offers Logout

#### Scenario: Valid link to sign-in

- **WHEN** a visitor opens a valid invite link, sees the checking state, then enters matching passwords and submits
- **THEN** the accept request carries the token, the username and the password
- **AND** the auth store applies the returned session and the app navigates to `/`

#### Scenario: Dead link

- **WHEN** checking or accepting an invite returns HTTP 404 because the link expired, was consumed or revoked, or is unknown
- **THEN** the screen shows only the single expiry message
- **AND** no role, inviter, form or retry control is rendered

#### Scenario: Rate-limited lookup

- **WHEN** the lookup answers `429`
- **THEN** the rate-limit message and a "Try again" control are shown instead of the expiry message
- **AND** activating the control re-requests the lookup

#### Scenario: Locked username

- **WHEN** the invite locks the username
- **THEN** the username field is read-only and the suggested username is sent unchanged

### Requirement: Login form username disclosure

The password form SHALL use the session's `login.usernameField` hint and the remembered non-default username to choose whether to show the username field. Sign-in with another account or a `422 username_required` response SHALL reveal and focus it. Guest access and bootstrap keep their existing flows.

#### Scenario: Submit the password form

- **WHEN** the username field is hidden or blank
- **THEN** the request omits the username
- **WHEN** login succeeds
- **THEN** the client remembers the typed username in `codex-lb.last-username`, or clears it if none was typed
- **AND** the visible username field has a username-and-password prompt
- **WHEN** sign-in requires TOTP, returns invalid credentials, or is rate limited
- **THEN** the form follows the corresponding existing sign-in step or error path

#### Scenario: Single-account install

- **GIVEN** `login.usernameField` is `hidden` and nothing is remembered
- **WHEN** the login form renders
- **THEN** only the password field and the different-account link are shown
- **AND** activating the link reveals the username field

#### Scenario: Multi-account install prefills the last username

- **GIVEN** `login.usernameField` is `shown` and `alice` is remembered
- **WHEN** the login form renders
- **THEN** the username field is shown with `alice`

#### Scenario: Remembered username prevents flapping

- **GIVEN** `login.usernameField` is `hidden` and `alice` is remembered
- **WHEN** the login form renders
- **THEN** the username field is shown with `alice`

#### Scenario: Server demands a username

- **WHEN** a password-only submit is answered with `422 username_required`
- **THEN** the username field appears with an inline message and the password error banner is not shown

### Requirement: Authenticator enrollment gate

An authenticated session with `totpEnrollmentRequired` SHALL show the shared authenticator setup form and a Logout action before opening the dashboard. Setup uses the existing start and confirm endpoints. On confirmation the gate verifies the code and applies the returned session. If verification fails it refreshes the session so the ordinary TOTP dialog can take over.

#### Scenario: Enrollment required after sign-in

- **GIVEN** an authenticated session with `totpEnrollmentRequired: true`
- **WHEN** the gate renders
- **THEN** the enrollment screen is shown and the app is not
- **AND** confirming a code verifies it and applies the verified session without a second TOTP prompt

### Requirement: Disclosure tier is a pure function

The auth store SHALL derive the disclosure tier with `resolveDisclosureTier(accessSummary, user)`. Components consume that tier. A missing summary yields team for a signed-in account and individual otherwise.

#### Scenario: Derive the tier from account facts

- **WHEN** a summary reports a non-password provider, any custom role, SCIM token, audit sink, role mapping, or a local login policy other than `enabled`
- **THEN** the tier is enterprise
- **WHEN** none of these applies
- **THEN** two or more accounts, a pending invite, or a non-admin user yields team, and every other summary yields individual

#### Scenario: Matrix

- **WHEN** each rule input is toggled individually on a single-account summary
- **THEN** the team inputs each yield `team`, the enterprise inputs each yield `enterprise`, a `null` summary yields `individual` without an account and `team` with one, and enterprise wins over team

### Requirement: Header account menu tiering

The header SHALL keep its Logout control for an individual install or a session without a user. On team and enterprise installs, a signed-in account receives a keyboard-operable menu with the visible account and role as its accessible name. The mobile navigation sheet retains Logout wherever logout is available.

#### Scenario: Choose an account action

- **WHEN** a signed-in account opens its menu
- **THEN** My password opens the password dialog, Log out everywhere calls `POST /api/dashboard-auth/logout-all` and refreshes the cleared session, and Log out ends the current session
- **AND** My two-factor is available when password management is enabled and the password session is active, including for a Viewer
- **AND** the invitation action requires `users:manage`

#### Scenario: Individual tier

- **GIVEN** the derived tier is `individual`
- **WHEN** the header renders for a signed-in account
- **THEN** the Logout button renders and no account chip is shown

#### Scenario: Team tier

- **GIVEN** the derived tier is `team`, the session has a `user`, and the TOTP card predicate holds
- **WHEN** the chip is opened
- **THEN** My password, My two-factor, Log out everywhere and Log out are offered

#### Scenario: Account without an active password session

- **GIVEN** the derived tier is `team` and the session's `passwordSessionActive` is false
- **WHEN** the chip is opened
- **THEN** My two-factor is not offered

#### Scenario: Invited account without users:manage

- **GIVEN** a signed-in account whose session carries no `accessSummary`
- **WHEN** the header renders
- **THEN** the derived tier is `team` and the chip renders

#### Scenario: Implicit admin

- **GIVEN** a session without a `user` (trusted-header, disabled-auth or local bootstrap principal)
- **THEN** the chip is never rendered regardless of tier

## MODIFIED Requirements

### Requirement: Header navigation progressive disclosure

The header SHALL show permitted core destinations as top-level links. Other destinations belong in Advanced on desktop and in the Advanced group on mobile. The header and route guards use the item's required permission at either scope. A disallowed route redirects to `/dashboard`, or shows the not-found surface if dashboard access itself is missing.

#### Scenario: Determine visible destinations

- **WHEN** the header reads the navigation metadata
- **THEN** Accounts requires `accounts:read`, while Dashboard, Reports, APIs, Settings and Automations require `dashboard:read`
- **AND** new destinations default to Advanced unless their specification makes them core

#### Scenario: Advanced menu reveals Automations

- **WHEN** a user opens the Advanced menu in the header
- **THEN** an Automations item is revealed
- **AND** activating it navigates to `/automations`

#### Scenario: Automations is not a top-level item

- **WHEN** a user views the header navigation
- **THEN** Dashboard, Reports, Accounts, APIs, and Settings render as top-level links
- **AND** Automations does not render as a top-level link

#### Scenario: Advanced trigger reflects the active route

- **WHEN** the current route is an advanced destination such as `/automations`
- **THEN** the Advanced menu trigger renders in the active state
- **AND** on core routes it renders in the inactive state

#### Scenario: Deep links to advanced destinations keep working

- **WHEN** a user opens `/automations` directly
- **THEN** the Automations page renders

#### Scenario: Legacy firewall route redirects

- **WHEN** a user opens `/firewall`
- **THEN** the app redirects to `/settings`

#### Scenario: Items follow the session's grants

- **GIVEN** a session whose grants include `dashboard:read` but not `accounts:read`
- **WHEN** the header renders
- **THEN** Dashboard, Reports, APIs and Settings render and Accounts does not
- **AND** opening `/accounts` directly redirects to `/dashboard`

#### Scenario: Guests keep today's navigation

- **GIVEN** a guest session (`dashboard:read` and `accounts:read`)
- **WHEN** the header renders
- **THEN** all five core destinations render
