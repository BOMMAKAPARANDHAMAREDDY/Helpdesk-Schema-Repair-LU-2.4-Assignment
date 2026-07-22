# Helpdesk Schema Repair — LU 2.4 Assignment

## What This Is

You are a backend engineer on the Helpdesk team. A colleague wrote the first draft of the PostgreSQL schema in `migrations/001_initial_schema.sql`. It has **intentional errors** — wrong column types, missing constraints, wrong ON DELETE behaviour, and a rejected table shape that should have never been there.

Your job: **fix the schema so it correctly implements the ER diagram** from the assignment question. The ER diagram is the source of truth. The schema must match it exactly.

When you're done, all 36 pgTAP tests must pass.

---

## Prerequisites

Make sure you have the following installed before starting:

| Tool | Why | Check |
|------|-----|-------|
| PostgreSQL (v13+) | Runs the test database | `psql --version` |
| pgTAP | Test framework for schema validation | `pg_prove --version` |
| pg_prove | pgTAP test runner | comes with pgTAP |
| Node.js + npm | Runs the helper scripts | `node --version` |

### Installing pgTAP

**macOS (Homebrew):**
```bash
brew install pgtap
```

**Ubuntu / Debian:**
```bash
sudo apt-get install postgresql-15-pgtap
# replace 15 with your postgres version
```

**Windows (via pgxn):**
```bash
pgxn install pgtap
```

After installing, enable it in your database:
```sql
CREATE EXTENSION IF NOT EXISTS pgtap;
```

---

## Setup

### Step 1: Clone or fork the repo

```bash
git clone <repo-url>
cd helpdesk-schema-repair
```

### Step 2: Make sure PostgreSQL is running

```bash
# macOS (Homebrew)
brew services start postgresql

# Ubuntu
sudo service postgresql start

# Docker (if you prefer)
docker run --name helpdesk-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:15
```

### Step 3: Create the test database and apply the schema

```bash
npm run db:reset
```

This command does three things in sequence:
1. Drops the `helpdesk_test` database if it exists
2. Creates a fresh `helpdesk_test` database
3. Applies `migrations/001_initial_schema.sql` to it

> ⚠️ If you see a "role does not exist" error, your PostgreSQL user might need to be set. Run `psql -U postgres` first and make sure you can connect. Then update the `db:reset` script in `package.json` to add `-U postgres` to each psql command.

### Step 4: Run the tests

```bash
npm test
```

The first time you run this, **most tests will fail**. That's expected — the schema is broken. Your job is to fix it until all 36 pass.

---

## What the Tests Check

The 36 pgTAP tests verify:

| Category | Tests | What they check |
|----------|-------|-----------------|
| Table existence | 6 | All 6 tables exist (including the 2 you need to add) |
| Column types | 16 | UUIDs are UUID not INTEGER, timestamps are TIMESTAMPTZ not TIMESTAMP, booleans are BOOLEAN not TEXT |
| NOT NULL | 11 | Required fields are actually marked NOT NULL |
| Nullable | 3 | Optional fields are correctly nullable |
| Column absence | 1 | The rejected `tags TEXT[]` column is gone |
| UNIQUE | 1 | `agents.email` is UNIQUE |

---

## The File to Fix

**Only edit this file:**

```
migrations/001_initial_schema.sql
```

Every broken line has a `-- wrong:` comment explaining what the problem is. Read each comment carefully.

---

## Hints

Work table by table. Don't try to fix everything at once.

**Hint 1 — Types:**
The ERD uses conceptual types. Translate them:
- `uuid` → `UUID`
- `string` → `TEXT` (not VARCHAR)
- `text` → `TEXT`
- `boolean` → `BOOLEAN` (not TEXT)
- `timestamp` → `TIMESTAMPTZ` (not TIMESTAMP — timezone matters in production)

**Hint 2 — Primary Keys:**
Every `SERIAL PRIMARY KEY` should be `UUID PRIMARY KEY DEFAULT gen_random_uuid()`. Check if you need to enable the `pgcrypto` extension first.

**Hint 3 — NOT NULL:**
If the ERD shows a field without `"nullable"` in quotes, it is required. Add `NOT NULL`. Go through every field in every entity in the ERD.

**Hint 4 — CHECK constraints:**
If the ERD attribute note shows pipe-separated values like `"starter|pro|enterprise"`, that means a CHECK constraint with exactly those allowed values. Do not use an ENUM type — use `TEXT NOT NULL CHECK (column IN (...))`.

**Hint 5 — Foreign Keys:**
All FK columns in the broken schema are `INTEGER`. They should all be `UUID`. Also: every FK needs an explicit `ON DELETE` clause. Look at the assignment question for the correct ON DELETE behaviour per FK (the table is provided there).

**Hint 6 — The Rejected Shape:**
There's an `ALTER TABLE` at the bottom of the broken schema adding `tags TEXT[]` to tickets. This is the wrong design. Remove that line entirely. Then add two new tables: `tags` and `ticket_tags`. Their columns are in the ER diagram.

**Hint 7 — Timestamps:**
All `created_at` columns should have `NOT NULL DEFAULT NOW()`. All nullable timestamp columns (`resolved_at`, `deactivated_at`) should have no DEFAULT and no NOT NULL.

---

## Workflow

The recommended loop while fixing:

```bash
# 1. Edit the schema
nano migrations/001_initial_schema.sql   # or use your editor

# 2. Reset the database (re-applies the schema from scratch)
npm run db:reset

# 3. Run the tests and see how many pass
npm test

# 4. Repeat until all 36 pass
```

Each time you run `db:reset`, the database is wiped and recreated from your current schema file. This means each run is a clean slate — no leftover state.

---

## Common Errors

**`ERROR: type "uuid" does not exist`**
→ Add `CREATE EXTENSION IF NOT EXISTS "pgcrypto";` at the top of your SQL file.

**`ERROR: function gen_random_uuid() does not exist`**
→ Same fix — pgcrypto extension is not enabled.

**`ERROR: column "tags" of relation "tickets" does not exist` (when running tests)**
→ You still have the `ALTER TABLE tickets ADD COLUMN tags TEXT[]` line. Remove it.

**`ERROR: there is no unique constraint matching given keys for referenced table`**
→ A FK references a column that is not a primary key or unique. Check your FK definitions.

**`pg_prove: command not found`**
→ pgTAP is not installed or not on your PATH. See prerequisites above.

**`psql: error: connection to server failed`**
→ PostgreSQL is not running. Start it with `brew services start postgresql` (macOS) or `sudo service postgresql start` (Linux).

---

## Submission

Once all 36 tests pass:

1. Commit your changes to a branch called `schema-repair`:
```bash
git checkout -b schema-repair
git add migrations/001_initial_schema.sql README.md
git commit -m "fix: repair helpdesk schema to match ERD"
```

2. Update `README.md` (this file) with exactly **3 ERD-to-schema decisions** and **1 rejected table shape** using this format:

```markdown
## ERD-to-Schema Decisions

### Decision 1: [Column type decision]
ERD said: ...
Schema decided: ...
Reason: ...

### Decision 2: [ON DELETE decision]
ERD said: ...
Schema decided: ...
Reason: ...

### Decision 3: [Default value decision]
ERD said: ...
Schema decided: ...
Reason: ...

## Rejected Table Shape

### Shape: [name what you removed or rejected]
What it was: ...
Why rejected: ...
What would break: ...
```

3. Push and open a PR:
```bash
git push origin schema-repair
```

4. In the PR description, paste your `npm test` output showing all 36 tests passing.

---

## What You May Not Do

- Change the ER diagram (it is the source of truth)
- Add columns that don't exist in the ER diagram
- Skip `ON DELETE` on any FK — every FK must have an explicit `ON DELETE` clause
- Use `SERIAL` or `INTEGER` for any PK or FK column
- Leave the `tags TEXT[]` array column on the tickets table
- Use ENUM type instead of TEXT + CHECK

---

## Project Structure

```
helpdesk-schema-repair/
├── migrations/
│   └── 001_initial_schema.sql   ← the broken schema — only file you edit
├── tests/
│   └── schema.test.sql          ← 36 pgTAP tests — do not edit
├── README.md                    ← this file — update with your decisions
└── package.json                 ← npm scripts — do not edit
```

---

## ERD-to-Schema Decisions

### Decision 1: Column type — enumerated columns as `TEXT + CHECK`, not PostgreSQL `ENUM`

**ERD said:** these attributes are `string` with a pipe-separated note listing the legal values — `plan "starter|pro|enterprise"`, `role "agent|supervisor|admin"`, `priority "low|medium|high|urgent"`, `status "open|pending|resolved|closed"`. The diagram states *which* values are allowed. It says nothing about how the database should store or enforce them.

**Schema decided:** a plain `TEXT` column plus a `CHECK` constraint on each, e.g.

```sql
plan TEXT NOT NULL CHECK (plan IN ('starter', 'pro', 'enterprise'))
```

**Reason:** the value set is a product decision that will change — Helpdesk will add plan tiers and ticket states such as `escalated` or `waiting_on_customer`. Widening a `CHECK` is a `DROP CONSTRAINT` / `ADD CONSTRAINT` pair scoped to one table. Widening a PostgreSQL `ENUM` needs `ALTER TYPE` on a shared catalog type, and values can never be removed or reordered once added. `TEXT + CHECK` costs nothing in storage or speed in PostgreSQL, and enforcement still lives in the database: an invalid `status` is rejected whether it arrives from the API, an importer, or a direct `psql` session.

The same reasoning settles the other type questions the ERD left open — `string` → `TEXT` rather than `VARCHAR(n)` (identical performance in PostgreSQL, and an arbitrary cap is a future migration); `timestamp` → `TIMESTAMPTZ` rather than `TIMESTAMP` (agents span time zones, and a bare `TIMESTAMP` records a wall-clock reading with no offset); `boolean` → real `BOOLEAN` rather than the draft's `TEXT DEFAULT 'false'` (the string `'false'` is truthy in most languages, and `TEXT` also admits `'FALSE'`, `'no'`, `'0'`, `''`); and every `uuid` PK/FK → real `UUID` rather than `SERIAL`/`INTEGER` (ticket IDs appear in URLs, so sequential integers leak the ticket count and are trivially enumerable).

### Decision 2: ON DELETE — `RESTRICT` on `tickets.created_by`, `SET NULL` on `tickets.assignee_id`

**ERD said:** `created_by` is a required FK to `Agent`; `assignee_id` is a FK to `Agent` marked `"nullable"`. The diagram fixes cardinality and optionality only — it is silent on what happens to a ticket when the referenced agent row is deleted.

**Schema decided:**

```sql
created_by  UUID NOT NULL REFERENCES agents(id) ON DELETE RESTRICT,
assignee_id UUID          REFERENCES agents(id) ON DELETE SET NULL,
```

**Reason:** both columns point at `agents`, but they carry opposite obligations. `created_by` is an **audit fact** — it records who filed the ticket and must outlive the agent's employment, so `RESTRICT` makes the delete fail loudly. The correct way to remove a departing agent is to set `deactivated_at`, which is exactly why that column exists in the ERD. `assignee_id` is an **operational pointer** — it records who is working the ticket right now. If that agent disappears the ticket is still real and still open, so `SET NULL` drops it back into the unassigned queue where a supervisor will pick it up. `CASCADE` on either column would be silent data loss: deleting an employee would delete customer tickets.

Every other FK carries the same explicit judgement. `comments.ticket_id`, `ticket_tags.ticket_id` and `ticket_tags.tag_id` are `CASCADE` because those rows are meaningless without their parent. `comments.author_id` and `ticket_tags.added_by` are `RESTRICT` because they are audit records. `agents.org_id` and `tickets.org_id` are `RESTRICT` so an organization cannot be deleted out from under live data. `tags.org_id` is `CASCADE` because a tag vocabulary belongs to its org and has no meaning outside it. No FK is left to the implicit default.

### Decision 3: Default value — `DEFAULT 'open'` in the schema, not in application code

**ERD said:** `status "open|pending|resolved|closed"` — four legal states, with no statement of which one a new ticket starts in or where that starting value comes from.

**Schema decided:**

```sql
status TEXT NOT NULL DEFAULT 'open'
       CHECK (status IN ('open', 'pending', 'resolved', 'closed'))
```

alongside `id UUID DEFAULT gen_random_uuid()`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`, and `comments.internal BOOLEAN NOT NULL DEFAULT FALSE`.

**Reason:** a default that lives only in the application is a default only one writer honours. This database will also be written by an email-to-ticket importer, by data-fix scripts, and by engineers in `psql` during an incident — none of which pass through the API's model layer. `DEFAULT 'open'` in the schema means every insert that omits `status` gets a valid state no matter which client ran it, and pairing it with `NOT NULL` means an insert that explicitly passes `NULL` is rejected rather than quietly creating a stateless ticket. `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` extends the same argument to time: the value is generated by the database server, so every row is stamped by one clock instead of by whichever machine happened to run the client.

---

## Rejected Table Shape

### Shape: `tickets.tags TEXT[]` — tags as an array column on the ticket

**What it was:** the draft resolved the ticket-to-tag relationship in a single line, `ALTER TABLE tickets ADD COLUMN tags TEXT[];`, so each ticket carried its own inline list of tag strings such as `{'billing','urgent-followup'}`. No `Tag` entity, no join table.

**Why rejected:** the ERD models `Tag` as a first-class entity owned by an `Organization`, with `id`, `name` and `color_hex`, and models `TicketTag` as a join entity that also records `added_by` and `added_at`. An array of strings expresses none of that. A tag inside the array has no identity, so it has no colour, no owning org, and no record of who applied it. It also has no referential integrity — `'biling'` is accepted exactly as readily as `'billing'`, and the typo silently becomes a permanent second tag.

**What would break:**

- **Renaming a tag.** Changing `billing` to `billing-and-payments` means rewriting the array on every ticket row containing it — a full scan and bulk `UPDATE` instead of a one-row `UPDATE tags SET name = ...`, with no way to make it one atomic logical change.
- **Tag metadata.** `color_hex` has nowhere to live, so every client hardcodes its own colour mapping and those mappings drift apart.
- **The audit trail.** `added_by` and `added_at` are lost outright. "Who tagged this ticket urgent, and when?" — the question that matters when an SLA is disputed — becomes unanswerable.
- **Org isolation.** A bare string array has no `org_id`, so one tenant's vocabulary bleeds into every other tenant's and no constraint can prevent it.
- **Querying and indexing.** Filtering by tag needs array-containment operators and a GIN index rather than an indexed equality join, and "how many tickets carry each tag" becomes an `unnest` and aggregate over the whole tickets table instead of a grouped count on a narrow join table.

**What replaced it:** the array column was removed entirely and the two ERD entities were added — `tags` (`id`, `org_id`, `name`, `color_hex`) with `org_id ON DELETE CASCADE`, since a tag vocabulary belongs to its organization; and `ticket_tags` (`id`, `ticket_id`, `tag_id`, `added_by`, `added_at`), the M:N join entity, with `CASCADE` on `ticket_id` and `tag_id` so associations vanish when either side is deleted, and `RESTRICT` on `added_by` so the record of who applied the tag survives.
