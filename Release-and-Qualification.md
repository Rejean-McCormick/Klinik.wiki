# Release and qualification

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** It does not import the application, access a database or network, generate output or perform medical validation. Source integrity is not clinical correctness. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Current local source snapshot: Klinik 2.9.1rc1, 20 December 2026.** Engineering qualification is pending for this corrected checkout. No prior test count is a current pass or clinical authorization.

## What 2.9.1rc1 changes

- Explicit UTF-8/LF and consistent POSIX-path ordering for reproducible generated documentation, manifest and SBOM. Independent validation must not rewrite delivered artifacts.
- Pinned setuptools/wheel build and separate build area; the installed wheel must include `episode_pathway.json` and its required Python and JSON assets.
- Verify the current source manifest and independently generated native artifacts; do not repurpose prior receipt fingerprints.
- SQLite fixture engines and connections are explicitly disposed/closed for Windows.
- Adds positive and negative tests for engineering boundaries, fictional intake, knowledge, security, import, integrity, budget and reconciliation. The 90% global coverage requirement has not been lowered or waived.
- Non-destructive local search for Hospital Ops data locations; a found directory does not establish ownership or migration.

The business API version 0.2.0 remains; technical schema identifiers use Klinik. No database migration, publication or clinical admission is claimed. `backend/pyproject.toml` identifies the engineering package as 2.9.1rc1. Studio's exposed OpenAPI still identifies its 2.9.0 schema surface; these version numbers refer to different objects.

## Acceptance gates

1. Verify the complete source delivery, exact dependency lock, SBOM, generated contracts and package contents.
2. Re-run the owner-provided isolated software qualification and independent LevelUpDiag profile against the exact candidate, including verified current bridge receipts, independently generated pinned native fixture, full Python and JavaScript suites, and independent coverage measurement.
3. Preserve all FAIL, WARN, BLOCKED, skipped and not-run states. Review uncovered lines and the actual release threshold; a missing environment cannot become a success.
4. Exercise Windows installation, the installed wheel, browser interactions, PostgreSQL concurrency/recovery and Docker deployment in their intended profiles.
5. Separately assess licensing, privacy, security, authorized identity mapping, scientific evidence, clinical model/protocol qualification and applicable regulatory requirements. Engineering acceptance alone is never clinical admission.
6. Review the [current ownership boundaries](Consolidation-and-Ownership).

This wiki review is based on source and recorded evidence, **not a new test execution**.

## Current source references

Local Klinik files: `docs/QUALIFICATION_2_9_1.md`, `docs/CONSOLIDATION.md`, `backend/pyproject.toml`.

[Home](Home) · [Development and testing](Development-and-Testing) · [Safety and governance](Safety-and-Governance)
