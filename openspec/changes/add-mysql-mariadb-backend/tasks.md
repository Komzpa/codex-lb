# Tasks

## 1. RFC review

- [ ] Decide whether to proceed with MySQL, MariaDB, or both, and approve the
      supported versions, drivers, and CI ownership.
- [ ] Review the proposed release gates before accepting any implementation.

## 2. Backend-neutral prerequisites in separate changes

- [ ] Scope epoch widening by column and engine. Exercise the online PostgreSQL
      plan against existing data and concurrent usage-history writes.
- [ ] Verify old/new application versions over the expanded schema, interrupted
      backfill and resume, and rollback of the application before schema cleanup.

## 3. Dialect and fresh-schema support in a separate change

- [ ] Keep released revisions intact and validate migration from empty and the
      documented prior release for each candidate engine.
- [ ] Verify migration serialization, drift checks, request writes, and
      semantics-based column sizing on MySQL and MariaDB independently.
- [ ] Run both engine lanes in nightly or opt-in CI within their time budgets.

## 4. Release and optional index work

- [ ] Record the maintainer's release decision and the verified support matrix
      before any public documentation or CI requirement advertises support.
- [ ] Review any request-log indexes separately, with engine-specific workload
      evidence and PostgreSQL concurrent-build and recovery checks.
