# dashboard-users Specification

## Purpose
Defines dashboard account storage, invitations, credential changes and the rules for managing or removing an account.

## Requirements

### Requirement: Dashboard user and identity tables

The system SHALL store dashboard accounts in `dashboard_users` with `id`, unique `username`, `display_name`, unique nullable `email`, `role_id` referencing `dashboard_roles` with RESTRICT deletion, string `role_source` (`manual`, `mapping`, `scim`; default `manual`), string `status` (`active`, `disabled`, `invited`; default `active`), nullable `password_hash`, nullable `totp_secret_encrypted` and `totp_last_verified_step`, `session_generation` (default 0), `must_change_password` and `is_break_glass` (default false), `created_at`, nullable self-referencing `created_by_user_id` (SET NULL), `updated_at`, and nullable `last_login_at`. External identities SHALL be stored in `dashboard_identities` with `user_id` cascading on user deletion and a unique `(provider, provider_key, subject)` triple. `api_keys` SHALL carry nullable `owner_user_id` and `created_by_user_id` (SET NULL on user deletion) and a nullable string `deactivated_reason`.

#### Scenario: Duplicate identity is rejected

- **WHEN** a second identity row with the same provider, provider key, and subject is inserted
- **THEN** the insert fails with a uniqueness violation

#### Scenario: Deleting a user detaches keys and removes identities

- **WHEN** a user who owns an API key and has an identity is deleted
- **THEN** the key remains with `owner_user_id` null
- **AND** the identity row is removed

### Requirement: Legacy shared admin is migrated into the admin user

The Alembic revision `20260909_010000_add_dashboard_users` MUST create the tables and columns above and, when `dashboard_settings.password_hash` is set, MUST insert a user with the deterministic compat id, username `admin`, the admin preset role, `status` `active`, `role_source` `manual`, `is_break_glass` true, and the same `password_hash`, `totp_secret_encrypted`, and `totp_last_verified_step`. When no legacy password is set the revision MUST create no user. The backfill MUST be idempotent on re-run and the downgrade MUST drop the new tables and columns.

#### Scenario: Install with a password gets one admin user

- **GIVEN** a database at the parent revision whose settings row has a password hash, TOTP secret, and replay step
- **WHEN** the revision is applied
- **THEN** exactly one `dashboard_users` row exists with username `admin`, the admin preset, break-glass designation, and the copied credential fields

#### Scenario: Install without a password gets no user

- **GIVEN** a settings row without a password hash
- **WHEN** the revision is applied
- **THEN** `dashboard_users` is empty

### Requirement: The users table is the authentication source of truth

`dashboard_users` SHALL be the only place the system reads or writes dashboard credentials and account state: password hashes, TOTP secrets and replay counters, `status`, and `session_generation`. No credential write MAY have a second destination: the legacy `dashboard_settings` credential columns are gone, nothing SHALL re-introduce a mirror, and the account's name MUST NOT decide whether a credential write happens. Advancing the TOTP replay counter MUST be a single conditional `UPDATE` of the account row (`totp_last_verified_step IS NULL OR totp_last_verified_step < :matched`) that MUST roll the transaction back and report a replay when it changes zero rows, so a code already consumed is refused and no partial write survives. First-run password setup MUST create the bootstrap account, or re-arm an existing bootstrap one that is **not an active account holding a password**, only when no active account can already sign in; that decision MUST be taken from `dashboard_users` alone.

#### Scenario: Writing credentials for the bootstrap account

- **WHEN** the bootstrap account changes its password or sets a TOTP secret
- **THEN** the account row carries the new value and no legacy credential mirror is written
- **AND** a password write also clears `bootstrap_token_encrypted` and `bootstrap_token_hash` in `dashboard_settings` in the same transaction, because the first-run token is inert once any account holds a password
- **AND** the same write on an account with any other name behaves identically

#### Scenario: A replayed TOTP code is still refused

- **GIVEN** the account's replay counter is already at the step a submitted code matches
- **WHEN** the code is verified again
- **THEN** the call reports a replay, the counter does not move, and the transaction is rolled back

#### Scenario: Other accounts are not mirrored

- **WHEN** an account other than the bootstrap account sets a TOTP secret
- **THEN** the secret is stored on that account alone

#### Scenario: Setting up an install with no accounts

- **GIVEN** the credential columns have been retired and no account exists
- **WHEN** the first password is set through the setup endpoint
- **THEN** the new bootstrap account holds the password and can sign in

#### Scenario: Setup refused while an account can sign in

- **GIVEN** an active account holds a password
- **WHEN** `POST /api/dashboard-auth/password/setup` is called
- **THEN** the response is `409 password_already_configured` and no account is created

#### Scenario: A renamed install can still be re-bootstrapped

- **GIVEN** the bootstrap account was renamed and its password was then removed
- **WHEN** `POST /api/dashboard-auth/password/setup` succeeds again
- **THEN** the same row is re-armed under its current name and exactly one account exists

### Requirement: Legacy credentials are re-projected once before the switch

Alembic revision `20260909_020000_reproject_compat_admin_credentials` (parent `20260909_010000_add_dashboard_users`) MUST run before the user row becomes authoritative and MUST copy the legacy `dashboard_settings` credential onto the compat `admin` row: when the legacy `password_hash` is set, the `admin` row MUST exist (created with the deterministic compat id, admin preset, `is_break_glass` true when missing) and its `password_hash`, `totp_secret_encrypted`, and `totp_last_verified_step` MUST equal the legacy values, overwriting whatever the row held; when the legacy `password_hash` is NULL and the row exists, those three columns MUST be set to NULL without deleting the row. `session_generation` MUST NOT change. When `dashboard_settings` has no row the revision MUST do nothing. The downgrade MUST be a no-op.

#### Scenario: Stale user row is overwritten

- **GIVEN** the legacy row holds a newer password hash and TOTP step than the `admin` row
- **WHEN** the revision is applied
- **THEN** the `admin` row carries the legacy values and its `session_generation` is unchanged

#### Scenario: Removed legacy password clears the row

- **GIVEN** the legacy `password_hash` is NULL and an `admin` row exists with credentials
- **WHEN** the revision is applied
- **THEN** the row still exists with NULL password hash, TOTP secret, and replay step

#### Scenario: No settings row

- **GIVEN** `dashboard_settings` is empty
- **WHEN** the revision is applied
- **THEN** `dashboard_users` is unchanged

### Requirement: Account management API

The dashboard SHALL expose `/api/dashboard-users` gated by `users:manage`. `GET /api/dashboard-users` SHALL list every account including `status=invited` rows as `{id, username, displayName, email, role: {id, slug, name, kind}, roleSource, status, isBreakGlass, totpConfigured, hasPassword, createdAt, lastLoginAt, pendingInvite: {expiresAt} | null}` and MUST never include a password hash, TOTP secret, or invite token. Every mutating route (`POST`, `PATCH`, `DELETE`, and the `invite`, `reset-totp`, `revoke-sessions`, `reactivate-keys` actions) MUST additionally require the caller to be an account (`principal.user_id` set) and MUST answer `409 admin_account_required` for the implicit local admin, the disabled-auth principal, and a trusted-header principal without an account. Every mutation MUST write an audit row attributed with the caller's actor and a `("user", <id>)` target. Every mutation that changes an account row MUST invalidate the `dashboard_users` cache namespace; `reactivate-keys` changes no account row and invalidates only the affected API-key cache entries.

#### Scenario: Implicit local admin may read but not mutate

- **GIVEN** a local install without a dashboard password
- **WHEN** the caller lists accounts and then posts a new account
- **THEN** the list answers `200` and the post answers `409 admin_account_required`

#### Scenario: Listing never carries secrets

- **WHEN** an admin lists accounts
- **THEN** no row contains a `passwordHash`, TOTP secret, or token field, and invited rows carry `pendingInvite.expiresAt`

### Requirement: Adding a person issues a one-time invite

`POST /api/dashboard-users` `{username, displayName?, email?, roleId, usernameLocked?, ssoOnly?, expectedIdentity?: {provider, providerKey?, subject}}` SHALL normalise the username (trim, casefold) and refuse an invalid shape with `422 validation_error`, refuse a taken username with `409 username_taken` and a taken e-mail with `409 email_taken`, refuse a role that does not exist or is not assignable (presets outside `admin`, `operator`, `viewer`; custom roles with `assignable_to_users=false`) with `422 role_not_assignable`, and refuse a role whose grants exceed the caller's (`assert_can_delegate`) with `403 insufficient_delegation`. Unknown fields MUST be rejected with `422`. `ssoOnly` or `expectedIdentity` MUST be refused with `409 sso_not_available` unless the named `(provider, providerKey)` is an active non-password provider; `ssoOnly` without `expectedIdentity` answers `422`; an `expectedIdentity` that already belongs to an account, or that another open (not consumed, not revoked) invite already waits for, answers `409 identity_taken` — a partial unique index on the open invites' expected triple backs the check, and its violation is mapped to the same code. A trusted-header `subject` is stored case-folded; `subject` is bounded to 512 characters like the identity column. The username `admin` is refused with `422`. On success it SHALL create the account with `status=invited`, `role_source=manual`, `created_by_user_id=<caller>` and one invite valid for 24 hours whose SHA-256 is stored, carrying `sso_only` and the `expected_*` triple, and SHALL answer `201 {user, invite}` where `invite` is `{token, expiresAt}` — the only time the plaintext token is returned — or `null` for an SSO-only account, whose activation is its first provider sign-in matching the expected identity. An SSO-only invite has no link and never expires: it stays live until consumed or revoked, is never purged, `POST /{id}/invite` (resend) answers `409 sso_only_invite`, and its token hash opens nothing on `GET /api/dashboard-auth/invite/{token}` or `POST .../invite/accept` (`404`). Account listings and `GET /api/dashboard-users/invites` carry `pendingInvite: {expiresAt, ssoOnly}` / `ssoOnly` with `expiresAt` null for SSO-only rows. It SHALL audit `user_created` (role slug) and `user_invited` (`sso_only`, `expires_at` only for link invites, and the expected provider and subject when set).

#### Scenario: Create returns the token once

- **WHEN** an admin creates `Bob` with the viewer role
- **THEN** the response is `201` with `user.username == "bob"`, `user.status == "invited"`, and a non-empty `invite.token`
- **AND** a later listing shows the account with `pendingInvite` but no token

#### Scenario: Duplicate and invalid input

- **WHEN** an admin creates a second account with the same username in another case, or the same e-mail
- **THEN** the responses are `409 username_taken` and `409 email_taken`
- **AND** creating an account with the `guest` or `member` role answers `422 role_not_assignable`

#### Scenario: Delegation

- **GIVEN** a caller whose role holds `users:manage` but not the admin grants
- **WHEN** it creates an account with the admin role
- **THEN** the response is `403 insufficient_delegation`
- **AND** creating an account with the viewer role succeeds

#### Scenario: SSO-only account

- **GIVEN** the trusted-header provider is active
- **WHEN** an admin creates `bob` with `ssoOnly: true` and `expectedIdentity: {provider: "trusted_header", subject: "Bob@Example.com"}`
- **THEN** the response is `201` with `invite: null`, the pending-invite list marks the row `ssoOnly`, and the account activates when the proxy first sends `bob@example.com`

#### Scenario: SSO-only account waits without expiring

- **GIVEN** an SSO-only viewer account whose invite row is 25 hours old
- **WHEN** an admin lists accounts and invites
- **THEN** the account is still listed with `pendingInvite.expiresAt` null, resend answers `409 sso_only_invite`
- **AND** the first proxy request for its identity signs in as that viewer instead of provisioning an admin

#### Scenario: SSO fields need a provider

- **GIVEN** a standard-mode install
- **WHEN** an admin posts `ssoOnly: true` with an expected identity
- **THEN** the response is `409 sso_not_available`

### Requirement: Editing an account enforces the account invariants

`PATCH /api/dashboard-users/{id}` `{username?, roleId?, displayName?, email?, status?: "active"|"disabled", force?: boolean}` SHALL apply these rules in this order: a role or status change on the caller's own account → `409 self_modification_forbidden`; a status change on an `invited` account → `409 invite_pending`; a role change on an account whose `role_source` is not `manual` (an account whose role a sign-in provider manages) → `409 role_managed_externally` unless the body carries `force: true`, which applies the change, flips `role_source` to `manual` so no later re-evaluation moves it again, and audits `role_source_overridden` (details: the provider and the previous `role_source`) next to `user_role_changed`; `force: true` without a role change → `422`, and `force: true` on an account that is already `manual` is accepted and changes nothing beyond the role; a role change → `assert_can_delegate` on the new role; any change on another account → `assert_can_act_on` on the account's current role (`403 insufficient_delegation`); a change that would leave zero active accounts holding the admin *preset* → `409 last_admin_protected` (custom roles never count); `status=active` on an account with no password and no identity → `409 credential_required`; `status=invited` → `422`. A `username` change SHALL be normalized and validated exactly as account creation is, SHALL be refused with `422 validation_error` when the requested name is reserved and with `409 username_taken` when another account holds it, MAY target the caller's own account (it is not a role or status change), MUST NOT change `session_generation`, and MUST audit `user_renamed` with the previous and the new name; the account the install bootstrapped is renameable like any other, and its deterministic id — not its name — remains the handle every other path uses to find it. The last-admin rule MUST be part of the write: the role/status UPDATE of an account that currently counts as an active admin MUST be conditional on another active admin-preset account existing at that moment, and a refused write MUST roll back the whole transaction including the key cascade. Concurrent account mutations MUST be serialised (SQLite: write-intent transaction; PostgreSQL: the active admin rows are locked `FOR UPDATE` first) so two admins disabling each other end with exactly one success. A role change and a disable MUST increment the account's `session_generation`. `status=disabled` MUST, in the same transaction, set every active key with `owner_user_id == id` to `is_active=false, deactivated_reason='owner_disabled'` and MUST invalidate the API-key cache for those keys; `status=active` MUST NOT restore keys. E-mail uniqueness applies (`409 email_taken`, also when a concurrent writer wins the race after the pre-check). The response SHALL use the listing shape, including `pendingInvite` for an invited account. Audit: `user_role_changed` (details `from`/`to` slugs), `user_disabled` plus `user_keys_deactivated` (details `count`), `user_enabled`, `user_updated`, `user_renamed`.

#### Scenario: Concurrent cross-disables keep one admin

- **GIVEN** two active admins
- **WHEN** each disables the other at the same time
- **THEN** exactly one request answers `200`, the other `409 last_admin_protected`, and one active admin remains

#### Scenario: Updating the migrated admin role or status

- **GIVEN** a second active admin exists
- **WHEN** a caller changes the migrated `admin` account's role or status
- **THEN** the change is applied under the same rules as any other account and no refusal mentions a compatibility lock

#### Scenario: The bootstrap account is renamed

- **GIVEN** an install whose bootstrap account is still named `admin`
- **WHEN** an admin sends `{"username": "alice"}` for that account
- **THEN** the response is `200`, the account signs in under the new name, its id is unchanged, its sessions survive, and `user_renamed` is audited

#### Scenario: A rename cannot take a name that is taken or reserved

- **WHEN** an admin renames an account to a name another account holds, or back to the reserved `admin`
- **THEN** the answers are `409 username_taken` and `422 validation_error`, and neither account changes

#### Scenario: Role change ends the target's sessions

- **GIVEN** an operator is signed in
- **WHEN** an admin changes the operator's role to viewer
- **THEN** the operator's next request answers `401` and an audit row `user_role_changed` records `from: operator, to: viewer`

#### Scenario: Self and last-admin protection

- **WHEN** an admin changes their own role or disables themselves
- **THEN** the response is `409 self_modification_forbidden`
- **AND** when another account with `users:manage` disables or demotes the only active admin the response is `409 last_admin_protected`

#### Scenario: Disable cascades owned keys with a reason

- **GIVEN** an account owns an active key and a key that was deactivated manually
- **WHEN** the account is disabled
- **THEN** the active key becomes inactive with `deactivated_reason = owner_disabled`, the manual key keeps its reason, and the key cache entry is dropped

#### Scenario: An externally managed role is not edited by accident

- **GIVEN** an account provisioned by a sign-in provider (`role_source=mapping`)
- **WHEN** an admin changes its role without `force`
- **THEN** the response is `409 role_managed_externally` and the account is unchanged

#### Scenario: Taking a managed account over by hand

- **GIVEN** the same account and a provider rule that would keep it a viewer
- **WHEN** an admin repeats the change with `force: true`
- **THEN** the role changes, `role_source` becomes `manual`, `user_role_changed` and `role_source_overridden` are audited
- **AND** the next sign-in of that identity leaves the new role alone

### Requirement: Deleting an account

`DELETE /api/dashboard-users/{id}` SHALL refuse the caller's own account with `409 self_modification_forbidden` and the last active admin-preset account with `409 last_admin_protected`, then apply `assert_can_act_on`. No account SHALL be exempt from deletion for compatibility reasons; the account the install bootstrapped is deletable under exactly these rules. The DELETE of an account that counts as an active admin MUST be conditional on another active admin existing at that moment (a refused write rolls the whole transaction back). On success it SHALL deactivate the account's active keys with `deactivated_reason='owner_disabled'`, clear their `owner_user_id`, delete the account with its identities and invite, answer `204`, and audit `user_deleted` keeping the username as text.

#### Scenario: Deleting the migrated admin while another admin is active

- **GIVEN** a second active admin exists and local sign-in is not restricted
- **WHEN** an admin deletes the migrated `admin` account
- **THEN** the response is `204` and the account is gone

#### Scenario: The last admin is still protected

- **GIVEN** the migrated `admin` account is the only active admin
- **WHEN** a caller with `users:manage` deletes it
- **THEN** the response is `409 last_admin_protected` and the account survives

#### Scenario: Keys survive their owner, inactive

- **GIVEN** an operator owns an active key
- **WHEN** an admin deletes the operator
- **THEN** the key row remains with `owner_user_id` NULL, `is_active` false, `deactivated_reason = owner_disabled`, and the operator's sessions are refused

### Requirement: Invite lifecycle on the management side

`POST /api/dashboard-users/{id}/invite` SHALL be allowed only for `status=invited` accounts (`409 invite_not_pending` otherwise), SHALL apply `assert_can_act_on`, SHALL replace the invite's token hash and expiry with an UPDATE conditional on the account still being `invited` at that moment (an acceptance that committed meanwhile answers `409 invite_not_pending` and its consumed invite is never re-armed; the previous link stops working immediately), SHALL answer `{token, expiresAt}`, and SHALL audit `invite_resent`. `DELETE /api/dashboard-users/{id}/invite` SHALL delete the account row together with the invite when the account is `invited` (an invited account has no credential, keys, or sessions) with a DELETE conditional on `status = 'invited'` (an account accepted meanwhile survives and the call answers `409 invite_not_pending`), SHALL mark a still-live invite of any other account revoked, SHALL answer `409 invite_not_pending` when there is nothing to revoke, SHALL answer `204`, and SHALL audit `invite_revoked`. `GET /api/dashboard-users/invites` SHALL list live invites (`{userId, username, roleId, expiresAt, createdByUserId}`). An invite whose `expires_at` has passed is not live; invited accounts with an expired invite are zombies: they MUST NOT be counted in `access_summary`, MUST be deleted lazily (by one DELETE whose `status = 'invited'` and no-live-invite predicates are evaluated in the deleting transaction, so an acceptance that committed meanwhile is never swept up) before the account list, the pending-invite list, and every account mutation (create, edit, delete, resend, revoke, reset-totp, revoke-sessions — a mutation targeting a zombie answers `404 user_not_found`) — there is no background job.

#### Scenario: Resend rotates the token

- **WHEN** an admin resends an invite
- **THEN** the previous token answers `404 invite_not_found` and the new token is valid

#### Scenario: Revoke or resend after a concurrent acceptance

- **GIVEN** the invitee accepted between the admin's read and the write
- **WHEN** the admin revokes or resends the invite
- **THEN** the response is `409 invite_not_pending` and the activated account is untouched

#### Scenario: Revoke removes the invited account

- **WHEN** an admin revokes the invite of an invited account
- **THEN** the response is `204`, the account no longer exists, and the token answers `404`

#### Scenario: Expired invites are purged on the next read

- **GIVEN** an invited account whose invite expired
- **WHEN** an admin lists pending invites
- **THEN** the list is empty and the account row is gone

### Requirement: Account actions

`POST /api/dashboard-users/{id}/reset-totp` SHALL refuse the caller's own account (`409 self_modification_forbidden`; self-service uses `/totp/disable`), SHALL apply `assert_can_act_on`, SHALL clear the account's TOTP secret and replay counter WITHOUT changing `totp_required_on_login`, increment its `session_generation`, and audit `user_totp_reset`; no account SHALL be exempt for compatibility reasons, and an account reset while a TOTP requirement binds it is held at the enrolment gate on its next request like any other. `POST /api/dashboard-users/{id}/revoke-sessions` SHALL apply `assert_can_act_on`, increment the generation, and audit `user_sessions_revoked` with `scope: admin`. `POST /api/dashboard-users/{id}/reactivate-keys` SHALL require the account to be `active` (`409 user_not_active`), apply `assert_can_act_on`, and set every key with `owner_user_id == id` and `deactivated_reason='owner_disabled'` back to active with the reason cleared by an UPDATE that is serialised with account mutations and conditional on the owner being `active` at that moment (a disable that commits concurrently leaves the keys inactive and the call answers `409 user_not_active`), invalidate their cache entries, answer `{reactivated: n}`, and audit `user_keys_reactivated` (details `count`).

#### Scenario: Administrative TOTP reset keeps the install policy

- **GIVEN** `totp_required_on_login` is on and two admins are enrolled
- **WHEN** one admin resets the other's TOTP
- **THEN** the flag stays on and the other admin's next login is held at `totp_enrollment_required`
- **AND** resetting the migrated `admin` account answers `200` under the same rule

#### Scenario: Reset and revoke end sessions

- **GIVEN** an account is signed in
- **WHEN** an admin calls `revoke-sessions` and later `reset-totp`
- **THEN** each call raises the account's `session_generation` and its previous cookie is refused

#### Scenario: Reactivation races a disable

- **WHEN** an admin disables an account while another request reactivates its keys
- **THEN** the end state is consistent: either the owner is active with its keys restored, or the owner is disabled and every owned key is inactive with reason `owner_disabled`

#### Scenario: Reactivation restores only the cascade

- **GIVEN** a re-enabled account with one `owner_disabled` key and one manually deactivated key
- **WHEN** an admin calls `reactivate-keys`
- **THEN** the response is `{reactivated: 1}` and only the cascaded key is active again

### Requirement: Delegation primitives

`assert_can_delegate(caller_grants, target_grants)` and `assert_can_act_on(caller_grants, target_user_grants)` SHALL pass only when every `(permission, scope)` of the target is satisfied by the caller's grant for that permission (`all` satisfies `all` and `own`; `own` satisfies `own`; a missing permission satisfies nothing) and SHALL raise `InsufficientDelegationError` otherwise. The API layer MUST map the error to `403 insufficient_delegation`.

#### Scenario: Preset ordering

- **WHEN** the primitives are applied to the preset grant tables
- **THEN** admin may delegate admin, operator may delegate viewer, and operator may not delegate admin

### Requirement: Credential-required guard

`assert_credential_remains(password_hash, identity_count, solo_install)` SHALL raise `CredentialRequiredError` when the resulting account would hold neither a password nor an identity, except when `solo_install` marks the single-account password removal that returns the install to bootstrap. Callers MUST map the error to `409 credential_required`.

#### Scenario: Guard

- **WHEN** the guard is evaluated with no password, no identity and `solo_install=false`
- **THEN** it raises; with a password, an identity, or `solo_install=true` it passes

### Requirement: Legacy dashboard credential columns are dropped

One Alembic revision parented on the single head (`20260912_000000_merge_thread_cache_and_bridge_retirement_heads`) MUST drop `dashboard_settings.password_hash`, `dashboard_settings.totp_secret_encrypted` and `dashboard_settings.totp_last_verified_step`, and MUST leave the graph with exactly one head. It MUST NOT touch `guest_password_hash`, `guest_session_generation`, `bootstrap_token_encrypted`, `bootstrap_token_hash`, `totp_required_on_login`, `totp_required_for_admin_role` or `local_login_policy`, all of which remain live. The revision MUST use `op.batch_alter_table` so SQLite is supported, MUST guard each column with an inspector check in **both** directions so re-running either body converges, and MUST NOT import anything from `app.*`. The downgrade MUST re-add the three columns as nullable **and** re-project them from the `dashboard_users` row carrying the deterministic compat id (frozen as a literal in the revision), because after this release the bootstrap account's username is no longer a stable way to find it; when that row is absent the columns MUST be left NULL. `DashboardSettings` MUST stop mapping the three columns in the same change, and `SettingsRepository.get_or_create()` MUST stop seeding them.

Re-applying the chain over a database that has already dropped the columns — a lost ledger, a rewound one, or an existing schema bootstrapped without one — MUST NOT damage the account rows, and MUST NOT be defended by editing an already-published revision. `20260909_010000_add_dashboard_users` and `20260909_020000_reproject_compat_admin_credentials` are ancestors of `main` and SHALL stay byte-identical apart from comments: an install that has already applied a revision never applies it again, so a guard added inside one is dead for exactly the installs it was added for, and changing what a shipped revision id does leaves one id with two histories. The defence therefore belongs to `run_upgrade()`, which reaches the replay before the first revision does. To make that possible the drop revision MUST record a durable marker — a `runtime_sentinels` row naming the revision that wrote it, removed again by its downgrade — stating that the legacy credential layer is retired. The marker MUST be data rather than ledger, precisely so that it survives whatever removed the ledger.

#### Scenario: The drop revision leaves a durable retirement marker

- **GIVEN** a database being upgraded across the drop revision
- **WHEN** the revision has run
- **THEN** `runtime_sentinels` carries a row naming the drop revision, and downgrading the revision removes that row again

#### Scenario: Upgrade drops exactly three columns

- **GIVEN** a database at the parent revision with the three legacy credential columns populated
- **WHEN** the revision is applied
- **THEN** `dashboard_settings` no longer has `password_hash`, `totp_secret_encrypted` or `totp_last_verified_step`
- **AND** the guest columns, the bootstrap-token columns, both TOTP requirement flags and `local_login_policy` are unchanged

#### Scenario: Downgrade re-projects from the account row

- **GIVEN** the schema is at the drop revision and the bootstrap account has been renamed and holds a password and a TOTP secret
- **WHEN** the revision is downgraded
- **THEN** the three columns exist again and carry that account's password hash, secret and replay step, found by its deterministic id rather than by its name

#### Scenario: Both bodies are idempotent

- **WHEN** the upgrade body runs against a database whose columns are already gone, or the downgrade body against one where they are already present
- **THEN** each completes without error and converges on the required schema and credential projection: the upgrade leaves the three columns absent, and the downgrade leaves them present and holding the compat account row's values, re-projecting them even when the columns were already there

### Requirement: Credential paths write install-wide settings without keying on an account name

The install-wide settings that credential paths write SHALL be decided by the operation, never by the acting account's username. Setting or changing any account's password MUST clear `bootstrap_token_encrypted` and `bootstrap_token_hash` in the same transaction, so a live remote bootstrap token cannot outlive the credential it was meant to create. Removing the dashboard password (`DELETE /api/dashboard-auth/password`, already restricted to a single-account install) MUST additionally clear both `totp_required_on_login` and `totp_required_for_admin_role`, so the install cannot be left requiring a factor no account can present. Self-service TOTP disable MUST clear `totp_required_on_login` **only** when the acting account is the install's only account; on any other install it MUST leave the requirement alone, because `/totp/disable` carries no `security:write` and an install-wide setting MUST NOT be movable from a self-service route. "Only account" SHALL count every account the install holds in any status, not only the active ones: a disabled account keeps its role and can be enabled again by anybody holding `users:manage`, so treating it as absent would let a self-service route decide somebody else's sign-in. Administrative `reset-totp` MUST never change either requirement.

#### Scenario: Password removal leaves no unreachable requirement

- **GIVEN** a single-account install with a password, a TOTP secret and `totp_required_on_login` on
- **WHEN** the account removes the dashboard password
- **THEN** both TOTP requirements are off, the bootstrap token is cleared and re-issued by the normal passwordless path, and the install requires no sign-in

#### Scenario: A team member cannot turn off the install requirement

- **GIVEN** an install with two active accounts and `totp_required_on_login` on
- **WHEN** one of them disables its own TOTP through `/totp/disable`
- **THEN** the requirement stays on and that account is held at the enrolment gate on its next request

#### Scenario: A disabled colleague is still an account

- **GIVEN** an install with one active account, one disabled account and `totp_required_on_login` on
- **WHEN** the active account disables its own TOTP through `/totp/disable`
- **THEN** the requirement stays on
- **AND** after the disabled account is deleted the same call turns it off

#### Scenario: The rules do not depend on the name

- **GIVEN** the bootstrap account has been renamed
- **WHEN** it changes its password, and later removes it on a single-account install
- **THEN** the bootstrap token is cleared on the change and both requirements are cleared on the removal, exactly as before the rename

### Requirement: Password removal counts every account the install holds

`DELETE /api/dashboard-auth/password` SHALL refuse with `409 other_users_exist` unless the acting account is the **only** account the install holds, counted in every status and not only among the active ones (live invites and the account's own external identities already refuse it). Now that any account may be disabled — including the one the install bootstrapped — a removal that ignored disabled rows would return the install to the passwordless bootstrap state while they survive: local requests are then served as the implicit admin, which holds no account and therefore cannot enable, delete or act as anybody, so a disabled row can neither sign in (`disabled_user`) nor be brought back, and it would return exempt from the two install-wide TOTP requirements the removal clears on the grounds that the acting account *is* the install. The refusal message SHALL name deleting the other accounts as the way through. Accounts whose invite is no longer live (awaiting the lazy purge) SHALL NOT count.

#### Scenario: A disabled account blocks the removal

- **GIVEN** an install with one active admin holding a password and one disabled account
- **WHEN** the active admin calls `DELETE /api/dashboard-auth/password`
- **THEN** the response is `409 other_users_exist` and sign-in is still required
- **AND** after the disabled account is deleted the same call answers `200`

### Requirement: The break-glass invariant is one guard called from every mutation

One shared guard SHALL reject a mutation that leaves a restricted installation with zero qualifying emergency accounts. Evaluate the proposed role, status, designation and factors in the write transaction and recheck at the guarded write. Acquire SQLite write intent or PostgreSQL row locks before the first read and hold them through commit. Roll back the whole refused mutation, including key cascades. An open policy bypasses the guard.

#### Scenario: Removing the last emergency password

- **GIVEN** `local_login_policy` is `break_glass_only` and the only qualifying account is the caller
- **WHEN** it submits `DELETE /api/dashboard-auth/password` with its correct password
- **THEN** the response is `409 last_break_glass_protected` and the password is unchanged

#### Scenario: A guard refuses a mutation without side effects

- **WHEN** the proposed change would remove the last qualifying emergency account under a restricted policy
- **THEN** the conditional write rechecks the remaining accounts and refuses with `409 last_break_glass_protected`
- **AND** no key cascade or success audit for the refused change survives
- **AND** any earlier TOTP replay-counter commit precedes the guard, so the lock remains held through the guarded write

#### Scenario: Two administrators racing the administrative reset

- **GIVEN** `local_login_policy` is `admins_only` and exactly two qualifying accounts exist
- **WHEN** two `reset-totp` requests for the two accounts are processed concurrently
- **THEN** exactly one succeeds and one qualifying account remains

#### Scenario: Demoting the last qualifying account

- **GIVEN** `local_login_policy` is `admins_only` and exactly one qualifying break-glass account exists
- **WHEN** an admin changes that account's role to operator
- **THEN** the response is `409 last_break_glass_protected` and the account keeps its role

#### Scenario: Disabling the last qualifying account

- **WHEN** the same account's `status` is set to `disabled`
- **THEN** the response is `409 last_break_glass_protected`, the account stays active, and none of its keys are cascaded

#### Scenario: Deleting the last qualifying account

- **WHEN** `DELETE /api/dashboard-users/{id}` names that account
- **THEN** the response is `409 last_break_glass_protected` and the row still exists

#### Scenario: Clearing the designation on the last qualifying account

- **WHEN** an admin patches that account with `isBreakGlass: false`
- **THEN** the response is `409 last_break_glass_protected` and the designation is unchanged

#### Scenario: Self-service removal of the last second factor

- **WHEN** that account posts a valid code to `/api/dashboard-auth/totp/disable`
- **THEN** the response is `409 last_break_glass_protected` and the secret is unchanged

#### Scenario: Administrative reset of the last second factor

- **GIVEN** a second, non-compat admin holds `users:manage`
- **WHEN** it posts `/api/dashboard-users/{id}/reset-totp` for the last qualifying account
- **THEN** the response is `409 last_break_glass_protected` and the secret is unchanged

#### Scenario: The shared deactivation back-channel refuses too

- **WHEN** `deactivate_user()` is called for the last qualifying account by any caller
- **THEN** it refuses with `409 last_break_glass_protected`, the account stays active, and an audit row `scim_deprovision_refused` records the attempt

#### Scenario: Custom-role deletion with reassignment

- **GIVEN** a custom role whose delete-and-reassign would move the last qualifying account off the admin preset
- **WHEN** the reassignment is submitted
- **THEN** the whole transaction is refused with `409 last_break_glass_protected` and no account is reassigned

#### Scenario: Mapping re-evaluation is exempt by construction

- **GIVEN** a provider rule that would demote everyone it does not match
- **WHEN** the resolver re-evaluates on the next sign-in
- **THEN** the break-glass account is skipped because its `role_source` is `manual`, and the guard is never consulted

#### Scenario: The guard sleeps while local sign-in is open

- **GIVEN** `local_login_policy` is `enabled` and exactly one qualifying break-glass account exists
- **WHEN** an admin disables, demotes, deletes it or removes its second factor
- **THEN** each change is applied, subject only to the ordinary account invariants

#### Scenario: Two administrators race the last two second factors

- **GIVEN** `local_login_policy` is `admins_only` and exactly two qualifying break-glass accounts exist
- **WHEN** two admins reset one second factor each at the same time
- **THEN** exactly one request answers `200`, the other `409 last_break_glass_protected`, and one qualifying account remains

### Requirement: The break-glass designation is editable and manual

`PATCH /api/dashboard-users/{id}` SHALL accept `isBreakGlass` through the normal `users:manage`, delegation and step-up checks. Designating a non-admin returns 422. Designation makes the role source manual and records `role_source_overridden` alongside `user_updated` when replacing provider management. Clearing it invokes the shared guard. The listing exposes the stored designation.

#### Scenario: Designating a second emergency account

- **GIVEN** one qualifying break-glass account and a second admin holding a TOTP secret
- **WHEN** an admin patches the second admin with `isBreakGlass: true`
- **THEN** the response is `200`, the account's `role_source` is `manual`, and the qualifying count is two

#### Scenario: Clearing is allowed once another account qualifies

- **WHEN** the first account is then patched with `isBreakGlass: false`
- **THEN** the response is `200` and the designation is cleared

### Requirement: Accounts are deactivated through one shared function

User status changes, identity demotion and SCIM deactivation SHALL use `deactivate_user()` for the guard, status, session generation, key cascade and audit. SCIM refusal returns 409 and audits `scim_deprovision_refused`. A refused resolver demotion pins the role source to manual and audits the refusal once, preventing repeated attempts on cache expiry.

#### Scenario: One implementation, one behaviour

- **GIVEN** the last qualifying break-glass account while `local_login_policy` is `break_glass_only`
- **WHEN** it is deactivated through the user PATCH and through the shared function directly
- **THEN** both refuse with `409 last_break_glass_protected` and neither cascades any key

#### Scenario: The resolver does not spin on a refusal

- **GIVEN** a provider rule whose no-match role is null, so it would disable a break-glass account
- **WHEN** the account signs in twice across the identity-cache window
- **THEN** the account stays active, its `role_source` is `manual`, and exactly one refusal is audited
