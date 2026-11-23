<div align="center">

# IU Research Commercialisation Platform (`res-handler`)

**High-Performance Go `1.25.4` + `htmx` + `PostgreSQL 18.6` (`pgvector` `halfvec(3072)` + Hybrid RRF) Platform Bridging University R&D, `17` Expert Houses, Anti-Hallucination AI Advisory («باحث»), and External Partner Portals**

[![Runtime](https://img.shields.io/badge/Go_1.25.4_+_Chi_v5.3.1-00ADD8?style=for-the-badge&logo=go&logoColor=white)](#four-tier-go-ssr-architecture)
[![Vector Search](https://img.shields.io/badge/PostgreSQL_18.6_+_pgvector_3072d-336791?style=for-the-badge&logo=postgresql&logoColor=white)](#two-tier-vector-search--hybrid-rrf-engine)
[![AI Assistant](https://img.shields.io/badge/Azure_OpenAI_+_Speech_Foundry-0078D4?style=for-the-badge)](#baheth-ai-assistant--anti-hallucination-guardrails)
[![Security](https://img.shields.io/badge/AST_Layer_Firewall_+_OIDC_RBAC-10B981?style=for-the-badge)](#access-governance--external-review-portals)

[Engineering Problems Solved](#four-hard-engineering-problems-solved) &nbsp;|&nbsp; [System Architecture](#four-tier-go-ssr-architecture) &nbsp;|&nbsp; [Semantic Search Engine](#two-tier-vector-search--hybrid-rrf-engine) &nbsp;|&nbsp; [External Portals & RBAC](#access-governance--external-review-portals) &nbsp;|&nbsp; [Clean Layer Extensibility](#compile-enforced-extensibility)

---

| Architectural Layer | Verified Production Stack | Core Responsibility |
| :--- | :--- | :--- |
| **Backend & SSR Edge** | `Go 1.25.4`, `Chi v5.3.1`, Go HTML Templates + vendored `htmx` | Server-rendered hypermedia UI with strict zero-CDN CSP & CSRF protection |
| **Semantic Vector Engine** | **PostgreSQL `18.6`** + `pgvector` (`halfvec(3072)` HNSW + `vector`) | Dual-tier `3,072`-d / `1,536`-d matching + Hybrid RRF (`rrfK = 60`) |
| **AI & Voice Advisory** | Azure OpenAI (`text-embedding-3-large`, `gpt-5.4-mini`) + Speech (`ar-SA`) | Tool-calling researcher synthesis («باحث») + neural voice synthesis & transcription |
| **Security & Sessions** | `scs/v2` (`postgresstore`), `nosurf`, `bcrypt`, `pwStamp` stamping | 5-tier RBAC, 6-state external PIN links, sliding rate limiters, zero shared keys |
| **Institutional Scope** | Expert Space, Research Atlas, & **17 Expert Houses (بيوت خبرة)** | University commercialization matchmaking, curated CMS portals, researcher edits |
| **Architectural Gate** | `layers_test.go` (`TestPackagesKeepToTheirLayers`), `goose/v3` | Compile/test-time AST import validation blocking unauthorized cross-coupling |

</div>

---

## Why Standard Web Stacks & Vector Naive Pipelines Fail University Commercialization

Translating raw university research across Applied Sciences, Computing, and Sharia/Arabic Linguistics into actionable industry partnerships introduces four non-trivial engineering failure modes: dense `3,072`-dimensional vectors exceed `pgvector`'s `2,000`-dim HNSW limit, prolific generalists distort expert rankings via sheer publication count, unconstrained LLMs hallucinate citations (`[#id]`), and external industry partners require temporary PIN-locked access to pre-commercial disclosures without permanent accounts.

**`res-handler`** resolves every one of these constraints cleanly inside a zero-JS-framework **Go `1.25` + `htmx` + `PostgreSQL 18.6`** monolith deployed passwordlessly on Azure Container Apps and self-hosted Caddy stacks.

---

## Four Hard Engineering Problems Solved

## Two-Tier Vector Search & Hybrid RRF Engine

<div align="center">
  <img src="assets/diagrams/diagram-1-problems-solved.png" alt="Four Semantic Vector Search and LLM Anti-Hallucination Problems Solved in res-handler" width="100%" />
</div>

### 1. Breaking `pgvector`'s `2,000`-Dim HNSW Ceiling (`internal/search/engine.go`, `001_baseline.sql`)

Standard `vector` HNSW indexes in `pgvector` refuse dimensions above `2,000`, blocking direct indexing on `text-embedding-3-large` (`3,072` dims). Instead of truncating dimensions or sacrificing accuracy, `001_baseline.sql` builds partial HNSW indexes on cast expressions `((embedding_large)::public.halfvec(3072)) public.halfvec_cosine_ops`. At query time, `Engine.QueryExperts` wraps `SET LOCAL hnsw.ef_search = 120` and `hnsw.iterative_scan = 'relaxed_order'` inside savepoints, orders candidates via `<=>` against `::halfvec(3072)` (guaranteeing index scans), and computes exact final cosine similarity against full-precision `1 - (r.embedding_large <=> $1::vector)` — with automatic graceful degradation to `TierSmall` (`1,536`-d) and `concept_anchors` / SHA-256 query caches if upstream endpoints throttle.

### 2. Volume-Capped Specialist Ranking & Co-Author Folding

Summing similarity scores lets high-volume researchers in broad domains outrank niche domain experts. `Engine.QueryExperts` caps depth bonuses cleanly:
`score = best_sim + LEAST(0.02 * ln(1 + n_above_floor), 0.04) + vsFacultyBoost`
while `dedupKeyExpr` collapses bilingual/translated duplicates and aggregates shared collaborators into `CoAuthors[]` via `ARRAY_AGG`.

### 3. Hybrid Reciprocal Rank Fusion (`queryHybridRRF`) + Arabic SQL Normalizers

Neither dense embeddings nor keyword search suffices alone for Arabic/technical queries (`rrfK = 60`): `queryHybridRRF` fuses a **`200`-row lexical pool** (`pg_trgm` `similarity(search_norm, $1) + ts_rank(search_tsv) * 2.0`) and a **`200`-row dense pool** (guarded by `1500ms` embedding timeout), backed by SQL `normalize_person_name`, `normalize_search_text`, and duplicate-title triggers (`research_reject_duplicate_title`).

---

## Four-Tier Go SSR Architecture

<div align="center">
  <img src="assets/diagrams/diagram-2-architecture.png" alt="Go 1.25, Chi v5, htmx, PostgreSQL 18.6 and Passwordless Azure Services Architecture" width="100%" />
</div>

### Baheth AI Assistant & Anti-Hallucination Guardrails

- **Verified Multi-Turn Research Synthesis (`internal/assistant/*`):** Multi-turn Azure Responses API (`2025-04-01-preview`, `gpt-5.4-mini`, `store = false`, encrypted reasoning) executes up to 5 deterministic tool-calling rounds (`search_research`, `get_research`, `get_researcher`). Strict `json_schema` planning checks that every `source_words` span exists inside the user prompt, while `chatToolbox` tracks verified returned DB IDs and blocks fabricated `[#id]` references before rendering or Azure Speech Foundry `ar-SA` TTS narration (`MAI-Transcribe-1.5` STT input).
- **Researcher Self-Service & Moderation (`internal/myresearch/*`):** Linked faculty submit edits via `researcher_edit_requests` with optimistic `old_value` conflict checks, DOI validation, and automatic `embedding_stale` vector refresh scheduling on approval.
- **Zero-Secret Cloud Operation:** Uses pure stdlib `net/http` Managed Identity tokens (`IDENTITY_ENDPOINT`) for Azure OpenAI, Speech Foundry, and Azure Blob Storage (with Shared Key access explicitly disabled in `deploy/azure/setup.sh`).

---

## Access Governance & External Review Portals

<div align="center">
  <img src="assets/diagrams/diagram-3-security-fsm.png" alt="Six-State External Review Portal FSM, PIN Brute-Force Lockout and 5-Tier RBAC with pwStamp" width="100%" />
</div>

- **5-Tier Internal RBAC (`user < researcher < authenticated_user < moderator < admin`):** Public registration lands strictly at tier `user` (zero visibility into university corpora until promoted), enforced via `authorize.go` and PostgreSQL-backed `scs/v2` sessions (`abood_session_id`, 20m idle / 7d max lifetime) paired with `pwStamp` SHA-256 verification so admin password resets invalidate every active session globally.
- **External Partner Portals (`/review/{token}/*` + `entity_pages` CMS):** Issues `16`-byte `crypto/rand` hex links paired with 6-digit `bcrypt` PINs under a deterministic **6-state FSM** (`Revoked > Paused > Expired > Locked > Exhausted > Active`), locking PIN brute-force after `5` attempts per `15m`, masking internal states via `HolderMessage`, and archiving resets transactionally into `entity_link_events_archive`. Admins customize partner micro-sites dynamically with uploaded HTML themes and `applyShowcaseToCard` overrides.

---

## Compile-Enforced Extensibility

Rather than relying on convention to keep a rich domain monolith clean as teams add new features, **`layers_test.go` (`TestPackagesKeepToTheirLayers`)** walks every Go package AST at `go test` time and enforces strict architectural seams:

<div align="center">
  <img src="assets/diagrams/diagram-4-extensibility-seams.png" alt="AST-Verified Layer Boundaries and Pluggable Cloud Provider Seams in res-handler" width="100%" />
</div>

1. **Platform & Catalog Firewalls:** `internal/platform/*` may import only sibling `platform` packages; `internal/catalog` imports only `platform/*`; feature packages (`search`, `entities`, `assistant`, `houses`, etc.) may import only allowlisted peers (`featureImports`).
2. **One-File AI & Storage Swaps:** Only `main` and `platform/webtest` may import `platform/ai/azure` or `platform/storage/azureblob`. Swapping cloud providers means implementing `ai.Embedder`, `ai.Chat`, or `storage.Store` cleanly in one wiring block (`main.setup()`).

---

> [!NOTE]
> Source code and institutional partner corpora remain private under institutional governance; this repository preserves verified engineering architecture documentation only.

<div align="center">

[Portfolio](https://abdulqader-alshihabi.github.io/) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/abdulqader-alshihabi-859b19260/) &nbsp;|&nbsp; Built by **Abdulqader Alshihabi**

</div>
