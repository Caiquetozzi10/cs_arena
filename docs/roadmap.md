# CS Arena — MVP Roadmap

This roadmap is a delivery hypothesis. Scope is refined after each milestone and validated against working software.

## Phase 0 — Foundation
- [x] Create repository and establish product/architecture baseline.
- [ ] Add workspace applications, formatting, linting and type checks.
- [ ] Add CI, local PostgreSQL/Redis development environment and migration workflow.
- [ ] Establish design tokens and responsive application shell (black, red and white esports identity).

## Phase 1 — Accounts and profiles
- [ ] Authentication and account lifecycle.
- [ ] Steam identity linking with server-side verification.
- [ ] Player profiles with separate CS2 and CS:GO contexts.
- [ ] Consent, privacy and account security settings.

## Phase 2 — Teams
- [ ] Create and edit teams.
- [ ] Invitations, roles and membership lifecycle.
- [ ] Enforce five active starters; support optional substitutes.
- [ ] Team profile, roster history and game-specific preferences.

## Phase 3 — Matchmaking and challenges
- [ ] Team-only 5v5 queue and direct challenges.
- [ ] Region, availability, skill and map preference matching.
- [ ] Match acceptance, scheduling and cancellation lifecycle.
- [ ] Abuse controls, rate limits and matchmaking audit events.

## Phase 4 — Match results and rankings
- [ ] Match room and roster snapshot.
- [ ] Result submission, confirmation and dispute process.
- [ ] Separate rating calculations for CS2 and CS:GO.
- [ ] Team and player ranking pages.

## Phase 5 — Demo analytics
- [ ] Secure demo upload and quarantine.
- [ ] CS2 parser worker and normalized event model.
- [ ] Heatmaps, player statistics and match timeline.
- [ ] CS:GO parser evaluated and implemented as its own compatibility track.

## Phase 6 — Operations and trust
- [ ] Admin moderation and support tooling.
- [ ] Audit trail, reports and account restrictions.
- [ ] Fair-play signals and review workflows.
- [ ] Security review, threat modeling and penetration testing.

## Phase 7 — Launch readiness
- [ ] PWA installation and offline-safe shell.
- [ ] Accessibility, performance and cross-browser QA.
- [ ] Load, backup-restore and incident-response exercises.
- [ ] Private beta and operational metrics.

## Separate gated track — Prizes and payments

Real-money functionality stays disabled by default. Any implementation beyond non-monetary sponsored rewards requires legal review for each target jurisdiction, payment-provider approval, fraud/AML and age-control assessment as applicable, operational procedures, reconciliation and a formal launch decision. Do not implement P2P wagering as an assumed legal default.

## First success metric

Measure completed, integrity-verified matches between distinct teams. Registrations and created teams are useful funnel metrics, but do not prove the core competitive loop works.
