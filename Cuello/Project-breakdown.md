# Real-Time Collaborative Kanban — Granular Breakdown

Derived from `Project.md`. Same seven phases, but each phase is split into atomic,
ordered steps. Every group ends with a **Done when** line — that is the exit
criterion, not a suggestion.

Everything is a checkbox so you can track it the same way as the original.

---

## How to use this

- Work top-to-bottom inside a phase. Items within a group are ordered.
- Do not start a group until the previous group's **Done when** is true.
- If a step takes more than a day, it is still too big — split it again.
- The original plan is horizontal (all backend, then all frontend). That is fine
  for learning, but see **Milestones** at the bottom: you want a working
  end-to-end path much earlier than Phase 5.

**Rule of thumb:** every checkbox should be something you can verify with a
command, a test, or a URL in a browser.

---

## Milestones (thin end-to-end checkpoints)

- [ ] **M1 — Walking skeleton:** `docker compose up` + a user can register, log in,
      see an empty protected page, and log out. No domain yet.
- [ ] **M2 — CRUD shell:** create a workspace → board → column → card and see it
      after refresh. No drag, no realtime.
- [ ] **M3 — Interactive:** drag cards between columns, optimistic UI, conflicts
      handled. Single user.
- [ ] **M4 — Collaborative:** two browsers sync live. Presence works.
- [ ] **M5 — Shippable:** tests green in CI, deployed, README, public URL.

Each milestone should be demoable. If you cannot demo it, it is not done.

---

## Phase 1 — Foundation

**Goal:** authentication works end to end, on a clean dev workflow.
**Exit:** M1.

### 1.1 Repository skeleton

- [ ] `git init`, `.gitignore` covering Java (`target/`, `.mvn` cache), Node
      (`node_modules/`, `dist/`), IDE, and `.env*`
- [ ] `.editorconfig` (2 spaces JS/TS, 4 spaces Java, LF)
- [ ] Top-level dirs: `/backend`, `/frontend`, `/docker`, `/docs`
- [ ] `README.md` stub with the one-command dev story you intend to have
- [ ] Task runner (`Makefile` or `justfile`) with `up`, `down`, `backend`,
      `frontend`, `test`, `lint`
- [ ] `.env.example` with every variable the app will need (no real secrets)

**Done when:** a fresh clone plus `make up` gets you a database and two empty apps.

### 1.2 PostgreSQL container

- [ ] `docker-compose.yml` with `postgres:16`, named volume, `healthcheck`
- [ ] Port mapping only to `127.0.0.1` in dev
- [ ] Credentials read from `.env`, with sane defaults
- [ ] `make db:psql` shortcut
- [ ] Verify data survives `docker compose restart`
- [ ] Leave a commented-out MinIO block for Phase 5

**Done when:** `docker compose up -d` reports healthy and `make db:psql` connects.

### 1.3 Spring Boot scaffold

- [ ] Generate at start.spring.io: Web, Security, Data JPA, Validation, Actuator,
      PostgreSQL, DevTools
- [ ] Root package (e.g. `dev.<you>.kanban`), package-by-feature not package-by-layer
- [ ] `application.yml` with `local` / `test` / `prod` profiles
- [ ] Datasource from env vars, Hikari pool sized explicitly
- [ ] `spring.jpa.open-in-view=false` (learn why now, not later)
- [ ] Actuator exposed: `health`, `info` only
- [ ] DevTools restart works

**Done when:** `GET /actuator/health` returns `UP` and Hibernate connects to the
containerized database.

### 1.4 Schema baseline and migration runner

- [ ] `backend/sql/` holding numbered, ordered files
- [ ] `001_enable_extensions.sql` (`citext`; `gen_random_uuid()` is built into
      Postgres 13+, so `pgcrypto` is not required)
- [ ] `002_users.sql`: `id`, `email` (citext, unique), `password_hash`,
      `display_name`, `created_at`, `updated_at`
- [ ] `003_refresh_tokens.sql`: `id`, `user_id` FK, `token_hash` unique,
      `expires_at`, `revoked_at`, `created_at`, `user_agent`, `ip`
- [ ] Decide UUID strategy (DB default vs application) and document it
- [ ] `make db:migrate` applies every not-yet-applied file in filename order and
      records it in a `schema_migrations` table (filename, checksum, applied_at)
- [ ] Re-running `make db:migrate` is a no-op
- [ ] `spring.jpa.hibernate.ddl-auto=validate` — Hibernate checks the schema,
      never creates or alters it
- [ ] Never edit an applied file — add a new numbered one
- [ ] `make db:reset` drops the volume, recreates it, and replays the baseline

**Done when:** dropping the volume and running `make db:migrate` rebuilds the
schema with zero manual steps, and the app boots against it with `validate`.

### 1.5 Auth domain + repositories

- [ ] `User` entity, `RefreshToken` entity
- [ ] `UserRepository.findByEmail`, `existsByEmail`
- [ ] `RefreshTokenRepository.findByTokenHash`, `revokeAllForUser`
- [ ] `@EnableJpaAuditing` + `@CreatedDate` / `@LastModifiedDate`
- [ ] `@DataJpaTest` covering save/load and unique-email violation

**Done when:** a slice test proves the schema and mappings agree.

### 1.6 Password hashing

- [ ] `PasswordEncoder` bean — BCrypt (cost 12) or Argon2id
- [ ] `PasswordPolicy` validation: length, and optionally a breach check
- [ ] Constant-time comparison (delegated to the encoder)
- [ ] Test: same password produces different hashes; `matches()` works

**Done when:** hashing is a single injectable seam, not scattered `new BCrypt()`.

### 1.7 Access tokens

- [ ] Pick a library: `spring-security-oauth2-jose` (Nimbus) over `jjwt`
- [ ] Claims: `sub`, `roles`, `iat`, `exp`, `iss`, `jti`
- [ ] 15 minute lifetime, configurable
- [ ] Signing key from config: RS256 keypair preferred, HS256 acceptable for learning
- [ ] `TokenService.issue()` / `parse()` / `isValid()`
- [ ] Tests: round trip, expired token rejected, tampered signature rejected

**Done when:** token issue/verify is covered by unit tests and the key never
appears in source.

### 1.8 Refresh tokens + rotation

- [ ] Opaque 256-bit random value, only the SHA-256 hash stored
- [ ] Cookie: `HttpOnly`, `Secure` (dev exception documented), `SameSite=Lax`,
      `Path=/api/auth`, `Max-Age` = 7–30 days
- [ ] Rotation on every refresh: revoke old row, insert new row
- [ ] Reuse detection: reusing a revoked token revokes the whole family
- [ ] Logout revokes the row and clears the cookie
- [ ] Scheduled cleanup of expired rows

**Done when:** replaying a used refresh token kills the session and returns 401.

### 1.9 Security filter chain

- [ ] `SecurityFilterChain`: `STATELESS`, CORS, CSRF decision made explicitly
- [ ] `JwtAuthenticationFilter extends OncePerRequestFilter`, placed before
      `UsernamePasswordAuthenticationFilter`
- [ ] Custom `AuthenticationEntryPoint` and `AccessDeniedHandler` returning
      `ProblemDetail`
- [ ] `permitAll`: `/api/auth/**`, `/actuator/health`, OpenAPI paths
- [ ] Everything else `authenticated()`
- [ ] Decide CSRF: cookie auth needs it — `CookieCsrfTokenRepository` +
      `XSRF-TOKEN`; if you disable it, write the reason down

**Done when:** unknown path without a token returns 401 (not 302, not 500), and
bad credentials return 401 with a ProblemDetail body.

### 1.10 Auth endpoints

- [ ] `POST /api/auth/register`
- [ ] `POST /api/auth/login`
- [ ] `POST /api/auth/refresh`
- [ ] `POST /api/auth/logout`
- [ ] `GET /api/auth/me`
- [ ] An `http/` file with every request for manual testing
- [ ] Duplicate email returns 409, wrong password returns 401 with the same shape

**Done when:** the whole cycle works via curl and the cookie is visible in browser
devtools as `HttpOnly`.

### 1.11 Error handling

- [ ] `@RestControllerAdvice`
- [ ] RFC 7807 `ProblemDetail` with `type`, `title`, `status`, `detail`, `instance`
- [ ] Validation errors include an `errors[]` array of `{field, message}`
- [ ] Map: `MethodArgumentNotValidException`, `EntityNotFound`, `AccessDenied`,
      `DataIntegrityViolation`, and a custom `DomainException`
- [ ] No stack traces or entity internals in responses
- [ ] Log 5xx with correlation id, log 4xx at debug

**Done when:** every error path returns the same JSON shape and the frontend can
parse it blindly.

### 1.12 CORS and dev proxy

- [ ] `CorsConfigurationSource` allowing `http://localhost:5173`, `credentials=true`
- [ ] Vite `server.proxy` mapping `/api` and `/ws` to `localhost:8080`
- [ ] Confirm cookies flow without `SameSite=None`

**Done when:** browser origin stays `localhost:5173` for all API calls.

### 1.13 Backend quality gates

- [ ] Spotless with google-java-format (or palantir)
- [ ] `mvn verify` runs formatting check + tests
- [ ] Optional: pre-commit hook
- [ ] Dependency versions pinned via parent/BOM only

**Done when:** `mvn verify` fails on badly formatted code.

### 1.14 React scaffold

- [ ] Vite `react-ts`, `strict: true`, `noUncheckedIndexedAccess`
- [ ] Path alias `@/` → `src/`
- [ ] ESLint flat config + Prettier + import sorting
- [ ] Layout: `src/app/`, `src/features/`, `src/components/`, `src/lib/`, `src/routes/`
- [ ] `npm run build`, `lint`, `typecheck` all green on the empty app

**Done when:** CI could run these three commands today.

### 1.15 Router + layout shell

- [ ] Choose the mode deliberately. **Data mode** (`createBrowserRouter`) is the
      pragmatic pick here — you get loaders later without adopting the Vite
      plugin. Framework mode is the alternative if you want SSR; Declarative is
      fine for the first week only.
- [ ] Root layout with header, `Outlet`, skip-to-content link
- [ ] Route tree: `/login`, `/register`, `/*` protected shell, `*` → 404
- [ ] `errorElement` on the root route
- [ ] Nav links with active states

**Done when:** typing any URL renders the right layout, and a bad URL shows a 404,
not a blank page.

### 1.16 Client auth state

- [ ] `AuthStore` (Zustand) with `user`, `status: 'loading' | 'authenticated' | 'anonymous'`
- [ ] Bootstrap on app load: call `GET /api/auth/me`, hold a splash until resolved
- [ ] Protected route wrapper redirecting to `/login`
- [ ] Preserve intended destination and return there after login
- [ ] Logout clears store and cache

**Done when:** hard-refreshing a deep link keeps you logged in; logged-out deep
links land on `/login` and return afterwards.

### 1.17 Forms

- [ ] React Hook Form + Zod, one schema per form
- [ ] Infer TS types from the Zod schema (`z.infer`) — no duplicate interfaces
- [ ] Login form: field errors, server error banner
- [ ] Register form: confirm password, password rules surfaced inline
- [ ] Disable submit while pending, show spinner

**Done when:** invalid input never reaches the network and errors are announced to
screen readers.

### 1.18 API client + token refresh

- [ ] Single `apiFetch` wrapper: base URL, JSON, `credentials: 'include'`
- [ ] Typed error class parsed from `ProblemDetail`
- [ ] On 401: single-flight refresh, then retry the original request once
- [ ] Refresh failure: clear auth, redirect to `/login`, no retry loop
- [ ] Never queue more than one refresh for concurrent 401s
- [ ] Request timeout + abort support

**Done when:** an expired access token mid-session is invisible to the user, and
five concurrent 401s produce exactly one refresh call.

---

## Phase 2 — Core Domain

**Goal:** full CRUD with real authorization boundaries.
**Exit:** M2.

### 2.1 Schema design

- [ ] `docs/erd.md` with a Mermaid ER diagram
- [ ] `workspaces`: `id`, `name`, `slug` (unique), `owner_id`, audit columns
- [ ] `workspace_members`: `(workspace_id, user_id)` PK, `role`, `joined_at`
- [ ] `boards`: `id`, `workspace_id`, `name`, `description`, `archived_at`, `created_by`
- [ ] `board_columns`: `id`, `board_id`, `name`, `position`, `wip_limit`
- [ ] `cards`: `id`, `column_id`, `title`, `description`, `position`, `due_date`,
      `priority`, `archived_at`, `created_by`, `version`
- [ ] `comments`: `id`, `card_id`, `author_id`, `body`, audit columns
- [ ] `labels`: `id`, `workspace_id`, `name`, `color`; unique `(workspace_id, name)`
- [ ] `card_labels`: `(card_id, label_id)` PK
- [ ] `card_assignees`: `(card_id, user_id)` PK
- [ ] Indexes: `cards(column_id, position)`, `boards(workspace_id)`,
      `comments(card_id, created_at)`, `workspace_members(user_id)`
- [ ] FK delete behavior chosen per relation (`CASCADE` only where meaningless alone)

**Done when:** the scripts apply cleanly to an empty DB and the ERD matches the
tables exactly.

### 2.2 Entities

- [ ] `BaseEntity` with `id`, audit fields
- [ ] `equals`/`hashCode` by `id`, null-safe for unsaved instances
- [ ] All associations `LAZY`; `ManyToOne` is lazy by default — do not fight it
- [ ] Bidirectional mappings only where you actually traverse both ways
- [ ] `@Version` on `Card`
- [ ] No `cascade = ALL` across aggregate roots
- [ ] `toString` excludes relations (avoid accidental loading)

**Done when:** the context loads and Hibernate emits no warnings about mappings.

### 2.3 Repositories and read models

- [ ] Spring Data interfaces per aggregate
- [ ] Board-view query using `@EntityGraph` or `JOIN FETCH`
- [ ] Record/interface projections for list endpoints
- [ ] `Pageable` on all collection endpoints
- [ ] Stable sort tiebreaker (`created_at`, `id`)

**Done when:** the board fetch is 1–3 queries, verified by enabling statement
counting and reading the numbers.

### 2.4 DTOs and mapping

- [ ] Request/response records for each resource
- [ ] MapStruct (or hand-written mappers if you prefer)
- [ ] No entity types in controller signatures — enforced by a grep/review rule
- [ ] Response DTOs never expose `password_hash` or internal FKs the UI does not need

**Done when:** `grep` for entity class names in `web/` returns nothing.

### 2.5 CRUD endpoints

- [ ] `WorkspaceController`: create, list mine, get, update, delete
- [ ] `WorkspaceMemberController`: add, list, change role, remove
- [ ] `BoardController`: create, list by workspace, get, update, archive
- [ ] `BoardColumnController`: create, rename, reorder
- [ ] `CardController`: create, get, update, delete
- [ ] `CommentController`: list, create, update, delete own
- [ ] `LabelController`: CRUD + assign/unassign to card
- [ ] Assignment endpoints: add/remove assignee

**Done when:** OpenAPI lists every endpoint with request and response schemas.

### 2.6 Authorization

- [ ] `Role` enum: `OWNER`, `ADMIN`, `MEMBER`, `VIEWER`
- [ ] Resolve the workspace from the resource, **never** from client input
- [ ] `PermissionService` (`canReadBoard`, `canWriteBoard`, `canAdminWorkspace`)
- [ ] `@PreAuthorize("@perm.canWriteBoard(#boardId)")` on writes
- [ ] Viewer cannot mutate; member cannot administer; last owner cannot be removed
- [ ] Cross-workspace access returns 404 (not 403 — do not leak existence)
- [ ] Tests for the role × action matrix

**Done when:** a viewer token receives 403 on every write endpoint and 404 on
another workspace's board.

### 2.7 Validation

- [ ] Bean Validation on every request DTO
- [ ] `@Valid` on controller params
- [ ] Custom validators: slug format, hex color, position >= 0
- [ ] Field errors flow into the `errors[]` array from 1.11

**Done when:** a payload with three bad fields returns three field errors, not one.

### 2.8 Pagination and sorting

- [ ] `page`, `size`, `sort` query params
- [ ] Whitelist sortable fields per endpoint
- [ ] Response envelope: `content`, `page`, `size`, `totalElements`
- [ ] Cap page size (e.g. 100)

**Done when:** `?sort=title,asc` works and `?sort=password_hash` is rejected.

### 2.9 OpenAPI

- [ ] springdoc dependency + `SwaggerConfig` with title, version, servers
- [ ] Bearer security scheme so Swagger UI can authenticate
- [ ] `@Operation` / `@Schema` on public endpoints
- [ ] Examples on the auth and card DTOs

**Done when:** "Try it out" works against a live token from Swagger UI.

### 2.10 Generated TypeScript client

- [ ] Decide: `orval` (hooks + types) vs `openapi-typescript` (types only)
- [ ] `npm run gen:api` fetches `/v3/api-docs` and writes `src/lib/api/schema.ts`
- [ ] Generated files marked in `.gitattributes` (`linguist-generated`)
- [ ] Decide commit-vs-generate-in-CI and document it

**Done when:** renaming a field in a Java DTO breaks the frontend build.

### 2.11 Frontend data layer

- [ ] `QueryClient` defaults: `staleTime`, `retry`, `refetchOnWindowFocus`
- [ ] Query key factory (`qk.workspaces()`, `qk.boards(wsId)`, `qk.board(id)`)
- [ ] `useQuery` for lists and detail
- [ ] `useMutation` with targeted `invalidateQueries`
- [ ] No `useEffect` fetching — ever
- [ ] Loading/error/empty states per query

**Done when:** full CRUD in the UI causes zero manual refetches and zero effect
warnings.

### 2.12 Screens

- [ ] Workspace list with create dialog
- [ ] Board list inside a workspace
- [ ] Board view: columns and cards, static
- [ ] Card create/edit forms
- [ ] Role-aware UI: hide or disable by `canEdit`
- [ ] Breadcrumbs / back navigation

**Done when:** M2 is demoable — create a workspace, board, column, card, refresh,
everything is still there.

---

## Phase 3 — Interactivity

**Goal:** dragging feels instant and stays correct under conflict.
**Exit:** M3.

### 3.1 Ordering algorithm

- [ ] Choose: `numeric(38,18)` fractional index vs LexoRank-style string keys
- [ ] Document the precision limit and rebalance threshold in `docs/ordering.md`
- [ ] Implement `keyBetween(prev, next)` for first/last/between
- [ ] Implement `rebalance(columnId)`
- [ ] Unit tests: first, last, between, equal neighbors, precision exhaustion

**Done when:** the ordering module has no Spring or React imports and 100% branch
coverage on edge cases.

### 3.2 Move endpoint

- [ ] `PATCH /api/cards/{id}/move` with `{ targetColumnId, beforeCardId?, afterCardId? }`
- [ ] Server computes the new position — never trust a client-sent position
- [ ] Validate the target column belongs to the same board
- [ ] Wrap in a transaction; return the updated card plus its new position
- [ ] `@Version` mismatch → `409 Conflict` with current state
- [ ] Two concurrent moves of the same card: one wins, one 409

**Done when:** concurrent moves produce a 409 and never duplicate positions.

### 3.3 Column reorder

- [ ] `PATCH /api/boards/{id}/columns/reorder` accepting ordered ids
- [ ] Bulk update in one transaction
- [ ] Verify order survives refresh

**Done when:** reordering columns persists and does not rewrite every row.

### 3.4 dnd-kit

- [ ] `DndContext` with pointer + keyboard sensors
- [ ] `SortableContext` per column
- [ ] `useSortable` in `Card`, `useDroppable` on columns
- [ ] `DragOverlay` so the dragged card is not re-parented mid-drag
- [ ] Collision detection tuned (`closestCorners` is a good default)
- [ ] Keyboard drag works: space to lift, arrows to move, space to drop

**Done when:** cards move within and across columns with mouse, touch, and keyboard.

### 3.5 Optimistic updates

- [ ] `onMutate`: cancel in-flight queries, snapshot, patch the cache
- [ ] `onError`: restore the snapshot, surface the error
- [ ] `onSettled`: invalidate the board query
- [ ] Optimistic create: temporary id reconciled on success
- [ ] No flicker when the server response matches the optimistic state

**Done when:** the drag lands instantly and a forced failure restores the exact
previous order.

### 3.6 Conflict UX

- [ ] Map 409 to "Someone else moved this card" + automatic refetch
- [ ] Deduplicate toasts (one per conflict, not per event)
- [ ] Keep the user's other in-flight edits intact

**Done when:** two tabs moving the same card never silently lose data.

### 3.7 Card detail

- [ ] Route `/boards/:boardId/cards/:cardId` renders a modal over the board
- [ ] Deep link opens the modal on a cold load
- [ ] Close restores the board route without a full reload
- [ ] Edit title, description, due date, priority
- [ ] Labels: attach/detach
- [ ] Assignees: add/remove with avatars
- [ ] Comments: list, add, edit own, delete own

**Done when:** deep-linking a card URL shows the modal with the correct card.

### 3.8 Autosave

- [ ] Debounce 500–800 ms plus save-on-blur
- [ ] Status indicator: `saving` / `saved` / `error`
- [ ] Do not overwrite a newer remote version (check `version` before write)
- [ ] Flush pending save on modal close and `beforeunload`

**Done when:** fast typing produces one request per pause and no lost edits.

### 3.9 Rendering performance

- [ ] `memo` on card components with stable props
- [ ] Stable keys (card id, never index)
- [ ] Memoized selectors for per-column card lists
- [ ] Profile with React DevTools; record before/after
- [ ] Consider virtualization past ~500 cards

**Done when:** dragging one card does not re-render the whole board (verify with
the profiler's highlight-updates).

---

## Phase 4 — Real-Time

**Goal:** two browsers stay in sync.
**Exit:** M4.

### 4.1 Transport decision

- [ ] `docs/adr/0001-realtime.md`: STOMP vs SSE, with the trade-offs you care about
- [ ] Spike both for 30 minutes if undecided
- [ ] Commit to one and move on

**Done when:** the ADR says why, not just what.

### 4.2 Server setup

- [ ] `spring-boot-starter-websocket`
- [ ] `@EnableWebSocketMessageBroker`, endpoint `/ws`, simple broker `/topic`
- [ ] Allowed origins from config
- [ ] Heartbeat configured

**Done when:** a browser can connect and subscribe to `/topic/boards/1`.

### 4.3 WebSocket auth

- [ ] Handshake interceptor reads the access token (cookie or query param)
- [ ] Set the `Principal` on the session
- [ ] `ChannelInterceptor` on `SUBSCRIBE`: verify membership for that board
- [ ] Reject non-members with an error frame, not silently
- [ ] Token expiry mid-session: disconnect and force refresh

**Done when:** a non-member cannot subscribe even with a valid token.

### 4.4 Domain events

- [ ] Event records: `CardCreated`, `CardMoved`, `CardUpdated`, `CommentAdded`, …
- [ ] Publish with `ApplicationEventPublisher` inside the service
- [ ] `@TransactionalEventListener(phase = AFTER_COMMIT)` for the broadcast
- [ ] Payload: `type`, `entityId`, `boardId`, `version`, `actorId`, `occurredAt`, `data`
- [ ] Rolled-back transactions emit nothing

**Done when:** a failing transaction produces zero WebSocket messages.

### 4.5 Client socket

- [ ] `useBoardSocket(boardId)` hook
- [ ] Exponential backoff with jitter, capped
- [ ] Reconnect on `visibilitychange` / `online`
- [ ] Subscribe/unsubscribe on board change; unsubscribe on unmount
- [ ] Ignore events where `actorId === me` (and `clientId` for multi-tab)

**Done when:** two tabs sync, and closing/reopening one reconnects transparently.

### 4.6 Cache integration

- [ ] `setQueryData` for events you can apply deterministically
- [ ] `invalidateQueries` for structural changes
- [ ] `version` gap detection → full refetch
- [ ] Pending optimistic mutations win over incoming events for the same entity

**Done when:** no flicker, no stale board after a laptop sleeps and wakes.

### 4.7 Presence

- [ ] Track sessions per board in memory
- [ ] Broadcast join/leave
- [ ] Heartbeat + TTL cleanup for crashed clients
- [ ] Avatar stack in the board header

**Done when:** opening a second browser shows a new avatar within ~2 seconds.

### 4.8 Load test

- [ ] Script with k6, Artillery, or a Node STOMP client pool
- [ ] 50 clients across 5 boards, sustained for 5 minutes
- [ ] Record p95 broadcast latency and memory
- [ ] Write the numbers in the ADR

**Done when:** you can state your capacity limit and the first bottleneck.

---

## Phase 5 — Polish and Features

**Goal:** it stops feeling like a demo.

### 5.1 Attachments

- [ ] MinIO service in compose
- [ ] `attachments` table: `id`, `card_id`, `object_key`, `filename`, `size`, `content_type`
- [ ] `POST /api/cards/{id}/attachments/presign` returning a PUT URL
- [ ] Client uploads directly, then confirms metadata
- [ ] Validate size and MIME on both sides
- [ ] Orphan cleanup job for uploads never confirmed

**Done when:** a 20 MB file uploads without touching the API's heap.

### 5.2 Activity feed

- [ ] `activities` table: `actor_id`, `verb`, `object_type`, `object_id`, `board_id`, `created_at`
- [ ] Write in the same transaction as the change
- [ ] Keyset pagination on `(created_at, id)`
- [ ] `useInfiniteQuery` + intersection-observer sentinel

**Done when:** scrolling an active feed never duplicates or skips entries.

### 5.3 Notifications

- [ ] `notifications` table with `read_at`
- [ ] Triggers: mention, assignment, due-soon
- [ ] Unread count endpoint + badge
- [ ] Mark-all-read
- [ ] Push new notifications over the existing socket

**Done when:** the badge increments live in a second browser.

### 5.4 Search

- [ ] `search_vector` generated column on `cards` (title + description)
- [ ] GIN index
- [ ] `GET /api/search?q=` using `websearch_to_tsquery`
- [ ] Scope results by workspace and permission — test cross-workspace leakage
- [ ] Debounced input, keyboard navigation, empty state

**Done when:** search never returns another workspace's card, even by guessing ids.

### 5.5 Soft delete

- [ ] `deleted_at` on boards and cards
- [ ] Hibernate `@SQLRestriction` (or `@Where`) to exclude soft-deleted rows
- [ ] Restore endpoint
- [ ] Purge job for rows older than N days

**Done when:** deleted cards vanish from every query but are restorable.

### 5.6 Auditing

- [ ] `@EnableJpaAuditing` with `AuditorAware` reading the `SecurityContext`
- [ ] `created_by`, `updated_by`, `created_at`, `updated_at` everywhere
- [ ] Expose as read-only DTO fields
- [ ] Background jobs must set an explicit system actor

**Done when:** a card created via the API records the real user, and a job records `system`.

### 5.7 UX and resilience

- [ ] Dark mode via CSS variables or Tailwind `dark:`
- [ ] Responsive board (horizontal scroll or stacked columns on mobile)
- [ ] Skeleton loaders, empty states, and retry buttons
- [ ] Route-level error boundaries
- [ ] `React.lazy` per route + a bundle-analysis pass
- [ ] Focus management in modals

**Done when:** throttling to Slow 3G is still usable and no route blanks out.

---

## Phase 6 — Testing

**Goal:** the suite catches regressions, not just paints a coverage number.

### 6.1 Backend unit tests

- [ ] JUnit 5 + AssertJ
- [ ] Pure tests for ordering, permission rules, token claims
- [ ] Mockito only at I/O boundaries
- [ ] No Spring context in unit tests

**Done when:** the fast test tier runs in seconds and covers the tricky logic.

### 6.2 Slice tests

- [ ] `@WebMvcTest` + Spring Security test for controllers
- [ ] `@DataJpaTest` against Testcontainers Postgres (not H2 — different SQL)
- [ ] `@JsonTest` for DTO serialization contracts

**Done when:** controller tests do not boot the whole application.

### 6.3 Integration tests

- [ ] `@SpringBootTest` + singleton Testcontainers for Postgres and MinIO
- [ ] Reusable base class, containers started once per JVM
- [ ] Full register → login → refresh → logout flow
- [ ] Realtime: move a card, assert the event arrives after commit

**Done when:** the integration tier finishes in under ~3 minutes.

### 6.4 Authorization matrix

- [ ] Parameterized test: every endpoint × every role
- [ ] Assert deny-by-default for unannotated endpoints
- [ ] Adding an endpoint without a matrix row fails the build

**Done when:** you cannot add a write endpoint without proving who may call it.

### 6.5 Frontend tests

- [ ] Vitest + jsdom + React Testing Library
- [ ] Query by role/label, never by class or test-id where avoidable
- [ ] MSW for network at the boundary
- [ ] Tests for: login form, protected redirect, board render, drag result handler

**Done when:** tests survive a refactor of component internals.

### 6.6 E2E

- [ ] Playwright config, one project per browser you care about
- [ ] Seed script creating a deterministic workspace
- [ ] `storageState` for authenticated tests
- [ ] Two-context test: move a card in A, assert it appears in B
- [ ] Zero arbitrary `waitForTimeout` — wait on locators and network

**Done when:** the suite passes 10 consecutive runs in CI.

### 6.7 Contract check

- [ ] CI regenerates the TS client and runs `git diff --exit-code`

**Done when:** a backend-only DTO change fails the frontend build.

### 6.8 Coverage

- [ ] JaCoCo for backend, Vitest coverage for frontend
- [ ] Upload as CI artifacts
- [ ] Track the trend; do not gate on a vanity percentage

**Done when:** you can see coverage move with each PR.

---

## Phase 7 — Production Readiness

**Goal:** a public URL you can hand to someone.

### 7.1 Container images

- [ ] Backend multi-stage build, layered jar, non-root user
- [ ] Frontend build → nginx with SPA fallback and cache headers
- [ ] `.dockerignore` for both
- [ ] Image size and startup time recorded

**Done when:** `docker compose -f docker-compose.prod.yml up` works locally.

### 7.2 CI pipeline

- [ ] PR job: lint, typecheck, unit, integration, build
- [ ] Maven and npm dependency caching
- [ ] Docker image build and push on main
- [ ] Required checks configured on the branch

**Done when:** a PR is green in under ~10 minutes.

### 7.3 Configuration and secrets

- [ ] All config via env with documented defaults
- [ ] Fail fast on missing required config
- [ ] Secrets only in the platform's secret store
- [ ] `prod` profile disables Swagger and DevTools

**Done when:** booting with a missing secret fails loudly at startup, not at first request.

### 7.4 Health and lifecycle

- [ ] Readiness probe including the database
- [ ] Liveness probe excluding external dependencies
- [ ] Graceful shutdown with in-flight request draining
- [ ] WebSocket sessions closed cleanly on shutdown

**Done when:** a rolling deploy drops zero requests.

### 7.5 Observability

- [ ] Micrometer + Prometheus endpoint
- [ ] JSON logs with `traceId` / `spanId`
- [ ] Request timing and slow-query logging
- [ ] Log level controlled by env
- [ ] (Optional) Grafana dashboard

**Done when:** one failing request is traceable across client → API → database.

### 7.6 Hardening

- [ ] Rate limit auth endpoints (Bucket4j)
- [ ] Security headers: CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`
- [ ] CORS restricted to production origins
- [ ] Dependabot + OWASP dependency check
- [ ] Cookies `Secure` in production

**Done when:** headers verified and the dependency scan is clean or triaged.

### 7.7 Data operations

- [ ] Automated database backups
- [ ] Restore drill into a fresh database
- [ ] Migration runbook (expand/contract) documented
- [ ] Never destructive migrations in a single deploy

**Done when:** you have restored production-shaped data at least once.

### 7.8 Deploy and document

- [ ] Deploy backend, database, and frontend
- [ ] Wire env vars and secrets
- [ ] Smoke test: register, create a board, move a card, two-browser sync
- [ ] README: architecture diagram, setup, env vars, decisions, screenshots
- [ ] Tag `v1.0.0`

**Done when:** the definition of done in `Project.md` is fully checked.

---

## Stretch Goals — first step for each

- [ ] **Spring Modulith:** add the dependency, run `ApplicationModules.verify()`,
      then extract the first module boundary (workspace or board).
- [ ] **Email digests:** add a scheduled job that reads the activity table and
      renders a template, then wire SMTP (MailHog locally).
- [ ] **Outbox pattern:** add an `outbox` table written in the same transaction,
      plus a poller that publishes and marks rows.
- [ ] **Offline support:** service worker caching the shell, IndexedDB mutation
      queue, and a replay-on-reconnect path.
- [ ] **STOMP vs SSE write-up:** implement the same feature both ways on a branch
      and compare latency, complexity, and ops burden.
- [ ] **OAuth2 login:** add `spring-boot-starter-oauth2-client`, link accounts by
      verified email, keep your own JWT issuance.
- [ ] **Redis fan-out:** move the broker to Redis pub/sub and verify with two
      app instances behind a load balancer.
- [ ] **Framework-mode variant:** port the frontend to React Router framework
      mode, compare loader/action ergonomics against TanStack Query.
- [ ] **PWA:** manifest + install prompt + mobile drag behavior (touch sensors).

---

## Cross-cutting map

Each item is "where you actually exercise it", so it does not float free.

### Backend

- [ ] Spring Security internals — phases 1.9, 2.6, 4.3
- [ ] Transaction boundaries — 2.5, 3.2, 4.4, 5.2
- [ ] JPA performance — 2.3, 3.2, 5.4
- [ ] Event-driven design in a monolith — 4.4, stretch outbox
- [ ] Idempotent/versioned APIs — 3.2, 3.8
- [ ] Module boundaries — stretch Spring Modulith

### Frontend

- [ ] Hooks deeply — 1.16, 3.7, 4.5
- [ ] When *not* to use `useEffect` — 2.11 (data), 3.8 (autosave), 4.5 (socket)
- [ ] Server state vs client state — 2.11, 3.5, 4.6
- [ ] Forms and schema validation — 1.17, 3.7
- [ ] Profiling — 3.9, 5.7
- [ ] Strict TypeScript — 1.14, 2.10, 6.7

### Full-stack seams

- [ ] Auth flow end to end — 1.10, 1.18, 4.3
- [ ] Shared contract via OpenAPI — 2.9, 2.10, 6.7
- [ ] Consistent error model — 1.11, 3.6
- [ ] Concurrency surfaced cleanly — 3.2, 3.5, 3.6
- [ ] Realtime + REST consistency — 4.4, 4.6
- [ ] One-command local dev — 1.1, 1.2, 1.12

---

## Progress log

| Date | Phase | What I learned |
|------|-------|----------------|
|      |       |                |
|      |       |                |
|      |       |                |
