# Safety and governance

> **December 7, 2026 update:** Klinik now includes opt-in private Pathos candidate read and documentary workshop paths in addition to the six-condition fictional overlay. None is clinical authorization. See [Pathos Private Evidence Workshop](Pathos-Private-Evidence-Workshop). Dated evidence below retains its original scope.

Klinik is an engineering prototype, not a clinically validated or authorized medical device. Software correctness, test counts, schema compliance and delivery integrity do not establish clinical performance or regulatory approval.

## Current safety boundaries

- Only synthetic pathology packages are accepted by the new core.
- The demonstration endpoint is restricted to local-demo development/test configuration and provides no clinical diagnosis.
- Missing evidence does not imply a negative result.
- Numerical saturation cannot be interpreted as formal impossibility.
- Display thresholds do not change evidence or probability; they are not validated clinical rule-out thresholds.
- Critical and unquantified conditions remain visible; this is a visualization safeguard, not a validated surveillance protocol.
- Failed requests do not leave a stale projection presented as current.
- No durable patient overlay or clinical audit is provided by the demonstration.

## Before clinical deployment

Separate qualification must cover clinical evidence and contextual rules, population-specific priors, calibration, dependent observations and coexistence of conditions, coverage gaps, clinically justified thresholds, human review, privacy, security, reliability and applicable regulatory requirements. These are unresolved work items, not implemented clinical guarantees.

The legacy reference implementation includes engineering access-control and persistence mechanisms; those do not automatically establish that the future pathology workflow meets privacy or clinical safety requirements.

## Public release and provenance

Keep patient data and credentials out of the public repository and wiki. Confirm the rights for the reused Konstellation layout module and any future external pathology data. Preserve evidence provenance and distinguish synthetic examples from real clinical content. Do not claim an open-source license unless the repository owner has selected one and cleared the relevant rights.

The English Edition retains untranslated historical specifications and some inherited labels. Use `docs/LOCALIZATION.md` for the translation scope; this wiki does not replace those specifications.

Source: `docs/KLINIK.md`, `docs/FINAL_SYSTEM_ENGINEERING_BOUNDARY.md`, `docs/CONSTELLATION_PARCOURS.md`, `docs/LOCALIZATION.md`.

[Home](Home) · [Roadmap](Roadmap)
