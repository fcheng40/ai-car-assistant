# Technical Decisions & Constraints

## Decisions

### ADR-001: Web-First Architecture (Not Native Mobile)
**Status:** Accepted
**Context:** MVP targets fast iteration and validation. A PWA web app reaches all devices instantly.
**Consequence:** Camera access uses WebRTC/MediaDevices API. Native camera features (barcode scanning, OCR) use client-side JS libraries. Native apps are a v2 consideration.

### ADR-002: Next.js Pages Router (Not App Router)
**Status:** Accepted
**Context:** Simpler mental model for MVP. Fewer abstraction layers.
**Consequence:** Pages router used throughout. Migration to App Router possible post-MVP.

### ADR-003: Firebase Cloud Functions for AI Calls
**Status:** Accepted
**Context:** OpenAI API key must not be exposed client-side. Cloud Functions provide server-side execution with Firebase integration.
**Consequence:** All AI diagnostic calls go through Cloud Functions. Adds ~200ms cold start latency.

### ADR-004: NHTSA API for VIN Decoding (No Cache Layer)
**Status:** Accepted (with caveat)
**Context:** NHTSA API is free, public, has 4 req/s rate limit. For MVP, direct calls are acceptable. A caching layer (Firestore lookups for previously decoded VINs) will be added if rate limiting becomes a problem.
**Consequence:** Simple fetch pattern. No additional infrastructure needed.

### ADR-005: Firebase Auth with Email + Google
**Status:** Accepted
**Context:** Simplest auth setup that covers most users. No OAuth provider creep.
**Consequence:** Users need either email/password or Google account.

### ADR-006: OpenAI gpt-4o-mini for Diagnostics
**Status:** Accepted
**Context:** Cost-efficient model with strong reasoning for diagnostic explanations.
**Consequence:** ~$0.15/1M input tokens. Estimated $0.01-0.05 per diagnostic query.

## Out of Scope (MVP)

- Native mobile app (iOS/Android)
- Social/community features
- Mechanic marketplace/finder
- Multi-language support
- Offline mode
- Apple CarPlay / Android Auto integration
- OBD-II scanner integration
