<!--
SYNC IMPACT REPORT
==================
Version change: (template) → 1.0.0
Added sections:
  - Core Principles (I–V)
  - Performance Standards
  - Business Rules & Escrow Model
  - Governance
Modified principles: N/A (initial ratification)
Removed sections: N/A
Templates reviewed:
  - .specify/templates/plan-template.md ✅ — Constitution Check section present; gates will reference Passago principles
  - .specify/templates/spec-template.md ✅ — Requirements section aligns with trust-first and security principles
  - .specify/templates/tasks-template.md ✅ — Phase structure supports security hardening and escrow tasks
  - .specify/templates/commands/ ✅ — No command files present; no stale references
Deferred TODOs: None
-->

# Passago Constitution

## Core Principles

### I. Trust-First Identity

Every user MUST complete manual identity verification before performing any transactional
action. "Transactional actions" are: posting a trip, posting a delivery request,
initiating or accepting a deal, and participating in deal chat.

- Unverified users MAY browse trips and requests but MUST NOT transact.
- Suspended users MUST have their JWTs blacklisted immediately (via Redis token blacklist);
  all their active trips and requests MUST be hidden platform-wide.
- Face verification (4-position photos) is performed by human admin review only.
  No automated AI or third-party biometric service is used in Phase 1.
- ID documents MUST reside in the private Supabase Storage bucket.
  Presigned URLs (15-minute expiry) are the only permissible access mechanism.
- Face photos MUST be accessible to admins only; they MUST NOT be exposed to any
  other user role under any endpoint.

**Rationale**: The platform's core value proposition — "verified identity" — is meaningless
without an enforcement gate. Trust is not a feature; it is the product.

### II. Lean Monolithic Architecture

Passago runs as a single NestJS backend with well-separated internal modules.
Microservices MUST NOT be introduced while the project is hosted on free-tier infrastructure.

- REST endpoints handle all CRUD and authentication operations.
- WebSocket (Socket.io) is used exclusively for real-time deal chat. It MUST NOT be used
  as a general-purpose event bus.
- Supabase PostgreSQL is the primary database. The total stored data MUST stay under 500 MB
  (free-tier ceiling).
- Upstash Redis handles: OTP TTL, rate-limit counters, JWT blacklist, and session cache.
  It MUST NOT be used as a primary data store.
- Supabase Storage (private bucket, ≤ 1 GB) stores all user-uploaded documents and item
  photos. Files MUST NOT be stored on the application server's filesystem.
- FCM delivers push notifications for deal events, verification results, and messages.
- Stripe PaymentIntents provide escrow (hold → release or refund). No custom wallet
  ledger or separate accounting service is introduced in Phase 1.

**Rationale**: Free-tier constraints are a deliberate choice to keep operating costs at
zero during early growth. Complexity must be justified against this constraint.

### III. Locked Technology Stack

The following technology choices are locked. Substitutions require a MAJOR constitution
amendment, a documented migration plan, and explicit ratification.

| Layer | Technology | Notes |
|-------|-----------|-------|
| Mobile app | Flutter — BLoC, GetIt, GoRouter, MVVM | |
| Admin dashboard | React.js — Redux, React Query, Recharts | |
| Backend | NestJS (TypeScript strict), Prisma ORM | |
| Database | PostgreSQL via Supabase | Free tier |
| Cache | Upstash Redis | Free tier |
| Storage | Supabase Storage (private bucket) | Free tier |
| Auth | JWT: 15-min access / 30-day refresh, secure storage | |
| Payments | Stripe PaymentIntents | |
| Push | Firebase Cloud Messaging (FCM) | |
| Maps | Google Maps Platform — Places API | City autocomplete |
| Email | SendGrid | Free tier: 100 emails/day |
| Face verification | Manual admin review | No AI / biometric service |

**Rationale**: Locking the stack eliminates decision fatigue, allows the team to build
deep expertise, and prevents free-tier ceiling violations from unexpected services.

### IV. Security & Privacy (NON-NEGOTIABLE)

Security controls listed in this principle MUST NOT be relaxed, bypassed, or deferred
to a later phase. Any code review or PR that weakens these controls MUST be rejected.

**OTP & Login Rate Limits (enforced via Redis counters + Upstash):**
- OTP: 6-digit code, 10-minute expiry. Max 3 OTP requests per hour per email.
- Login: Max 5 failed attempts per 15-minute window per email.

**Deal & Contact Rate Limits:**
- Contact initiation and deal initiation: max 10 per hour per user.

**Storage Access:**
- All presigned URLs MUST carry a 15-minute expiry. Long-lived signed URLs are prohibited.
- Private bucket access controls MUST prevent direct public URL access to any object.

**Suspended User Enforcement:**
- On suspension, the user's JWT MUST be added to the Redis blacklist within the same
  request/event that triggers the suspension.
- All active trips and requests owned by a suspended user MUST be hidden immediately
  (soft-hidden, not deleted).

**Rationale**: The platform handles government-issued ID documents and financial escrow.
A breach of user documents or a payment exploit would be unrecoverable for the brand.

### V. Code Quality & Correctness

All backend code MUST comply with the following standards. Deviations require explicit
documented justification and MUST be flagged in code review.

- TypeScript strict mode is enabled. The `any` type is prohibited. All service methods
  MUST declare explicit return types.
- All incoming data MUST be validated with `class-validator` DTOs on the backend and
  `Zod` schemas for types shared across boundaries.
- Functions MUST NOT exceed 60 lines. Each service method MUST have a single
  responsibility.
- Prisma ORM is used for all database access. Raw SQL is permitted only for complex
  reporting queries and MUST be reviewed by a second engineer.
- No commented-out code, dead imports, or unused variables may be merged to the main
  branch.

**Rationale**: A small team moving fast is most at risk from entropy in code quality.
Hard limits (60 lines, no `any`) create clear, reviewable gates rather than subjective
"clean code" debates.

## Performance Standards

These targets define the observable performance contract. Any feature whose implementation
provably degrades these metrics below threshold MUST be optimized before merging.

| Operation | Target | Measurement point |
|-----------|--------|-------------------|
| Standard CRUD API response | < 300 ms p95 | Server response time |
| Trip/request search with filters | < 500 ms | Server response time |
| Chat message delivery (WebSocket) | < 200 ms | End-to-end delivery |
| OTP email delivery via SendGrid | ≤ 30 s | From API call to inbox |
| Presigned URL generation | < 100 ms | Server response time |

Performance degradation caused by free-tier resource limits is acknowledged. If a target
cannot be met within free-tier constraints, the issue MUST be documented as a known
limitation rather than silently accepted.

## Business Rules & Escrow Model

These rules define invariants that the codebase MUST enforce at the service layer.
They are not UI-only validations.

**Commission:**
- The platform commission percentage is configurable by Super Admins only.
  It MUST be stored as a system-level configuration, not hardcoded.

**Stripe Escrow Flow (invariant):**
1. Sender pays: agreed reward + platform commission → Stripe PaymentIntent (held).
2. On deal completion: funds released to traveler's `walletBalance` on the `users` table.
3. On dispute: admin mediates and triggers either full refund or escrow release.
   No partial releases in Phase 1.

**Traveler Wallet:**
- Released earnings accumulate in `walletBalance` on the `users` table.
- Payout/withdrawal mechanics are out of scope for Phase 1.

**Dispute Resolution:**
- Any disputed deal MUST be paused (no automatic state transitions) pending admin review.
- Admins hold sole authority to finalize escrow direction on a disputed deal.

## Governance

This constitution supersedes all other practices, conventions, and verbal agreements
within the Passago project. When a conflict arises between this document and any other
artifact, this document takes precedence.

**Amendment procedure:**
1. Propose the change in a dedicated PR with rationale and impact analysis.
2. Increment the version following semantic versioning:
   - **MAJOR**: Principle removal, redefinition, or stack replacement.
   - **MINOR**: New principle, new section, or materially expanded guidance.
   - **PATCH**: Clarifications, wording fixes, typo corrections.
3. Update `LAST_AMENDED_DATE` to the date of ratification.
4. Run the consistency propagation checklist (templates, commands, README) and record
   results in the Sync Impact Report comment at the top of this file.

**Compliance review:**
- Every PR MUST include a "Constitution Check" section confirming no principles are
  violated or documenting justified exceptions.
- Complexity violations (e.g., introducing a 4th backend service) MUST be recorded in
  the plan's Complexity Tracking table with explicit justification.

**Version**: 1.0.0 | **Ratified**: 2026-05-08 | **Last Amended**: 2026-05-08
