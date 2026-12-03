## MODIFIED Requirements

### Requirement: Unfiltered request-log filter options avoid full DISTINCT passes

For unfiltered `GET /api/request-logs/options`, each facet MUST probe ordered distinct values using indexes. Eligibility MUST respect visibility and status predicates. Results MUST match unbounded `DISTINCT`, including ordering and NULLs. On PostgreSQL, seed and successor probes for API keys, model/reasoning-effort pairs and status/error-code pairs MUST use indexes restricted to live rows (`deleted_at IS NULL`).

#### Scenario: Unfiltered facets return identical option sets via bounded probes

- **GIVEN** request logs spanning multiple accounts, models with and without reasoning effort, API keys, and statuses with and without error codes
- **WHEN** the options endpoint is called with no filters
- **THEN** each facet MUST advance through indexed distinct values rather than a full `DISTINCT` pass
- **AND** the response MUST equal the legacy `DISTINCT` results, including `(value, NULL)` pairs and ordering

#### Scenario: SQLite facet traversal does not require planner statistics

- **GIVEN** SQLite request logs with many repeated visible rows, the standard facet indexes, and no planner statistics
- **WHEN** the unfiltered options endpoint is called
- **THEN** facet traversal MUST use the facet's ordered values and equality-constrained eligibility checks
- **AND** adding duplicate visible rows MUST NOT cause each recursive step to rescan the entire live-row cohort

#### Scenario: Soft-deleted rows stay excluded from skip-scanned facets

- **GIVEN** request-log values present only in rows with `deleted_at` set or an unsupported status
- **WHEN** the options endpoint is called without filters
- **THEN** those values MUST NOT be returned
- **AND** a value shared by visible and invisible rows MUST be returned exactly once when a visible row qualifies

#### Scenario: Soft-deleted cohorts do not lengthen facet probes

- **GIVEN** live request-log rows spread over several models, api keys and statuses, soft-deleted rows sharing those values, and a large soft-deleted cohort on a model, api-key id and error code that no live row carries
- **WHEN** the options endpoint is called with no filters on PostgreSQL and each issued `facet_skip` statement for the model, api-key and status facets is explained
- **THEN** every `min()` seed and successor probe MUST be served by the facet's live-row partial index (`idx_logs_live_model_effort`, `idx_logs_live_api_key`, `idx_logs_live_status_error`), remove no rows by filter and read a single index entry per probe
- **AND** every `(value, NULL)` existence probe MUST be served by an index whose predicate excludes soft-deleted rows
- **AND** the options response MUST exclude the soft-deleted cohort's values

#### Scenario: Filtered requests keep bounded DISTINCT semantics

- **WHEN** the options endpoint receives user filters such as time bounds, account, API-key, model, or reasoning-effort constraints
- **THEN** the facets MUST apply those filters with unchanged semantics and results
