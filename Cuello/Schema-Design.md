
_(Companion to `Project-breakdown.md` §2.1. Design notes only — no SQL, so the implementation stays yours.)_

## The shape of the schema

Four clusters, and everything else hangs off them:

1. **Identity** — `users`, `refresh_tokens` (already designed in 1.4).
2. **Tenancy** — `workspaces`, `workspace_members`. This is your authorization boundary. Every other row ultimately belongs to exactly one workspace, even when the workspace id isn't a column on that table.
3. **Content** — `boards` → `board_columns` → `cards`, plus `comments`.
4. **Cross-cutting links** — `labels`, `card_labels`, `card_assignees`.

The mental model: a **workspace is the tenant**, a **board is the unit of realtime subscription and permission checks**, and a **column is the unit of ordering**. If you remember nothing else: *authorization is resolved by walking up from the row to the workspace, never by trusting an id the client sends.*

```
users ──< refresh_tokens
users ──< workspace_members >── workspaces ──< boards ──< board_columns ──< cards
                                   │                                        │
                                   └──< labels ──< card_labels >────────────┤
                                                                            ├──< comments
                                                                            └──< card_assignees >── users
```

---

## Decisions to lock before you write SQL

These are the forks where a wrong choice costs you a rewrite in Phase 3 or 5. My recommendation in **bold**.

**1. UUID strategy.** DB default (`gen_random_uuid()`, built into Postgres 13+ — you do not actually need `pgcrypto`; you do need `citext`) vs application-generated.
→ **Generate in the application (UUIDv7 if available, else v4).** It makes entities assignable before flush, keeps tests deterministic-ish, and lets you switch databases. If you pick DB defaults, Hibernate needs `@GeneratedValue` + a read-back, and your JPA auditing gets awkward. Whichever you pick, write it down — the checklist explicitly asks.

**2. Position representation.** `numeric(38,18)` fractional index vs LexoRank-style strings.
→ **Fractional numeric** unless you want the learning exercise of rank strings. Fractional is easy to reason about, easy to compute in SQL and Java, and 18 decimal places gives you ~60 consecutive halvings between two neighbours before you must rebalance. Rank strings never need a rebalance but require a `C` collation and careful `keyBetween` logic. This choice determines whether 3.3's "does not rewrite every row" is achievable — see traps.

**3. Uniqueness of `position`.** Unique `(column_id, position)` vs not.
→ **Not unique.** Fractional indices collide under concurrent moves; a unique constraint turns a benign tie into a 500. Order by `(position, id)` and let the tiebreaker make it deterministic.

**4. Who owns timestamps.** DB defaults + triggers vs Hibernate auditing.
→ **DB default `now()` for `created_at`, Hibernate `@LastModifiedDate` for `updated_at`.** Pick exactly one writer per column. Do not run both a trigger and JPA auditing; you will "fix" a clock skew bug for a week.

**5. Hard delete vs soft delete vs archive.** The checklist has both `archived_at` (2.1) and `deleted_at` (5.5).
→ They are different things: **archive** is a user-visible state ("this board is done, keep it, hide it from the main list"), **delete** is a trash/recovery state. Give `boards` and `cards` both columns. Every read path filters `deleted_at IS NULL`; archive is a filter the UI toggles. Purge job hard-deletes only rows past the retention window.

**6. Enum storage.** Postgres `ENUM` type vs `varchar` + `CHECK`.
→ **`varchar` + `CHECK`.** Postgres enums are painful to alter (you can add, never remove, and ordering is baked in). Map with `@Enumerated(EnumType.STRING)`.

**7. Owner representation.** `workspaces.owner_id` *and* a `workspace_members` row with role `OWNER` is duplication.
→ Keep both, but agree on the rule: `owner_id` is the **primary/billing owner** and is immutable-ish; **`role = OWNER` in `workspace_members` is the source of truth for permissions**, and multiple owners are allowed. The "last owner cannot be removed" rule (2.6) is enforced in the service against `workspace_members`, not `owner_id`. Document this or you'll have two competing truths.

**8. Denormalized `board_id` on `cards`.**
→ **Don't.** Derive it via `board_columns`. It costs one join in the authorization path and one extra join in the board fetch, both indexed. The alternative — carrying `board_id` for cheaper queries and composite-FK integrity — is a valid pattern, but it introduces drift risk that you then have to police. Skip it at this scale.

---

## Conventions applied to every table

- **PK:** `uuid`, generated in the app.
- **Timestamps:** `timestamptz`, never `timestamp`. Store UTC, render local.
- **Text:** `text`, not `varchar(n)`. Add a `CHECK (length(...) <= n)` only where a real limit exists (names ~100, bodies ~20k). Postgres treats them identically in storage; `varchar(n)` just adds a migration when the limit changes.
- **Email:** `citext` + unique.
- **Audit:** `created_at`, `updated_at` everywhere; `created_by` where the checklist asks for it. Decide now whether you add `updated_by` in Phase 5 — if yes, make it nullable from day one so you never need a backfill migration.
- **FK naming:** `<singular>_id`. Indexes named `ix_<table>_<cols>`, uniques `uq_<table>_<cols>`, checks `ck_<table>_<rule>`.
- **Join tables** use a composite PK and no surrogate id.

---

## The tables, in plain English

### `users`
Already specified in 1.4: `id`, `email` (citext, unique), `password_hash`, `display_name`, `created_at`, `updated_at`. Add `deleted_at` when you get to soft delete, or plan to anonymize instead. **Never hard-delete a user** — comments, assignments and audit columns point at them. Anonymous-ize (`email` → tombstone, `password_hash` → unusable) is the pragmatic rule; note that `email` unique still holds because the tombstone is unique per user.

### `refresh_tokens`
Also from 1.4, but it is incomplete for a feature you already promised: **reuse detection that revokes the whole family** requires a `family_id` (a session lineage id). Without it you can only revoke one row. Add: `family_id uuid`, `replaced_by uuid` (self-FK, nullable), `last_used_at`, `revoked_at`. `token_hash` unique. Index `(user_id)` and `(expires_at)` for the cleanup job. FK to users `ON DELETE CASCADE` — a token is meaningless without its user.

### `workspaces`
`id`, `name` (text, non-empty), `slug` (text, globally unique, lowercase, `CHECK` matching `^[a-z0-9]+(-[a-z0-9]+)*$`), `owner_id` → users, audit columns.
- Slug is unique but **soft delete will fight you**: once a workspace is trashed, its slug still occupies the namespace. Either purge eagerly, or use a partial unique index `WHERE deleted_at IS NULL` and accept that restoring may collide — decide and write it down.
- `owner_id` FK `ON DELETE RESTRICT`. You protect users, not cascade through them.

### `workspace_members`
PK `(workspace_id, user_id)`, `role` (`OWNER|ADMIN|MEMBER|VIEWER`), `joined_at`, optional `invited_by`.
- FK workspace `CASCADE` (removing the tenant removes memberships), FK user `RESTRICT`.
- **The composite PK is not enough for the queries you'll actually run.** "List my workspaces" scans by `user_id`, which is the second column. Add an index on `user_id`. This is the index the checklist asks for and the one people forget.
- Role changes and removals are the authorization cache invalidation point for realtime subscriptions (4.3). No extra columns needed, but note that a demoted user's open socket must be kicked based on this table.

### `boards`
`id`, `workspace_id`, `name`, `description` (nullable), `archived_at` (nullable), `deleted_at` (Phase 5), `created_by`.
- FK workspace `CASCADE`, FK `created_by` → users `SET NULL` (column nullable) so audit survives user anonymization.
- Index `(workspace_id)`; the real list query is `(workspace_id, archived_at, deleted_at)`, so a composite or partial index is better than the bare one. Do not add a unique on `(workspace_id, name)` — board names legitimately repeat; if you want it, scope it to active rows only.
- No `position` here. Boards are listed by name or recency, not hand-ordered.

### `board_columns`
`id`, `board_id`, `name`, `position` numeric, `wip_limit` integer nullable.
- FK board `CASCADE`.
- `position` uses the same fractional scheme, scoped per board. Index `(board_id, position)`.
- `wip_limit`: `NULL` means unlimited; `CHECK (wip_limit IS NULL OR wip_limit > 0)`. **WIP is a soft limit enforced in the service**, not a DB constraint. Counting cards and inserting in the same transaction has a race; if you care, you need a row lock on the column (`SELECT ... FOR UPDATE`) or a serializable transaction. Say so in a comment so future-you doesn't assume it's airtight.
- The `board_columns` name exists because `column` is a reserved word in SQL. Keep it out of Java too (`BoardColumn`).

### `cards`
The busiest table. `id`, `column_id`, `title` (non-empty, ≤ ~200), `description` (text, nullable), `position` numeric, `due_date` (`timestamptz` — due-soon notifications need a moment, not a calendar day), `priority` (`LOW|MEDIUM|HIGH|URGENT`, default `MEDIUM`, or nullable if "no priority" is a real state — pick one and be consistent), `archived_at`, `deleted_at`, `created_by`, `version`.
- FK `column_id` → board_columns. **Delete behavior is the subtle one.** `CASCADE` means "delete a column, lose its cards silently." For a workspace purge that's correct; for a user clicking "delete column" it's a data-loss footgun. Recommendation: **`RESTRICT` at the DB level**, and make column deletion an explicit two-step API (move cards, or an endpoint that says "delete with cards" and deletes them in a transaction). Structural deletes via board/workspace/purge can cascade from those parents because the card row goes when its parent goes — but you can only have one FK action, so put `CASCADE` on `board_id` and `RESTRICT` on `column_id`… which conflicts. Resolve it explicitly: either allow cascade and require a confirmation in the UI, or use `RESTRICT` everywhere and let the service do ordered deletes inside a transaction. I'd choose the latter and write a one-line note in `docs/erd.md`.
- `version` is the optimistic lock for 3.2/3.8. `bigint`, `NOT NULL DEFAULT 0`, incremented by Hibernate. **Only `cards` needs it.** Column reorder is last-writer-wins and that's fine.
- Index `(column_id, position)` — the checklist item. Consider making it partial `WHERE deleted_at IS NULL` so trash doesn't bloat the hot path; the trade-off is that restore queries need the other path.
- Phase 5 bolts on: `search_vector tsvector GENERATED ALWAYS AS (...)` + GIN. Design for it now only to the extent that you don't add a `NOT NULL` title rule that blocks generation.

### `comments`
`id`, `card_id`, `author_id`, `body` (text, non-empty, length check), `created_at`, `updated_at`, optional `edited_at`, optional `deleted_at`.
- FK card `CASCADE`, FK author `RESTRICT` (or `SET NULL` + "[deleted user]" rendering — choose; `RESTRICT` matches "never hard-delete users").
- Index `(card_id, created_at)` — the checklist item, and exactly what the thread renderer needs.
- Edit/delete is "own only" (2.5), which is an app rule; the schema just needs `author_id` present.

### `labels`
`id`, `workspace_id`, `name`, `color`.
- FK workspace `CASCADE`.
- Unique `(workspace_id, name)` — case-insensitive in practice, so make it unique on `lower(name)` or store name in `citext`, and remember the partial-index problem again if labels are ever soft-deleted.
- `color`: `char(7)` with `CHECK (color ~ '^#[0-9A-Fa-f]{6}$')`. Hex, not names — the UI needs a swatch.
- Labels are **workspace-scoped, not board-scoped**. That is deliberate: reuse across boards. It also creates the invariant below.

### `card_labels`
PK `(card_id, label_id)`. Both FKs `CASCADE`. No surrogate id, no timestamps needed (add `created_at` only if you want "when was this tagged" for the activity feed). Add an index on `label_id` if you ever filter "cards with label X" — the PK only serves `card_id`-first lookups.

### `card_assignees`
PK `(card_id, user_id)`. FKs `CASCADE`. Same reverse-index note on `user_id` for "my cards."

---

## Invariants the database will not enforce for you

These are the ones that produce security bugs rather than ugliness, so they need tests (§6.4):

1. **A card's column belongs to the board you think it does.** Structurally guaranteed by `column_id`, so no check needed — but the *move* endpoint must reject a target column from another board (3.2).
2. **A label attached to a card must belong to the card's workspace.** Nothing in the join table prevents linking a label from workspace A to a card in workspace B. Enforce in the service, test for it. (A composite-FK trick exists: carry `workspace_id` on `cards` and `labels` and FK `(card_id, workspace_id)` — but it forces the denormalization from decision 8. Not worth it here.)
3. **An assignee must be a member of the card's workspace.** Same class of bug, same fix: service check plus a test.
4. **At least one `OWNER` per workspace**, and you can't remove the last one. Partial unique indexes don't help (multiple owners allowed); it's a service rule inside the transaction.
5. **WIP limit** — service rule, with the race noted above.
6. **`archived_at` / `deleted_at` are independent**, and queries must handle all four combinations. Decide whether an archived card occupies a WIP slot (I'd say no).

---

## Query patterns the schema must serve

Sanity-check every design decision against these; each should be 1–3 indexed queries:

| Screen / endpoint | Query shape | Needs |
|---|---|---|
| Board view (2.3, the one with the 1–3 query budget) | columns of board, cards of those columns, ordered | `(board_id, position)`, `(column_id, position)` |
| "My workspaces" | memberships by user, join workspace | `workspace_members(user_id)` |
| Boards in a workspace | filter by workspace + not archived/deleted | `(workspace_id, archived_at, deleted_at)` |
| Card detail modal | card + labels + assignees + comments | PK lookup, `card_labels(card_id)`, `card_assignees(card_id)`, `comments(card_id, created_at)` |
| Permission check on every write | card → column → board → workspace → membership | the three FKs, all indexed by their parents |
| Activity feed (5.2) | keyset by `(created_at, id)` within board | `(board_id, created_at DESC, id)` |
| Search (5.4) | tsvector match scoped to workspace | GIN on `search_vector` + workspace filter |
| Move card (3.2) | read neighbours, write one row | `(column_id, position)` |

The permission-check row is the reason not to put `board_id` on cards lazily — but it also means that path must be fast. If you later see it in a slow-query log, that's the moment to revisit decision 8, not before.

---

## Delete behavior, summarized

| Relation | Action | Why |
|---|---|---|
| `refresh_tokens` → users | CASCADE | meaningless alone |
| `workspace_members` → workspaces | CASCADE | meaningless alone |
| `workspace_members` → users | RESTRICT | protect identity |
| `workspaces.owner_id` → users | RESTRICT | protect identity |
| `boards` → workspaces | CASCADE | tenant owns content |
| `board_columns` → boards | CASCADE | meaningless alone |
| `cards` → board_columns | RESTRICT (or CASCADE with explicit API) | prevent silent data loss |
| `comments` → cards | CASCADE | meaningless alone |
| `comments.author_id` → users | RESTRICT / SET NULL | never hard-delete users |
| `labels` → workspaces | CASCADE | tenant-scoped |
| `card_labels`, `card_assignees` | CASCADE | join rows |
| `created_by` / `updated_by` → users | SET NULL, nullable | audit survives anonymization |

With soft delete, all of the above is only exercised by the **purge job**; the normal delete path just stamps `deleted_at`. That's another reason the "explicit column deletion" API can simply soft-delete the cards.

---

## How this flows into the rest of the phase

- **2.2 Entities:** one `@MappedSuperclass BaseEntity` (id + audit). Id-based `equals`/`hashCode`, but return a constant hash for unsaved instances — Hibernate's generated-id-in-hashCode trap. All `@ManyToOne` lazy (default, don't "fix" it). Bidirectional collections only where you truly traverse both ways — the board view should be a repository query, not `Column.cards`. `@Version` on `Card` only. `@SQLRestriction("deleted_at IS NULL")` on `Card`/`Board`, knowing it does **not** apply to JPQL bulk updates or native SQL — so the purge job and any native query must filter explicitly.
- **2.3 Repositories:** the board fetch is a join-fetch (or two queries: columns, then cards by column ids) with `ORDER BY position`. `Pageable` everywhere, with a stable tiebreaker `(created_at, id)` — otherwise page 2 duplicates rows under concurrent inserts.
- **2.4 DTOs:** a `CardResponse` carries `columnId`, label summaries, assignee summaries, `version`. Never `workspace_id` internals, never entity types in controller signatures. `version` must be in the response or the client can't send it back for optimistic locking in 3.2/3.8.
- **2.6 Authorization:** resolve workspace from the resource id in a single repository query per aggregate (`cardId → workspaceId + role`). Returning 404 for cross-workspace access works naturally because the scoped query returns empty rather than "found but forbidden."
- **2.10 Generated client:** none of this leaks; it only sees DTOs.

---

## Traps specific to this checklist

1. **3.3 contradicts the fractional scheme.** "Reorder accepting ordered ids" + "does not rewrite every row" is only achievable if the endpoint takes `{columnId, beforeColumnId?, afterColumnId?}` and computes one new position, or if you skip the write for columns whose relative order didn't change. A naive array-index rewrite invalidates decision 2. Design the endpoint shape now.
2. **`updated_at` drift with `@Version`.** Autosave (3.8) checks `version` before writing. If you also touch `updated_at` on read paths you'll generate false conflicts. Only writes bump it.
3. **`citext` and unique constraints** — `citext` gives you case-insensitive comparison but you must remember `LIKE`/regex behave differently. For slugs, plain `text` + a lowercase `CHECK` is more predictable than `citext`.
4. **Extensions script:** on Postgres 16, `gen_random_uuid()` is core. You only need `citext`. Keeping a `pgcrypto` line "just in case" is harmless but document *why* it's there or drop it.
5. **Script granularity:** one numbered file per aggregate (`004_workspaces.sql`, `005_workspace_members.sql`, `006_boards.sql`, `007_board_columns.sql`, `008_cards.sql`, `009_comments.sql`, `010_labels.sql`, `011_card_labels.sql`, `012_card_assignees.sql`). Never edit an applied file — add the next number instead. `001`–`003` are the baseline from 1.4.
6. **Verification for "Done when":** drop the volume, run `make db:migrate`, confirm every file is recorded in `schema_migrations` and a second run is a no-op; then `\d+` every table and diff the columns/FKs/indexes against your Mermaid ERD line by line. The ERD is the spec — if they disagree, the ERD is wrong, not the scripts.
