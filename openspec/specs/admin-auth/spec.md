# admin-auth Specification

## Purpose

Define dashboard authentication behavior so login, bootstrap, TOTP, and session handling stay secure and predictable.

## Requirements

### Requirement: Login rate limiting

The system SHALL rate-limit failed password login attempts with **two** buckets, both spent by every attempt:

- a per-**(client address, normalized username)** bucket of 8 failures per 60-second window, so a limit reached for one username at one address bars neither that username at another address nor another username at the same address; and
- a coarse per-**client address** bucket of 60 failures per 60-second window, which is the endpoint's actual ceiling.

A successful sign-in SHALL clear the per-(address, username) bucket and SHALL NOT clear the per-address bucket. Clearing the coarse bucket on success would hand its ceiling to anyone holding one valid account on the install: seven guesses at another username, one sign-in of their own, seven more, without limit — so the only ceiling the endpoint has would be resettable on demand by the very caller it bounds. The coarse bucket SHALL instead expire with its own window, which a person signing in never meets (one sign-in against 60 per minute).

The second bucket SHALL NOT be omitted or replaced by the first. The per-account bucket is local by construction, so any address can mint a fresh bucket for every username it invents, and each attempt costs a blocking password-hash comparison on the event loop that also serves the proxy; without an address ceiling the endpoint has none. The ceiling SHALL be well above the per-account allowance (60/60 s is seven and a half times it) so that a shared NAT egress reaches the per-account limit long before the address limit, and the two SHALL use distinct limiter types so the per-account 8/60 s semantics are unchanged.

On rate limit breach either bucket answers `429` with a `Retry-After` header and a body that does not reveal whether the submitted username exists. Requests rejected because password login is not configured or because the username is required MUST NOT consume either failed-login budget; the `422 username_required` audit guard SHALL read the per-address bucket, which is the one ordinary logins increment. The system MUST NOT lock an account after failed attempts (a remotely triggerable lockout is not acceptable). **No account SHALL be exempt from either bucket**, including a break-glass account: both keys carry the client address, so an attacker exhausting a username's budget from their own address cannot bar the operator signing in from a different one, which is what "no remotely triggerable lockout" requires. An exemption would also be an enumeration oracle — whether the ninth failure for a username answers `429` or `401` would name the emergency account to an unauthenticated caller.

Because a recorded attempt is only ever cleared by a *successful* sign-in of that same username, and the key space includes a caller-supplied username, the system SHALL age recorded attempts out of the database on the leader pass of the existing periodic cleanup scheduler, independently of any sticky-session cleanup toggle.

#### Scenario: Rate limit triggered

- **WHEN** 8 failed login attempts occur within 60 seconds
- **THEN** the 9th attempt returns 429 with `Retry-After` header indicating seconds until the window resets

#### Scenario: Rate limit resets on success

- **WHEN** a successful login occurs after failed attempts
- **THEN** the per-(address, username) failure counter for that client and username resets to zero

#### Scenario: A valid account cannot reset the address ceiling

- **GIVEN** a client address that holds one valid account and has spent part of the per-address ceiling on other usernames
- **WHEN** it signs in successfully to its own account
- **THEN** the per-address counter still holds those attempts, and the attempt that exceeds the ceiling answers `429`

#### Scenario: One address cannot spray unlimited usernames

- **WHEN** one client address submits failed logins naming a different, never-seen username each time
- **THEN** the attempt that exceeds the per-address ceiling answers `429` with a `Retry-After` header
- **AND** the same username submitted from a different address is still served

#### Scenario: Recorded attempts do not accumulate forever

- **GIVEN** failed-login rows older than the retention window
- **WHEN** the periodic cleanup scheduler runs its leader pass
- **THEN** those rows are deleted, whether or not sticky-session cleanup is enabled

#### Scenario: Unconfigured password login does not spend rate-limit budget

- **WHEN** no password is configured and a login request is submitted
- **THEN** the system returns `password_not_configured`
- **AND** it does not consume one of the failed-login attempts for that client

#### Scenario: Username required does not spend rate-limit budget

- **WHEN** two active accounts hold passwords and a login request omits the username
- **THEN** the system returns `422 username_required`
- **AND** it does not consume one of the failed-login attempts for that client

#### Scenario: One address does not bar another

- **GIVEN** 8 failed attempts for `alice` from address X
- **WHEN** `alice` submits a correct password from address Y
- **THEN** the sign-in succeeds
- **AND** a different username from address X is also still served

#### Scenario: A break-glass account cannot be locked out remotely

- **GIVEN** a qualifying break-glass account
- **WHEN** an attacker exhausts that username's budget from its own address
- **THEN** the operator submitting the correct password from a different address still signs in

#### Scenario: The limiter is not an oracle

- **WHEN** 9 wrong passwords are submitted from one address for the qualifying break-glass username and for a username that does not exist
- **THEN** the ninth answer is `429` in both cases, with the same body

### Requirement: Password length is bounded by bcrypt's input limit

The system SHALL enforce both a minimum and a maximum length on dashboard passwords submitted to `POST /api/dashboard-auth/password/setup` and to the `new_password` field of `POST /api/dashboard-auth/password/change`. The maximum length MUST be measured against the UTF-8 encoded byte length of the password (matching bcrypt's internal limit), not against the codepoint count, and MUST be set to exactly 72 bytes.

#### Scenario: Setup rejects passwords longer than 72 bytes

- **WHEN** `POST /api/dashboard-auth/password/setup` receives a password whose UTF-8 encoded length exceeds 72 bytes
- **THEN** the system returns HTTP 422 with error code `password_too_long`
- **AND** the response message references the 72-byte limit so the client can render it

#### Scenario: Setup accepts passwords up to 72 bytes inclusive

- **WHEN** `POST /api/dashboard-auth/password/setup` receives a password whose UTF-8 encoded length is exactly 72 bytes
- **THEN** the system accepts the password and configures it

#### Scenario: Length is measured in UTF-8 bytes, not codepoints

- **WHEN** `POST /api/dashboard-auth/password/setup` receives a password whose codepoint count is below 72 but whose UTF-8 encoded length exceeds 72 bytes (e.g. an emoji-only string)
- **THEN** the system returns HTTP 422 with error code `password_too_long`

#### Scenario: Change applies the same upper bound to the new password

- **WHEN** `POST /api/dashboard-auth/password/change` receives a `new_password` whose UTF-8 encoded length exceeds 72 bytes
- **THEN** the system returns HTTP 422 with error code `password_too_long` before attempting to hash the password

### Requirement: Dashboard password sessions use a configurable absolute lifetime

The system SHALL issue dashboard password-authenticated sessions with an absolute lifetime controlled by persisted dashboard settings. The default persisted lifetime SHALL be 1 year. Configured lifetimes at or below 30 days SHALL apply to newly issued dashboard password sessions by setting both the encrypted session expiry payload and the cookie `Max-Age` to the same value. Configured lifetimes above 30 days SHALL apply only in standard dashboard auth mode when the request is socket-level local, or when an explicit loopback-host-header override is enabled, the request uses a loopback dashboard URL, and every field value of every forwarded client-IP header is empty. Non-loopback, proxy-aware, trusted-header, or bridge-without-override requests MUST receive a 12-hour effective lifetime without rewriting the persisted setting. Sessions issued to accounts holding the `admin` preset role MUST additionally be capped at 12 hours whenever the request does not qualify for a long local session, regardless of the configured lifetime.

#### Scenario: Newly issued dashboard password session honors configured lifetime

- **WHEN** an admin configures a dashboard session lifetime and successfully completes password authentication from a socket-level local request
- **THEN** the newly issued dashboard session expires after the configured absolute lifetime
- **AND** the cookie `Max-Age` matches the same configured lifetime

#### Scenario: Long localhost-published bridge session requires explicit override

- **WHEN** an admin configures a dashboard session lifetime greater than 30 days and successfully completes password authentication through a loopback dashboard URL whose socket peer is not loopback
- **AND** the explicit loopback-host-header override is disabled
- **THEN** the newly issued dashboard session expires after 12 hours

#### Scenario: Long localhost-published bridge session can opt in

- **WHEN** an admin configures a dashboard session lifetime greater than 30 days and successfully completes password authentication through a loopback dashboard URL whose socket peer is not loopback
- **AND** the explicit loopback-host-header override is enabled
- **AND** every field value of every forwarded client-IP header is empty
- **THEN** the newly issued dashboard session expires after the configured absolute lifetime

#### Scenario: Later duplicate forwarded client identity disables the long session override

- **WHEN** a non-loopback socket peer authenticates through a loopback dashboard URL with the explicit loopback-host-header override enabled
- **AND** a forwarded client-IP header contains an empty first field followed by a non-empty field
- **THEN** the newly issued dashboard session expires after 12 hours
- **AND** the cookie `Max-Age` is `43200`

#### Scenario: Long dashboard password session falls back for non-loopback access

- **WHEN** an admin configures a dashboard session lifetime greater than 30 days and successfully completes password authentication from a non-loopback, proxy-aware, or trusted-header request
- **THEN** the newly issued dashboard session expires after 12 hours
- **AND** the cookie `Max-Age` is `43200`

#### Scenario: Existing dashboard sessions keep their original expiry

- **WHEN** an admin changes the configured dashboard session lifetime after a session cookie has already been issued
- **THEN** previously issued cookies continue to expire according to the expiry embedded in their encrypted payload
- **AND** only newly issued dashboard password sessions use the updated lifetime

#### Scenario: Remote admin session is capped even under thirty days

- **WHEN** the configured lifetime is 30 days and an account holding the `admin` preset completes password authentication from a non-loopback request
- **THEN** the newly issued session expires after 12 hours
- **AND** an account holding the `operator` preset receives the full 30 days from the same request

### Requirement: Dashboard OAuth callback errors hide internal exception details

Dashboard OAuth manual-callback responses MUST NOT include raw unexpected
exception strings, stack traces, local file paths, or other internal diagnostic
text in the response body. The server MAY log unexpected exceptions for operator
troubleshooting. User-actionable OAuth provider errors MAY continue to expose the
explicit provider-facing error code/message.

#### Scenario: Unexpected manual callback exception is sanitized

- **GIVEN** a dashboard session is authorized
- **AND** the OAuth manual-callback service raises an unexpected exception whose
  message contains internal diagnostic text
- **WHEN** the client calls `POST /api/oauth/manual-callback`
- **THEN** the response returns HTTP 500 with error code `manual_callback_failed`
- **AND** the response message is a generic internal-error message
- **AND** the response body does not contain the raw exception text

#### Scenario: OAuth provider error remains user-actionable

- **GIVEN** a dashboard session is authorized
- **AND** the OAuth manual-callback service raises `OAuthError` with an explicit
  error code and message
- **WHEN** the client calls `POST /api/oauth/manual-callback`
- **THEN** the response exposes that OAuth error code and message to the client

### Requirement: Dashboard guest access is read-only

The system SHALL support a dashboard `guest` role with read permission and without write permission. Among the fine-grained permissions the `guest` role holds exactly `dashboard:read` and `accounts:read`; full conversation archives and request-log filtering by a dedicated conversation identifier MUST require the `conversations:read` permission, which the guest role does not hold. A signed-in account, including one resolved by the trusted-header provider, MUST receive the grants of its assigned role.

#### Scenario: Guest can read dashboard APIs

- **WHEN** guest access is enabled and a guest principal requests a guest-safe dashboard GET endpoint
- **THEN** the request succeeds using read-only dashboard access
- **AND** the session response identifies the principal as `guest`
- **AND** the only coarse alias in the session response is `read`

#### Scenario: Guest cannot read conversation archives

- **WHEN** a guest principal requests any conversation-archive endpoint
- **THEN** the system returns HTTP 403 with error code `permission_required` and `param` `conversations:read`
- **AND** no archive file metadata, payload, headers, or other archive record data is returned

#### Scenario: Guest cannot filter request logs by conversation identifier

- **WHEN** a guest principal requests request logs with the dedicated `conversation_id` filter
- **THEN** the system returns HTTP 403 with error code `permission_required` and `param` `conversations:read`
- **AND** no filtered rows, request count, or aggregated conversation cost is returned

#### Scenario: Guest cannot mutate dashboard state

- **WHEN** guest access is enabled and a guest principal requests a dashboard mutating endpoint gated only by the generic write gate
- **THEN** the system returns HTTP 403 with error code `read_only_access`
- **AND** no dashboard state is changed

#### Scenario: Guest on a permission-gated mutation

- **WHEN** a guest principal requests a mutating endpoint gated by a specific permission (firewall rules, guest password, upstream-proxy endpoint creation, account credential export)
- **THEN** the system returns HTTP 403 with error code `permission_required` and `param` naming the missing permission
- **AND** no dashboard state is changed

### Requirement: Guest access may be enabled without a guest password

The system SHALL allow operators to enable guest access without configuring a guest password. When guest access is enabled and no guest password is configured, remote dashboard requests that do not have an admin session SHALL be authorized as a `guest` principal for read-only routes.

#### Scenario: Passwordless guest reads remotely

- **WHEN** guest access is enabled
- **AND** no guest password is configured
- **AND** a remote request has no admin dashboard session
- **THEN** dashboard GET endpoints treat the request as a `guest`

#### Scenario: Passwordless guest still cannot write

- **WHEN** guest access is enabled without a guest password
- **AND** a remote request has no admin dashboard session
- **THEN** dashboard mutating endpoints return HTTP 403 with error code `read_only_access` when gated only by the generic write gate, or `permission_required` when gated by a specific permission

### Requirement: Guest access may require a guest password

The system SHALL allow operators to configure a separate guest password. When guest access is enabled and a guest password is configured, unauthenticated remote dashboard requests SHALL remain blocked until the guest password login endpoint issues a guest session.

#### Scenario: Password-protected guest login succeeds

- **WHEN** guest access is enabled with a guest password
- **AND** a remote client submits the correct guest password
- **THEN** the system issues a dashboard session with role `guest`
- **AND** subsequent guest-safe dashboard GET requests are allowed

#### Scenario: Password-protected guest write is denied

- **WHEN** a password-authenticated guest session requests a dashboard mutating endpoint
- **THEN** the system returns HTTP 403 with error code `read_only_access` when gated only by the generic write gate, or `permission_required` when gated by a specific permission

### Requirement: Legacy default dashboard session TTL migration

The migration for this change MUST update `dashboard_settings.dashboard_session_ttl_seconds` from `43200` to `31536000` only for rows that still carry the legacy default value. Rows with any customized value MUST remain unchanged.

#### Scenario: Legacy default row migrates to 1 year

- **GIVEN** a dashboard settings row has `dashboard_session_ttl_seconds = 43200`
- **WHEN** the migration runs
- **THEN** the row has `dashboard_session_ttl_seconds = 31536000`

#### Scenario: Customized row remains unchanged

- **GIVEN** a dashboard settings row has `dashboard_session_ttl_seconds = 7200`
- **WHEN** the migration runs
- **THEN** the row still has `dashboard_session_ttl_seconds = 7200`

### Requirement: Security-bearing dashboard settings converge across replicas
Mutations to security-bearing dashboard settings (dashboard password hash, guest access and guest password, TOTP requirement, proxy API-key auth toggle) MUST durably bump the `settings` cache-invalidation namespace before the mutation response is returned, and every replica MUST re-read the settings row within the invalidation-bus poll bound. The per-process settings cache TTL (5s) is the documented fallback bound when a bump is lost.

#### Scenario: Enabling API-key auth on one replica is enforced on peers within one poll cycle

- **GIVEN** two replicas share one database and each runs the cache-invalidation poller
- **AND** replica B's settings cache was refreshed just before the change
- **WHEN** bootstrap or a settings mutation served by replica A sets a dashboard password and enables proxy API-key auth
- **THEN** after replica B's next poll cycle, replica B's settings cache reflects the new password hash and API-key auth toggle
- **AND** replica B rejects keyless proxy requests and unauthenticated dashboard requests without waiting for the settings TTL to expire

### Requirement: Trusted proxy client identity resists appended Forwarded chain spoofing

When proxy-header trust is enabled and the socket peer belongs to a configured trusted proxy CIDR, the system MUST resolve an RFC 7239 `Forwarded` client chain from right to left. It MUST advance toward an earlier `for=` hop only while the immediately downstream peer is trusted. Every forwarded element MUST contain exactly one valid IP `for=` node, optionally with a valid port. Every parameter name and value MUST follow RFC 7239 token or quoted-string syntax, and no parameter name may repeat within an element. IPv6 nodes MUST be bracketed and quoted, and every node carrying a port MUST be quoted; numeric ports MUST contain one to five ASCII digits and fall within `0..65535`. Otherwise the entire `Forwarded` value MUST fail closed and MUST NOT classify the request as local.

`X-Real-IP`, `True-Client-IP`, and `CF-Connecting-IP` MUST each occur at most once. Repetition of any such singleton client-IP header MUST return no resolved client IP and MUST NOT classify the request as local.

#### Scenario: Client-preseeded loopback value cannot bypass remote bootstrap protection

- **WHEN** a trusted socket proxy appends `for=203.0.113.24` to a client-supplied `Forwarded: for=127.0.0.1` value
- **THEN** the resolved client is `203.0.113.24`
- **AND** the request is not classified as local

#### Scenario: Proxy appends a separate Forwarded field

- **WHEN** a client supplies `Forwarded: for=127.0.0.1`
- **AND** a trusted socket proxy appends a second `Forwarded: for=203.0.113.24` field
- **THEN** the system combines both field values in arrival order
- **AND** resolves the client as `203.0.113.24`
- **AND** does not classify the request as local

#### Scenario: Complete trusted multi-proxy chain resolves the originating client

- **WHEN** the socket peer and each downstream proxy hop belong to configured trusted proxy CIDRs
- **AND** the `Forwarded` elements contain one valid IP `for=` node per hop
- **THEN** the system resolves the originating client IP from the earliest reachable element

#### Scenario: Malformed or incomplete Forwarded chain fails closed

- **WHEN** any `Forwarded` element has a missing, duplicate, obfuscated, unknown, or malformed `for=` node
- **THEN** trusted proxy client resolution returns no client IP from that header
- **AND** the request is not classified as local

#### Scenario: Unquoted IPv6 or port-bearing node fails closed

- **WHEN** a `Forwarded` element contains an unquoted bracketed IPv6 node or an unquoted node with a port
- **THEN** trusted proxy client resolution returns no client IP from that header
- **AND** the request is not classified as local

#### Scenario: Bracketed IPv6 node with port is resolved

- **WHEN** a trusted socket proxy supplies a valid quoted bracketed IPv6 `for=` node with a numeric port
- **THEN** the system resolves the IPv6 address without the brackets or port

#### Scenario: Repeated singleton client-IP header fails closed

- **WHEN** a trusted socket request contains more than one field for `X-Real-IP`, `True-Client-IP`, or `CF-Connecting-IP`
- **THEN** trusted proxy client resolution returns no client IP
- **AND** the request is not classified as local

### Requirement: Trusted-proxy locality requires trusted socket provenance

When proxy-header trust is enabled, the system MUST classify a forwarded loopback client as local only when the raw socket peer belongs to a configured trusted-proxy CIDR and forwarded client resolution succeeds. The mere presence of a forwarded client-IP header from an untrusted socket peer MUST NOT establish locality or bypass remote dashboard bootstrap requirements.

#### Scenario: Untrusted loopback proxy cannot bypass remote bootstrap

- **WHEN** proxy-header trust is enabled
- **AND** the raw loopback socket peer is outside every configured trusted-proxy CIDR
- **AND** the request supplies a local Host header and a forwarded client-IP header
- **THEN** the request is classified as remote
- **AND** first-run password setup requires the configured bootstrap token

#### Scenario: Trusted proxy may forward a loopback client

- **WHEN** proxy-header trust is enabled
- **AND** the raw socket peer belongs to a configured trusted-proxy CIDR
- **AND** valid forwarded client resolution yields a loopback address
- **AND** the Host header is local
- **THEN** the request is classified as local

### Requirement: Direct locality inspects every forwarded client hint field

When proxy-header trust is disabled, the system MUST classify a loopback socket peer with a local Host as local only when no non-empty forwarded client-IP field value is present. When such a header occurs more than once, the system MUST inspect every field value rather than only the first.

#### Scenario: Later duplicate forwarded hint prevents local bootstrap

- **WHEN** proxy-header trust is disabled
- **AND** a loopback request with a local Host contains an empty `X-Forwarded-For` field followed by a non-empty `X-Forwarded-For` field
- **THEN** the request is classified as remote
- **AND** first-run password setup requires the configured bootstrap token

### Requirement: Trusted-proxy locality requires raw-peer identity consensus

When proxy-header trust is enabled, locality decisions used by dashboard bootstrap and disabled API-key authentication MUST evaluate trusted-proxy source membership against the launcher-preserved raw socket peer. If that peer is unavailable, the request MUST NOT establish proxy-derived locality. For a trusted peer, every allowed identity family among `X-Forwarded-For`, `Forwarded`, `X-Real-IP`, `True-Client-IP`, and `CF-Connecting-IP` that contains a non-whitespace value MUST be resolved independently with its established validation and trusted-hop behavior. The request MUST use a header-derived identity only when every populated family resolves successfully to the same IP. A malformed or unresolvable populated family, or differing resolved IPs, MUST fail closed and MUST NOT classify the request as local. Empty-only families MUST be ignored; same-family chain and singleton-duplicate behavior MUST remain unchanged. Untrusted raw peers and generic resolver callers MUST retain their established behavior.

#### Scenario: Redundant proxy families agree

- **WHEN** a trusted raw peer supplies multiple populated identity families that independently resolve to the same IP
- **THEN** locality uses that IP
- **AND** common `X-Forwarded-For` plus `CF-Connecting-IP` or `X-Real-IP` combinations remain valid

#### Scenario: Proxy families disagree or are invalid

- **WHEN** a trusted raw peer supplies populated families that resolve to different IPs, or any populated family cannot be resolved
- **THEN** the request is not classified as local

#### Scenario: Empty and repeated fields retain family behavior

- **WHEN** a family is empty-only, a chain family is repeated, or a singleton family is duplicated
- **THEN** empty-only evidence is ignored
- **AND** established chain combination and singleton duplicate rejection still apply

#### Scenario: Untrusted peer and generic resolver behavior are unchanged

- **WHEN** the raw peer is untrusted or a caller uses the generic client-IP resolver
- **THEN** the existing socket-identity or header-precedence behavior applies without locality consensus

### Requirement: Guest conversation reads require an admin principal

Conversation list and detail routes are not guest-safe dashboard reads and MUST
require the `conversations:read` permission. The requirement is expressed as a
permission rather than a role; among the built-in roles only `admin` holds it.
Existing guest-safe GET behavior and the existing read-only write restrictions
SHALL remain unchanged.

#### Scenario: Guest cannot read conversations

- **WHEN** a guest principal requests `GET /api/conversations`, `GET /api/conversations/`, or `GET /api/conversations/{id}`
- **THEN** the system returns HTTP 403 with error code `permission_required` and `param` `conversations:read`
- **AND** no conversation list or detail payload is returned

#### Scenario: Admin can read conversations

- **WHEN** an admin principal requests a conversation list or detail route
- **THEN** the request succeeds with the existing conversation response contract

### Requirement: Trusted-header identity evidence is singular

The system MUST create a trusted-header dashboard principal only when a trusted raw proxy peer supplies exactly one occurrence of the configured identity field and its trimmed value is non-empty. The system MUST treat two or more occurrences as ambiguous regardless of field-name casing, field order, value equality, or whether another occurrence is empty. Ambiguous identity evidence MUST NOT produce an authenticated principal or actor.

#### Scenario: Duplicate trusted identity fields are rejected

- **WHEN** a trusted raw proxy peer sends two or more occurrences of the configured dashboard identity field
- **THEN** a protected dashboard request returns HTTP 401 with error code `proxy_auth_required`
- **AND** no trusted-header principal or actor is produced

#### Scenario: One non-empty trusted identity field authenticates

- **WHEN** a trusted raw proxy peer sends exactly one configured dashboard identity field with a non-empty trimmed value
- **THEN** the system resolves that trimmed value through the identity resolver and serves the request as the resolved account

### Requirement: Security audit reads require an admin principal

The dashboard security-audit route MUST require `audit:read` at `all` scope. A guest
MUST receive HTTP 403 with code `permission_required` and `param` set to `audit:read` and MUST NOT receive an audit
row, actor IP, identifying detail, or request ID. An admin MUST retain the
existing response contract including `actorIp`, `details`, and `requestId`.

#### Scenario: Guest cannot read security-audit records

- **GIVEN** an audit row contains identifying fields
- **WHEN** a guest requests `GET /api/audit-logs`
- **THEN** the response is HTTP 403 `permission_required` with `param` set to `audit:read`
- **AND** no identifying audit value is returned

#### Scenario: Admin retains security-audit detail

- **WHEN** an admin requests the same row
- **THEN** the request succeeds
- **AND** actor IP, details, and request ID remain present

### Requirement: Trusted-header authentication requires trusted socket provenance

When dashboard trusted-header authentication is enabled, the system MUST
authorize the configured identity header against the launcher-preserved raw
socket peer. The raw peer MUST belong to a configured trusted-proxy CIDR and
proxy-header trust MUST be enabled before the header can establish a dashboard
principal. A projected client address MUST NOT replace this provenance check.
If raw-peer capture is missing or the raw peer is untrusted, the identity
header MUST be ignored and trusted-header authentication MUST NOT establish a
dashboard principal. Before downstream HTTP handling, the identity-header
sanitizer MUST remove the configured identity header whenever raw-peer capture
is missing, the raw peer is untrusted, or proxy-header trust is disabled.

#### Scenario: Trusted proxy supplies dashboard identity

- **WHEN** the raw socket peer belongs to a configured trusted-proxy CIDR
- **AND** proxy-header trust and trusted-header authentication are enabled
- **AND** the proxy supplies the configured identity header
- **THEN** the request is authenticated with that trusted-header principal
- **AND** forwarded client projection remains available to downstream handling

#### Scenario: Untrusted peer cannot project itself into the trusted network

- **WHEN** the raw socket peer is outside every configured trusted-proxy CIDR
- **AND** the request supplies a forwarded client address inside a trusted-proxy CIDR
- **AND** the request supplies the configured identity header
- **THEN** the configured identity header is removed before downstream HTTP handling
- **AND** trusted-header authentication does not establish a dashboard principal

#### Scenario: Missing raw-peer capture fails closed

- **WHEN** trusted-header authentication receives a request without preserved
  raw socket provenance
- **THEN** the configured identity header is removed before downstream HTTP handling
- **AND** trusted-header authentication does not establish a dashboard principal

### Requirement: Dashboard authorization uses resource-scoped permissions

The dashboard MUST validate resource permissions and their scopes before using any grant table. Scope `all` satisfies either scope requirement. Scope `own` satisfies an `own` requirement only.

#### Scenario: Validate the permission vocabulary

- **WHEN** a role grants a permission
- **THEN** the permission is one of `dashboard:read`, `accounts:read`, `accounts:write`, `accounts:export`, `api_keys:read`, `api_keys:write`, `api_keys:assign`, `ops:write`, `security:write`, `users:manage`, `roles:manage`, `conversations:read`, or `audit:read`
- **AND** only `dashboard:read`, `api_keys:read`, and `api_keys:write` accept scope `own`
- **AND** granting `api_keys:assign`, `accounts:export`, or `security:write` requires `api_keys:write`, `accounts:read`, or `ops:write` respectively at scope `all`

#### Scenario: Built-in role grants are validated at startup

- **WHEN** the application imports the dashboard access module
- **THEN** every built-in role grant table passes the scope and dependency rules
- **AND** a table granting `security:write` without `ops:write`, or granting `security:write` with `own` scope, is rejected with an error

#### Scenario: All scope satisfies own scope

- **WHEN** a principal holds `api_keys:read` at `all` scope
- **THEN** it satisfies a requirement for `api_keys:read` at `own` scope
- **AND** a principal holding `api_keys:read` at `own` scope does not satisfy a requirement at `all` scope

### Requirement: Built-in roles map to fixed grant tables

Each dashboard preset MUST use its fixed grant table. The session MUST return the coarse aliases first and then the scoped grants as `<permission>:<scope>`, each group sorted. A grant of `dashboard:read` at either scope yields `read`. All-scope grants of `accounts:write`, `api_keys:write`, and `ops:write` together yield `write`.

#### Scenario: Resolve a preset's grants

- **WHEN** the dashboard resolves a preset role
- **THEN** it uses the following permissions and scopes

| Role | Scope | Permissions |
| --- | --- | --- |
| Admin | all | Every permission |
| Operator | all | `dashboard:read`, `accounts:read`, `accounts:write`, `api_keys:read`, `api_keys:write`, `api_keys:assign`, `ops:write` |
| Viewer, Guest | all | `dashboard:read`, `accounts:read` |
| Member | own | `dashboard:read`, `api_keys:read`, `api_keys:write` |

#### Scenario: Admin session exposes both aliases

- **WHEN** an admin principal is issued
- **THEN** its grants contain every permission at `all` scope
- **AND** the session response `permissions` list starts with `read` and `write`, followed by every grant with scope `all`

#### Scenario: Guest session exposes the read alias and its grants

- **WHEN** a guest principal is issued
- **THEN** its grants contain exactly `dashboard:read` and `accounts:read`
- **AND** the session response `permissions` list contains exactly `read`, `accounts:read:all`, and `dashboard:read:all`, in that order

#### Scenario: Partial writer does not receive the write alias

- **WHEN** a principal is granted `dashboard:read`, `accounts:write`, and `api_keys:write` at `all` scope but not `ops:write`
- **THEN** its derived permissions contain `read` but not `write`
- **AND** the generic dashboard write gate rejects it with `read_only_access`

### Requirement: Permission denials name the missing permission

When an authenticated dashboard principal lacks a permission a route requires, the system MUST return HTTP 403 with error code `permission_required` and MUST set the error envelope `param` field to the missing permission name. The dashboard error envelope MAY carry an optional `param` string; it MUST be omitted when no parameter applies. The generic write gate MUST continue to return `read_only_access` for principals without the `write` alias.

#### Scenario: Missing specific permission

- **WHEN** a principal without `audit:read` requests `GET /api/audit-logs`
- **THEN** the response is HTTP 403
- **AND** the body is `{"error": {"code": "permission_required", "message": ..., "param": "audit:read"}}`

#### Scenario: Read-only principal on a generic mutation

- **WHEN** a guest principal requests a mutating endpoint gated by the generic write gate
- **THEN** the response is HTTP 403 with error code `read_only_access`

### Requirement: Sensitive dashboard routes are gated by their own permission

Sensitive dashboard operations MUST check the permission required for the resource at scope `all`. Requests that change a security setting also require the generic write gate.

#### Scenario: Check a sensitive operation

- **WHEN** a principal requests one of the following operations
- **THEN** the dashboard applies the indicated permission check

- `POST /api/accounts/{id}/export/auth` → `accounts:export`
- `GET /api/audit-logs` → `audit:read`
- `GET /api/conversations`, `GET /api/conversations/`, `GET /api/conversations/{id}`, `GET /api/conversation-archive/records` → `conversations:read`
- `GET /api/request-logs` with the `conversation_id` filter → `conversations:read`; request-log sensitive metadata (client IP, full user agent, conversation ID, archive lookup ID) MUST be included only for principals holding `conversations:read`
- `GET /api/dashboard/overview`, `GET /api/dashboard/projections`, `GET /api/usage/summary`, `GET /api/usage/history`, `GET /api/usage/window` → `accounts:read`
- `GET /api/models` → `dashboard:read`
- Pure account mutations — `POST /api/accounts/import`, `PATCH /api/accounts/{id}`, `DELETE /api/accounts/{id}`, `POST /api/accounts/{id}/pause`, `POST /api/accounts/{id}/reactivate`, `POST /api/accounts/{id}/probe`, `PUT /api/accounts/{id}/alias`, `PUT /api/accounts/{id}/limit-warmup`, `PUT /api/accounts/{id}/routing-policy`, `POST /api/accounts/{id}/usage-reset-credits/consume`, `POST /api/accounts/{id}/rate-limit-reset-credits/consume`, `POST /api/oauth/start`, `POST /api/oauth/complete`, `POST /api/oauth/manual-callback` → `accounts:write` (in place of the coarse write alias, so a custom role granting `accounts:write` alone can operate accounts; a guest answers `403 permission_required` naming `accounts:write`)
- `POST /api/firewall/ips`, `DELETE /api/firewall/ips/{ip}`, `POST /api/dashboard-auth/guest/password`, `DELETE /api/dashboard-auth/guest/password`, `POST /api/settings/upstream-proxy/endpoints` → `security:write`
- `PUT /api/settings` → `security:write` in addition to the generic write gate when the request body **changes** any of `totp_required_on_login`, `totp_required_for_admin_role`, `local_login_policy`, `api_key_auth_enabled`, `guest_access_enabled`, `dashboard_session_ttl_seconds`, or `hide_upstream_quota_from_api_keys` (a non-null value that differs from the stored setting); requests that re-send the stored values or omit these fields MUST remain authorized by the generic write gate alone, because the dashboard client submits the whole form on every save

#### Scenario: Write-capable principal cannot export credentials

- **WHEN** a principal holding the `write` alias but not `accounts:export` requests `POST /api/accounts/{id}/export/auth`
- **THEN** the response is HTTP 403 with error code `permission_required` and `param` `accounts:export`
- **AND** the same principal may still update the account alias

#### Scenario: Write-capable principal cannot change security settings

- **WHEN** a principal holding the `write` alias but not `security:write` sends `PUT /api/settings` with `apiKeyAuthEnabled` set to a value different from the stored one
- **THEN** the response is HTTP 403 with error code `permission_required` and `param` `security:write`
- **AND** a `PUT /api/settings` from the same principal that sets only `stickyThreadsEnabled` succeeds

#### Scenario: Full-form save with unchanged security fields needs no extra permission

- **WHEN** a principal holding the `write` alias but not `security:write` sends `PUT /api/settings` containing every settings field, with the security fields equal to their stored values and one operational field changed
- **THEN** the request succeeds and the operational change is applied

#### Scenario: Generic write gate runs before the security gate

- **WHEN** a guest principal sends `PUT /api/settings` changing `guestAccessEnabled`
- **THEN** the response is HTTP 403 with error code `read_only_access` and no `param`
- **AND** a principal holding `security:write` but not the `write` alias receives `read_only_access` for the same request

#### Scenario: Account-window projections require account read access

- **WHEN** a principal holding only `dashboard:read` requests `GET /api/dashboard/overview` or `GET /api/usage/summary`
- **THEN** the response is HTTP 403 with error code `permission_required` and `param` `accounts:read`
- **AND** `GET /api/models` succeeds for the same principal

#### Scenario: Invited Operator

- **GIVEN** an admin invited an account with the operator preset and the person accepted the invite
- **WHEN** the operator updates an account alias, creates an API key and saves `stickyThreadsEnabled`
- **THEN** each request succeeds
- **AND** `GET /api/conversations`, `GET /api/audit-logs`, `POST /api/accounts/{id}/export/auth`, `GET /api/dashboard-users`, `POST /api/firewall/ips` and `PUT /api/settings` changing `totpRequiredForAdminRole` answer `403 permission_required` naming the missing permission

#### Scenario: Invited Viewer

- **GIVEN** an admin invited an account with the viewer preset and the person accepted the invite
- **WHEN** the viewer lists accounts
- **THEN** the response is `200` with masked e-mail and no upstream account identifier
- **AND** `GET /api/api-keys` answers `403 permission_required` (`api_keys:read`)
- **AND** saving settings answers `403 read_only_access`
- **AND** changing an account alias answers `403 permission_required` for `accounts:write`

### Requirement: Dashboard route authorization is machine-verified

The test suite MUST inspect the application's registered routes, verify session and mutation guards on dashboard endpoints, and check the effective permission on sensitive routes. It MUST account for session-issuing endpoints and routes that use their own authentication.

#### Scenario: New unguarded endpoint fails CI

- **WHEN** a dashboard router adds a `POST` route whose dependency tree contains neither the generic write gate nor a non-read permission requirement
- **THEN** the route authorization matrix test fails naming that method and path

#### Scenario: Sensitive route regression fails CI

- **WHEN** `GET /api/audit-logs` is changed to require only a dashboard session
- **THEN** the route authorization matrix test fails naming the route and its current requirements

### Requirement: Dashboard authentication resolves against user accounts

The system SHALL decide whether a dashboard install requires sign-in, who a session belongs to, and what that session may do from `dashboard_users`. The schema SHALL carry no second copy of a dashboard credential: `dashboard_settings` no longer holds `password_hash`, `totp_secret_encrypted` or `totp_last_verified_step`, and nothing MAY re-derive sign-in state from a settings column. The derived local auth state MUST expose: whether any account exists, the number of active accounts, the number of active accounts holding a password, whether sign-in is required (an active account holds a password or an external identity), and the id of the sole active password-holding account when exactly one exists. The state MUST be served from a per-process cache with a time-to-live of at most 5 seconds that is dropped whenever the `dashboard_users` cache-invalidation namespace is bumped, and every user write MUST bump that namespace. An install whose state does not require sign-in MUST keep today's behaviour: local requests act as the implicit admin (`auth_method` `local_bootstrap`) and remote requests require the bootstrap token or guest access.

#### Scenario: Passwordless install is unchanged

- **GIVEN** no active account holds a password or identity
- **WHEN** a local request reaches a dashboard route
- **THEN** it is served as the implicit admin with no user id
- **AND** a remote request without guest access is refused with `bootstrap_required`

#### Scenario: Authentication reads account credentials

- **GIVEN** a database at head
- **WHEN** the schema is inspected and the session dependency evaluates a request
- **THEN** `dashboard_settings` carries none of the three legacy credential columns and the decision is taken from the accounts alone

### Requirement: Session cookies bind to an account and are re-validated on every request

Account session cookies SHALL carry payload version `2` with the account id (`uid`), the account's `session_generation` at issue time (`sg`), issued-at and expiry times, whether the password (`pv`) and TOTP (`tp`) steps were completed, the authentication method (`am`), and optionally the unix time of the account's last step-up re-verification (`su`). Guest cookies SHALL carry version `2`, a `guest` marker, and the guest session generation (`gg`). Cookies whose payload lacks version `2`, carries the previous keys (`pw`, `tv`, `role`, `gv`), or is malformed MUST be rejected. On every request the system MUST load the account named by `uid` and refuse the session with `401 authentication_required` when the account does not exist, is not `active`, or its `session_generation` differs from `sg`. The principal built for a valid account session MUST carry the account id, username, role slug, authentication method, the grants resolved from the account's role, and `su` as `step_up_verified_at`; its wire `role` MUST remain `admin`. A session minted for an account carrying the break-glass designation SHALL additionally set the emergency marker (`bg`) on the same version-2 payload; the marker is optional and its absence means false, so cookies minted before this release keep decoding and the payload version does not change. The principal built from such a cookie MUST carry the marker.

#### Scenario: Previous-release cookie is refused

- **WHEN** a request presents a cookie whose payload uses the `pw`/`tv`/`role` keys
- **THEN** the session is treated as absent and protected routes answer `401 authentication_required`

#### Scenario: Disabled account loses its sessions

- **GIVEN** an account with an outstanding session cookie
- **WHEN** the account's `status` becomes `disabled`
- **THEN** requests carrying that cookie answer `401 authentication_required`

#### Scenario: Generation bump revokes cookies

- **GIVEN** an account with an outstanding session cookie
- **WHEN** the account's `session_generation` is incremented
- **THEN** requests carrying that cookie answer `401 authentication_required`
- **AND** a cookie issued after the bump is accepted

#### Scenario: Cookie without a step-up

- **WHEN** a version-2 cookie carries no `su`
- **THEN** the session is accepted and its principal's `step_up_verified_at` is absent

#### Scenario: Emergency session is marked

- **GIVEN** a break-glass admin completes its password and TOTP steps
- **WHEN** the session cookie is decoded
- **THEN** it carries the emergency marker and the session response reports the emergency session
- **AND** a session minted for any other account carries no marker

#### Scenario: Cookie minted before this release still decodes

- **WHEN** a version-2 cookie without the emergency marker is presented
- **THEN** the session is accepted and reports no emergency session

### Requirement: Password login resolves the account

`POST /api/dashboard-auth/password/login` SHALL accept `{username?, password}`; `username` MUST be at most 64 characters. Usernames MUST be normalized by trimming and case-folding before lookup, and only usernames matching `[a-z0-9._-]{1,64}` after normalization MAY be recorded in the audit log (others are recorded as null with reason `invalid_username`). When `username` is omitted the system MUST use the sole active password-holding account if exactly one exists and otherwise answer `422 username_required` without consuming any rate-limit budget. When no active account holds a password the system MUST answer `400 password_not_configured` without consuming budget. Any credential failure — unknown username, inactive account, wrong password — MUST answer `401 invalid_credentials` with an identical body. A successful login MUST record the account's `last_login_at`, issue a version-2 account cookie with `pv` true and `tp` false, and audit `login_success` with the username unless a TOTP step follows. Local password sign-in SHALL additionally obey `local_login_policy`: under `enabled` (the default) every active password-holding account may sign in, under `admins_only` only an account holding the admin preset may, and under `break_glass_only` only a **qualifying** break-glass account may — the designation alone SHALL NOT admit, because every upgraded install carries the designation on an `admin` row with no second factor and admitting it would leave the strictest policy with a password-only admin door, weaker than `admins_only`. That cannot lock an install out: the policy cannot be tightened while the qualifying count is zero, and while it is tightened no mutation may take the last qualifying account away, so `break_glass_only` implies at least one admissible account; a designated account that has not enrolled yet is still admitted under `enabled` and `admins_only`, where it enrols. A refusal by policy MUST answer `401 invalid_credentials` with the same body, the same status and the same single password-hash comparison as every other credential failure, and MUST audit `login_failed` with `reason: login_policy` and the username. An account carrying the break-glass designation **that holds a TOTP secret** MUST always complete that second factor, whatever `totp_required_on_login` and `totp_required_for_admin_role` say: its password step MUST NOT issue a fully verified session on its own but leave the session pending (`200` with `authenticated: false` and `totp_required_on_login: true`), and every other dashboard route MUST answer `401 totp_required` until `POST /api/dashboard-auth/totp/verify` completes it. The designation on its own MUST NOT require a factor the account does not hold; that account is specified by **A designation without a second factor signs in as an ordinary admin**.

#### Scenario: Single-account install signs in without a username

- **GIVEN** exactly one active account holds a password
- **WHEN** `{password}` is submitted without a username
- **THEN** the session is issued for that account

#### Scenario: Second account makes the username mandatory

- **GIVEN** two active accounts hold passwords
- **WHEN** `{password}` is submitted without a username
- **THEN** the response is `422 username_required`
- **AND** the per-client failure counter is not incremented

#### Scenario: Unknown and wrong-password failures are indistinguishable

- **WHEN** one login names an account that does not exist and another names a real account with the wrong password
- **THEN** both answer `401 invalid_credentials` with the same body

#### Scenario: Policy refuses an ordinary account

- **GIVEN** `local_login_policy` is `break_glass_only` and an active operator holds a password
- **WHEN** the operator submits its correct password
- **THEN** the response is `401 invalid_credentials`, byte-identical to the answer for an unknown username
- **AND** an audit row `login_failed` records `reason: login_policy` for that username

#### Scenario: Policy admits the account it is meant to admit

- **GIVEN** the same install and a break-glass admin holding a password and a TOTP secret
- **WHEN** it submits its correct password
- **THEN** the session is issued pending (`authenticated: false`, `totp_required_on_login: true`) and a protected request answers `401 totp_required`
- **AND** `/totp/verify` with a valid code completes the sign-in

#### Scenario: The strictest policy refuses a designation that has not enrolled

- **GIVEN** `local_login_policy` is `break_glass_only` and the designated `admin` account has no TOTP secret
- **WHEN** it submits its correct password
- **THEN** the response is `401 invalid_credentials`, byte-identical to the answer for an unknown username
- **AND** the same account signs in normally once the policy is `enabled` or `admins_only`

#### Scenario: Break-glass sign-in needs a second factor even with every TOTP toggle off

- **GIVEN** `totp_required_on_login` and `totp_required_for_admin_role` are both off, `local_login_policy` is `enabled`, and a break-glass admin holds a TOTP secret
- **WHEN** it submits its correct password
- **THEN** no verified session is issued: the session is pending and a protected request answers `401 totp_required`
- **AND** a non-break-glass admin on the same install signs in with the password alone

### Requirement: Per-user TOTP with an enrolment state

TOTP secrets and replay counters SHALL be stored per account and operated on the signed-in account (`/totp/setup/start` labels the otpauth URI with the username, `/totp/setup/confirm` stores the account's secret, `/totp/verify` and `/totp/disable` check the account's secret and advance its replay counter). These routes SHALL accept a password session or, in `trusted_header` mode, the account the identity header resolves to, so an account without a password can enrol its only step-up method: for such an account `/totp/verify` SHALL set the step-up cookie instead of a session cookie, `/totp/disable` SHALL require only a valid code, and `/totp/disable` SHALL answer `{status, stepUpAvailable}` where `stepUpAvailable` is false when the account holds no password. The global `totp_required_on_login` setting SHALL mean that every account with a password must complete TOTP. When it is enabled and the account has a secret, a session without `tp` MUST be refused with `401 totp_required`. When it is enabled and the account has no secret, the session MUST be issued in the `totp_enrollment_required` state: `GET /api/dashboard-auth/session` reports `totp_enrollment_required: true`, and only the following self-service routes serve the session: `GET /api/dashboard-auth/session`, `POST /api/dashboard-auth/totp/setup/start`, `POST /api/dashboard-auth/totp/setup/confirm`, `POST /api/dashboard-auth/totp/verify`, `POST /api/dashboard-auth/logout`, `POST /api/dashboard-auth/logout-all`, `GET /api/dashboard-auth/me`, and `POST /api/dashboard-auth/password/change`. Every other dashboard route — including the guest-password, guest logout-all, password-removal and TOTP-disable routes under the same prefix — MUST answer `403 totp_enrollment_required`. Password verification MUST run exactly one password-hash comparison whether or not the named account exists or holds a password, so response timing does not reveal which usernames are real. While `local_login_policy` is not `enabled`, `/totp/disable` MUST first run the shared break-glass guard and MUST answer `409 last_break_glass_protected` when removing the secret would leave the install with no qualifying break-glass account; the secret is unchanged and the refusal names no other account.

#### Scenario: Account without a secret must enrol first

- **GIVEN** `totp_required_on_login` is enabled and the signed-in account has no TOTP secret
- **WHEN** the account requests `/api/settings`
- **THEN** the response is `403 totp_enrollment_required`
- **AND** `/api/dashboard-auth/session` answers `200` with `totp_enrollment_required: true`
- **AND** `/api/dashboard-auth/totp/setup/start` succeeds
- **AND** `POST /api/dashboard-auth/guest/password`, `DELETE /api/dashboard-auth/password` and `POST /api/dashboard-auth/totp/disable` answer `403 totp_enrollment_required`

#### Scenario: Replayed code is refused for the account

- **WHEN** a TOTP code already accepted for the account's current step is submitted again
- **THEN** the request answers `400 invalid_totp_code`
- **AND** the account's replay counter is unchanged

#### Scenario: Reverse-proxy account enrols without a password

- **GIVEN** a trusted-header account with no password
- **WHEN** it calls `/totp/setup/start` and `/totp/setup/confirm` with a valid code
- **THEN** both succeed and the account's secret is stored
- **AND** `/totp/disable` with a valid code answers `{status: "ok", stepUpAvailable: false}`

#### Scenario: The last break-glass account cannot remove its own second factor

- **GIVEN** `local_login_policy` is `admins_only` and the signed-in account is the only qualifying break-glass account
- **WHEN** it posts a valid code to `/totp/disable`
- **THEN** the response is `409 last_break_glass_protected` and the account keeps its secret
- **AND** the same request succeeds once a second qualifying break-glass account exists

### Requirement: Roles without all-scope dashboard read are refused at the session gate

Until own-scoped dashboard views declare their own route requirements, the session dependency MUST refuse any account session whose resolved grants do not include `dashboard:read` at scope `all` with `403 permission_required` and `param: dashboard:read`. Signing in as such an account MUST still succeed and `GET /api/dashboard-auth/session` MUST still describe the session, so the account can be told why it sees nothing.

#### Scenario: Member account cannot read all-scope views

- **GIVEN** an active account holding the `member` preset with a password
- **WHEN** it signs in and requests `GET /api/accounts` and `GET /api/request-logs`
- **THEN** the login answers `200` and `GET /api/dashboard-auth/session` reports `authenticated: true`
- **AND** both reads answer `403 permission_required` with `param: dashboard:read`

### Requirement: First-run setup is compare-and-set

`POST /api/dashboard-auth/password/setup` MUST write the first credential with a compare-and-set, and MUST identify the row it may re-arm by that row's deterministic compat id and break-glass designation rather than by its username, so an account renamed after bootstrap is still the account setup re-arms: a missing row is inserted (a concurrent insert fails on the unique id and username), an existing bootstrap row is re-armed only while it is **not an active account holding a password** — the same fact the refusal above tests, re-read inside the statement — and when zero rows change the request MUST answer `409 password_already_configured` and MUST NOT touch the bootstrap token. The condition MUST NOT be narrowed to `password_hash IS NULL`: a disabled bootstrap row still holds its hash, so such a row would never match again and the install could neither sign in (the local form refuses every non-active account) nor ever set a password — with no in-product way back. Because the row setup hands back is the install's way in, the same statement MUST restore the state setup promises: `active`, the admin preset, and a manually sourced role. Setup is refused only while an active account holds a password: accounts that sign in through an external identity alone do not count, so a reverse-proxy install can still create the local break-glass password account. Exactly one of any set of concurrent setups succeeds and only its password signs in. The request body carries no username and the bootstrap screen offers no username field; the account is created as `admin` and may be renamed afterwards through account management.

#### Scenario: Concurrent setups admit exactly one password

- **WHEN** two `POST /api/dashboard-auth/password/setup` requests race
- **THEN** one answers `200` and the other `409 password_already_configured`
- **AND** only the password of the `200` response signs in

#### Scenario: Proxy accounts do not block the break-glass admin

- **GIVEN** a trusted-header install whose only accounts were created from proxy identities
- **WHEN** a proxy-authenticated admin runs the password setup
- **THEN** the `admin` account is created with that password and signs in without the header

#### Scenario: Re-bootstrap after a rename

- **GIVEN** the bootstrap account was renamed to `alice` and `DELETE /api/dashboard-auth/password` left its credential-less row in place
- **WHEN** `POST /api/dashboard-auth/password/setup` is called
- **THEN** the response is `200`, the row named `alice` holds the new password, and no second account is created

#### Scenario: Re-bootstrap after the account was disabled

- **GIVEN** a reverse-proxy install whose bootstrap account was disabled while still holding its password hash, so no active account holds a password
- **WHEN** an account that manages users runs `POST /api/dashboard-auth/password/setup`
- **THEN** the response is `200`, that same row is active, admin-preset and still designated, and it holds the new password
- **AND** the new password signs in through the local form while the one it replaced does not

### Requirement: Guest cookies carry the generation they were verified against

The guest login MUST read the settings row once from the database, verify the guest credential against that row, and stamp the cookie with that same row's `guest_session_generation`; it MUST NOT re-read the generation after verification.

#### Scenario: Guest password enabled between check and mint

- **GIVEN** passwordless guest access and a guest login whose credential check has just passed
- **WHEN** an admin enables a guest password (bumping the generation) before the cookie is minted
- **THEN** the minted cookie carries the pre-bump generation and is refused on the next request

### Requirement: Session revocation and self-service account routes

`POST /api/dashboard-auth/password/change` SHALL, after verifying the current password, store the new hash, increment the account's `session_generation`, and return a fresh cookie for the caller whose lifetime does not exceed the remaining lifetime of the replaced session, so every other session of the account ends while the caller stays signed in. `POST /api/dashboard-auth/logout-all` SHALL require a password-verified account session, increment the account's `session_generation`, clear the caller's cookie, and audit `user_sessions_revoked`. `DELETE /api/dashboard-auth/password` SHALL be allowed only when the caller is the single active account and holds no external identity; otherwise it MUST answer `409 other_users_exist`. When allowed it MUST clear the account's password, TOTP secret, replay counter, and identities, keep the account row, increment its generation, regenerate the bootstrap token as before, and audit `password_removed`. A later `POST /api/dashboard-auth/password/setup` on that passwordless install MUST re-arm the same account. `GET /api/dashboard-auth/me` SHALL return `{id, username, display_name, email, role: {id, slug, name, kind}, auth_method, totp_configured, must_change_password}` for a fully authenticated account session and `401 user_account_required` for guests, implicit admins, and unauthenticated callers.

#### Scenario: Password change keeps this device signed in and signs out the others

- **GIVEN** the same account is signed in from two clients
- **WHEN** one client changes the password
- **THEN** that client receives a new cookie and keeps access
- **AND** the other client's requests answer `401 authentication_required`

#### Scenario: Logout everywhere

- **GIVEN** the same account is signed in from two clients
- **WHEN** one client calls `POST /api/dashboard-auth/logout-all`
- **THEN** both clients' previous cookies are refused

#### Scenario: Password removal refused with other accounts

- **GIVEN** two active accounts exist
- **WHEN** the admin calls `DELETE /api/dashboard-auth/password`
- **THEN** the response is `409 other_users_exist`

### Requirement: Session response describes the account and the login screen

`GET /api/dashboard-auth/session` (and the session-issuing endpoints) SHALL add the optional fields `user` (`{id, username, display_name, role: {id, slug, name, kind}}` or null), `auth_method`, `must_change_password`, `totp_enrollment_required`, `login`, `access_summary`, `assignable_role_ids`, and `step_up`. `login` MUST be present for every caller, MUST never contain a username, MUST set `username_field` to `hidden` exactly when one active account holds a password and to `shown` otherwise, MUST list the active providers in `providers` (`{kind, provider_key, label, login_url}`; `password` first, `trusted_header` when active, `oidc` when active; `login_url` is the provider's own sign-in start path for a redirect-style provider and null for the others), MUST set `pending_identity` to true exactly when the request carried a provider identity that resolved to no active account, and MUST report `local_login` as the effective `local_login_policy` (`enabled`, `admins_only` or `break_glass_only`) so the login screen knows whether the local password form is shown, collapsed behind a link, or reachable only at `/login?local=1`. `login` MUST NOT name the break-glass account or any other username to an unauthenticated caller; the account name is served only to the authenticated `security:write` caller who can act on it. `access_summary` (`users_total`, `users_active`, `users_invited`, `users_disabled`, `pending_invites`, `non_admin_users`, `custom_roles`, `providers_enabled` = the active provider kinds, `role_mappings`, `scim_tokens`, `audit_sinks`, `local_login_policy`) and a non-empty `assignable_role_ids` MUST be returned only to an authenticated principal holding `users:manage`; every other caller MUST receive `null` and `[]`. `assignable_role_ids` MUST list exactly the `admin`, `operator`, and `viewer` presets in this release (`member` becomes assignable when own-scoped views ship; `guest` never). `step_up` (`{verified_at, expires_at, methods}`) MUST be returned for signed-in accounts only: `verified_at`/`expires_at` are set when a step-up recorded for the account is still within 300 seconds (from the session cookie's `su` or the step-up cookie) and null otherwise, and `methods` lists the factors the account must present (`password`, `totp`, both, `oidc`, or none); every other caller MUST receive `null`. `break_glass_session` MUST be true exactly when the session was minted for an account carrying the break-glass designation and false otherwise (never null for a signed-in account), so the header can show the emergency-session indicator. `permissions` MUST keep the `read`/`write` aliases and additionally list every grant as `<permission>:<scope>`. `role` MUST remain `admin` or `guest`. `password_required` MUST equal the derived "sign-in required" state, except that a header-less request in `trusted_header` mode while no active account holds a password reports `password_required=false` and `authenticated=false` (the client shows the reverse-proxy notice, not a login form). A trusted-header request resolved to an account SHALL be described like that account's session (`authenticated=true`, `user`, `auth_method=trusted_header`, the account's permissions, team facts when it holds `users:manage`); `password_session_active` reports whether a fallback password cookie the login policy admits also rode along, which an OIDC session is not.

#### Scenario: Signed-in admin sees the account block and the summary

- **WHEN** an admin account requests the session
- **THEN** `user.username` is the account's username, `auth_method` is `password`, `login.username_field` is `hidden`
- **AND** `access_summary.users_total` counts every account and `permissions` contains `read`, `write`, and `users:manage:all`

#### Scenario: Guest and unauthenticated callers get no team facts

- **WHEN** a guest session or an unauthenticated client requests the session
- **THEN** `access_summary` is null, `assignable_role_ids` is empty, `user` is null and `step_up` is null
- **AND** `login` is present without any username

#### Scenario: Refused proxy identity

- **WHEN** a trusted-header request whose identity resolves to no active account asks for the session
- **THEN** `authenticated` is false, `user` is null and `login.pending_identity` is true

#### Scenario: Step-up block follows the account

- **GIVEN** a password account without TOTP that signed in 301 seconds ago and has not stepped up since
- **WHEN** it requests the session
- **THEN** `step_up` is `{verified_at: null, expires_at: null, methods: ["password"]}`
- **AND** after a successful `/step-up` the block carries `verified_at` and `expires_at = verified_at + 300`

#### Scenario: Unauthenticated caller learns the policy but no name

- **GIVEN** `local_login_policy` is `break_glass_only`
- **WHEN** an unauthenticated client requests the session
- **THEN** `login.local_login` is `break_glass_only` and `login.providers` lists the active providers
- **AND** the response contains no username and `access_summary` is null

#### Scenario: Emergency session is reported

- **WHEN** a break-glass admin that completed both factors requests the session
- **THEN** `break_glass_session` is true
- **AND** the same field is false for every other signed-in account

#### Scenario: An active OIDC provider is advertised with its start path

- **GIVEN** an enabled and active OIDC row labelled by the operator
- **WHEN** any caller requests the session
- **THEN** `login.providers` contains an entry of kind `oidc` carrying that label and a `login_url` of the OIDC sign-in start path
- **AND** the entry disappears when the row is disabled, and the client that does not know the kind ignores it

### Requirement: Invite acceptance routes

`GET /api/dashboard-auth/invite/{token}` SHALL be unauthenticated, rate limited per client (30 per 60 s, `429 invite_rate_limited` with `Retry-After`), and SHALL answer `{roleName, inviterDisplayName, suggestedUsername, usernameLocked, expiresAt}` for a live invite (`inviterDisplayName` is the inviter's display name, else username, else null) and one `404 invite_not_found` for an expired, consumed, revoked, or unknown token. `POST /api/dashboard-auth/invite/accept` `{token, username?, password, displayName?}` SHALL be unauthenticated and SHALL: answer `409 already_signed_in` when the request carries a valid account session cookie; apply the same password policy as `/password/setup`; be rate limited per client (8 per 60 s) and per token hash (5 per 60 s) with `429 invite_rate_limited`; answer `404 invite_not_found` for any token that is not live; allow `username` to replace the pre-filled one unless the invite is `usernameLocked` (`422 username_locked`), subject to the username shape (`422 validation_error`) and uniqueness (`409 username_taken`); consume the invite compare-and-set with the presented token hash in the predicate, so a second accept of the same token, or an accept whose token was rotated by a resend between lookup and consume, answers `404`; a username collision that the pre-check missed MUST still answer `409 username_taken` and leave the invite unconsumed; set the account's password, display name, `status=active`, `last_login_at`, increment its `session_generation`; audit `invite_accepted` with the new account as actor; and issue a v2 account session with the same TTL and TOTP-enrolment rules as password login. Cross-site requests to `/invite/accept` are refused by the origin check like every other mutation.

#### Scenario: Lookup and acceptance

- **WHEN** a signed-out browser opens the invite link and then posts the token with a password
- **THEN** the lookup answers `200` with the role name and suggested username, the accept answers `200` with `authenticated: true` and a session cookie, and `GET /api/dashboard-auth/me` works

#### Scenario: A link works once

- **WHEN** the same token is posted again from another client
- **THEN** the response is `404 invite_not_found`

#### Scenario: Signed-in browsers do not consume invites

- **GIVEN** a valid account session cookie
- **WHEN** the client posts a valid token to `/invite/accept`
- **THEN** the response is `409 already_signed_in` and the invite stays live

#### Scenario: Rate limits

- **WHEN** a client exceeds 30 lookups or 8 accept attempts within a minute, or 5 attempts for one token
- **THEN** the next request answers `429 invite_rate_limited`

### Requirement: Invite tokens never reach the logs

Rendered log lines (access logs, error lines) that contain `/api/dashboard-auth/invite/<token>` MUST have the token segment replaced by `[REDACTED]` at every log level; `/api/dashboard-auth/invite/accept` stays readable.

#### Scenario: Access log

- **WHEN** a request for `/api/dashboard-auth/invite/<40-character token>` is logged
- **THEN** the rendered line contains `/api/dashboard-auth/invite/[REDACTED]`

### Requirement: Password removal is refused while an invite is pending

`DELETE /api/dashboard-auth/password` SHALL, under the same write-intent serialisation as account mutations, additionally refuse with `409 other_users_exist` while any live (unconsumed, unrevoked, unexpired) invite exists, so a passwordless install can never become one where sign-in is mandatory again but no admin holds a password.

#### Scenario: Pending invite blocks removal

- **GIVEN** the only active admin has invited a viewer
- **WHEN** the admin removes the dashboard password
- **THEN** the response is `409 other_users_exist`
- **AND** after revoking the invite the same call answers `200`

### Requirement: Self-service profile edit

`PATCH /api/dashboard-auth/me` `{displayName?, email?}` SHALL require a fully authenticated account session (an unenrolled account under the TOTP policy may use it), SHALL update only the fields present (`null` clears), SHALL normalise the e-mail and refuse a taken one with `409 email_taken` and an invalid one with `422 validation_error`, SHALL audit `user_updated` with the account as actor, and SHALL return the same shape as `GET /api/dashboard-auth/me`.

#### Scenario: Edit own profile

- **WHEN** an account patches its display name and e-mail
- **THEN** the response echoes the trimmed display name and lower-cased e-mail, and a second account cannot claim that e-mail

### Requirement: Pending invites are counted in the access summary

`access_summary.pending_invites` in the session response SHALL equal the number of live invites (not consumed, not revoked, not expired) of `invited` accounts.

#### Scenario: Count follows the lifecycle

- **WHEN** an admin creates an account and the person accepts
- **THEN** `pending_invites` is `1` before acceptance and `0` after

### Requirement: Admin-level accounts

An account SHALL count as *admin-level* when the resolved grant table of its role holds at least one privileged permission: `security:write`, `users:manage`, `roles:manage`, `accounts:export`, `conversations:read` or `audit:read`. The admin preset is therefore admin-level by definition; a custom role becomes admin-level as soon as it holds one of these permissions; the operator, member, viewer and guest presets never are. The definition MUST be derived from the grant table (`is_admin_level(grants)`), not stored, so that a role's classification follows its grants without a second source of truth.

#### Scenario: Presets

- **WHEN** the admin, operator and viewer grant tables are classified
- **THEN** admin is admin-level and operator and viewer are not

#### Scenario: Custom role with one privileged permission

- **GIVEN** a custom role granting `dashboard:read`, `accounts:read` and `audit:read`
- **WHEN** it is classified
- **THEN** it is admin-level

### Requirement: TOTP may be required for admin-level accounts only

The dashboard settings row SHALL carry a boolean `totp_required_for_admin_role` (default false, migrated with a server default so existing installs keep today's behaviour). The TOTP policy binding an account SHALL be `totp_required_on_login OR (totp_required_for_admin_role AND is_admin_level(grants))`, evaluated by one predicate that the session dependency, the dashboard-auth management-session checks, the login audit branch and `GET /api/dashboard-auth/session` all use, so the enrolment state reported to the client can never differ from the one enforced on requests. When the policy binds an account that has a secret, a session without TOTP verification MUST be refused with `401 totp_required`; when it binds an account without a secret, the session MUST be issued in the `totp_enrollment_required` state with exactly the self-service routes of "Per-user TOTP with an enrolment state" open. Accounts the policy does not bind (for example an operator or viewer while only the admin-role toggle is on) MUST sign in and work exactly as with both toggles off. `totp_required_for_admin_role` on its own MUST NOT make a passwordless install require a login, and MUST NOT affect the implicit admin principals (local bootstrap, trusted header, disabled auth), which have no account.

#### Scenario: Admin-role requirement binds an admin without a secret

- **GIVEN** `totp_required_for_admin_role` is on and `totp_required_on_login` is off
- **AND** an admin-preset account with a password and no TOTP secret is signed in
- **WHEN** it requests `/api/settings`
- **THEN** the response is `403 totp_enrollment_required`
- **AND** `/api/dashboard-auth/session` answers `200` with `totp_enrollment_required: true`
- **AND** after enrolling, the same session answers `401 totp_required` until the code is verified

#### Scenario: Operator is unaffected

- **GIVEN** the same install
- **WHEN** an operator account without a TOTP secret signs in
- **THEN** the login response and the session report `totp_enrollment_required: false` and `/api/settings` answers `200`

#### Scenario: Custom role holding a privileged permission is bound

- **GIVEN** the same install and an account whose custom role grants `audit:read`
- **WHEN** it requests `/api/dashboard/overview`
- **THEN** the response is `403 totp_enrollment_required`

### Requirement: Enabling a TOTP requirement needs the acting account's own secret

Turning `totp_required_on_login` or `totp_required_for_admin_role` from off to on through `PUT /api/settings` MUST be refused with `400 invalid_totp_config` unless the acting account holds a TOTP secret; the guard MUST read the acting account's secret (the user row) and MUST fire only on the off→on transition so that saving other settings while a requirement is on is not refused for accounts without a secret. No further condition SHALL gate either transition: the state of any other account, including the account the install bootstrapped, MUST NOT refuse it, and the settings response MUST NOT report a per-account compatibility fact. The settings response SHALL NOT carry a per-account `totpConfigured` (it lives in the session response, which is not cached across accounts); it SHALL report `usersWithoutTotpCount` as the number of active password accounts without a secret and `adminsWithoutTotpCount` as the subset of those that are admin-level. `totp_required_for_admin_role` SHALL be a security field of `PUT /api/settings` and SHALL appear in the `settings_changed` audit details when its value changes. Removing the dashboard password on a single-account install (`DELETE /api/dashboard-auth/password`) SHALL reset both requirements, so the next bootstrap starts with neither.

#### Scenario: Actor without a secret cannot enable either requirement

- **GIVEN** a signed-in admin without a TOTP secret
- **WHEN** it sends `PUT /api/settings` with `totpRequiredForAdminRole: true`, or with `totpRequiredOnLogin: true`
- **THEN** the response is `400 invalid_totp_config` and the setting is unchanged

#### Scenario: Enabling global two-factor with an unenrolled migrated admin

- **GIVEN** the migrated `admin` account has a password and no TOTP secret, and a second admin has enrolled
- **WHEN** the second admin sends `PUT /api/settings` with `totpRequiredOnLogin: true`
- **THEN** the response is `200`, the requirement is on, and the migrated account is held at the enrolment gate at its next sign-in
- **AND** no response of the settings API reports a compatibility state for that account

#### Scenario: Password removal clears both requirements

- **GIVEN** a single-account install with `totp_required_for_admin_role` on
- **WHEN** the admin removes the dashboard password and a new password is set up
- **THEN** the new admin reads `/api/settings` with `200` and both requirements are off

#### Scenario: Counts and enabling after enrolment

- **GIVEN** two admin-preset accounts, one operator, one viewer and one account with a custom role granting `audit:read`, none with a secret
- **WHEN** the first admin reads `/api/settings`
- **THEN** `usersWithoutTotpCount` is 5 and `adminsWithoutTotpCount` is 3
- **WHEN** that admin enrols and sends `PUT /api/settings` with `totpRequiredForAdminRole: true`
- **THEN** the response is `200` with `totpRequiredForAdminRole: true`, `usersWithoutTotpCount` 4 and `adminsWithoutTotpCount` 2
- **AND** an operator's `PUT /api/settings` changing only `stickyThreadsEnabled` still succeeds

### Requirement: Trusted-header requests resolve to accounts

When `dashboard_auth_mode` is `trusted_header` and the request carries the singular trusted identity header, the session dependency SHALL resolve the identity through the identity resolver and serve the request as a **user principal** of the resolved account (its role's grants, `auth_method=trusted_header`, `auth_mode=trusted_header`, audit actor = the account) instead of an implicit admin. A role without `dashboard:read` at scope `all` is refused with `403 permission_required`. When the identity is refused (no account, or a disabled account) and the request also carries a password-verified cookie of an active account, that account SHALL be served only when `local_login_policy` admits it — `enabled` admits every active account, which is today's behaviour and therefore a no-op for the operator and viewer sessions that already work; `admins_only` admits an account holding the admin preset; `break_glass_only` admits a **qualifying** break-glass account and not a bare designation, exactly as the local password form does, so the strictest policy is never the weaker of the two here either — the emergency admin stays reachable while the proxy asserts a stranger, and a cookie the policy does not admit is treated as absent. The ad-hoc fallback branch is replaced by this one policy decision, which the session gate and the session response MUST read from the same function so `password_session_active` never advertises a fallback the gate would refuse. A resolved header account always wins over a cookie. Otherwise a refused identity SHALL answer `401 identity_not_provisioned` and a disabled account `401 account_disabled`. A header whose provider row is disabled, or whose trimmed value is empty or longer than 512 characters, SHALL be treated as absent (`401 proxy_auth_required`). Requests without the header keep today's behaviour (`401 proxy_auth_required` unless a password session is present). The TOTP policy is not applied to header sessions in this release.

#### Scenario: Header user is an account

- **WHEN** the proxy sends `alice@example.com` on a fresh trusted-header install
- **THEN** the request is served as the new account `alice.example.com` and audit rows written by that request carry its user id

#### Scenario: Refused identity

- **GIVEN** the trusted-header provider refuses unknown identities
- **WHEN** an unknown identity requests a protected route
- **THEN** the response is `401 identity_not_provisioned`

#### Scenario: Break-glass cookie behind a refused identity

- **GIVEN** the provider refuses unknown identities and the caller holds the `admin` password session
- **WHEN** the proxy asserts a stranger on a protected route
- **THEN** the request is served as `admin`, while the same request without the cookie answers `401 identity_not_provisioned`
- **AND** a request whose header resolves to an account is served as that account even with the cookie

#### Scenario: The default policy leaves the fallback untouched

- **GIVEN** `local_login_policy` is `enabled` and an operator holds a password-verified cookie
- **WHEN** the proxy asserts a stranger on a protected route
- **THEN** the request is served as that operator, exactly as it is today

#### Scenario: A tightened policy narrows the fallback

- **GIVEN** the same request while `local_login_policy` is `break_glass_only`
- **THEN** the response is `401 identity_not_provisioned` and the session response reports `password_session_active` false
- **AND** the same request with a **qualifying** break-glass admin's cookie is served as that admin

### Requirement: Break-glass setup behind the proxy needs a managing account

In `trusted_header` mode `POST /api/dashboard-auth/password/setup` SHALL apply the ordinary session dependency and require `users:manage`: a bare request answers `401 proxy_auth_required`, a refused identity `401 identity_not_provisioned`, a resolved account without `users:manage` `403 permission_required`; only then is the local `admin` created. The route MUST NOT create an account for a request that carries neither a resolved header identity nor a valid password session.

#### Scenario: Only a managing account creates the break-glass admin

- **GIVEN** proxy-created accounts exist
- **WHEN** the setup is posted without the header, with a refused identity, and with a viewer's identity
- **THEN** the answers are `401 proxy_auth_required`, `401 identity_not_provisioned` and `403 permission_required`, and no `admin` account exists
- **AND** the same request from an admin's identity answers `200`

### Requirement: The username admin is reserved

`admin` SHALL remain reserved for the local break-glass account even though that account may be renamed away from it: `POST /api/dashboard-users`, the username edit of `POST /api/dashboard-auth/invite/accept` and a `username` change through `PATCH /api/dashboard-users/{id}` MUST refuse the name with `422 validation_error`, and the just-in-time username derived for an external identity MUST skip it. The rename is therefore one-way — the bootstrap account may leave the name and MUST NOT be able to return to it, and no other account may take it — so the name cannot come to mean a different account than the recovery documentation says it does. The reservation SHALL be a rule about the *name* only: no refusal, gate or credential path MAY identify the bootstrap account by it, and first-run setup MUST re-arm on the row's deterministic compat id and break-glass designation instead, answering `409 password_already_configured` for any other row.

#### Scenario: Reserved name

- **WHEN** an admin creates an account named `Admin`, an invitee renames themselves to `admin`, or an admin renames an account to `admin`
- **THEN** all three answer `422`, and a stray non-break-glass row named `admin` is never re-armed by setup

#### Scenario: A proxy identity called admin still gets its own name

- **GIVEN** a trusted-header install
- **WHEN** the header first carries `admin`
- **THEN** the account created for that identity is named `admin-2` and the bootstrap account is untouched

### Requirement: Sensitive mutations require a recent step-up

Every non-safe request (`POST`, `PUT`, `PATCH`, `DELETE`) authorised by `security:write`, `users:manage`, `roles:manage` or `accounts:export` (the `STEP_UP_PERMISSIONS` set) SHALL additionally require that the acting account re-verified a credential within the last 300 seconds. `PUT /api/settings` SHALL require it exactly when the request changes the stored value of a security field (the existing changed-field rule). Reads SHALL never require it. Principals without an account (the implicit local admin, the disabled-auth principal) have nothing to re-verify and SHALL NOT be gated; every account principal SHALL be, whatever provider signed it in, and a provider's `idp_mfa_enforced` flag SHALL NOT waive it. The step-up is recorded by the `su` claim of the session cookie, by the step-up cookie for the same account, or by a password session of the same account accompanying a trusted-header request. When none is fresh the request SHALL answer `403 step_up_required` with `param` naming the permission and `details.methods` listing the factors the account must present (`password` when it holds a password hash, `totp` when it holds a TOTP secret, both when it holds both, and `oidc` when it holds neither but has an identity on an active OIDC provider); when the account has no factor at all the request SHALL answer `403 step_up_unavailable` with the message "Set up two-factor authentication or a local password to change security settings".

#### Scenario: Stale session is asked to confirm

- **GIVEN** a password account whose last step-up is older than 300 seconds
- **WHEN** it sends `PUT /api/settings` changing `guest_access_enabled`
- **THEN** the response is `403 step_up_required` with `param` `security:write` and `details.methods` `["password"]`
- **AND** `GET /api/settings` and a `PUT /api/settings` that changes only non-security fields succeed

#### Scenario: Reverse-proxy account without any factor

- **GIVEN** a trusted-header account with no password, no TOTP secret and no OIDC identity
- **WHEN** it sends `PATCH /api/auth-providers/{id}`
- **THEN** the response is `403 step_up_unavailable`
- **AND** `GET /api/auth-providers` still succeeds

#### Scenario: Passwordless local install is not asked

- **WHEN** the implicit local admin sends `POST /api/dashboard-auth/guest/password`
- **THEN** the request succeeds without a step-up

#### Scenario: An account whose only factor is its identity provider

- **GIVEN** an account with no password and no TOTP secret whose identity is on an active OIDC provider
- **WHEN** it sends a mutation gated by `security:write`
- **THEN** the response is `403 step_up_required` with `details.methods` `["oidc"]`, not `403 step_up_unavailable`

### Requirement: Step-up endpoint and cookies

`POST /api/dashboard-auth/step-up` `{password?, code?}` SHALL re-verify the signed-in account principal (session cookie or trusted-header identity; guests and account-less principals answer `401 user_account_required`). The account MUST present every factor it holds: its password when it has a hash, its TOTP code when it has a secret (the replay counter advances). Any refusal SHALL answer `401 invalid_credentials` with an identical body; attempts SHALL spend the per-client password limiter budget (8 per 60 s, `429 step_up_rate_limited`); an account whose only factor is an identity provider SHALL answer `403 step_up_unavailable` here, because this endpoint takes a body and that factor takes a redirect round trip, and an account with no factor at all SHALL answer the same. Success SHALL audit `step_up_verified` (actor = the account, `details.methods`) and answer `{verifiedAt, expiresAt = verifiedAt + 300}`. For a password session it SHALL re-issue the session cookie with `su = now`, keeping the method, TOTP step and remaining lifetime; for a trusted-header account it SHALL set the cookie `codex_lb_step_up` (sealed `{v: 1, uid, su, exp = su + 300}`, HttpOnly, SameSite=Lax, Secure on HTTPS, five-minute max-age), which SHALL be honoured only when its `uid` is the acting account. Password login and invite acceptance SHALL mint `su = now` when the account has no TOTP secret; `/totp/verify` SHALL mint `su = now` **only when it completes a recent local password sign-in** — a session whose `auth_method` is `password` — because that is the case in which both of the account's factors were presented inside the window. Completing it against a session an identity provider minted SHALL NOT mint a step-up, however recent that session is: its `password_verified` flag is set because that is the flag the session gate reads, not because a password was presented, and stamping there would let an account that holds a password change every security setting having proven one of its two required factors. A password change SHALL copy `su` unchanged into the re-issued cookie. A completed OIDC step-up flow SHALL mint the step-up through these same two paths and SHALL NOT introduce a third.

#### Scenario: Password account confirms and the change goes through

- **GIVEN** a password account without TOTP that was refused with `step_up_required`
- **WHEN** it posts `{password}` to `/step-up` and repeats the change
- **THEN** `/step-up` answers `200` with `verifiedAt` and `expiresAt`, the session cookie now carries `su`, the change succeeds, and a `step_up_verified` audit row names the account

#### Scenario: Password account with TOTP presents both

- **GIVEN** a password account with a TOTP secret
- **WHEN** it posts only `{password}` or only `{code}`
- **THEN** the response is `401 invalid_credentials`
- **AND** posting both succeeds and the same code is refused afterwards

#### Scenario: Reverse-proxy account confirms by code

- **GIVEN** a trusted-header account that enrolled TOTP and has no password
- **WHEN** it posts `{code}` to `/step-up`
- **THEN** the response sets `codex_lb_step_up`, the sensitive route succeeds for that account and stays refused for another identity presenting the same cookie
- **AND** 301 seconds later the route answers `403 step_up_required` again

#### Scenario: A second factor on an SSO session is not a password

- **GIVEN** an account holding a password hash that signed in through OIDC and then enrolled and verified a TOTP secret
- **WHEN** it repeats a mutation gated by `security:write`
- **THEN** the response is still `403 step_up_required` with `details.methods` `["password", "totp"]` and the session carries no `su`
- **AND** the same `/totp/verify` completing a fresh local password sign-in still mints one

#### Scenario: The body endpoint cannot serve a redirect factor

- **GIVEN** an account whose only step-up method is `oidc`
- **WHEN** it posts anything to `/step-up`
- **THEN** the response is `403 step_up_unavailable`
- **AND** completing the OIDC step-up flow instead sets the same cookie the code path would have set

### Requirement: Host password recovery says when the account it reset still cannot sign in

Every account can now be disabled, including the one the install bootstrapped, and a password is a way in only for an `active` account: the local form refuses every other status before it looks at a hash. `codex-lb admin reset-password` SHALL therefore report the target's status in terms of that consequence, naming re-enabling by an administrator as what is still missing, whenever the account it just wrote to is not `active`. The command SHALL NOT change the status itself — turning an account an administrator disabled back on is an administrator's decision, not a recovery command's — and SHALL still perform the write, the session revocation and the audit exactly as it does for an active account.

#### Scenario: Resetting the password of a disabled account

- **GIVEN** an account that an administrator disabled
- **WHEN** the operator runs `codex-lb admin reset-password <that account>`
- **THEN** the stored hash changes and the report says the account cannot sign in until an administrator re-enables it
- **AND** the account's status is unchanged

### Requirement: OIDC sign-in endpoints

The system SHALL serve four routes on the existing dashboard-auth router, adding no router, no CSRF exemption and no nav item:

- `GET /api/dashboard-auth/oidc/login/start` — public. It SHALL answer `404 provider_not_found` when no OIDC provider is active, and otherwise `303` to the identity provider's authorization endpoint.
- `GET /api/dashboard-auth/oidc/callback` — public. It SHALL answer `303` to an in-app path derived from the completed flow's stored purpose.
- `POST /api/dashboard-auth/oidc/test-login/start` — `security:write` and an attributable account (else `409 admin_account_required`), therefore also a recent step-up. It SHALL answer the authorization URL as JSON so the settings UI can open it, and SHALL run against the stored row whether or not it is enabled, because proving a connection is what precedes enabling it.
- `POST /api/dashboard-auth/oidc/step-up/start` — the signed-in account principal (guests and account-less principals answer `401 user_account_required`). It SHALL answer the authorization URL as JSON.

Unlike the two public routes, the two signed-in starts SHALL answer `502 oidc_provider_unreachable` when the discovery document or key set cannot be fetched, carrying no detail from the identity provider's own response: the caller is the admin who typed the URL, and telling them it does not resolve is the point of a pre-flight. Neither start is `404` for an unconfigured row alone — the test-login start SHALL answer `404 provider_not_found` when no connection document is stored, and the step-up start when no OIDC provider is active.

Both browser-facing routes SHALL be `GET` with the query response mode, so the cross-site origin middleware never inspects them: a `form_post` callback would be a cross-site `POST` that middleware refuses before routing, and the exemption that would "fix" it covers session-minting routes.

**No destination is ever accepted from the caller.** There SHALL be no `next`, `return_to` or `redirect` parameter on any of the four routes and no destination carried inside `state`; where the browser lands is derived by the server from the flow's stored purpose out of a closed set of in-app paths (the dashboard on a completed sign-in, `/auth/pending` for an identity the resolver refuses, the settings page for a completed test login or step-up, the login screen for a failure). Every redirect SHALL be a `303` to a relative path.

Failures SHALL be uniform: every callback refusal other than an unprovisioned identity SHALL end at the same failure path with no detail, SHALL NOT reflect the identity provider's `error_description`, and SHALL audit `login_failed` with `reason: oidc_login_failed` and a coarse stage name. No audit detail, log line or response SHALL carry an authorization code, a `state`, a `nonce`, an ID token, an access token or the client secret, and no log line SHALL format the request URL or its query string.

Because the server's own access logging renders the whole request line, the logging path SHALL mask the callback's `code` and `state` query parameters in every rendered record, at every level — access logs are `INFO`, below the level at which the costlier keyed redaction runs. The mask SHALL identify a parameter by its **decoded** name, because that is the name the route binds: the request line is rendered from the raw query bytes with their percent-encoding intact, while the router builds `query_params` with `parse_qsl`, which unquotes names, so `?c%6Fde=` reaches the handler as `code` and MUST be masked identically. Parameter values SHALL never be decoded, only replaced whole. The rule SHALL be anchored to the callback path, so no other route's `code` or `state` parameter is touched, and SHALL leave the rest of the query (an identity provider's `error`, a `session_state`, for instance) readable. A **refused** callback SHALL be masked exactly like a completed one: its code was never exchanged and is therefore still live at the identity provider, and refusals are what an operator reads the access log for. The unprovisioned identity is the one deliberate distinction: the person authenticated at the company identity provider, and the pending screen is what the plan asks them to see.

Both public routes SHALL be rate-limited by client address before any database work, and the callback SHALL additionally spend a per-`state` budget keyed on a hash of the value, never the value itself; a success SHALL clear only the per-`state` bucket, leaving the per-address ceiling to expire. A limited caller SHALL receive `429` with `Retry-After` as JSON rather than a redirect.

#### Scenario: The login start sends the browser to the identity provider

- **GIVEN** an active, configured OIDC provider
- **WHEN** an unauthenticated browser requests the login start
- **THEN** the response is `303` to the identity provider's authorization endpoint and sets the short-lived flow cookie
- **AND** with no active OIDC provider the response is `404 provider_not_found` and no cookie is set

#### Scenario: No caller-supplied destination exists

- **WHEN** the start or the callback is requested with `next`, `return_to` or `redirect` query parameters naming an external site
- **THEN** every parameter is ignored, and every redirect the flow issues is a relative in-app path

#### Scenario: Every failure looks the same

- **WHEN** callbacks arrive with an unknown state, a state whose cookie is missing, a mismatched nonce, or a token exchange the identity provider refuses
- **THEN** all four answer the same `303` to the same failure path with no detail in the response
- **AND** each writes one `login_failed` row with `reason: oidc_login_failed` whose details carry no code, state, nonce or token

#### Scenario: The callback is a safe method and needs no exemption

- **WHEN** the cross-site origin middleware evaluates the route table
- **THEN** the callback and the login start are safe methods it does not inspect, the two starts are same-origin dashboard `POST`s it does protect, and the exemption list is unchanged

#### Scenario: The callback's credentials never reach the access log

- **WHEN** a callback carrying `code` and `state` is served, whether it completes, is refused, or is rate-limited
- **THEN** the rendered access line carries neither value, the path and status stay readable, and an `error` parameter from the identity provider is still shown
- **AND** the same query parameters on any other route are left alone

#### Scenario: An encoded parameter name is still the parameter

- **WHEN** the callback is served with the credentials under percent-encoded names (`?c%6Fde=…&%73tate=…`), which the router decodes to `code` and `state`
- **THEN** the rendered access line carries neither value
- **AND** a name that merely contains those letters (`session_state`, `decode`, `statement`) is left readable

#### Scenario: A captured code cannot be hammered

- **WHEN** a caller replays one callback URL repeatedly
- **THEN** the per-address and per-state budgets answer `429` with `Retry-After` as JSON, and the stored state is not revealed by the key

### Requirement: The OIDC login flow is single-use, browser-bound and exchanged exactly once

Starting a flow SHALL generate a `state`, a `nonce` and a PKCE `code_verifier` from a cryptographic source, send `code_challenge_method=S256` and the S256 challenge (`plain` SHALL never be sent or accepted), and persist a row in `dashboard_oidc_login_flows` holding the SHA-256 of the `state` as its primary key, the SHA-256 of the `nonce`, the `code_verifier` encrypted with the existing `TokenEncryptor`, the purpose, the acting account for a test or step-up flow, the redirect URI as sent, a digest of the connection document the flow was started against, and a ten-minute expiry. The clear `state` and `nonce` SHALL NOT be stored. The same start SHALL set the cookie `codex_lb_oidc_flow` carrying the `state` sealed with the same encryptor, `HttpOnly`, `SameSite=Lax` (not `Strict`, which a top-level cross-site callback navigation would drop), `Secure` on HTTPS, scoped to the OIDC path, with a ten-minute max-age.

The callback SHALL further require the provider to still hold the connection document the flow named: a flow whose provider was reconfigured while the browser was at the identity provider SHALL end in the uniform failure **before** the authorization code is exchanged. A code issued by one identity provider is not exchangeable at another, and a pre-flight proves the connection it reached rather than whichever one the row holds when the browser returns.

The callback SHALL require **both**: the `state` in the query must equal the `state` the cookie carries, compared in constant time, and the row must still exist. The row SHALL be consumed by one conditional `DELETE … RETURNING` so that exactly one caller in the fleet wins it, and that consume SHALL happen **before** the authorization code is exchanged, so a replayed code can never reach the token endpoint twice through this system. The token request SHALL be issued once, on the non-retrying client, over `https`, with the client secret sent in the request rather than a URL, and its body SHALL NOT be logged. The `nonce` claim of the returned ID token SHALL be required to match the row's stored hash in constant time; because the row is already gone, a `nonce` is accepted at most once. An expired row SHALL be treated as absent, and expired rows SHALL be purged opportunistically on the next start and by the periodic cleanup leader pass. The flow cookie SHALL be cleared with the same attributes when the callback completes, however it completes.

#### Scenario: PKCE is S256

- **WHEN** a flow starts
- **THEN** the authorization request carries `code_challenge_method=S256` and the challenge derived from the verifier, and no code path can send or accept `plain`

#### Scenario: A reused state is refused

- **GIVEN** a callback that has already completed
- **WHEN** the same callback URL is requested again with the same cookie still present
- **THEN** the row is gone, the request ends in the uniform failure, and no token exchange is attempted

#### Scenario: A replayed authorization code never reaches the token endpoint twice

- **GIVEN** two callbacks carrying the same code and state arriving simultaneously on two replicas
- **WHEN** both attempt to consume the flow
- **THEN** exactly one wins the conditional delete and exchanges the code, and the other ends in the uniform failure without contacting the identity provider

#### Scenario: A state without its browser is refused

- **GIVEN** a valid, unconsumed flow started in one browser
- **WHEN** the callback URL is opened in another browser, or with the flow cookie stripped, or with a cookie carrying a different state
- **THEN** each ends in the uniform failure and the flow row is left unconsumed for its owner

#### Scenario: A mismatched nonce is refused

- **GIVEN** a valid state and a successful code exchange
- **WHEN** the returned ID token carries a nonce that is not the one this flow sent, or carries none at all
- **THEN** the sign-in is refused, no session is issued, and no account is created or linked

#### Scenario: An abandoned flow expires

- **GIVEN** a flow started eleven minutes ago
- **WHEN** its callback finally arrives
- **THEN** the row is treated as absent, the request ends in the uniform failure, and the row is purged

### Requirement: An OIDC session is an account session, capped, and is not a local password session

A completed OIDC sign-in SHALL issue the same version-2 account session cookie every other account sign-in issues, with `auth_method` `oidc`, and SHALL audit `login_success` with that method. Its lifetime SHALL be capped at the existing twelve-hour remote-session ceiling; a shorter configured dashboard lifetime SHALL still win. No new setting and no new constant SHALL be introduced for the cap.

The session's `password_verified` flag SHALL be set, because it is the flag the session gate reads to admit a cookie at all — and for that exact reason the two places that treat that flag as evidence of a *local password session* when applying `local_login_policy` (the password-fallback principal and the header-less fallback branch) SHALL additionally require `auth_method` to be `password`. Without that, an OIDC session would count as the local fallback and single sign-on would silently defeat `admins_only` and `break_glass_only`, the two policies that exist to close the local door once single sign-on is on.

#### Scenario: The SSO session is capped at twelve hours

- **GIVEN** a configured dashboard session lifetime of one year
- **WHEN** an account completes OIDC sign-in
- **THEN** the cookie and its sealed payload both expire in twelve hours
- **AND** a configured lifetime of one hour yields one hour

#### Scenario: An OIDC session is not a local password fallback

- **GIVEN** `local_login_policy` is `admins_only` or `break_glass_only`
- **WHEN** an account holding neither the admin preset nor the break-glass designation signs in through OIDC and then sends a request in `trusted_header` mode with no identity header
- **THEN** it is not admitted as a password fallback, and the session response does not report an active password session
- **AND** an actual local password session of an admitted account still is

#### Scenario: The session is described like any other

- **WHEN** an account that signed in through OIDC requests the session
- **THEN** `auth_method` is `oidc`, `user` names the account, and its permissions come from its role exactly as for a password session

### Requirement: Re-authentication at the identity provider is a step-up factor for an account that has no other

An account that holds **neither** a password hash **nor** a TOTP secret and has an identity on an active OIDC provider SHALL be able to step up by re-authenticating at that provider, and its step-up methods SHALL be reported as `["oidc"]`. An account that holds a password hash or a TOTP secret SHALL be unaffected: its methods, and what it must present, are unchanged. Offering an identity-provider round trip as an *alternative* to a factor the account holds would let a stolen session cookie plus a still-live provider session change security settings while presenting nothing the attacker does not already have.

`POST /api/dashboard-auth/oidc/step-up/start` SHALL begin a flow whose authorization request carries `prompt=login` and `max_age=0`. On completion the system SHALL require that the verified identity's `(provider, provider_key, subject)` is already linked to the acting account, and that the ID token carries an `auth_time` claim no older than the step-up window (with the same clock-skew tolerance); a missing `auth_time` after `max_age` was requested SHALL be refused rather than treated as success. It SHALL then record the step-up exactly as the step-up endpoint does — re-issuing the session cookie's `su` for a cookie session and setting the generation-bound step-up cookie otherwise — and audit `step_up_verified` with `details.methods` `["oidc"]`. No account is created, linked or re-evaluated by this flow.

The dashboard's step-up dialog SHALL be able to drive that factor. When the interrupted request reports `details.methods` `["oidc"]` the dialog SHALL render no password and no code input and SHALL NOT offer the body submit — an empty `/step-up` payload is refused, which is the dead end `step_up_unavailable` was introduced to remove — and SHALL instead offer one action that calls `POST /api/dashboard-auth/oidc/step-up/start` and follows the returned authorization URL. Because that is a full page navigation, the interrupted request SHALL be settled as *not verified* before leaving, rather than left pending: nothing can replay it across a page load, and the person repeats the action after the callback returns them to the app. A payload that ever listed `oidc` alongside `password` or `totp` SHALL still ask for those stronger factors.

#### Scenario: The dialog drives the identity-provider round trip

- **GIVEN** a sensitive mutation refused `403 step_up_required` with `details.methods` `["oidc"]`
- **WHEN** the step-up dialog opens
- **THEN** it shows neither a password field, nor a code field, nor the body submit
- **AND** its one action starts the OIDC step-up flow and navigates to the authorization URL the server returned
- **AND** the interrupted request is settled as not verified rather than left pending across the navigation

#### Scenario: An OIDC-only admin can finally step up

- **GIVEN** an account with no password and no TOTP secret whose identity is on an active OIDC provider
- **WHEN** it is refused `403 step_up_unavailable` today and instead completes the OIDC step-up flow
- **THEN** the refusal becomes `403 step_up_required` with `details.methods` `["oidc"]` before the flow and the sensitive mutation succeeds after it
- **AND** `step_up_verified` records `methods` `["oidc"]`

#### Scenario: An account that holds a factor is not offered the shortcut

- **GIVEN** an account holding a password hash, or a TOTP secret, or both
- **WHEN** its step-up methods are computed
- **THEN** they are exactly what they were before this change, and completing an OIDC step-up flow does not satisfy step-up for it

#### Scenario: A stale re-authentication is refused

- **GIVEN** a step-up flow whose identity provider returned an ID token with no `auth_time`, or an `auth_time` older than the step-up window
- **WHEN** the callback completes
- **THEN** no step-up is recorded, the sensitive mutation still answers `403`, and the failure is audited

#### Scenario: Another person's identity cannot step up for this account

- **GIVEN** a step-up flow started by one account
- **WHEN** the person authenticates at the identity provider as a different subject
- **THEN** no step-up is recorded for either account and the flow ends in the uniform failure

### Requirement: The local login policy is a database-only setting

`dashboard_settings.local_login_policy` SHALL default to `enabled` and accept `admins_only` and `break_glass_only`. Its reversible, idempotent migration follows the previous Alembic head. Only the runtime settings API configures it, with no environment override or tier entry. Changes require `security:write` and step-up within five minutes, and audit the old and new values as `login_policy_changed`. Re-saving the stored value bypasses the change gates.

#### Scenario: Existing installs are unaffected by the migration

- **GIVEN** an install upgrading from the previous release
- **WHEN** the migration runs
- **THEN** `local_login_policy` is `enabled` and every account that could sign in before still can

#### Scenario: The policy has no environment variable

- **WHEN** the configuration-tier check and the `.env.example` budget run
- **THEN** `local_login_policy` appears in neither, because it is not a `Settings` field

#### Scenario: Writing the policy is a security change

- **GIVEN** a signed-in admin whose last step-up was more than five minutes ago
- **WHEN** it submits `local_login_policy: "admins_only"`
- **THEN** the response is `403 step_up_required` and the stored policy is unchanged

### Requirement: A qualifying break-glass account

An emergency account SHALL qualify only if it is designated, active, assigned the admin preset, and holds both a local password and a TOTP secret. All gates MUST calculate qualification from the current account rows. Designation is restricted to admins and is allowed before enrolment. Enrolling or removing a factor changes qualification immediately.

#### Scenario: The migrated admin is designated but not qualifying

- **GIVEN** an install upgraded from the legacy credential columns whose `admin` account has no TOTP secret
- **WHEN** the qualifying accounts are counted
- **THEN** the count is zero, while the `admin` account still reports `is_break_glass`

#### Scenario: A designated admin with no local password does not qualify

- **GIVEN** an active designated admin holding a TOTP secret but no `password_hash`
- **WHEN** the qualifying accounts are counted
- **THEN** the count is zero
- **AND** tightening `local_login_policy` answers `409 break_glass_requires_totp`

#### Scenario: Enrolling a second factor qualifies the account

- **WHEN** that account completes `/totp/setup/confirm`
- **THEN** the qualifying count becomes one without any further write to `is_break_glass`

#### Scenario: The designation is limited to the admin preset

- **WHEN** an admin sets `is_break_glass` on an operator account
- **THEN** the response is `422` and the flag is unchanged

### Requirement: Break-glass sign-in is audited at critical severity

Completing the second factor of a designated account SHALL mark the session as an emergency session and emit one critical `break_glass_login` in addition to `login_success`. The row records the actor, target, authentication method and client address. A designated account without a secret MAY sign in and enrol under the open policy. Password authentication alone MUST NOT emit the critical event.

#### Scenario: The emergency sign-in is recorded

- **WHEN** a break-glass admin completes password and TOTP
- **THEN** an audit row `break_glass_login` exists with severity `critical` naming that account
- **AND** an ordinary admin signing in writes no such row

#### Scenario: The migrated admin can still get in and enrol

- **GIVEN** `local_login_policy` is `enabled` and the designated `admin` account has no TOTP secret
- **WHEN** it signs in with its password
- **THEN** the session is issued and the enrolment routes serve it

### Requirement: A designation without a second factor signs in as an ordinary admin

A designated admin without a TOTP secret SHALL follow ordinary admin enrolment under `enabled` and `admins_only`. It receives a full session if neither TOTP policy applies. Under `break_glass_only` it receives `401 invalid_credentials`. Its session reports the designation, but the critical sign-in event requires a completed second factor. Confirming enrolment does not verify the session.

#### Scenario: An install that requires two-factor sends the designation to enrolment

- **GIVEN** `totp_required_on_login` is on and the designated `admin` account holds a password and no TOTP secret
- **WHEN** it submits its correct password
- **THEN** the response is `200` with `authenticated: true`, `totp_enrollment_required: true` and `break_glass_session: true`
- **AND** `/api/settings` answers `403 totp_enrollment_required` while `/totp/setup/start` and `/totp/setup/confirm` serve it
- **AND** no `break_glass_login` row exists, because no second factor was presented

#### Scenario: Enrolment hands the account to the enrolled rule

- **GIVEN** that account has just confirmed its first TOTP secret on the session it enrolled from
- **WHEN** it requests `/api/settings`
- **THEN** the response is `401 totp_required`
- **AND** `/totp/verify` with a valid code serves the next request and writes one critical `break_glass_login` row

### Requirement: Tightening the local login policy requires a qualifying break-glass account

Entering either restricted policy, including switching between them, SHALL require a qualifying emergency account. The check and settings write MUST share the account lock from before the first read through commit (SQLite write intent or PostgreSQL active-admin row locks). A refusal names the designated account to enrol. Reopening the policy or saving its current value requires no qualifying account. Enabling a passwordless provider uses the same gate.

#### Scenario: A concurrent account mutation cannot slip between the count and the write

- **GIVEN** exactly one qualifying break-glass account
- **WHEN** a policy tightening and a mutation that would un-qualify that account are processed concurrently
- **THEN** either the tightening is refused with `409 break_glass_requires_totp`, or the mutation is refused with `409 last_break_glass_protected`
- **AND** the stored policy is never restricted while the qualifying count is zero

#### Scenario: Tightening without a qualifying account is refused

- **GIVEN** the designated `admin` account has no TOTP secret
- **WHEN** an admin sets `local_login_policy` to `break_glass_only`
- **THEN** the response is `409 break_glass_requires_totp`, its body names `admin`, and the stored policy is still `enabled`

#### Scenario: Tightening succeeds once the account qualifies

- **WHEN** the same admin enrols a second factor and repeats the change
- **THEN** the response is `200`, the policy is `break_glass_only`, and `login_policy_changed` is audited

#### Scenario: Relaxing is always allowed

- **GIVEN** `local_login_policy` is `break_glass_only` and no account qualifies any more
- **WHEN** an admin sets it back to `enabled`
- **THEN** the response is `200`

#### Scenario: Re-saving the settings form is not a tightening

- **GIVEN** `local_login_policy` is already `admins_only` and no account qualifies
- **WHEN** the settings form is submitted unchanged
- **THEN** the response is `200` and no break-glass gate runs

### Requirement: Host recovery commands

The four `codex-lb admin` recovery commands SHALL operate directly on the configured database without loading the web app, contacting the network or introducing an environment setting. Each bypasses interactive policy gates and commits exactly one critical `break_glass_cli_used` audit row atomically with its change, naming the command and target with CLI authentication and no acting account.

#### Scenario: Re-opening local sign-in from the host

- **GIVEN** `local_login_policy` is `break_glass_only` and the identity provider is unreachable
- **WHEN** the operator runs `codex-lb admin local-login enable` on the host
- **THEN** the stored policy becomes `enabled` without any qualifying-account check
- **AND** one `break_glass_cli_used` row with severity `critical` and `auth_method` `cli` is written

#### Scenario: Resetting a password without exposing it

- **WHEN** the operator runs `codex-lb admin reset-password admin`
- **THEN** the command prompts for the password instead of reading it from the arguments
- **AND** the stored hash changes, the account's sessions are invalidated, and `break_glass_cli_used` is audited

#### Scenario: A lost authenticator does not strand the emergency account

- **GIVEN** the only qualifying break-glass account enrolled a second factor and the authenticator is gone
- **WHEN** the operator runs `codex-lb admin reset-password <username> --clear-two-factor`
- **THEN** the account's secret is removed, the install-wide two-factor requirement is left as configured, and the account signs in with the new password and enrols again

#### Scenario: Clearing the last second factor re-opens local sign-in

- **GIVEN** `local_login_policy` is `break_glass_only` and one designated admin is the only qualifying account
- **WHEN** the operator runs `codex-lb admin reset-password <that account> --clear-two-factor`
- **THEN** the stored policy becomes `enabled`, the report names the value it came from, and the audit row records the re-open

#### Scenario: A policy that still has a way in is left alone

- **GIVEN** `local_login_policy` is `break_glass_only` and a second qualifying break-glass admin exists
- **WHEN** the operator runs `codex-lb admin reset-password <the first one> --clear-two-factor`
- **THEN** the stored policy is still `break_glass_only` and the report says nothing about re-opening it

#### Scenario: Disconnecting a provider from the host

- **WHEN** the operator runs `codex-lb admin disable-provider <id>`
- **THEN** only the selected provider is disabled
- **WHEN** the operator runs `codex-lb admin reset-login-policy`
- **THEN** local login becomes `enabled`, non-password providers are disabled, and the password provider remains available

#### Scenario: A bare admin invocation does not start a server

- **WHEN** `codex-lb admin` is run with no sub-command
- **THEN** the process exits non-zero with a message and no server is started

#### Scenario: A database without a schema explains itself

- **GIVEN** a database that has never been migrated
- **WHEN** any `codex-lb admin` command runs
- **THEN** the output is a readable instruction to run the migrations, not a traceback
