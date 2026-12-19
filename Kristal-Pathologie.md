# Pathos (formerly Kristal Pathologie)

**Name and ownership:** Pathos is the external medical knowledge reference intended for the public Kristal collection. Its historical name is Kristal Pathologie (`pathologie`). It is not a Klinik subproject, a private patient database or a clinical decision engine. The available Pathos Staging 01 and Medical 02 candidate releases are private, owner-controlled and read-only. The public Pathos release is not enabled.

## Boundaries

| Reference side | Klinik side |
| --- | --- |
| Source facts, relations, evidence and provenance | Observations, corrections, projection and decision review |
| Source keys and candidate semantic identities | Explicit reference release pins and interpretation |
| Owner-controlled immutable release | Tenant/case authorization and private work |
| Rights, approved mappings and publication decisions | No direct writes to reference files or canon |

Two independent read ports are documented: the medical SQLite candidate evidence adapter and the pinned Kristal Integration Pack v11 derived view. They are different representations; the Medical 02 evidence store is not the Pack read-view. Neither admits candidate identities or writes to the reference. The workshop host supplies explicit access controls.

Staging 01 is reported to contain 44,749 candidate entities and 88,728 candidate assertions; Medical 02 has 403,315 indexed source annotations. These are counts for the cited private candidate releases, not unique diseases, independently verified clinical facts or a full medical universe.

## Preserve identity and meaning

- Framework logical identity is `(namespace_id, id)`. Only accepted `exactMatch` external mappings authorize alignment in the applicable profile. Do not merge matching numbers, QID proposals, lexical variants, `candidate` or `closeMatch`.
- Source group polarity, frequency, modifiers and citations remain visible. Missing evidence, explicit negative annotations and reported zero do not constitute clinical exclusions.
- Language is representation, not identity. Preserve source text, locale, preferred/variant/fallback/missing status, provenance and rights. The private rehearsal English labels do not form an approved multilingual terminology.
- Distinguish the five source-specific [medical corpus bridges](Medical-Corpus-Bridges) in Studio from Pathos private reference releases and from the synthetic native fixture. Do not merge overlapping records into independent proofs or create another canon.

## Current paths and remaining integration

- The six-condition pathology overlay uses only the bundled synthetic package. It rejects non-synthetic scope; it does not directly load Pathos real medical annotations into its probability model.
- The separate [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop) reads the candidate evidence via explicit opt-in. It performs reversible documentary selection, not clinical reasoning.
- Studio supports a separate native synthetic workspace and source-specific bridge status; those do not activate Pathos or authorize a clinical reference release.

The future public-reference consumer must be based on owner-approved release/version and digest, mapping authority, license/redistribution permission, validated evidence, clinical coverage and approved host authorization. Native admitted reference integration, real clinical likelihoods and exclusions, and durable case binding remain subject to their own qualification. Do not treat missing knowledge as negative evidence.

Pinned source: [Pathos integration](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_INTEGRATION.md) · [original Klinik architecture](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/KLINIK.md)

[Home](Home) · [Architecture](Architecture) · [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop)
