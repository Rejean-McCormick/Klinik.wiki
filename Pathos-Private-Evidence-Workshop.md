# Pathos private evidence workshop

**Retained in the Klinik 2.9.1rc1 source candidate.** The workshop is an explicit opt-in engineering consumer of private, pinned Pathos Staging 01 and Medical 02 candidate references. It is distinct from the six-condition fictional probability overlay and from Studio's five corpus bridge inputs.

No public Pathos release is enabled. The documentary workshop is not a diagnostic tool or medical decision-support authorization.

## Current documentary navigation

The original fixed-four-observation `project` endpoint remains for backward compatibility. The newer protected `search` and `explore` endpoints provide bounded, ephemeral navigation:

- Search English labels and source synonyms; add up to 24 catalogued HPO findings and set fictional `present`, `absent`, `unknown` or `not_assessed` states. The search result is a reference lookup, not a clinical suggestion.
- A shared observation history and selected entry drive the source list, orbital constellation, comparison matrix and trace details. Corrections and filters are reversible.
- The documented private reference catalog contains **12,880 annotated source keys** and **11,597 active documented HPO findings**. These are source identifiers, not unique canonical diseases or all possible diseases.
- Source-classification navigation uses the pinned Orphanet English product 3 (34 classifications, 48,227 parent occurrences). It associates 4,355 direct Orphanet keys, 3,373 OMIM mapping candidates and 5,152 keys not linked to the indexed classifications. Candidate placement is not admitted identity; multiple memberships and overlapping counts are preserved.
- Bounded drill-down, breadcrumbs, branch pagination (up to 36) and evidence pages (up to nine records) keep presentation bounded. The constellation is a presentation of visible records, not a ranking of diseases. Native comparison and trace perspectives share the observation selection.

The focus/retrieval view counts documentary groups independently of polarity or declared observation state. A positive, negative/zero, mixed or missing group is a source-evidence state, not clinical agreement. The retained reference universe is unchanged; probabilities are null and formal exclusion count is zero. Empty filters do not exclude clinical possibilities. Source frequencies are not likelihood ratios.

## Ownership, consent and technical boundary

Pathos owns its candidate reference and evidence; Klinik owns private observation state and projections; Konstellation provides visualization. The adapter accepts structured source keys and ephemeral states only. It does not accept patient IDs or free-text clinical notes, upload or persist observations, or mutate the reference graph. Never include patient data in searches, logs, screenshots or examples.

The adapter validates the exact owner-controlled release hashes and opens its SQLite evidence inputs read-only. The Pack v11 reader is a separate pinned derived-read path, not the Medical 02 database and not an admission mechanism. Only accepted external mappings may authorize identity alignment; candidate QIDs and source matches remain distinct.

## Running locally

Use the dedicated owner-documented launcher from the isolated source checkout:

```powershell
& .\Start-Pathos-Workshop.ps1
```

The dedicated host binds to `127.0.0.1:8016` by default and prints a temporary local token. It runs the same protected workshop router without a patient database. Alternatively, [Getting started](Getting-Started) describes the consolidated local launcher, with both `--pathos-medical` and `--pathos-staging` explicitly supplied.

In the main local development/test host the gate is disabled by default. The reviewer requires the correct bearer permission (`pathos:review` or an explicitly authorized host policy); local auth cannot be used as production authorization. Do not expose the host remotely, store tokens in browser history, or enter patient data. Source input hashes and authorization errors fail explicitly.

Representative routes (separate engineering lane):

| Route | Purpose |
| --- | --- |
| GET `/pathos-workshop` | Local gated workspace. |
| POST `/api/v2/pathos-workshop/project` | Retained fixed-observation technical projection. |
| POST `/api/v2/pathos-workshop/search` | Bounded English finding lookup. |
| POST `/api/v2/pathos-workshop/explore` | Documentary exploration, explicit states, filters, family and page navigation. |

## Verification

Targeted source tests include disabled-route/access controls, invalid input, missing references, mixed polarity, replay, bounded results, classification membership, visual mapping and isolated host access. Run them with the exact approved roots when qualifying the current revision. Historical Pathos tests and native renderer tests passed in earlier scoped campaigns, while optional Pack tests were skipped where tools were absent; no new test execution is asserted by this wiki.

Native Konstellation integration is a presentation rehearsal. Qualification of clinical inference, source admission/publication, browser and full deployment, rights, security and real patient workflow remains separate.

Sources: [Pathos integration contract](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_INTEGRATION.md) · [workshop and unified exploration](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_WORKSHOP.md) · [adaptive and classification navigation](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_KONSTELLATION.md)

[Home](Home) · [Pathos reference](Kristal-Pathologie) · [Konstellation workspace](Konstellation-Workspace)
