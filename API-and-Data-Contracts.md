# API and data contracts

> **Current scope, 2.9.1rc1.** The application package version is 2.9.1rc1; the legacy business API stays at 0.2.0, with the existing contracts and migrations retained. Studio is a separate v2 engineering router (its descriptor version is 2.9.0); synthetic episode and gated Pathos transports also remain separate. No new runtime API test or partner integration is implied by this source review.

## Contract responsibilities

| Lane | Authority and limit |
| --- | --- |
| Legacy business v1 | Checked-in `contracts/openapi.json` (80 operations, 107 schema definitions in the documented original scope). Authenticated engineering case, knowledge and operational contracts. Same legacy namespace, no automatic data migration. |
| Episode v2 | Separate source-defined workflow with explicit observations, grants, orders, receipts, distinct results, decisions and verified outcomes. Local fictional usage only. |
| Fictional pathology demo | Explicit isolated development/test mode. Synthetic reference and no patient persistence. |
| Private Pathos workshop | Opt-in, review permission, immutable candidate releases, documentary evidence only. |
| Studio v2 | Current source router `/api/v2/studio` with own generated descriptor, reference read, candidate review, synthetic release lifecycle, native views and bridge status. See [Studio and semantic reference data](Studio-and-Reference-Data). |

The current consolidation does not authorize clinical or partner use. A shared version label is not sufficient proof of compatibility or authorization. Retain producer identity, exact descriptor digest and validation evidence at handoff.

## Historical episode 2.0 contract divergence — V11, 2026-12-08 (pre-consolidation)

Both historical repositories declared `$id: urn:medikristal:schema:episode-de-soins:2.0` and `format: medikristal.episode-de-soins/2.0`, but `contracts/episode-de-soins-v2.schema.json` is not identical. Klinik adds optional `reported_symptoms` (maximum 180 items, closed item schema with 11 required fields, intensity integer 1–4 or null), plus typed `timeline[].events[]` with 13 allowed event kinds. MediKristal has a closed top-level object without `reported_symptoms` and does not constrain the `events` property of timeline items. The common DTO schema at `urn:medikristal:contracts:domain:0.2.0` differs only in root title; the two v1 episode schema JSON objects are equal despite different raw bytes.

| Synthetic structural case | MediKristal v2 | Klinik v2 |
|---|---|---|
| Minimal common fixture | Accepted | Accepted |
| Add empty `reported_symptoms` | Refused | Accepted |
| Add unknown timeline event kind | Accepted | Refused |
| Add `intake_created` event kind | Accepted | Accepted |

These eight checks were executed with Draft 2020-12 validation and format checking against each actual schema. They are intentionally artificial shape tests: the digest is a placeholder, no application API, identity, patient data, clinical logic or valid casefile digest was tested. The differences are bidirectional; do not treat the shared ID/version as a sufficient compatibility signal. Keep producer identity and exact schema hash in validation and handoff decisions. A new owner-approved version or explicit adapter may be necessary; this wiki update neither changes schemas nor grants clinical authority.

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Documented local contract; synthetic qualification only, not clinical authorization. Private Pathos routes may be outside this OpenAPI document.

**Snapshot references:** `contracts/openapi.json`, `contracts/episode-de-soins-v2.schema.json`.


## Local synthetic projection endpoint

```http
GET /api/v2/pathology-demo?a=present&b=present&b_repeat=unknown&threshold=0.01
```

For a running local Windows launcher:

```bash
curl 'http://127.0.0.1:8005/api/v2/pathology-demo?a=present&b=present&b_repeat=unknown&threshold=0.01'
```

| Parameter | Accepted values | Default |
| --- | --- | --- |
| `a`, `b`, `b_repeat` | `present`, `absent`, `unknown`, `not_assessed` | `unknown` |
| `threshold` | Fraction from 0 to 1 | `0.01` |

This GET endpoint is restricted to explicit local demonstration mode in development/test. Do not put personal or clinical data in its query parameters. It is intentionally outside the stable legacy clinical contract.

### Response fields

| Field | Meaning |
| --- | --- |
| `format` | `klinik.pathology-overlay/1` |
| `scope` / `coverage` | `synthetic` / `synthetic_only` |
| `clinical_use` | `false` |
| `reference_version` / `reference_sha256` | Package version and HTTP adapter digest |
| `threshold` / `observations` | Projection input snapshot |
| `conditions` | Ranked condition records with explanations |
| `branches` | Flat branch aggregates (`count`, `formally_excluded`, `visible`) |
| `counts` | Counts by status; statuses with no rows may be omitted |

A condition row includes `id`, `label`, `branch`, `probability`, `status`, `critical`, `visible`, `formal_exclusions`, `missing_rules`, `dependent_features`, `applied_rules`. The probability is a fraction or null. No joint distribution is returned.

### Errors

| HTTP code | Meaning |
| --- | --- |
| 404 | Local demonstration not enabled |
| 422 | Invalid overlay or query validation failure |
| 503 | Synthetic reference unavailable or invalid |

## Legacy contracts

The existing `/api/v1` reference implementation is driven by `contracts/openapi.json`, with schemas in `contracts/domain.schema.json`. The source describes 80 method/route pairs and 107 schema definitions. It includes authenticated case, observation, evaluation and operational workflows, HMAC bearer authentication, tenant isolation, permissions, revisions, `ETag`/`If-Match` and idempotency.

These inherited capabilities are not proof that the new pathology overlay persists clinical observations. The application exposes its checked-in OpenAPI contract at `/openapi.json` and developer documentation at `/developer/docs`; the synthetic demo route is excluded from that schema.

## Episode API v2 — source-defined surface

This is the synthetic engineering lane, distinct from the checked-in legacy API contract. `episodes.py` uses per-operation `episode:*` permissions, tenant/case access and explicit input models; mutation headers include `Idempotency-Key` and `If-Match` where declared. The local fictional demo access is confined to its configured local mode; it is not production authentication or authorization for patient information.

| Method | Route | Handler |
| --- | --- | --- |
| `GET` | `/api/v2/openapi.json` | `episode_schema` |
| `GET` | `/api/v2/catalog` | `catalog` |
| `GET` | `/api/v2/episodes` | `episodes` |
| `POST` | `/api/v2/episodes` | `start` |
| `GET` | `/api/v2/episodes/{episode_id}` | `episode` |
| `GET` | `/api/v2/episodes/{episode_id}/projection` | `episode_projection` |
| `POST` | `/api/v2/episodes/{episode_id}/observations` | `collect` |
| `POST` | `/api/v2/episodes/{episode_id}/grants` | `grant` |
| `POST` | `/api/v2/episodes/{episode_id}/orders` | `order` |
| `POST` | `/api/v2/episodes/{episode_id}/orders/{order_id}/task-completed` | `complete_task` |
| `POST` | `/api/v2/episodes/{episode_id}/orders/{order_id}/result` | `lab_result` |
| `POST` | `/api/v2/episodes/{episode_id}/orders/{order_id}/cancel` | `cancel_order` |
| `POST` | `/api/v2/episodes/{episode_id}/decision` | `decide` |
| `POST` | `/api/v2/episodes/{episode_id}/verified-outcome` | `verify_outcome` |
| `POST` | `/api/v2/episodes/{episode_id}/statistics-consent` | `consent` |
| `GET` | `/api/v2/resources` | `resources` |
| `PUT` | `/api/v2/resources/{code}` | `edit_resource` |
| `GET` | `/api/v2/statistics` | `statistics` |
| `GET` | `/api/v2/hospital-ops` | `hospital_ops` |
| `GET` | `/api/v2/references` | `search_references` |

The operation order is observation → order → task receipt → distinct result → decision. Cancellation, corrected result versions, consent and verified outcome have separate operations. The `task-completed` route is not a result, and the `decision` route is not a verified outcome. The route inventory is a static observation of the code, not proof that every call or deployment was exercised. The synthetic episode protocol is distinct from the Studio v1 local-release pointer.

## Private Pathos documentary workshop

The opt-in workshop is a different read surface from the fictional pathology-pruning route. It exposes source-grounded candidate documentary projections, not clinical inference. The code uses a reviewer dependency for private API operations and rejects unsupported fictional observations; no patient/episode state belongs in these requests.

| Method | Route | Handler |
| --- | --- | --- |
| `GET` | `/pathos-workshop` | `page` |
| `GET` | `/pathos-workshop.js` | `script` |
| `POST` | `/api/v2/pathos-workshop/project` | `projection` |
| `POST` | `/api/v2/pathos-workshop/search` | `search_features` |
| `POST` | `/api/v2/pathos-workshop/explore` | `explore` |
| `GET` | `/pathos-visual/{asset}` | `visual_asset` |

The retained `project` transport requires the fixed fictional observation keys. The newer protected `search` and `explore` paths support bounded search, up to 24 catalogued finding states, classification family and pagination. An unavailable pinned candidate source produces 503; an invalid observation snapshot produces 422. See [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop) for limits and semantics. Use the private configuration and review instructions in [Pathos workshop](Pathos-Private-Evidence-Workshop), not the legacy clinical OpenAPI document, for this lane.

## Consolidated Studio surface

The source declares these representative routes below `/api/v2/studio` (use the actual per-route descriptor for input validation and access policy):

- GET `/openapi.json`, `/overview`, `/knowledge`, `/exchange`, `/operations`.
- GET `/reference`, `/projection/status`, `/projection/identity`, `/projection/neighbors`.
- GET/POST `/reference-candidates`, GET `/reference-candidates/{id}`, POST `/reference-candidates/{id}/reviews`, GET `/reference-candidates/{id}/handoff`.
- GET `/native-read`, `/native-candidate`.
- GET `/release-lifecycle`, POST `/release-lifecycle/build`, POST `/release-lifecycle/{selector}/actions`.
- GET `/corpus-bridges`, `/corpus-bridges/attributions?code=CODE`.

Read-only documentary inspection is not admission or identity approval. Mutations use the established contribution and v1 business release services, authorization and idempotency. The local release lifecycle applies to the synthetic corpus, not native Kristal publication or activation. See the [actual Studio router](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/backend/medikristal/studio.py).

## Configuration

| Environment variable | Purpose |
| --- | --- |
| `MEDIKRISTAL_ENV` | Environment selection |
| `MEDIKRISTAL_LOCAL_EPISODE_DEMO` | Enables local fictional workspace only in development/test |
| `MEDIKRISTAL_DATABASE_URL` | Database connection |
| `MEDIKRISTAL_AUTH_SECRET` | Authentication secret; at least 32 characters outside development/test |
| `MEDIKRISTAL_PUBLIC_INDEX` | Optional local read-only public-reference index |
| `MEDIKRISTAL_REFERENCE_PROJECTION` | Matching derived source projection (read-only) |
| `MEDIKRISTAL_CORPUS_BRIDGE_ROOT` | Existing bridge observations and receipts |
| `MEDIKRISTAL_KRISTAL_WORKSPACE` / `MEDIKRISTAL_KRISTAL_RECEIPT_SHA256` | Explicitly paired synthetic native workspace and pinned receipt |
| `KLINIK_PATHOS_WORKSHOP`, `PATHOS_MEDICAL_ROOT`, `PATHOS_STAGING_ROOT` | Opt-in workshop gate and both immutable candidate release roots |

Source: `backend/medikristal/app.py`, `config.py`, `contracts/openapi.json`, `IMPLEMENTATION.md`.

[Home](Home) · [Architecture](Architecture) · [Release and qualification](Release-and-Qualification)
