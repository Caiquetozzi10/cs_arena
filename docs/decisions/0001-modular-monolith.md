# ADR 0001: Start with a modular monolith

- Status: Accepted
- Date: 2026-12-13

## Context

The product has several domains (accounts, teams, matchmaking, matches, analytics, moderation and potential prize operations), but the MVP team and operational scale do not justify distributed-service complexity.

## Decision

Build the initial API as a NestJS modular monolith with explicit domain boundaries, versioned REST contracts, asynchronous workers for demo processing and a separate web client. Keep demo parsing isolated from the API process.

## Consequences

- Faster iteration and simpler local development.
- Domain boundaries and contracts must be enforced in code to prevent a monolith becoming tightly coupled.
- Background processing remains independently scalable.
- Services can be extracted later based on measured needs, not speculation.
