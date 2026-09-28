# RFC for MySQL and MariaDB backend support

**Proposed for maintainer review.**

## Why

codex-lb supports PostgreSQL and SQLite. Operators with an existing MySQL or
MariaDB fleet would otherwise need to run an additional database engine. The
[PostgreSQL design](../archive/2026-03-03-add-optional-postgresql-backend/design.md)
left other SQL dialects outside its scope. Supporting either engine now needs
an explicit decision about server versions, maintenance cost, and rollout.

## What Changes

This RFC extracts the OpenSpec work from [PR #2502](https://github.com/Soju06/codex-lb/pull/2502)
and records prospective acceptance requirements. That PR remains the prototype.
Review of this document does not enable a backend, change published deployment
guidance, authorize database conversion, or approve the prototype's migrations.

The [maintainer review](https://github.com/Soju06/codex-lb/pull/2502#issuecomment-5866471831)
proposes the following review order if adoption proceeds:

1. Agree on the backend contract and whether to adopt MySQL, MariaDB, or both.
   Decide the supported versions, drivers, and ongoing CI ownership. MySQL 8.4
   and MariaDB 11.8 are proposed validation targets.
2. Submit backend-neutral prerequisites separately. An epoch-second widening
   must first establish an online PostgreSQL migration and mixed-version rollout
   plan covering live writes, backfill, verification, and rollback.
3. Submit the dialect and fresh-schema path. Prove clean installs, supported
   upgrades, and normal request paths on each candidate engine. Run both engine
   lanes in nightly or opt-in CI during evaluation. Promotion to a required
   check needs reliable runs and a separate maintainer decision.
4. Review request-log indexes separately with workload evidence for each
   affected engine. PostgreSQL builds must be concurrent and recover from an
   invalid index left by interruption.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `database-backends` ([current specification](../../specs/database-backends/spec.md))
  would gain release gates for the proposed engines. SQLite and PostgreSQL
  remain the supported engines during evaluation.

## Impact

The RFC ships no backend code, SQL, migration, dependency, CI configuration,
or deployment change. Future implementation must follow the existing
[database migration contract](../../specs/database-migrations/spec.md) and
[contributing rules](../../../.github/CONTRIBUTING.md). It must preserve released
revisions, use one new revision per migration window, and leave existing
deployments upgradeable. Cross-engine data transfer is outside this proposal.
