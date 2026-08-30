# Ms. Allis Thesis-to-KTS Technical Documentation Crosswalk

**Status:** DOCUMENTED  
**Owner:** Kidd's Technical Services (KTS)  
**Purpose:** Maps public thesis material to KTS operational and technical
documentation without duplicating or overstating claims.

## Documentation relationship

The `msjarvis-public-docs` repository contains the broader Ms. Allis thesis,
architecture narrative, conceptual vocabulary, and as-built research record.

The KTS technical documentation translates applicable material into
implementation-facing, customer-legible, operationally testable documentation
for services, managed deployments, governance, assurance, and support.

The KTS repository is not a replacement for the thesis. It is a curated
technical-operational companion.

## Translation rules

1. Do not copy a thesis chapter wholesale unless it is already operationally
   scoped and appropriate for KTS audiences.
2. Preserve the source chapter and link to it.
3. Translate metaphors into testable engineering terms.
4. Label every KTS claim using the repository evidence-status vocabulary.
5. Do not disclose secrets, client data, private topology, credentials,
   internal hostnames, exploit details, or sensitive deployment configuration.
6. Separate documented design requirements from implemented and tested controls.
7. When a thesis claim is exploratory, label it as explanatory or planned
   rather than presenting it as a KTS service guarantee.

## Initial crosswalk

| Thesis source | KTS technical destination | Translation focus | Status |
|---|---|---|---|
| Ch. 4, Hilbert Space State | `architecture/03-data-and-memory-lifecycle.md` | State classes, candidate/trusted separation, promotion conditions | Planned |
| Ch. 5, ChromaDB Semantic Memory | `architecture/03-data-and-memory-lifecycle.md` | Semantic retrieval, retention, provenance, access boundaries | Planned |
| Ch. 6, GeoDB Spatial Body | `architecture/06-geospatial-and-heritage-services.md` | Geospatial services, data source controls, public/private layers | Planned |
| Ch. 7, RAG Pipeline and Routers | `architecture/05-model-routing-and-rag.md` | Retrieval, routing, validation, source handling | Planned |
| Ch. 9, Darwin-Gödel Machines | `operations/change-and-promotion-control.md` | Sandboxed candidate improvement, testing, promotion, rollback | Planned |
| Ch. 14, Internal-State Sandbox | `architecture/03-data-and-memory-lifecycle.md` | Isolated candidate state and governed promotion | Planned |
| Ch. 16, Safeguards | `../07_assurance/AI-safety/authority-boundary.md` | Trust-boundary enforcement and prohibited authority | Documented |
| Ch. 19, Container Architecture | `architecture/02-component-map.md` | Service boundaries and deployment zones | Planned |
| Ch. 27, Web Research and Autonomy | `governance/research-ingress.md` | Untrusted ingress, provenance, review, and action limits | Planned |
| Ch. 28, Heartbeat and Live Cycles | `architecture/07-scheduled-services-and-heartbeat.md` | Bounded monitoring, ticketing, alerting, shutdown respect | Planned |
| Ch. 36, Identity and Registration | `architecture/04-identity-and-role-model.md` | Authentication, roles, authority, revocation | Planned |
| Ch. 38, External Communication | `governance/external-communication.md` | Draft-only behavior, approval, representation boundary | Planned |
| Ch. 40–41, Audit and Test Harness | `reference/control-catalog.md` | Control evidence, test status, validation records | Planned |
| Ch. 43, Role-Gated Knowledge Access | `architecture/04-identity-and-role-model.md` | Least privilege and data segmentation | Planned |
