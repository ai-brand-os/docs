# API Design — AI Brand OS

> Task23 (2026-10-21): [ADR-017](16_API_AND_FRONTEND_INTEGRATION_ADR.md) and [public API1.0](../contracts/public-api/README.md) supply canonical proposed DTO/transport/UI contracts and a [46-operation matrix](../contracts/public-api/ENDPOINT_MATRIX.md). D-AUD-08 is Specified — Pending Product/Architecture/Frontend/Security Review. The inventory below is preserved; route presence is not adoption or runtime evidence. Creation identity storage, telemetry transport, authentic history ordering and relationship restore remain gated. R23 / D-AUD-07 owns aggregate import outcomes. See [final-audit decisions](../DECISION_REGISTER.md#final-audit-decisions) for options and ownership.

> Approval evidence audit (2026-10-13): [DECISION_REGISTER.md](../DECISION_REGISTER.md). Recorded baseline engineering decisions are preserved. Approved labels do not sign off pending import product choices D-IMP-01/02/03, later integrated PRD revisions, or proposed legal/operational retention periods. Dependency/release gates remain disclosed.

> Scope authority (2026-10-13): [MVP_SCOPE.md](../MVP_SCOPE.md). This document specifies intended behavior; design approval does not establish implementation. Historical decisions and long-term concepts do not expand MVP.

Document

[05_API_DESIGN.md](05_API_DESIGN.md)

Version

1.0.0

Status

Draft — current integrated Architecture/Engineering review pending; historical baseline evidence retained

Owner

Architecture

Priority

P0

Last Updated

2026-07-02

---

# Purpose

This document defines the NestJS module architecture and the public REST API surface for AI Brand OS. It translates recorded baseline service specifications (Ingestion, Document Processing, Knowledge Extraction, Knowledge Management, Context Engine, AI Orchestrator), the AI Workspace PRD, the Brand Brain PRD, and the Knowledge Import PRD into concrete NestJS modules and HTTP endpoints.

It does not redefine business logic — every module here is a thin translation layer over decisions already made in those documents.

---

# Mission

Give every future endpoint a single, predictable home: one NestJS module per bounded context, mapped 1:1 to an already-approved service or PRD, with a public surface small enough that most of the platform's complexity never needs to cross an HTTP boundary at all.

---

# Core Architectural Clarification (Read Before Anything Else)

The six Core Domain service specs (`01_INGESTION_SERVICE.md` through `06_AI_ORCHESTRATOR.md`) describe "Service Interfaces" and "Primary Operations" in provider-agnostic language. Given the Modular Monolith decision (`03_ENGINEERING_BIBLE.md`), these are **not** six internal HTTP services calling each other over the network. They are six NestJS modules in one process, calling each other's exported providers directly via Dependency Injection.

This matters because it resolves an ambiguity none of the six specs settled explicitly: "the service exposes application interfaces" means a TypeScript interface + injectable provider, not a controller. Only modules explicitly listed in the Public API Surface below have HTTP controllers. Everything else is DI-only.

---

# Relationship to Other Documents

```text
02_PRODUCT_BIBLE.md            (module list, layer boundaries)
03_ENGINEERING_BIBLE.md        (Modular Monolith decision, auth strategy)
01_INGESTION_SERVICE.md ... 06_AI_ORCHESTRATOR.md   (internal module contracts)
02_AI_WORKSPACE_PRD.md         (Conversation/Message endpoints)
01_BRAND_BRAIN_PRD.md          (Brand Brain field endpoints)
03_KNOWLEDGE_IMPORT_PRD.md     (import job endpoints)
domain/04_DATABASE_DESIGN.md   (underlying tables each endpoint reads/writes)
        │
        ▼
05_API_DESIGN.md  ← this document
```

---

# NestJS Module Map

Follows `02_PRODUCT_BIBLE.md`'s four-layer architecture and its Module Dependency Rule (`Platform Services → Core Domain → Core Applications`, one-directional, no reverse dependencies).

```text
AppModule
│
├── Platform Layer
│   ├── AuthModule
│   ├── UsersModule
│   └── OrganizationsModule
│
├── Core Domain Layer
│   ├── BrandModule                (Brand, BrandVoice)
│   ├── KnowledgeEngineModule
│   │   ├── IngestionModule
│   │   ├── DocumentProcessingModule
│   │   ├── KnowledgeExtractionModule
│   │   └── KnowledgeManagementModule
│   ├── ContextEngineModule
│   └── AIOrchestratorModule
│
└── Core Application Layer
    ├── AIWorkspaceModule           (Conversation, Message, Feedback)
    └── KnowledgeImportModule       (orchestrates KnowledgeEngineModule on behalf of the UI)
```

Import product scope gates: [D-IMP-01/02/03](../DECISION_REGISTER.md#decisions-requiring-founder-input) remain Proposed — Pending Founder Approval. Module/controller architecture is recorded; admission/UI choices are conditional proposals until disposition.

`KnowledgeImportModule` is a thin Core Application module, not a Core Domain one — it exists specifically to implement `03_KNOWLEDGE_IMPORT_PRD.md`'s UX contract (job status polling, one-job-in-flight rule, candidate review) on top of the four Knowledge Engine modules. This keeps the PRD's product-layer rules (BR-1 through BR-5) out of the Core Domain modules, which must stay UX-agnostic per every service spec's own Non-Responsibilities section.

---

# Public API Surface

Everything not listed here is DI-only, per the Core Architectural Clarification. Base path: `/api/v1`.

## Auth (Platform)

| Method | Path            | Notes                                                                                                   |
| ------ | --------------- | ------------------------------------------------------------------------------------------------------- |
| POST   | `/auth/signup`  | Creates User + sole Organization/Owner membership, then issues session/access credential + secure refresh cookie; Brand created separately |
| POST   | `/auth/login`   | Returns access JWT JSON + secure HttpOnly refresh cookie (ADR-009)                                                                       |
| POST   | `/auth/refresh` | Atomically rotates signed refresh credential/hash and access JWT; detects validated reuse (ADR-009)                                                                                   |
| POST   | `/auth/logout`  | Revokes AuthSession token family and clears refresh cookie (ADR-009)                                                                                   |

## Organizations (Platform)

| Method | Path                         | Notes                                                                                                                         |
| ------ | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| GET    | `/organizations`             | Returns the sole MVP Organization; additional Organizations and switching are Phase 2 — see ADR-005                                        |
| GET    | `/organizations/:id`         |                                                                                                                               |
| PATCH  | `/organizations/:id`         | Industry, company size, region, language                                                                                      |

## Brand Brain (`BrandModule`)

| Method                                                                                               | Path                              | Notes                                                                                                                    |
| ---------------------------------------------------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| POST                                                                                                 | `/organizations/:id/brand`        | MVP: fails if a Brand already exists (enforces Ontology 1:1 cardinality)                                                 |
| GET                                                                                                  | `/organizations/:id/brand`        | Includes currentRevisionId and persisted revision completeness plus effective readiness (ADR-002; KNOWLEDGE_PROVENANCE.md)                                                        |
| PATCH                                                                                                | `/organizations/:id/brand`        | Mission, vision, core values, business goals                                                                             |
| PATCH                                                                                                | `/organizations/:id/brand/voice`  | Tone/vocabulary manual-only; revision/evidence approval transaction with expectedRevisionId + Idempotency-Key |
| POST                                                                                                 | `/brands/:id/products`            |                                                                                                                          |
| GET                                                                                                  | `/brands/:id/products`            |                                                                                                                          |
| PATCH                                                                                                | `/brands/:id/products/:productId` |                                                                                                                          |
| DELETE                                                                                               | `/brands/:id/products/:productId` |                                                                                                                          |
| _(identical pattern for `/brands/:id/services`, `/brands/:id/audiences`, `/brands/:id/competitors`)_ |                                   |                                                                                                                          |

## Approved Brand Brief (`BrandModule`)

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/brands/:id/brief` | Returns copyable text from current human-approved knowledge only (Brand Brain FR-11); no file, job, or generated unreviewed claims. |

## Knowledge Import (`KnowledgeImportModule`)

| Method | Path                                                             | Notes                                                                                                                                                                                                                |
| ------ | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| POST   | `/brands/:id/import`                                             | Body: `{ sourceType: "url" \| "file", url? }` or multipart file. Proposed rejection with 409 if a job is in-flight (PRD BR-2 / D-IMP-02 pending Founder approval)                                                                                           |
| GET    | `/brands/:id/import-jobs/:correlationId`                         | Returns one of the UX-facing Job Lifecycle states from `03_KNOWLEDGE_IMPORT_PRD.md` — derived from correlation-scoped artifacts and per-item decisions, without a dedicated domain status table. Uses the [versioned import projection](../contracts/import-lifecycle/README.md) and [ADR-012](11_IMPORT_LIFECYCLE_ADR.md): all selected records, review coverage, committed publications and durable closure; D-AUD-07 review pending |
| GET    | `/brands/:id/import-jobs/:correlationId/candidates`              | Returns governance-eligible `AutoApproved` candidates, still pending human confirmation (Gate 1 already passed)                                                                                                                                                       |
| PATCH  | `/brands/:id/import-jobs/:correlationId/candidates/:candidateId` | Body: `{ action: "confirm" \| "edit" \| "delete", value?, expectedRevisionId }`, Idempotency-Key — Gate 2 creates approved revision or records rejection                                                                                                                                         |

## AI Workspace (`AIWorkspaceModule`)

| Method | Path                          | Notes                                                                                                        |
| ------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| POST   | `/brands/:id/conversations`   |                                                                                                              |
| GET    | `/brands/:id/conversations`   | Ordered by `lastActivityAt` (FR-006)                                                                         |
| GET    | `/conversations/:id`          | Restores messages                                                                                            |
| DELETE | `/conversations/:id`          | 204 after tenant-authorized tombstone + durable purge commit; immediate denial of all normal access; physical removal pending (DATA_LIFECYCLE.md / ADR-006)                                                                        |
| POST   | `/conversations/:id/messages` | Body: `{ content: string }`. Response: Server-Sent Events stream (see ADR-003 below)                         |
| POST   | `/messages/:id/feedback`      | Body: `{ rating: "helpful" \| "not_helpful" }`. 409 on duplicate (unique constraint on `feedback.messageId`) |

---

# Request/Response Conventions

## Error Format

Historical minimal envelope from Engineering Bible (preserved below for context). The canonical proposed full Error DTO/status mapping and success envelope are now [public transport](../contracts/public-api/transport.md); D-API-03/07 require compatibility review before adoption:

```json
{
  "success": false,
  "error": {
    "code": "",
    "message": ""
  }
}
```

## Authentication

Planned signed access/refresh JWT contract with NestJS Guards, @nestjs/jwt and optional Passport integration; AuthSession stores refresh hash/expiry/revocation. [ADR-009](08_BACKEND_AUTH_AND_CONSTRAINTS_ADR.md) governs fixed token-family expiry, rotation/reuse, per-request session checks, memory-only access JWT, secure HttpOnly refresh cookie, CSRF/CORS/TLS and key handling. No external identity vendor or implemented provider is asserted.

## Authorization

Shared NestJS Guards validate authenticated session plus current sole Owner membership and actual resource Organization/Brand ownership for every direct and nested route. Future Admin/Editor/Viewer enum values confer no MVP access. Never authorize using only a route/body or JWT role/tenant claim; use the ADR-009 checks consistently across modules.

## Conversation deletion access gate

All direct and nested Conversation, Message, Feedback, generation Artifact and memory operations must check deletedAt IS NULL after tenant authorization. Deletion is idempotent while the tenant-scoped request/receipt exists; unknown or unauthorized IDs return 404. Serialize generation/feedback writes and stream publication with deletion. Purge/exception operators use separate narrowly scoped service access; there is no public Conversation restore or purge receipt endpoint; approved Brand Brain version restoration is a separate knowledge operation. See [DATA_LIFECYCLE.md](../DATA_LIFECYCLE.md).

## Multi-Tenancy

Every query is scoped by `organizationId` (and `brandId` where applicable) at the repository layer, not just the controller layer — matching `domain/02_ARTIFACT_MODEL.md`'s Security requirement that tenant isolation have no exceptions.

### Frontend routing convention

- In `/[local]/[orgId]/...`, the Organization ID is a navigation and context-reset key only. It never grants authorization. The server must authorize each request using current database membership and actual resource ownership, per [ADR-009](08_BACKEND_AUTH_AND_CONSTRAINTS_ADR.md).
- Each MVP account has exactly one Organization under [ADR-005](#adr-005--single-organization-and-brand-per-account-in-mvp), so the Organization switcher is a static label. Organization switching and multi-org navigation are Phase 2.
- If retained, `[local]` is a UI-locale routing segment only. It does not enable multilingual output or management. [ADR-015](14_KNOWLEDGE_QUALITY_AND_TAXONOMY_ADR.md) limits the MVP to one confirmed `primaryLanguage`.

**Open question (needs Founder decision)** [D-ROUTE-01](../DECISION_REGISTER.md#d-route-01). Keep `[local]` in MVP routes or drop it until localisation is in scope?

---

# Architectural Decisions

## ADR-001 — Minimal Public Surface, DI for Everything Else

**Decision:** Only `AuthModule`, `OrganizationsModule`, `BrandModule`, `KnowledgeImportModule`, and `AIWorkspaceModule` expose HTTP controllers. `IngestionModule` through `AIOrchestratorModule` are DI-only.

**Reason:** Every one of the six Core Domain service specs already restricts its own upstream callers (e.g., Ingestion Service: _"Direct user access is prohibited... accepts requests only from Brand Brain onboarding flow / Knowledge Import"_). Giving them HTTP controllers anyway would mean maintaining an unused public contract for six services that explicitly forbid direct external access.

## ADR-002 — Persisted Revision Completeness, Separate Effective Readiness

**Decision (2026-10-13):** Supersedes compute-on-read-only completeness. BrandBrainRevision persists score, missing mandatory paths, ontology/calculation versions and calculatedAt for its immutable approved Artifact snapshot. GET returns the current head snapshot; historical scores never drift. Effective readiness separately checks required approved facts, complete offer/Audience, manual tone, current ontology compatibility and Brand archival. Runtime request authorization/deletion/provider gates are separate.

**Reason:** The versioned result is reproducible and inspectable with prior approved facts. There is no duplicate score column on Brand. See [KNOWLEDGE_PROVENANCE.md](../KNOWLEDGE_PROVENANCE.md#api-contracts-ownertenant-scoped-planned) for field reads/history/diff/verify/restore contracts and all mutation concurrency/idempotency rules.

## ADR-003 — Server-Sent Events for Message Streaming, Not WebSockets

**Decision:** `POST /conversations/:id/messages` returns a Server-Sent Events (SSE) stream, not a WebSocket connection.

**Reason:** AI Workspace PRD FR-004 requires streaming responses, but the interaction is strictly one-directional (server → client, token by token) and short-lived (one response per request). WebSockets solve a bidirectional, long-lived connection problem AI Brand OS doesn't have in MVP. SSE is simpler to implement, debug, and reason about — matches the "boring over clever" principle already applied to the Database Design's polling-over-push decision for import job status.

## ADR-005 — Single Organization and Brand Per Account in MVP

**Decision (2026-10-13):** Supersedes the previous multiple-Organization MVP decision. Signup provisions one owned Organization; a user cannot create additional Organizations or access other users’ tenants in MVP. The Brand remains unique per Organization. Enforce the per-account restriction in the application service transaction; relational cardinality alone does not enforce the product limit.

**Reason:** Multiple client Organizations would expose multi-brand management through a workaround. Organization creation beyond signup, membership listing/invitations, switching, and delegated role access are Phase 2. [COMMERCIAL_PACKAGING.md](../COMMERCIAL_PACKAGING.md) applies the same limit to proposed Starter/Pro offers; future independent memberships do not create an Agency subscription, portfolio or consolidated billing relationship.

## ADR-004 — `KnowledgeImportModule` as a Core Application, Not Core Domain

**Decision:** The PRD-specific rules from `03_KNOWLEDGE_IMPORT_PRD.md` (one-job-in-flight, UX-facing Job Lifecycle mapping, Two-Gate Model surfacing) live in a new `KnowledgeImportModule` in the Core Application layer, not inside any of the four Knowledge Engine modules.

**Reason:** Every Knowledge Engine service spec's Non-Responsibilities section explicitly forbids UX/product-layer concerns leaking into that service. Placing PRD rules there would violate specs already Approved for Architecture & Engineering Design. `KnowledgeImportModule` depends on (imports) the four Knowledge Engine modules but adds no business logic of its own beyond orchestration and status derivation.

---

# MVP Scope

Included in this API Design:

- All endpoints listed in Public API Surface above, scoped to the sole Owner and Brand. No export, extra Organization creation, or team endpoints are MVP.
- DI-only internal module wiring for all six Core Domain services.

# Deferred

- `POST /organizations/:id/members` (multi-user invite) — reserved path, not implemented, per Product Bible Phase 2.
- Any endpoint implying batch import, scheduled import, or concurrent import jobs — matches Knowledge Import PRD's Explicitly Deferred list.
- Any Context Inspector / retrieved-context-preview endpoint — matches AI Workspace PRD's Context Visibility section (hidden in MVP).

---

# Definition of Done

The API Design is complete when:

- Every Functional Requirement in `01_BRAND_BRAIN_PRD.md`, `03_KNOWLEDGE_IMPORT_PRD.md`, and `02_AI_WORKSPACE_PRD.md` maps to exactly one endpoint above.
- No Core Domain service gains a public controller that its own spec's Upstream Dependencies section forbids.
- Every endpoint's authorization path resolves to the canonical role enum, with no per-module role redefinition.
- Documentation is synchronized with `domain/04_DATABASE_DESIGN.md` (no endpoint implies a table that doesn't exist, and no table lacks an endpoint if the PRDs require one).

---

# Related Documents

`02_PRODUCT_BIBLE.md`

`03_ENGINEERING_BIBLE.md`

`01_INGESTION_SERVICE.md`

`02_DOCUMENT_PROCESSING_SERVICE.md`

`03_KNOWLEDGE_EXTRACTION_SERVICE.md`

`04_KNOWLEDGE_MANAGEMENT_SERVICE.md`

`05_CONTEXT_ENGINE.md`

`06_AI_ORCHESTRATOR.md`

`01_BRAND_BRAIN_PRD.md`

`02_AI_WORKSPACE_PRD.md`

`03_KNOWLEDGE_IMPORT_PRD.md`

`domain/04_DATABASE_DESIGN.md`

---

# Version History

## Version 1.0.0

Initial design baseline; production readiness was not verified. Original API Design.

Defines:

- NestJS module map across all three product layers
- Minimal public REST surface (5 controller-owning modules out of 9 total)
- Request/response conventions (error format, auth, multi-tenancy enforcement)
- 4 Architectural Decisions, including SSE-over-WebSocket and the historical computed-only completeness call (superseded by persisted revision snapshots on 2026-10-13)

---

## Brand Brain provenance API surface

The planned public contracts in [KNOWLEDGE_PROVENANCE.md](../KNOWLEDGE_PROVENANCE.md#api-contracts-ownertenant-scoped-planned) are part of this API design: knowledge read, revision list/detail, field-history, revision-diff, explicit verify, restore-preview and restore. Existing entity PATCH/DELETE and import confirm/edit use expectedRevisionId and Idempotency-Key and return newRevisionId, persisted completeness and effective readiness. Owner/tenant authorization applies to every historical revision and source citation. No direct projection setter or pointer rollback endpoint exists.

---

## Metrics and incomplete-user response contract

GET Brand Brain/knowledge returns the pinned persisted completeness snapshot, current effectiveReady/readinessReasons and missing mandatory keys, per [PRODUCT_METRICS.md](../PRODUCT_METRICS.md). A no-head response explicitly shows draft 0/no persisted calculation timestamp. Generation APIs reject not-ready/ungrounded requests; read/review/edit and partial approved Brief remain available under their normal tenant/deletion checks. Output presentation acknowledgements are authenticated application telemetry operations validating tenant/output/revision evidence before QualifiedFirstValue; accepting raw client grounded=true is prohibited. No public analytics dashboard is implied.

---

# END OF DOCUMENT


# Task 11 — Approval-based knowledge improvement

The learning lifecycle adds a proposed bounded GET /brands/:id/knowledge-change-candidates read facade over existing review artifacts; Product/Engineering review and concrete import-candidate binding remain required. Confirm/edit/reject uses the existing candidate PATCH, manual corrections use existing Brand Brain PATCH, and history/restore uses provenance APIs. No duplicate mutation route family or feedback-to-learning endpoint is authorized.

[KNOWLEDGE_LEARNING_LIFECYCLE.md](../KNOWLEDGE_LEARNING_LIFECYCLE.md) defines the MVP/later boundary, minimum payload/API contracts, correction acceptance, independently reviewed factual accuracy, staleness and paired repeated-error metrics, plus KL-AT-01–14 acceptance scenarios. This is specified behavior pending review/implementation evidence, not a claim of training, automatic accuracy improvement or new approval.

## Task16 — canonical Artifact serialization boundary

[Versioned Artifact contracts](../contracts/artifacts/README.md) define all internal Artifact envelopes, payload variants, error codes and exact enums. The [2.0.0 envelope schema](../contracts/artifacts/2.0.0/artifact.schema.json) is the full DI validation entry point; this does not expose six new HTTP controllers or a raw Artifact API. Public adapters return their scoped existing DTOs and safe `{success:false,error:{code,message}}` responses, never raw context/prompts/source payloads in errors. Canonical operationStatus is not a public import UX state or MessageStatus; D-AUD-07 still owns aggregate import resolution and D-AUD-08 the remaining transport DTOs.

Existing candidate PATCH maps confirm/edit/delete to CONFIRM/EDIT_AND_CONFIRM/REJECT inside KNOWLEDGE_CANDIDATE/candidate_decision. Server assigns actor/time, validates actual candidate Artifact/item, expectedRevisionId and hashed idempotency identity; arbitrary envelope/approval metadata in a user body is rejected. Manual Brand Brain save needs no source Document or extraction job: a terminal manual_commit plus approved_snapshot/revision/head/projections commit atomically under provenance rules. The public request supplies reviewed changes/concurrency, not a forged successful Artifact.

Shape/unregistered version/ontology failures return422 with safe code; stale head, mismatched idempotency body or previously decided item return409; foreign references return non-disclosing404. Reference/ownership validation and session checks precede content exposure; a UUID-valid reference is not authorization. In-flight generation errors use the existing stream lifecycle and safe diagnostics; no new cancel endpoint/deadline is authorized.

Legacy1.0.0 histories remain version-routed and immutable. The canonical compatibility/migration rules require registered readers before new writers, no invented provenance or in-place version relabeling, and fail-closed generation for unsupported head formats. Formal D-AUD-04 Architecture/Engineering review and application reference/transaction tests are pending; local conformance tests do not grant sign-off.


## Internal AI Provider Gateway — no new HTTP surface

[ADR-011](10_AI_PROVIDER_GATEWAY_ADR.md), D-AUD-02 **Specified — Pending Architecture/Security Review**, adds a platform NestJS module exported through `invoke(request, trustedExecutionContext, abortSignal): Promise<Response>`. [Versioned internal request/terminal-response contracts](../contracts/ai-provider/README.md) are canonical. Extraction and AI Orchestrator are its only authorized callers; Context and Knowledge Management have no provider interface. The trusted context is an authenticated opaque DI capability, not body-provided caller/tenant claims. Existing public import, Workspace and single-response SSE endpoints are unchanged. No extraction operation is added to Orchestrator or public Gateway controller.

Gateway performs transport/shape/policy enforcement; Extraction performs ontology/evidence validation, KM independently governs human approval, Orchestrator validates final generation and commits Message/RESPONSE linkage. Buffer bounded provider output where needed before existing SSE release checks. Recheck tenant, grant, source/Conversation deletion, cancellation and fencing after async execution and before durable publication. No provider success can approve facts or complete Message by itself. D-AUD-08 public DTO/SSE recovery work remains open, separate from this internal DTO.


## Task18 — Existing import polling and review interfaces

[ADR-012](11_IMPORT_LIFECYCLE_ADR.md) and [projection1.0.0](../contracts/import-lifecycle/README.md) specify the existing status GET; no new close/cancel endpoint. terminal=true requires durable closure; recoverable failures/partial/finalizing use existing status plus safe reason. Candidate PATCH action confirm/edit/delete maps to existing terminal CONFIRM/EDIT_AND_CONFIRM/REJECT, current expectedRevisionId and Idempotency-Key. Resolve candidateId uniquely within the frozen original Artifact/item manifest; ambiguous IDs are integrity errors, not guessed matches. Authorize before conditional GET/ETag/replay; no cross-tenant 304/data disclosure. Candidate facade and generic public DTO/error/conditional mutation details remain D-LEARN-02/D-AUD-08; bulk discard/expiry/forced cancellation needs D-IMP-LC-02 approval.


## Task19 — Evidence read expansion, no new endpoint

[ADR-013](12_SOURCE_EVIDENCE_MAPPING_ADR.md) and [typed source-evidence contracts](../contracts/source-evidence/README.md) define internal representation/locator/validation data. Existing candidate/revision/provenance readers may return only authorized safe source display metadata, evidence precision/classification and current availability, with bounded inert excerpts when actually retained. No raw manifest, object key, source prompt or new public evidence route is exposed by this proposal. Reauthorize before ETag/cache/historical source reads; no arbitrary URL refetch/remote media rendering. Public facade/error/pagination/UX DTO integration stays D-AUD-08/D-LEARN-02 review, not completed by internal schemas. Candidate writes keep existing approval/expected-head/idempotency and frozen-review guards.


## Task20 — Relationship persistence and lifecycle

**Specified — Pending Architecture/Product Review (D-AUD-06).** [ADR-014](../domain/13_ONTOLOGY_RELATIONSHIP_PERSISTENCE_ADR.md) and [canonical registry/contracts](../contracts/ontology-relations/README.md) define the versioned mapping.

No new public relationship route, field or archive screen is authorized. Existing expectedRevisionId/Idempotency-Key publication and restore contracts must include reviewed member/edge consequences when the extension is adopted. Relationship-only diff review/transport requires D-REL-02 and D-AUD-08; until approved the writer is disabled. Authorize before idempotency receipt replay; identical committed requests replay even after head advances, conflicting reuse/stale new requests reject. Validate exact registry/type/direction/scoped membership/approval/source refs server-side. Resolve safe 404/403, 409 and 422 using existing API error contracts; do not invent Artifact enum aliases. Selected context refs bind one approved Artifact/revision. Legacy graph-unknown restoration blocks pending explicit migration/preview policy.


## Task21 — Taxonomy and knowledge-quality contracts

**Specified — Pending Product/Architecture Review (D-AUD-03).** [ADR-015](../domain/14_KNOWLEDGE_QUALITY_AND_TAXONOMY_ADR.md) and [canonical quality1.0 contracts](../contracts/knowledge-quality/README.md) define semantics, versions, calculations and review gates.

No new public scoring, country, locale or multi-language API is introduced. Existing read adapters may expose proposed versioned field/indicator states only after D-KQ-02/03/04/05 and D-AUD-08 contract review; they must distinguish unknown/null from absent and known0. Historical values remain version-routed; raw legacy scores show method unavailable, not new confidence. Invalid/unsupported vocabularies/versions fail validation, same-tenant source/policy/subject checks remain server-side. Profile size2 writes stay disabled pending Product/enum migration; unknown mandatory values remain draft/incomplete and cannot be invented in required Prisma fields. Existing approval/revision/idempotency/readiness gates remain unchanged.


## Task22 — Bounded conversation history

**Specified — Pending Product/Architecture/Security Review (D-AUD-01), 2026-10-21.** [ADR-016](../domain/15_CONVERSATION_CONTEXT_AND_HISTORY_ADR.md) and [history1.0 contracts](../contracts/conversation-context/README.md) define canonical rules and pending gates.

Existing send/retry/status/history routes require an internal accepted operation reference/current USER/assistant/correlation/catalog/cutoff/revision binding; this task adds no new public route or regeneration/cancellation/SSE recovery promise. D-AUD-08/D-HIST-03 owns exact DTO/error/cursor/fallback disclosure. Scoped key/body replay returns original accepted IDs/pin after live reauthorization; changed body conflicts, stale terminal retry/older-turn branching rejects. AI-input history traversal pins frozen receipt/catalog; public UI message pagination uses a separate bounded read snapshot and sequence order, never live timestamp OFFSET. Current request is serialized once; user-supplied tenant/sequence/provider/approval/cutoff/policy flags cannot authorize acceptance. Proposal internal error reasons map through existing safe domain/API errors, not invented Artifact error enums.


## Task23 — Canonical typed public surface

[OpenAPI3.1](../contracts/public-api/1.0.0/openapi.json), [closed DTOs](../contracts/public-api/1.0.0/schemas.json) and [matrix](../contracts/public-api/ENDPOINT_MATRIX.md) define all38 core + eight already-incorporated provenance operations. Proposed candidate facade/optional knowledge filtering and relationship edit expansion remain outside enabled inventory. Public source/rating/action aliases are explicitly mapped; exact Prisma enums exposed unchanged otherwise. Shared auth/errors/keyed mutation/pagination/stream profiles are normative for every row. No additional public endpoint.

GET Conversation proposes operationId query or X-Accepted-Request-Key header and recoveredAttempt outside paginated messages, including current status/IDs/feedback/final text only when durable. This is a review-gated DTO amendment for lost acceptance/final acknowledgements. New ordinary send body remains content; terminal retry adds retryOfOperationId only under D-API-06/D-HIST-03. No public regeneration/cancel/reconnect or Last-Event-ID replay. Brand/knowledge null confidence, readiness and approved snapshots remain independent. Telemetry acknowledgement transport is an explicit unresolved gap D-API-05, not a newly approved route. D-API-01–07, current PRDs and all prior Founder/architecture/security/policy gates remain pending.
