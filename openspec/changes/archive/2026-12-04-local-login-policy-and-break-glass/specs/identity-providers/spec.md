## MODIFIED Requirements

### Requirement: Provider settings API

`GET /api/auth-providers` (`security:write`) SHALL list every row as `{id, kind, providerKey, label, enabled, active, unknownIdentityRoleId, noMatchRoleId, linkByEmail, skipRoleSync, idpMfaEnforced, config, testLoginVerifiedAt, createdAt, updatedAt}` where `config` masks every secret (`****` + last four) and `active` is computed. `PATCH /api/auth-providers/{id}` (`security:write` and an attributable account, else `409 admin_account_required`) SHALL accept `label`, `enabled`, `unknownIdentityRoleId`, `noMatchRoleId` (null allowed), `linkByEmail`, `skipRoleSync`, `idpMfaEnforced` and, on an `oidc` row only, a typed `config` object; unknown fields answer `422`; a `config` body on a row of another kind answers `422 config_not_supported`; an unknown id `404 provider_not_found`; a role that is not assignable `422 role_not_assignable`; a role whose grants exceed the caller's `403 insufficient_delegation`.

Three levers on this endpoint reach further than any single role and SHALL therefore require the caller to hold **every** grant the admin preset holds, answering `403 insufficient_delegation` otherwise: writing the `config` document, setting `linkByEmail` **true**, and setting `enabled` **true** on a row whose `unknownIdentityRoleId` or `noMatchRoleId` names a role the caller could not delegate. An identity provider asserts *who someone is*, so whoever repoints the connection can point it at an identity provider they run, mint a token carrying an existing admin's subject and be resolved into that admin's account; turning e-mail linking on widens the same move from "accounts that already have an identity here" to "any active account whose address you know"; and arming a row is the same act as writing the role it already hands out, performed without ever naming it. `security:write` is permission to administer sign-in, not permission to become somebody else. The narrowing directions — clearing `linkByEmail`, disabling a row — SHALL NOT be gated, so the recovery direction stays open. Enabling a provider whose kind offers no local password fallback SHALL require at least one qualifying break-glass account and SHALL otherwise answer `409 break_glass_requires_totp` whose body names the designated account that would qualify — the same refusal, for the same reason, as tightening `local_login_policy`: an install must keep one way in that does not depend on the identity provider. Enabling an `oidc` row SHALL additionally require the acting account's own test login recorded within the last ten minutes and SHALL otherwise answer `409 oidc_test_login_required`. Disabling a provider SHALL never be gated, so the recovery direction is always open. Like the policy tightening it mirrors, the count and the provider write SHALL be one atomic step: a request that could enable a provider SHALL take the account write intent before its first read and hold it until the commit, so a concurrent account mutation cannot remove the last qualifying account in between. A change SHALL audit `provider_updated` (target `auth_provider`) with the changed fields — naming a changed secret only as the fact that it changed — and an `enabled` change SHALL additionally audit `provider_enabled` or `provider_disabled`; every change SHALL invalidate the registry on every replica.

#### Scenario: Operator changes the default role

- **WHEN** an admin patches the trusted-header row's `unknownIdentityRoleId` to the viewer preset
- **THEN** the next unknown identity becomes a viewer, earlier accounts keep their roles, and `provider_updated` names the caller

#### Scenario: Role handout is bounded by the caller's grants

- **GIVEN** a caller whose role holds `security:write` but not the admin grants
- **WHEN** it sets `unknownIdentityRoleId` to the admin preset
- **THEN** the response is `403 insufficient_delegation`, while the viewer preset succeeds

#### Scenario: Repointing the identity provider is bounded the same way

- **GIVEN** that same caller, refused the admin preset a moment ago
- **WHEN** it instead sends a `config` naming an issuer it controls, or sets `linkByEmail` true
- **THEN** each answers `403 insufficient_delegation` and the stored row is unchanged
- **AND** setting `linkByEmail` false and writing a label both succeed

#### Scenario: Arming a row that hands out admin is bounded too

- **GIVEN** a disabled row whose `unknownIdentityRoleId` is the admin preset
- **WHEN** that caller sets `enabled` true
- **THEN** the response is `403 insufficient_delegation` and the row stays disabled
- **AND** a row handing out no more than the caller holds reaches the break-glass and test-login gates as before

#### Scenario: Enabling a password-less sign-in method without an emergency account

- **GIVEN** the designated `admin` account has no TOTP secret
- **WHEN** an admin enables a provider whose kind offers no local password fallback
- **THEN** the response is `409 break_glass_requires_totp`, its body names `admin`, and the row stays disabled

#### Scenario: Enabling succeeds once the account qualifies

- **WHEN** that account enrols a second factor and the change is repeated
- **THEN** the response is `200`, and `provider_updated` and `provider_enabled` are both audited

#### Scenario: Disabling is never gated

- **GIVEN** no account qualifies
- **WHEN** an admin disables that provider
- **THEN** the response is `200` and `provider_disabled` is audited

#### Scenario: The OIDC configuration is written typed and read back masked

- **WHEN** an admin patches the `oidc` row's `config` with an issuer, a client id, a client secret and claim names
- **THEN** the response and every later `GET` carry the issuer, client id, redirect URI and claim names in clear and the client secret as `****` plus its last four characters
- **AND** the same body sent to the `password` or `trusted_header` row answers `422 config_not_supported`
