## ADDED Requirements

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
