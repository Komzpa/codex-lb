## ADDED Requirements

### Requirement: MySQL and MariaDB adoption requires independent evidence

A MySQL or MariaDB backend MUST remain experimental until the maintainer
approves its versions and drivers and the candidate passes schema and
request-path checks for that engine. Passing one engine's checks SHALL NOT
qualify the other.

#### Scenario: Candidate engine starts on an empty database

- **GIVEN** an empty database on a proposed engine version
- **WHEN** the application runs migrations and a request-path smoke test
- **THEN** migrations reach the expected head with `migration_policy=ok` and `schema_drift=none`
- **AND** representative request writes and reads succeed

#### Scenario: One proposed engine lacks release evidence

- **GIVEN** one engine passes and the other lacks approval or a passing check
- **WHEN** release support is evaluated
- **THEN** the unqualified engine remains outside the supported matrix

### Requirement: Database rollout preserves compatibility across versions

Adoption MUST preserve released migration revisions and the existing upgrade
contract. Any shared-schema prerequisite MUST be verified with the old and new
application versions during rollout, before any incompatible cleanup.
PostgreSQL migrations MUST document how they avoid blocking live writes
during schema expansion and backfill.

#### Scenario: Existing deployment pauses or rolls back an epoch widening

- **GIVEN** a production-like PostgreSQL schema at the previous supported revision and active usage-history writes
- **WHEN** a rollout mixes the previous and candidate application versions and the backfill is paused
- **THEN** both application versions can read and write the compatible schema
- **AND** resuming the backfill or rolling back the application preserves committed data and service availability

#### Scenario: Two processes start during a supported upgrade

- **GIVEN** two application processes sharing a database at a supported prior revision
- **WHEN** both start while migration is enabled
- **THEN** the migration is serialized and the resulting database passes the revision and drift checks

### Requirement: MySQL-family column lengths follow request data semantics

MySQL and MariaDB column lengths MUST follow the documented semantics of each
value. Supported client-supplied values MUST round-trip without truncation or
database length errors on normal request paths.

#### Scenario: A representative long client identifier is stored

- **GIVEN** a supported client identifier longer than the prototype's 96-character column limit
- **WHEN** a request stores the identifier in MySQL or MariaDB
- **THEN** the stored value matches the submitted identifier and the request completes without a database length error
