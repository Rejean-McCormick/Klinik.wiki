# Source review — 23 December 2026

**Klinik — 2.9.1rc1 (engineering candidate, not clinical authorization)**

The December delivery checker compares standalone and embedded frontends and ships a read-only pinned-SBOM integrity check; qualification remains bounded.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- The source package checker verifies shipped hashes, pinned lock/SBOM and equality of frontend/ and backend/klinik/_assets/frontend/ inventories. Links/junctions and missing mirrors are reported.
- It does not import the application, access a database or network, generate output or perform medical validation. Source integrity is not clinical correctness.
- Klinik is the active clinical-application codebase; Pathos holds medical reference knowledge. The application’s delivery plan distinguishes persisted engineering increments from synthetic fixtures and real clinical data.
- No clinical deployment, patient-data admission or integration qualification is established by this wiki update.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `backend/pyproject.toml` | `5384af614b06f6ec28c1d7a5dff48689d157af3e948fa87b01e72ae3bd0c8ac6` |
| `docs/19-delivery.md` | `2f7c1682fc3cb7f7cb5ac8edea11ef4fc2abd63bf5dab32eb6428c7a24df6968` |
| `tools/check_delivery_integrity.py` | `8ae44fcc2c3cdea87956a57cae6cb3ab1e3a4f4b53f0f48c77716e15a60050a7` |
| `backend/klinik/api.py` | `4390b6c3eb6639ffa6d7d2950e18df84988ab1e2c19dfcc075e5ff0a7a42159a` |

## Wiki navigation

- [Home](Home)
- [Development and Testing](Development-and-Testing)
- [Release and Qualification](Release-and-Qualification)
- [Safety and Governance](Safety-and-Governance)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
