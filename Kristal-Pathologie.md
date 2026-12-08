# Kristal Pathologie

> **December 7, 2026 update:** Klinik now includes opt-in private Pathos candidate read and documentary workshop paths in addition to the six-condition fictional overlay. None is clinical authorization. See [Pathos Private Evidence Workshop](Pathos-Private-Evidence-Workshop). Dated evidence below retains its original scope.

**Kristal Pathologie** (`pathologie`) is intended to be a reusable knowledge Kristal in the public Kristal collection. It is not a Klinik subproject, private patient database or diagnostic application. Klinik is a prospective read-only consumer. The official French name is retained in the English documentation.

## Responsibility boundary

| Public reference | Private application |
| --- | --- |
| General knowledge about conditions | Observations and corrections for an individual case |
| Stable semantic identifiers and relations | Context-specific inference and projections |
| Release version and provenance | Reference version associated with an evaluation |
| Evidence and licensing metadata | Access controls and private audit requirements |

The right-hand column describes the intended integrated architecture. The current pathology workspace keeps only fictional, transient observations; the durable connection is not implemented.

## Native integration requirements (planned)

- Confirm the actual published Kristal format and supported release contract.
- Verify version, digest, stable identifiers, provenance and redistribution rights.
- Map disease and phenotype identifiers, including relevant ICD, HPO and Orphadata mappings.
- Define the scope, coverage and semantics of exclusion and statistical evidence.
- Reject incompatible releases rather than silently treating missing knowledge as negative evidence.
- Bind evaluations to a specific reference release and document revisions.

These are design requirements, not claims about an existing public repository or its contents. A disease taxonomy alone does not provide validated likelihood ratios or diagnostic exclusion rules.

## Current adapter

`pathology_reference.py` supports only the bundled synthetic format. It rejects references whose `scope` is not `synthetic`. The local example has six fictional conditions; it is not a substitute for Kristal Pathologie. The native adapter, evidence mapping and publication qualification remain unimplemented.

The optional legacy public SQLite index is a distinct reference integration and does not make the new pruning engine clinically operational.

Source: `docs/KLINIK.md`, `docs/KLINIK_OPTIMISATION.md`.

[Home](Home) · [Roadmap](Roadmap)
