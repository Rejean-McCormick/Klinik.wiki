# Release and qualification

**Documentation review: 19 December 2026. Current source: Klinik 2.9.1rc1, commit [9af4b7c](https://github.com/Rejean-McCormick/Klinik/commit/9af4b7cb22976651043b9ddfc995663341147e2a), dated 18 December 2026.** The package is a release *candidate* for engineering qualification; it is not an installation release or authorization for clinical use.

## Qualification history

| Generation / dated observation | Scope | Reported evidence |
| --- | --- | --- |
| Historical Klinik 2.4 | Fictional cumulative overlay and optimization | 111 Python tests and 218 documentary checks reported; the 20,000-cloned-condition projection benchmark reported 989.32 ms to 179.31 ms (5.52×). Not a current run. |
| Historical MediKristal 2.6–2.9 | Progressive semantic Studio, synthetic native reader and corpus bridges | Historical campaigns reported 112, 120, 127 and 132 Python tests respectively. Each result belongs to its own snapshot. |
| Consolidation 2.9.0rc1, preparation observation 17 Dec | Retained Klinik baseline and transferred engineering code; no full merged application run in the packaging environment | 533 baseline hash matches; 5 core checks, 3 episode constellation, 11 private Pathos adapter tests (2 skipped for missing tools), 6 JS tests passed; documentary and source integrity checks recorded. |
| Consolidated predecessor, owner Windows campaign 17 Dec local time | LevelUpDiag 1.4.0, run `20261218T013137Z-303c8d11` | **180 application tests without failure; global coverage 88.1526%, API 86.5025%; 15 PASS, 5 WARN, 3 FAIL.** 56 sources reconciled, five bridges and 4,693 historical archive files checked. Global minimum 90% not reached. |
| 2.9.1rc1, current source | Corrective candidate; new independent campaign required | **205 Python tests expected (180 + 25), six JS tests expected.** Inventory, not pass counts. No current coverage or independent PASS is asserted. |

The predecessor's Windows result supersedes neither historical artifact provenance nor the need to remeasure the current revision. Do not add counts from separate campaigns to invent a consolidated total.

## What 2.9.1rc1 changes

- Explicit UTF-8/LF and consistent POSIX-path ordering for reproducible generated documentation, manifest and SBOM. Independent validation must not rewrite delivered artifacts.
- Pinned setuptools/wheel build and separate build area; the installed wheel must include `episode_pathway.json` and its required Python and JSON assets.
- Historical archive verification derives missing entry counts only from original ZIPs whose size and SHA-256 match the recorded evidence. Missing originals remain a qualification failure (MK50).
- SQLite fixture engines and connections are explicitly disposed/closed for Windows.
- Adds positive and negative tests for engineering boundaries, fictional intake, knowledge, security, import, integrity, budget and reconciliation. The 90% global coverage requirement has not been lowered or waived.
- Non-destructive local search for Hospital Ops data locations; a found directory does not establish ownership or migration.

No change to the legacy business contract 0.2.0, business schema, database migration or publication is claimed. `backend/pyproject.toml` identifies the engineering package as 2.9.1rc1. Studio's exposed OpenAPI still identifies its 2.9.0 schema surface; these version numbers refer to different objects.

## Acceptance gates

1. Verify the complete source delivery, exact dependency lock, SBOM, generated contracts and package contents.
2. Re-run the owner-provided isolated software qualification and independent LevelUpDiag profile against the exact candidate, including the original source ZIPs, bridge receipts, pinned native fixture, full Python and JavaScript suites, and independent coverage measurement.
3. Preserve all FAIL, WARN, BLOCKED, skipped and not-run states. Review uncovered lines and the actual release threshold; a missing environment cannot become a success.
4. Exercise Windows installation, the installed wheel, browser interactions, PostgreSQL concurrency/recovery and Docker deployment in their intended profiles.
5. Separately assess licensing, privacy, security, authorized identity mapping, scientific evidence, clinical model/protocol qualification and applicable regulatory requirements. Engineering acceptance alone is never clinical admission.
6. Meet the [consolidation and retirement gates](Consolidation-and-Ownership) before any legacy retirement. No deletion or relocation is implicit in this candidate.

This wiki review is based on source and recorded evidence, **not a new test execution**.

## Pinned source evidence

- [Qualification 2.9.1rc1](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/QUALIFICATION_2_9_1.md)
- [Previous consolidation observation](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/consolidation-engineering-observation.json)
- [Consolidation decision](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/CONSOLIDATION.md)
- [Historical evidence register](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/ETAT_QUALIFICATION.md)
- [Package metadata](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/backend/pyproject.toml)

[Home](Home) · [Development and testing](Development-and-Testing) · [Safety and governance](Safety-and-Governance)
