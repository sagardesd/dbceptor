# dbceptor

> Intercept breaking schema changes before they ship.

A fully local, zero-egress CLI tool that statically detects backward-incompatible PostgreSQL schema changes in migration files at the Pull Request stage.

**Status:** v1 Specification (Frozen)
**Last updated:** 2026-06-23

---

# 1. Problem Statement

> Given a set of new/changed SQL migration files in a pull request, statically detect changes that would break backward compatibility for application code still running during a rolling deployment, and fail the CI check with a clear, structured explanation.

Everything in v1 serves this single sentence. Any capability that does not directly serve it is explicitly deferred to a later version.

---

# 2. Definition of "Backward Incompatible"

> A change is backward-incompatible if an older version of the application (compiled against the previous schema) would error or misbehave when run against the new schema — specifically during the **rolling deploy window** where old and new application code coexist.

This is sharper than a generic "breaking change" because it is tied to the period where both schema versions and both code versions are simultaneously live.

---

# 3. Scope

## 3.1 In Scope (v1)

* PostgreSQL only.
* Static analysis only — no live DB, no shadow DB, no network calls.
* Raw SQL migration files as input.
* Five high-confidence breaking-change rules (PG001–PG005).
* CLI that exits with a meaningful code and emits structured JSON.
* Statement-level line numbers in findings.
* 100% local execution — zero data leaves the user's network.

## 3.2 Out of Scope (Explicitly Deferred)

* Shadow/live database inspection (stateful analysis).
* Multiple dialects (MySQL, SQLite, etc.).
* ORM-native source files (Prisma `.prisma`, Alembic Python) — only generated SQL.
* Rich PR comments, Slack / Microsoft Teams alerts (the future paid layer).
* Auto-generation of safe migration fixes.
* Config files / rule customization / line-level suppression.
* Central dashboard, web backend, or any server-side component.

---

# 4. Frozen Decisions Summary

| #  | Decision        | Value                                                                |
| -- | --------------- | -------------------------------------------------------------------- |
| 1  | Dialect         | PostgreSQL only                                                      |
| 2  | Input model     | Explicit file list (paths/globs as args); CLI is git-agnostic        |
| 3  | State           | Stateless per-statement analysis                                     |
| 4  | Rules           | PG001–PG005                                                          |
| 5  | Parser          | `sqlparser-rs` (Postgres dialect)                                    |
| 6  | Architecture    | 100% local, zero data egress, no dashboard                           |
| 7  | Output format   | Versioned structured JSON                                            |
| 8  | Output streams  | JSON → `stdout`, human-readable summary → `stderr`                   |
| 9  | Severity model  | `block` (exit 1) / `warn` (exit 0)                                   |
| 10 | Categories      | `schema_contract` vs `lock_availability`                             |
| 11 | Parse failure   | **B+C** — fail hard, per-file opt-out marker, distinct exit code `2` |
| 12 | Line numbers    | Statement-offset tracking (statement start line)                     |
| 13 | Crate structure | Library crate + thin binary crate split                              |

---

# 5. The Rules Engine

## 5.1 Two Failure Categories

```math
\text{Breaking Change} =
\begin{cases}
\text{Schema-Contract Break} & \text{(Rules PG001--PG004)} \\
\text{Lock / Availability Break} & \text{(Rule PG005)}
\end{cases}
```

* `schema_contract` — breaks the contract between schema and running application code.
* `lock_availability` — breaks availability via migration-time locking, even if the contract is intact.

Every finding carries a category field so the future remediation layer can branch correctly.

## 5.2 Rule Verdict Matrix

| Rule                      | ID    | Category          | Trigger                                                  | Severity |
| ------------------------- | ----- | ----------------- | -------------------------------------------------------- | -------- |
| Column / Table drop       | PG001 | schema_contract   | DROP COLUMN, DROP TABLE (incl. IF EXISTS, CASCADE)       | block    |
| NOT NULL without default  | PG002 | schema_contract   | ADD COLUMN ... NOT NULL without DEFAULT                  | block    |
| Rename                    | PG003 | schema_contract   | RENAME COLUMN, RENAME TO                                 | block    |
| Destructive type change   | PG004 | schema_contract   | ALTER COLUMN ... TYPE ...                                | warn     |
| Lock-y index / constraint | PG005 | lock_availability | CREATE INDEX without CONCURRENTLY; ADD CONSTRAINT UNIQUE | block    |

## 5.3 Rule Detail

### PG001 — Column / Table Drops

**Why:** Older app code still running on surviving nodes will instantly crash when it queries a missing column or table.

| Statement                               | Verdict |
| --------------------------------------- | ------- |
| `ALTER TABLE x DROP COLUMN y`           | block   |
| `ALTER TABLE x DROP COLUMN IF EXISTS y` | block   |
| `ALTER TABLE x DROP COLUMN y CASCADE`   | block   |
| `DROP TABLE x`                          | block   |
| `DROP TABLE IF EXISTS x`                | block   |

### PG002 — Adding a NOT NULL Column Without a Default

**Why:** Existing rows violate the new constraint, and old app nodes performing inserts will not supply the new field.

| Statement                             | Verdict                         |
| ------------------------------------- | ------------------------------- |
| `ADD COLUMN y int NOT NULL`           | block                           |
| `ADD COLUMN y int NOT NULL DEFAULT 0` | pass (PG ≥ 11 backfills safely) |
| `ADD COLUMN y int` (nullable)         | pass                            |

### PG003 — Column / Table Renames

**Why:** A rename is functionally an instant drop of the old name plus creation of a new one, immediately breaking live queries from older code.

| Statement                            | Verdict |
| ------------------------------------ | ------- |
| `ALTER TABLE x RENAME COLUMN a TO b` | block   |
| `ALTER TABLE x RENAME TO y`          | block   |

### PG004 — Destructive Data Type Changes

**Why:** Changing a column's type (e.g., INT → VARCHAR, or narrowing VARCHAR(255) → VARCHAR(50)) can break strict ORM mappings on active production instances.

| Statement                         | Verdict |
| --------------------------------- | ------- |
| `ALTER COLUMN y TYPE varchar`     | warn    |
| `ALTER COLUMN y TYPE varchar(50)` | warn    |

**Stateless limitation:** We cannot know the previous type without schema state. We therefore warn rather than block, preserving high precision (no false blocks). True narrowing detection is deferred to a future stateful version.

### PG005 — Adding a Unique Constraint / Index Without CONCURRENTLY

**Why:** A standard index build or unique-constraint add takes a heavy lock on large tables, causing cascading application timeouts during the migration.

| Statement                                               | Verdict |
| ------------------------------------------------------- | ------- |
| `CREATE INDEX ...` (without CONCURRENTLY)               | block   |
| `CREATE INDEX CONCURRENTLY ...`                         | pass    |
| `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE`             | block   |
| `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE USING INDEX` | pass    |

---

# 6. Input Model

## 6.1 File Discovery

The CLI receives an explicit list of file paths / globs as arguments.

The CLI does not perform any git operations. Computing the PR diff (e.g., `git diff --name-only origin/main...HEAD`) is the responsibility of the GitHub Action / CI wrapper.

## 6.2 Migration File Detection (in the wrapper)

Convention-based path globs:

| Ecosystem            | Default migration path         |
| -------------------- | ------------------------------ |
| Rails / ActiveRecord | `db/migrate/**/*.sql`          |
| Prisma               | `prisma/migrations/**/*.sql`   |
| Alembic / SQLAlchemy | `migrations/versions/**/*.sql` |
| Flyway               | `**/db/migration/**/*.sql`     |
| Generic              | `migrations/**/*.sql`          |

## 6.3 Rationale

This mirrors the standard for CI linters (squawk, eslint, ruff, golangci-lint):

* Separation of concerns — engine logic is pure and git-agnostic.
* Testability — feed file paths, get findings; no git fixtures needed.
* Flexibility — works locally, in CI, and in pre-commit hooks.
* Smaller binary — no embedded git dependency.

---

# 7. Parse-Failure Philosophy (B+C)

For a safety guardrail, **"I cannot understand this SQL"** must never be silently treated as **"this SQL is safe."**

| Behavior         | Rule                                                                             |
| ---------------- | -------------------------------------------------------------------------------- |
| Default          | Fail hard. A parse error on a non-ignored file aborts with a non-zero exit code. |
| No silent skip   | A file is never silently ignored.                                                |
| Per-file opt-out | A file containing `-- drift:ignore-file` is consciously skipped in its entirety. |
| Distinct signal  | Parse failures use exit code `2`, separate from `1` (breaking finding found).    |

Why this matters with `sqlparser-rs`: it does not cover 100% of valid Postgres. Valid-but-unsupported SQL can therefore legitimately trigger the exit-2 path. The opt-out marker is the conscious escape hatch for these rare cases.

---

# 8. Output Contract

## 8.1 Streams

* `stdout` — structured JSON (machine-consumable by CI wrappers and future paid layers).
* `stderr` — human-readable summary (for developers running locally).

## 8.2 Exit Codes

| Code | Meaning                                           |
| ---- | ------------------------------------------------- |
| 0    | Passed — no blocking findings (warnings allowed). |
| 1    | At least one blocking finding.                    |
| 2    | Parse failure on a non-ignored file.              |

## 8.3 JSON Schema (v1.0)

```json
{
  "schema_version": "1.0",
  "summary": {
    "files_scanned": 3,
    "findings": 2,
    "blocking": 1,
    "warnings": 1,
    "result": "blocked"
  },
  "findings": [
    {
      "rule_id": "PG001",
      "category": "schema_contract",
      "severity": "block",
      "title": "Column drop breaks backward compatibility",
      "message": "Dropping column \"token\" will crash older app versions still running during a rolling deploy.",
      "file": "migrations/0042_drop_token.sql",
      "line": 3,
      "statement": "ALTER TABLE users DROP COLUMN token",
      "remediation_hint": "expand_contract"
    }
  ]
}
```

## 8.4 Field Definitions

| Field                         | Type       | Notes                                    |
| ----------------------------- | ---------- | ---------------------------------------- |
| `schema_version`              | string     | JSON contract version.                   |
| `summary.files_scanned`       | int        | Files actually analyzed.                 |
| `summary.findings`            | int        | Total findings across all severities.    |
| `summary.blocking`            | int        | Count of block-severity findings.        |
| `summary.warnings`            | int        | Count of warn-severity findings.         |
| `summary.result`              | enum       | `"passed"` or `"blocked"`                |
| `findings[].rule_id`          | string     | Stable rule code (e.g., `PG001`)         |
| `findings[].category`         | enum       | `schema_contract` or `lock_availability` |
| `findings[].severity`         | enum       | `block` or `warn`                        |
| `findings[].title`            | string     | Short human-readable headline            |
| `findings[].message`          | string     | Full explanation                         |
| `findings[].file`             | string     | Migration file path                      |
| `findings[].line`             | int | null | Statement start line                     |
| `findings[].statement`        | string     | Offending SQL statement                  |
| `findings[].remediation_hint` | string     | Stable hint key                          |

---

# 9. Internal Architecture

## 9.1 Crate Structure

```text
dbceptor/
├── crates/
│   ├── dbceptor-core/
│   └── dbceptor-cli/
├── Cargo.toml
└── README.md
```

### Why library + binary split?

* `dbceptor-core` is pure logic.
* Trivially unit-testable.
* `dbceptor-cli` owns argv, file I/O, stdout/stderr, and exit codes.
* Future paid layers can embed `dbceptor-core` directly.

## 9.2 Component Pipeline

```text
CLI / Arg Layer
    │
    ▼
File Reader + Ignore-Marker Scanner
    │
    ▼
Statement Splitter
    │
    ▼
Parser Layer (sqlparser-rs)
    │
    ▼
Rule Engine
    │
    ▼
Report Model
    │
    ▼
Output Serializer
```

## 9.3 Component Responsibilities

| # | Component                    | Crate         | Responsibility                       |
| - | ---------------------------- | ------------- | ------------------------------------ |
| 1 | CLI / Arg Layer              | dbceptor-cli  | Parse arguments and own exit codes   |
| 2 | File Reader + Ignore Scanner | dbceptor-cli  | Read files and detect opt-out marker |
| 3 | Statement Splitter           | dbceptor-core | Split SQL and record line numbers    |
| 4 | Parser Layer                 | dbceptor-core | Parse statements                     |
| 5 | Rule Engine                  | dbceptor-core | Apply PG001–PG005                    |
| 6 | Report Model                 | dbceptor-core | Aggregate findings                   |
| 7 | Output Serializer            | dbceptor-cli  | Emit JSON and summaries              |

## 9.4 Statement Splitter (Critical Component)

The splitter must correctly handle:

* Semicolon statement terminators.
* Single-quoted strings.
* Line comments (`--`).
* Block comments (`/* */`).
* Dollar-quoted strings (`$$ ... $$` and tagged variants).
* Semicolons inside any of the above.

It outputs `(statement_text, start_line)` pairs.

---

# 10. Rule Trait Model (Design Sketch)

```rust
pub trait Rule {
    fn id(&self) -> &'static str;
    fn category(&self) -> Category;
    fn inspect(&self, stmt: &ParsedStatement) -> Vec<Finding>;
}

pub enum Category {
    SchemaContract,
    LockAvailability,
}

pub enum Severity {
    Block,
    Warn,
}

pub struct Finding {
    pub rule_id: String,
    pub category: Category,
    pub severity: Severity,
    pub title: String,
    pub message: String,
    pub file: String,
    pub line: Option<usize>,
    pub statement: String,
    pub remediation_hint: String,
}
```

---

# 11. Distribution

Single static Rust binary.

Packaged as a GitHub Action (thin wrapper that computes the git diff, filters migration globs, and passes file paths to the binary).

Example:

```bash
dbceptor check migrations/0042_drop_token.sql
```

---

# 12. Monetization Strategy (Context — Not v1 Scope)

The CLI and core engine are free and open source.

Potential paid layer:

* Markdown reports injected into GitHub PR comments.
* Slack / Microsoft Teams alerts.
* Interactive remediation guides expanding `remediation_hint`.
* Safe migration workflows (expand → dual-write → contract).

---

# 13. Deferred to Future Versions

| Feature                      | Target     |
| ---------------------------- | ---------- |
| Stateful analysis            | v2         |
| True narrowing detection     | v2         |
| MySQL / SQLite support       | v2+        |
| ORM-native parsing           | v2+        |
| Line/rule suppression        | v2         |
| Configurable rules and globs | v2         |
| PR comments and alerts       | Paid layer |

---

# 14. Glossary

| Term                    | Meaning                                                  |
| ----------------------- | -------------------------------------------------------- |
| Rolling deploy window   | Period where old and new application versions coexist    |
| Schema-contract break   | Change that violates schema expectations of running code |
| Lock/availability break | Downtime caused by migration locking                     |
| Stateless analysis      | Analysis without prior schema knowledge                  |
| Opt-out marker          | `-- drift:ignore-file` comment excluding a file          |
|                         |                                                          |
