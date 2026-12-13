# CS Arena — Architecture Overview

## 1. Goals and boundaries

CS Arena connects complete Counter-Strike teams for competitive 5v5 matches and builds a trustworthy record of team and player performance. CS2 and CS:GO are distinct game contexts: ratings, map pools, match records and parser pipelines must never be mixed implicitly.

The MVP is team-versus-team. A team has up to five active starters and may register substitutes. Match roster snapshots are immutable once a match is confirmed.

## 2. High-level architecture

- **Web client:** React + TypeScript + Vite. Responsive desktop/mobile experience; PWA capabilities follow the web MVP.
- **API:** NestJS modular monolith initially, with versioned REST endpoints under `/api/v1`.
- **Realtime:** WebSocket gateway for match lifecycle and notification events. Authorization is enforced server-side for every channel.
- **Primary database:** PostgreSQL. It is the source of truth for identities, teams, matches, ratings and audit records.
- **Identity:** Supabase Auth may provide authentication primitives. Application authorization remains explicit in the API and database policies.
- **Cache and jobs:** Redis + BullMQ for queues, transient state and background processing.
- **Demo processing:** isolated Python workers. Parser compatibility is game/version-specific; CS2 and CS:GO are separate pipelines.
- **Object storage:** private S3-compatible storage for demo uploads and generated artifacts, with short-lived signed access.
- **Observability:** structured logs, error tracking and distributed tracing.

Start as a modular monolith. Extract services only when scale, ownership or reliability requirements justify the operational cost.

## 3. Domain modules

1. Identity & Accounts
2. Team Management
3. Game Catalog (CS2 / CS:GO)
4. Matchmaking & Challenges
5. Match Lifecycle & Results
6. Rankings & Reputation
7. Demo Ingestion & Analytics
8. Communication & Notifications
9. Administration & Moderation
10. Security, Fair Play & Audit
11. Subscriptions
12. Prize Operations (feature-flagged and inactive by default)

## 4. Core invariants

- A team cannot have more than five active starters. Enforce this in transactional application logic and database constraints where practical.
- A player cannot occupy conflicting roster slots in the same match.
- Every match references one game and a valid map for that game.
- Match participants and teams are snapshotted at match lock-in.
- A confirmed result is append-only/corrected through an audited dispute workflow, never silently overwritten.
- Ratings are scoped by game and rating season/version.
- Client-provided scores, Steam IDs and uploaded files are untrusted input.
- Financial ledgers, if ever enabled, use integer minor currency units and immutable double-entry records.

## 5. Matchmaking baseline

The first release matches complete teams. A candidate scoring model can consider skill rating, region/latency, availability, map preferences, recent activity and reputation. Initial weights are hypotheses and must be calibrated with real match data; they are not a product guarantee.

Do not expose hidden anti-abuse signals or allow client-side matchmaking decisions to be authoritative.

## 6. Match integrity and demo analytics

A match moves through explicit states such as proposed, accepted, scheduled, ready, live, submitted, under_review, confirmed, disputed and cancelled. State transitions are validated by the API and recorded in an audit trail.

Demo ingestion is asynchronous:
1. authorize upload and issue a short-lived upload URL;
2. validate size, extension, content signature and ownership;
3. quarantine and scan the object;
4. enqueue a parser job with game/parser version metadata;
5. parse in a resource-limited worker;
6. validate output and persist normalized events;
7. publish analytics only after integrity checks.

Heatmaps should be generated from normalized position/event data and versioned map coordinate metadata. Multi-level maps need floor/level separation. A parser result is evidence, not automatically an official result.

## 7. Identity and Steam

Use a supported Steam OpenID sign-in flow or trusted identity provider. Validate the returned Steam identity on the server and bind a stable SteamID64 to the application account. Never request a Steam password, session cookie or authenticator code. Steam Web API availability does not imply access to private match results or every player's demo data.

## 8. Security baseline

Use OWASP ASVS and OWASP API Security Top 10 as engineering checklists. Implement server-side authorization, role-based access, least privilege, rate limits, input validation, secure session handling, CSRF protections where applicable, output encoding, upload isolation, secret management, TLS, encrypted backups, audit trails and tested restoration procedures.

Apply row-level security when using Supabase directly, but do not rely on frontend checks as authorization. Administrative accounts require MFA. Add dependency scanning, static analysis, security tests and an independent penetration test before public launch.

## 9. Money and prizes

Real-money functionality is deliberately out of scope for activation in the MVP. Keep the capability behind a server-side feature flag defaulting to off. No P2P wager, entry-fee pool, custody or payout flow may be enabled based only on product implementation. Obtain jurisdiction-specific legal advice and validate payment-provider, fraud, age, tax, consumer-protection and operational requirements first.

If approved later, use a regulated/appropriate payment partner, signed and idempotent webhooks, reconciliation, refunds/chargebacks handling, immutable double-entry ledger, fraud controls and complete auditability. Never treat a frontend balance as authoritative.

## 10. API conventions

- Prefix: `/api/v1`
- JSON request/response contracts with schema validation.
- UUID identifiers for internal entities.
- Consistent error envelope and correlation/request ID.
- Cursor pagination for growing collections.
- Idempotency keys for retryable state-changing operations.
- OpenAPI documentation generated from API contracts.

## 11. Deployment and quality

Use reproducible builds, CI checks, database migrations reviewed in version control, staged deployments, health/readiness endpoints, backups and rollback procedures. Test critical domain invariants at unit, integration and end-to-end levels. Load-test matchmaking, match state transitions and analytics ingestion before scaling.
