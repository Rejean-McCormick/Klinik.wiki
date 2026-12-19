# Studio and semantic reference data

The consolidated Klinik source retains Studio engineering capabilities introduced during MediKristal 2.5–2.9. They are available in the **2.9.1rc1 candidate**, not a newly qualified clinical release. The autonomous launcher opens `/studio` on loopback; see [Getting started](Getting-Started).

## Keep four kinds of state separate

| State | What it means |
| --- | --- |
| Local source index and semantic projection | Read-only access to original reference keys, source attributes and documentary relation occurrences. A projection cache is regenerable and not an authoritative medical canon. |
| Review dossier / contribution | Selected occurrences, their source locators and a technical review decision with revision and durable receipt. Acceptance of a dossier is not approved external identity mapping or clinical review. |
| Native synthetic workspace | Explicit owner-controlled, pinned build and receipt for the exact fictional fixture. Derived fr-CA and en-CA views have eight direct fixture entries per language in the historical 2.8 build; no medical dictionary follows from this evidence. |
| Local engineering release | The same v1 business operations for build, publication, activation and revocation of the synthetic content, with permission, explicit decision and justification. The local lifecycle is not publication or activation of a Kristal State Snapshot. Episode v2's embedded protocol remains separate. |

## Walkthrough (fictional or documentary data only)

1. Start Klinik in the isolated loopback profile. Open Studio's overview and identify the optional reference, bridge and native workspace inputs that are actually available.
2. Search source identities, for example `ORPHA:58` or `HP:0001250`, and browse direct relations filtered by source and predicate. Inspect the original record, source file digest and attributes. These are source-documentation examples, not clinical diagnoses.
3. Create a reference review dossier from 1–40 distinct occurrences, using the explicit action in the local engineering workspace. Review the immutable references and inspect the receipt. The handoff view will identify unresolved authority, approved mappings, rights and scientific-review gates.
4. Inspect the pinned **synthetic** native-view workspace when configured; switch between fr-CA and en-CA fixture labels. The optional lexical candidate export is not registered or accepted identity mapping.
5. Exercise the local synthetic release lifecycle on a fresh test store: build, explicit local publish/activate decision and revocation. Inspect the corresponding permissions, state and receipt. Revoked content is not usable even if history remains visible.
6. Return to the fictional episode workflow. Work through a simulated multi-motive scenario, task receipt, distinct result, decision, corrected result and renewed review; exercise abstention when evidence is insufficient. Reference facts do not feed the fictional probability models.

No personal information belongs in these engineering exercises. Do not enter actual case observations, identifiers or free-text clinical notes into the reference search.

## Studio API

The current source router has prefix `/api/v2/studio`, with its own `GET /openapi.json` descriptor (surface version 2.9.0). The following are representative source-defined routes beneath that prefix; consult the actual descriptor for parameters, response schemas, permission and idempotency requirements.

| Route | Responsibility |
| --- | --- |
| GET `/overview`, `/knowledge`, `/exchange`, `/operations` | Local engineering overview, content and operational state. |
| GET `/reference`, `/projection/status`, `/projection/identity`, `/projection/neighbors` | Reference search, availability, identity-specific occurrences and bounded direct neighbor view. |
| GET/POST `/reference-candidates`, GET `/reference-candidates/{id}` | Review dossier lookup and controlled creation. |
| POST `/reference-candidates/{id}/reviews`, GET `/reference-candidates/{id}/handoff` | Technical review and read-only readiness preflight; the source contributions/knowledge permissions apply. |
| GET `/native-read`, `/native-candidate` | Pinned synthetic view or unregistered native candidate export. |
| GET `/release-lifecycle`, POST `/release-lifecycle/build`, POST `/release-lifecycle/{selector}/actions` | Explicit local synthetic release lifecycle using v1 business operations. |
| GET `/corpus-bridges`, `/corpus-bridges/attributions?code=CODE` | Bridge status and exact source identity attribution; no clinical use or source mutation. |

The current source declares an API surface, not proof that all endpoints have been newly exercised on Windows. Missing optional inputs remain unavailable. Review dossier and release operations preserve local/authenticated authorization and existing idempotency and revision rules. Do not expose the local development host remotely.

## Local presentation

The consolidated source brings Facet styling into Studio while retaining Klinik's existing interfaces and Konstellation. Its inherited 2.9 presentation lot used kOA Facet 0.8.0 with generated tokens 0.9.4, local assets and light/dark preferences. Textual state, not color alone, communicates bridge status. The old static presentation checks and earlier runtime tests are historical; full visual and interactive qualification is still required.

Sources: [Studio implementation](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/backend/medikristal/studio.py) · [historical 2.8 delivery](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/README_2.8.md) · [historical 2.9 bridge delivery](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/README_2.9.md) · [Facet presentation](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/FACET_UI_2_9.md)

[Home](Home) · [Medical corpus bridges](Medical-Corpus-Bridges) · [API and data contracts](API-and-Data-Contracts)
