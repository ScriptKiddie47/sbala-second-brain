# Real-Time Collaborative Kanban: Todo & Learnings

A full-stack learning project: **Spring Boot 3 + React (TypeScript)**.
Use the checkboxes to track progress. Each phase lists **Todos** and the **Learnings** you should walk away with.

---

## Tech Stack

| Layer | Choices |
|-------|---------|
| Backend | Spring Boot 3, Spring Security (JWT + refresh in httpOnly cookie), Spring Data JPA, PostgreSQL, Spring WebSocket (STOMP) or SSE, springdoc-openapi, Testcontainers |
| Frontend | React + TypeScript, Vite, TanStack Query, Zustand or Redux Toolkit, React Router, dnd-kit, React Hook Form + Zod, Vitest + RTL, Playwright |
| Ops | Docker Compose, GitHub Actions, Fly.io / Render, Actuator + Micrometer |

---

## Phase 1: Foundation

### Todos
- [ ] Create monorepo layout (`/backend`, `/frontend`, `/docker`)
- [ ] Scaffold Spring Boot project (Web, Security, JPA, Validation, Actuator)
- [ ] Scaffold React + TS app with Vite (strict mode on)
- [ ] Docker Compose with PostgreSQL (and later MinIO)
- [ ] Baseline schema as numbered SQL scripts: `users`, `refresh_tokens`
- [ ] Register / login / refresh / logout endpoints
- [ ] JWT access token (short-lived) + refresh token in httpOnly, Secure, SameSite cookie
- [ ] Global exception handling with `@ControllerAdvice` and RFC 7807 `ProblemDetail`
- [ ] Configure CORS properly for local dev
- [ ] React: router, layout shell, protected routes, login/register forms (React Hook Form + Zod)
- [ ] React: Axios/fetch wrapper with automatic token refresh on 401
- [ ] Set up ESLint, Prettier, and Checkstyle/Spotless

### Learnings
- [ ] How Spring Security's filter chain works and where to plug in a JWT filter
- [ ] Access vs refresh token trade-offs; XSS vs CSRF considerations for token storage
- [ ] Password hashing with BCrypt/Argon2
- [ ] React component model, hooks, and controlled vs uncontrolled forms
- [ ] TypeScript fundamentals for React (props, generics, discriminated unions)
- [ ] How Vite dev proxy avoids CORS headaches

---

## Phase 2: Core Domain

### Todos
- [ ] Data model: `workspace`, `workspace_member`, `board`, `column`, `card`, `comment`, `label`, `card_label`, `card_assignee`
- [ ] Versioned SQL scripts for all tables with proper indexes and FKs
- [ ] JPA entities with careful relationship mapping (lazy by default)
- [ ] DTOs and mapping (MapStruct or manual); never expose entities
- [ ] CRUD APIs for workspaces, boards, columns, cards, comments
- [ ] Role model: owner, admin, member, viewer
- [ ] Method-level security (`@PreAuthorize`) with a custom `PermissionEvaluator`
- [ ] Bean Validation on request DTOs
- [ ] Pagination and sorting on list endpoints
- [ ] springdoc-openapi configured; Swagger UI available
- [ ] Generate TypeScript types/client from OpenAPI (`openapi-typescript` or `orval`)
- [ ] React: workspace list, board list, board view (static columns/cards)
- [ ] TanStack Query setup: query keys convention, `useQuery`, `useMutation`, invalidation
- [ ] Permission-aware UI (hide/disable actions by role)

### Learnings
- [ ] JPA pitfalls: N+1 queries, `LazyInitializationException`, `equals/hashCode` on entities
- [ ] Fetch strategies: `JOIN FETCH`, `@EntityGraph`, DTO projections
- [ ] Multi-tenancy by workspace: scoping every query to prevent data leaks
- [ ] Contract-first vs code-first API design
- [ ] Server state vs client state; why TanStack Query exists
- [ ] Cache invalidation strategies and query key design
- [ ] Designing consistent error responses and handling them in the UI

---

## Phase 3: Interactivity

### Todos
- [ ] Drag-and-drop for cards (within and across columns) using dnd-kit
- [ ] Drag-and-drop for column reordering
- [ ] Implement fractional indexing / LexoRank for ordering (avoid mass row updates)
- [ ] Backend move endpoint: `PATCH /cards/{id}/move` with target column + position
- [ ] Rebalancing job/logic when fractional keys get too long
- [ ] Optimistic updates in TanStack Query (`onMutate`, rollback in `onError`)
- [ ] Optimistic locking with `@Version`; return `409 Conflict` on stale writes
- [ ] UI conflict handling: toast + refetch/reconcile
- [ ] Card detail modal: edit title/description, labels, assignees, due date, comments
- [ ] Debounced autosave for card description
- [ ] Unit tests for the ordering algorithm (edge cases: first, last, between equal neighbors)

### Learnings
- [ ] Ordering strategies and their trade-offs (integer positions vs gaps vs fractional vs linked list)
- [ ] Optimistic UI: when it is safe and how to roll back
- [ ] Optimistic vs pessimistic locking in JPA
- [ ] React rendering performance: `memo`, `useMemo`, `useCallback`, keys, and avoiding re-render storms
- [ ] Accessibility in drag-and-drop (keyboard support)
- [ ] Controlled modals and URL-driven UI state (e.g. `/boards/:id/cards/:cardId`)

---

## Phase 4: Real-Time

### Todos
- [ ] Add Spring WebSocket + STOMP (or SSE for a simpler variant)
- [ ] Authenticate WebSocket handshake with JWT (channel interceptor)
- [ ] Authorize subscriptions per board (`/topic/boards/{id}`)
- [ ] Publish domain events after successful DB commit (`@TransactionalEventListener(AFTER_COMMIT)`)
- [ ] Event payload design: type, entity ID, version, actor ID, timestamp
- [ ] React: WebSocket client hook with reconnect + exponential backoff
- [ ] Apply incoming events to TanStack Query cache (`setQueryData`) or invalidate
- [ ] Ignore echo of the user's own actions (actor ID / client ID)
- [ ] Handle missed events on reconnect (resync via last event ID or refetch)
- [ ] Presence: show who is currently viewing the board
- [ ] Optional: live cursors / "user is editing card" indicators
- [ ] Load test with several simulated clients

### Learnings
- [ ] WebSocket vs SSE vs long polling trade-offs
- [ ] STOMP protocol basics, broker relay vs simple in-memory broker
- [ ] Why publish events after commit, not before (consistency)
- [ ] Scaling WebSockets: sticky sessions, external broker (Redis/RabbitMQ) for multi-instance
- [ ] Reconciling real-time events with optimistic updates
- [ ] Idempotency and event ordering problems

---

## Phase 5: Polish & Features

### Todos
- [ ] File attachments with MinIO/S3 (pre-signed upload URLs)
- [ ] File type/size validation on both client and server
- [ ] Activity feed with cursor-based pagination and infinite scroll (`useInfiniteQuery`)
- [ ] Notifications (in-app; mentions, assignments, due dates)
- [ ] Full-text search (PostgreSQL `tsvector` + GIN index)
- [ ] Search UI with debounced input and keyboard navigation
- [ ] Soft delete and archive for cards/boards
- [ ] Audit fields (`createdAt`, `updatedAt`, `createdBy`) via Spring Data auditing
- [ ] Dark mode and responsive layout
- [ ] Error boundaries, loading skeletons, empty states
- [ ] Code-splitting with `React.lazy` and route-based chunks

### Learnings
- [ ] Pre-signed URLs and why files should bypass your API server
- [ ] Offset vs cursor pagination
- [ ] PostgreSQL full-text search vs external engines (Elasticsearch/OpenSearch)
- [ ] Suspense and error boundaries in React
- [ ] Bundle analysis and performance budgets
- [ ] Basic UX patterns for async-heavy UIs

---

## Phase 6: Testing

### Todos
- [ ] Backend unit tests (JUnit 5, Mockito, AssertJ)
- [ ] Slice tests: `@DataJpaTest`, `@WebMvcTest` with security
- [ ] Integration tests with Testcontainers (PostgreSQL, MinIO)
- [ ] WebSocket integration test (STOMP test client)
- [ ] Authorization tests: every endpoint × every role matrix
- [ ] Frontend component tests (Vitest + React Testing Library)
- [ ] Mock API with MSW in frontend tests
- [ ] Playwright E2E: login, create board, move card, real-time sync between two browser contexts
- [ ] Contract check: fail CI if generated TS types are out of date
- [ ] Coverage reporting (JaCoCo + Vitest coverage)

### Learnings
- [ ] Right-sizing the test pyramid
- [ ] Testing security rules reliably
- [ ] Testing React by behavior, not implementation details
- [ ] Mocking network at the boundary (MSW) vs mocking modules
- [ ] Making E2E tests deterministic (seed data, avoid sleeps)

---

## Phase 7: Production Readiness

### Todos
- [ ] Multi-stage Dockerfiles for backend and frontend (nginx or serve via CDN)
- [ ] GitHub Actions: build, test, lint, Docker image push
- [ ] Environment-based configuration (Spring profiles, `.env`, secrets management)
- [ ] Actuator health/readiness/liveness endpoints
- [ ] Metrics with Micrometer + Prometheus/Grafana (optional)
- [ ] Structured JSON logging with correlation/trace IDs
- [ ] Rate limiting (Bucket4j or gateway-level) on auth endpoints
- [ ] Security headers (CSP, HSTS, X-Content-Type-Options)
- [ ] Dependency scanning (Dependabot, OWASP Dependency-Check)
- [ ] Database backup and migration strategy
- [ ] Deploy to Fly.io / Render / similar
- [ ] Write a solid README with architecture diagram and setup steps

### Learnings
- [ ] Containerizing JVM apps (layered jars, memory flags, optional GraalVM native image)
- [ ] 12-factor config and secrets handling
- [ ] Observability: logs vs metrics vs traces
- [ ] OWASP Top 10 applied to your own app
- [ ] Zero-downtime migrations (expand/contract pattern)

---

## Stretch Goals

- [ ] Restructure backend into a modular monolith with **Spring Modulith**
- [ ] Background email digests (Spring Scheduler, or RabbitMQ/Kafka consumer)
- [ ] Outbox pattern for reliable event publishing
- [ ] Offline support with service worker + sync queue
- [ ] Compare STOMP vs SSE implementations and document the findings
- [ ] Add OAuth2 login (Google/GitHub) via Spring Authorization/OAuth2 Client
- [ ] Redis caching and pub/sub for multi-instance WebSocket fan-out
- [ ] Next.js or React Router framework mode variant of the frontend (SSR experiment)
- [ ] Mobile-friendly PWA

---

## Cross-Cutting Learnings Checklist

### Backend (Spring Boot)
- [ ] Spring Security internals (filter chain, `SecurityContext`, method security)
- [ ] Transaction boundaries and propagation
- [ ] JPA performance tuning and query inspection (`hibernate.show_sql`, p6spy)
- [ ] Event-driven design inside a monolith
- [ ] Idempotent and versioned APIs
- [ ] Clean package/module boundaries

### Frontend (React)
- [ ] Hooks deeply (`useState`, `useReducer`, `useRef`, `useEffect`, custom hooks)
- [ ] `useEffect` pitfalls: when *not* to use it
- [ ] Server-state caching vs local UI state
- [ ] Form handling and schema validation
- [ ] Performance profiling with React DevTools
- [ ] Strict TypeScript patterns

### Full-Stack Seams
- [ ] Auth flow end to end (cookies, refresh, logout, expiry UX)
- [ ] Shared contract via OpenAPI and generated types
- [ ] Consistent error model and user-facing messages
- [ ] Concurrency conflicts surfaced cleanly in the UI
- [ ] Real-time + REST consistency
- [ ] Local dev experience (one command to run everything)

---

## Progress Log

| Date | Phase | Notes / What I learned |
|------|-------|------------------------|
|      |       |                        |
|      |       |                        |
|      |       |                        |

## Definition of Done (whole project)

- [ ] Two users in separate browsers see each other's card moves live
- [ ] Concurrent edits are handled with no silent data loss
- [ ] Role-based access enforced on backend and reflected in the UI
- [ ] CI green with unit, integration, and E2E tests
- [ ] App deployed with a public URL and a README
