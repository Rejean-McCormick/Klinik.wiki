# Development and testing

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The source package checker verifies shipped hashes, pinned lock/SBOM and equality of frontend/ and backend/klinik/_assets/frontend/ inventories. Links/junctions and missing mirrors are reported. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Current candidate:** 2.9.1rc1. Engineering tests only; no clinical qualification. The exact code revision, input hashes, dependency environment, execution date, scope and verdict belong together. See [Release and qualification](Release-and-Qualification).

## Follow the repository's owning documents

Start with the pinned [AGENTS.md](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/AGENTS.md), the relevant owning architecture/contract chapters and [consolidation decision](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/CONSOLIDATION.md). Use a separate checkout and synthetic test store. Never run test commands against installed case databases or live reference artifacts.

The current application package uses Python >=3.12. The reported candidate pins build tools (setuptools 80.9.0, wheel 0.45.1) and uses the delivered `backend/requirements.lock`. Use the exact test dependencies specified for the accepted test environment. The historical reconstructed lock noted in earlier wiki pages is provenance, not a substitute for the current lock or installed-dependency verification.

## Useful targeted checks

From the isolated source candidate root, using the declared compatible environment:

```bash
python tools/check_delivery_integrity.py
python tools/check_consolidation_core.py
```

The integrity check is read-only. Do not regenerate artifacts during an independent acceptance run just to remove a mismatch.

For the synthetic overlay (POSIX; set the equivalent environment variable in PowerShell):

```bash
PYTHONPATH=backend python -m pytest -q tests/test_pathology_overlay.py
node --check frontend/pathology-demo.js
node --check frontend/konstellation-layout.mjs
```

For the retained documentary visual renderer:

```bash
node --test tests/test_pathos_visual_projection.mjs
```

Pathos tests must use approved pinned release roots and optional actual Framework/Integration Pack tools where required. Missing roots may produce skips or blocked checks; those are not success. See [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop).

For the owner's isolated consolidation qualification, use the source-defined `tools/qualify_consolidation.py` with explicit paths to the installed baseline (read-only inspection), medical root, index, projection, bridge root, native workspace, Pathos root, Framework, Pack and a new output directory. Review the [actual script](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/tools/qualify_consolidation.py) before use. It isolates inherited database and deployment flags, records input checks, actual test counts (including skips), local JavaScript tests and qualification state. Its engineering verdict never authorizes clinical use or retirement. Independent LevelUpDiag, the full Windows campaign, exact package build/installation and coverage measurement remain necessary.

The source manifest, generated documentation, SBOM and wheel contain coupled artifacts. For deliberate source changes only, follow owner generation procedures; verify the final immutable delivery separately. Preserve route/contracts, permission/revision semantics and test evidence.

## Current versus historical results

| Evidence | Recorded scope |
| --- | --- |
| Previous consolidated Windows run | 180 tests executed without failure; global coverage 88.1526%, API 86.5025%. LevelUpDiag 1.4.0 recorded 15 PASS / 5 WARN / 3 FAIL. Global coverage minimum 90% not met. |
| Current 2.9.1rc1 | Adds 25 Python tests; expected 205 tests and six JavaScript tests. Current measured coverage and complete independent qualification are not established by this documentation review. |
| Historical cumulative optimization | 111 Python tests, 218 documentary checks, 256 fixture state/threshold combinations in one test. Historical browser and Docker/PostgreSQL gaps. |
| Historical corpus bridge lot | 132 Python tests and six HTTP observations in the 2.9 engineering campaign; not a test of the consolidated release. |

The underlying report from the owner and repository documents are not a test run performed for this wiki.

### Historical core-only benchmark

Synthetic local benchmark: Python 3.13.5, 20,000 cloned fictional conditions, 1,000 branches, two active observations, five repetitions.

| Implementation | Median projection time |
| --- | ---: |
| Earlier Klinik | 989.32 ms |
| Compiled core | 179.31 ms |
| Improvement | 5.52× / 81.9% reduction |

The measurement excludes compilation, network, database and browser rendering. It is not a benchmark on actual disease data or the new consolidated system. The original optimization reduced branch aggregation from a repeated scan to a single pass plus branch sorting; ranking and per-condition evaluation remain separate costs.

## Evidence to record for any new campaign

- Exact candidate revision and complete delivered source hashes; dependency lock, SBOM and wheel identity.
- Host and versions, filtered configuration, declared synthetic fixtures, optional source hashes and exact receipts.
- Actual commands, test counts, skips, failing/blocked outcomes, coverage by module with uncovered lines, expected and observed behavior.
- Explicit distinction between local SQLite, installed Windows, browser, PostgreSQL concurrency/recovery, Docker, rights/clinical evidence and partner qualification.
- Keep failed or missing evidence visible. Do not lower the coverage gate, invent a test, or make clinical claims from a software PASS.

Sources: [qualification correction](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/QUALIFICATION_2_9_1.md) · [historical optimization scope](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/KLINIK_OPTIMISATION.md) · [previous software validation](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/APP_VALIDATION.md)

[Home](Home) · [Release and qualification](Release-and-Qualification) · [Safety and governance](Safety-and-Governance)

For current namespace qualification, provide independent current-namespace artifacts and exact digests. In the supplied source snapshot, `tools/qualify_consolidation.py` reads `a.native_receipt_sha256` but does not register the corresponding argument; qualification is blocked until the owner corrects that CLI declaration. The documentation update is not a successful qualification.
