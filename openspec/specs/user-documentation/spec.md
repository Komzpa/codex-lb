# user-documentation Specification

## Purpose
Contracts for user-facing documentation: the published mkdocs-material site (strict builds, deploy from `main`, spec backlinks on behavior pages) and the entry-point documents — a README that stays a quickstart and a fully commented, zero-drift `.env.example` — so detailed material lives on the docs site instead of re-growing the README. OpenSpec remains the normative SSOT; docs pages render behavior, they do not define it.

## Requirements

### Requirement: Documentation site builds strictly and deploys from main

The repository SHALL contain a mkdocs-material documentation site (`mkdocs.yml` with `docs_dir: docs`) published at https://soju06.github.io/codex-lb/. A dedicated GitHub Actions workflow SHALL build the site with `mkdocs build --strict` on every pull request that touches docs inputs and on pushes to `main`, and SHALL deploy to GitHub Pages only for non-pull-request events on `main`. The deploy job MUST use least-privilege permissions (`pages: write`, `id-token: write` scoped to the deploy job) and MUST NOT cancel in-flight deploys.

#### Scenario: PR with a broken internal docs link fails the build

- **GIVEN** a pull request editing a page under `docs/` with a link to a nonexistent page or anchor
- **WHEN** the Docs workflow runs
- **THEN** `mkdocs build --strict` fails the build check
- **AND** no Pages deploy is attempted for the pull request

#### Scenario: Push to main deploys the site

- **WHEN** a commit touching `docs/**` or `mkdocs.yml` lands on `main`
- **THEN** the workflow builds the site strictly, uploads the Pages artifact, and deploys it to the `github-pages` environment

### Requirement: Docs pages link their governing OpenSpec capability

OpenSpec remains the normative source of truth. Every docs page that documents spec-governed behavior SHALL carry a link to the governing `openspec/specs/<capability>/` location on GitHub, and docs pages MUST NOT introduce requirements or behavior claims absent from OpenSpec.

#### Scenario: Behavior page carries a spec link

- **WHEN** a reader opens a docs page describing spec-governed behavior (e.g. routing strategies)
- **THEN** the page contains a link to the governing capability under `openspec/specs/` on GitHub

### Requirement: README stays a quickstart

`README.md` SHALL remain a slim quickstart: hero screenshots, feature summary, Quick Start, a single in-README client configuration path (Codex CLI) with a table linking other clients to the docs site, configuration and data pointers, documentation links, and development notes. Detailed operational content (auth modes, routing guide, database runbooks, Kubernetes, remote setup, per-client walkthroughs) SHALL live on the documentation site instead. The README SHALL carry a prominent link to the documentation site and SHALL keep the all-contributors generated block between its `ALL-CONTRIBUTORS-LIST` markers. `README.zh-CN.md` SHALL carry a banner identifying the English documentation site as canonical.

#### Scenario: Moved content is reachable from the README

- **WHEN** a reader looks for content removed from the README (e.g. the Postgres 16→18 upgrade runbook)
- **THEN** the README links to the documentation site where that content now lives

#### Scenario: Contributors block survives the diet

- **WHEN** the all-contributors bot regenerates the contributors table
- **THEN** the `ALL-CONTRIBUTORS-LIST:START`/`:END` markers still exist in `README.md` and the update applies cleanly

### Requirement: .env.example is a commented zero-drift sample

`.env.example` SHALL contain only commented-out values, SHALL NOT state values that contradict the code defaults in `app/core/config/settings.py`, and SHALL retain the commented `# CODEX_LB_LEADER_ELECTION_ENABLED=false` single-instance escape hatch. Copying the file verbatim MUST yield the same behavior as running with no configuration.

#### Scenario: Copying the sample changes nothing

- **GIVEN** a fresh install
- **WHEN** the operator copies `.env.example` to `.env.local` without uncommenting anything
- **THEN** the application starts with identical effective settings to a no-.env install
- **AND** leader election remains enabled

#### Scenario: Leader-election escape hatch stays documented

- **WHEN** `.env.example` is read
- **THEN** it contains the commented line `# CODEX_LB_LEADER_ELECTION_ENABLED=false`
- **AND** no active (uncommented) assignment disables leader election

### Requirement: Generated settings reference stays in sync with the code

The documentation site SHALL include a settings reference page
(`docs/reference/settings.md`) generated from `Settings.model_fields` by
`scripts/generate_settings_reference.py`. The page SHALL list, for every
setting, its environment variable name — the `CODEX_LB_`-prefixed name, or,
for a setting declared with explicit validation aliases, the primary alias
followed by the remaining aliases — its type, and its default
(environment-derived defaults rendered symbolically), grouped by functional
area; it SHALL document the bare `PORT` special case, the
`CODEX_LB_ENV_FILE` bootstrap variable, and the `CODEX_LB_WORKERS_PER_INSTANCE`
startup guard (which is not a setting), SHALL list the process-level
environment variables codex-lb honors without making them settings
(third-party or POSIX conventions read by the launcher, libraries, or frozen
migrations), and SHALL list the removed (`_REMOVED_SETTINGS`) env names
sourced from the code. The generated page SHALL be
checked into the repository so the strict docs build stays hermetic, SHALL
carry a header identifying it as generated, and SHALL link the owning
OpenSpec capability. CI unit tests MUST fail when the checked-in page differs
from regenerated output, when the settings surface exceeds its ratchet
(lower-only without a simplicity-budget decision), or when an uncommented
`.env.example` assignment differs from the code default.

#### Scenario: Settings change without regeneration fails CI
- **GIVEN** a change to `Settings` fields in `app/core/config/settings.py`
- **WHEN** the unit test suite runs without regenerating `docs/reference/settings.md`
- **THEN** the regenerate-and-diff test fails until the page is regenerated and committed

#### Scenario: Reference page is reachable and generated
- **WHEN** a reader opens the published settings reference page
- **THEN** it is in the site navigation and linked from the Configuration page
- **AND** it identifies itself as generated from `scripts/generate_settings_reference.py`
- **AND** it links the owning OpenSpec capability

#### Scenario: Settings surface growth trips the ratchet
- **WHEN** the number of `Settings` fields exceeds the ratchet value
- **THEN** the ratchet unit test fails, forcing a simplicity-budget discussion before the surface grows

#### Scenario: Aliased setting renders every env name
- **WHEN** a setting is declared with validation aliases (for example `forwarded_allow_ips`)
- **THEN** the reference row shows the primary env name and each alias
- **AND** an operator can find the setting by either name

#### Scenario: Process-level conventions are documented but not settings
- **WHEN** codex-lb honors an environment variable that is a third-party or POSIX convention
- **THEN** the reference lists it in the process-level section with its consumer
- **AND** it is not counted toward the settings ratchet

#### Scenario: Removed names are listed without a deprecated-alias section

- **WHEN** the reference page is regenerated
- **THEN** its "Removed" section lists exactly the names in `_REMOVED_SETTINGS`
- **AND** the page has no deprecated-env-alias list

### Requirement: The upgrade order for the credential-column drop is documented

The documentation SHALL state the upgrade contract of the release that drops the legacy dashboard credential columns, in the operator's own words and not only in a spec. `docs/deployment/kubernetes.md` SHALL carry the sequence: replicas of any earlier release MUST be stopped before the migration runs, because the chart's migration Job is a `pre-upgrade` hook that commits its DDL while the previous release's pods are still serving, and those pods map the dropped columns — their settings reads fail and, on the release immediately before this one, their credential mirror writes fail too. It SHALL name the concrete ways to achieve that (blue/green with the old colour stopped, taking the replica count to zero, or disabling the Job and running `python -m app.db.migrate upgrade` by hand after the stop) and SHALL state that a stock rolling `helm upgrade` of a multi-replica install is not a supported path for this release. It SHALL state that **rollback is supported to the immediately preceding release only**: the downgrade re-creates the columns and re-projects them from the bootstrap account row, which an older build would read as its credential, and when that account has been deleted an older build reads the empty columns as a never-bootstrapped install. `docs/troubleshooting.md` SHALL carry the symptom an operator who skipped the stop actually sees — an earlier-release replica failing its settings reads against the post-drop schema — and SHALL say that the remedy is to finish the roll rather than to re-run the migration, since the upgrade itself refuses nothing. `docs/authentication.md` SHALL stop promising the retired behaviour: the sign-in paragraph MUST drop the clause that says "Require TOTP on login" waits for the migrated account (`409 compat_user_locked`), the accounts paragraph MUST drop the clause that says the migrated account keeps its role and status and cannot be deleted, and both MUST say instead that the migrated account is now ordinary and may be renamed from the People tab while the name `admin` itself stays reserved. `docs/sso.md` SHALL keep working for a renamed install: its recovery commands MUST show the username as an argument the operator substitutes rather than assume the bootstrap account is still called `admin`.

#### Scenario: The operator meets the order before the upgrade

- **WHEN** an operator planning the upgrade reads the Kubernetes deployment page
- **THEN** it states that earlier-release replicas must be stopped first, gives at least one concrete way to do it, and says a stock rolling upgrade is unsupported for this release

#### Scenario: The consequence of skipping the stop is findable

- **WHEN** an operator whose earlier-release pods started failing their settings reads searches the troubleshooting page
- **THEN** the page names the dropped columns as the cause, says the migration is complete and must not be re-run, and points at the deployment page's stop-first sequence

#### Scenario: The pages no longer promise the lock

- **WHEN** the authentication page is read after this change
- **THEN** it mentions neither `compat_user_locked` nor a migrated account that cannot be deleted, and it says the bootstrap account can be renamed while the name `admin` stays reserved

#### Scenario: The recovery runbook survives a rename

- **WHEN** an operator whose bootstrap account was renamed follows the recovery page
- **THEN** every command shows the account name as a substitutable argument and the page builds with `mkdocs build --strict`

### Requirement: The company sign-in and recovery page

`docs/sso.md` SHALL appear beside Authentication in the site navigation and link to the specifications and reverse-proxy deployment guide. It MUST cover all three local-login policies, identity-provider outages, lost authenticators and all four host recovery commands with complete standard-image, distroless and Helm examples. Explain the proxy administrator’s two-factor prerequisite for managing people. Link to the authentication contract and omit realistic secret values.

#### Scenario: The page builds and is reachable

- **WHEN** the docs workflow runs `mkdocs build --strict`
- **THEN** the build succeeds, `sso.md` is in the navigation, and every internal link and anchor it uses resolves

#### Scenario: A locked-out operator finds the way back

- **WHEN** an operator whose identity provider is down opens the page
- **THEN** it names the command that re-opens local sign-in and the command that resets a password, and states that both act on the database directly and need no environment variable

#### Scenario: The proxy admin learns the enrolment requirement before it bites

- **WHEN** an operator setting up a reverse-proxy install reads the page
- **THEN** it states that the administrator must enrol two-factor before it can manage people, and links to the section of the authentication page that governs step-up
