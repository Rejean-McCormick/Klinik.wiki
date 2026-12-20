# Medical corpus bridges

Klinik can consume existing, pinned reference data and native candidate bridge receipts in read-only mode. The corpus tool inherited from 2.9 prepares source-specific candidates using the existing Kristal assembly (`medi-connaissances`, ARK-15), not a new clinical identity authority. The 2.9.1rc1 consolidated candidate reuses existing outputs; do not rebuild or overwrite them just to start Klinik.

## Recorded inventory and projection

| Source | Indexed source rows | Projected occurrences | Contextualized identities |
| --- | ---: | ---: | ---: |
| CIM-11 (ICD-11) | 74,248 | 73,935 | 42,939 |
| DPD (Drug Product Database) | 354,638 | 354,638 | 120,922 |
| HPO | 307,133 | 311,087 | 33,362 |
| Orphadata | 8,714 | 233,328 | 13,115 |
| RxNorm | 6,226,991 | 553,970 | 82,773 |
| **Total** | **6,971,724** | **1,526,958** | **293,111** |

These are documented engineering counts of an exact observed index and derived projection. Occurrences can repeat a relationship, and the identities are contextualized in source namespaces, not globally deduplicated medical concepts. The total is not the number of diseases, unique facts, clinically validated assertions or independent studies.

Each indexed source row has a recorded disposition:

| Disposition | Rows |
| --- | ---: |
| Represented by projected occurrences | 1,297,797 |
| Source attributes | 3,384,661 |
| Lexical records | 247,388 |
| Terms without projected relation | 906 |
| Source relations outside projection profile | 2,040,972 |
| **Total** | **6,971,724** |

The original source semantics remain intact, including HPO negation/aspects, Orpha frequency text, DPD historical statuses and RxNorm relation direction and suppression markers. Missing or unprojected material is not absent clinical evidence. Other documented source families may be unavailable, not located in scanned roots or have no implemented import profile; their status is explicit. No claim of complete medical coverage or automatic ingestion of new editions is made.

## Native candidate build chain

1. Inventory explicitly supplied local source roots and exact files; compare sizes and hashes, distinguish duplicate copies and editions, and preserve the source index read-only.
2. Verify the index and projection; account for individual source rows without inventing relations.
3. Form five independent candidate namespaces identified by source family and pinned index. A matching code, lexical label or provisional KQ/KP identity is not an approved equivalence.
4. Register six artifacts for each candidate: identity registry, semantic graph, dictionary catalog, external crosswalk, source identities and source record sets. Source provenance stays available. Candidate crosswalks and lexical catalogs do not grant accepted clinical mappings.
5. The explicit authoring campaign uses pinned Kit, Framework and Integration Pack commands for build and validation. It records per-source receipts and failure states; no automatic publication, activation or admission.

The corpus bridge tooling does not download sources, grant rights or replace the source index. No documentary relation, frequency, candidate graph or corpus count is passed off as a diagnostic model.

## Evidence phases

Historical 2.9 engineering observation: 11 indexed files, four raw files verified in the preparation environment, five fixture native builds verified using pinned tools; full native campaign incomplete at that observation.

**Owner-reported Windows observation, 17 December 2026:** the later status reports `native_builds_complete`, all five bridges `native_build_verified`, and all 11 raw artifacts verified. This is the owner's recorded campaign, not a new independent check by this wiki. No admission or publication. The previous consolidated LevelUpDiag run reconciled five bridges and the 56-source inventory, with its own independent FAIL/WARN/PASS verdict. The current 2.9.1rc1 campaign must recheck exact receipts against the current namespace; older receipt bytes are not evidence of newly generated artifacts.

## Using existing data

The current autonomous launcher accepts optional `--index`, `--projection` and `--corpus-bridge-root` inputs for existing, verified artifacts. See [Getting started](Getting-Started). Studio exposes read-only bridge status and source identity attribution. The initial source and existing output directories stay immutable.

The source command for a **separate engineering preparation campaign**, after owner approval and verification of exact tool paths, is:

```text
python scripts/bridge_medical_corpora.py --index INDEX --projection PROJECTION --sha256 HASH --data-root CORPUS --output SORTIE --author --kit KIT --framework FRAMEWORK --pack PACK
```

Use `--inventory-only` to inventory without preparing graphs. Omit `--author` for preparation without native build. Use an isolated output and allow for significant storage and runtime. This is not needed simply to consume the five existing receipts, and it does not certify a candidate. Never overwrite a live reference release or remove an active campaign lock.

## Pinned references

- [2.9 corpus bridge contract and observed counts](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/README_2.9.md)
- [Earlier campaign evidence](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/preuves-2.9/campaign-observation.json)
- [Owner-reported Windows status](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/preuves-2.9/windows-campaign-status.json)
- [Historical qualification register](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/ETAT_QUALIFICATION.md)

[Home](Home) · [Studio and semantic reference data](Studio-and-Reference-Data) · [Release and qualification](Release-and-Qualification)
