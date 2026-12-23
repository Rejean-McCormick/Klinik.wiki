# Safety and governance

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Klinik is the active clinical-application codebase; Pathos holds medical reference knowledge. The application’s delivery plan distinguishes persisted engineering increments from synthetic fixtures and real clinical data. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Klinik 2.9.1rc1 is an engineering qualification candidate. **It is not clinically validated, authorized for patient care or a qualified medical device.** No application or software test result establishes clinical efficacy, public publication rights or regulatory approval.

## Data minimization, autonomy and control

The autonomous engineering profile can operate with fictitious observations and local reference artifacts without remote AI, a paid provider or Internet access. A reference search or synthetic projection need not receive a name, patient identifier or clinical record. Keep reference corpora, private individual information and metrics distinct.

Health observations may remain sensitive even without a name; do not describe de-identification as a guarantee of anonymity. No private patient information, free-text notes or credentials should enter the local demo, the Pathos adapter, corpus bridges, public graphs, examples, logs, screenshots or repositories.

The explicit local development host is loopback-only, not production authentication. Private documentary access requires the opt-in gate, owner-controlled immutable inputs and the appropriate review authorization. Actual authenticated tenancy, grants, case restrictions and permissions belong to the host; no review or technical-administrator role creates clinical authority.

## Separate evidence and decisions

| Boundary | Invariant |
| --- | --- |
| Reference input | Validate exact version, rights and source provenance. Candidate identities and lexical matches do not authorize external mapping. |
| Fictional projection | Explicit observations activate only fixture rules. Missing or unassessed is not negative; statistical thresholding is not formal exclusion. Critical and unquantified items remain identifiable; this is not a validated clinical safeguard. |
| Documentary Pathos | All source candidates retained, posteriors null, zero formal exclusions; source evidence is not patient concordance or a likelihood ratio. |
| Studio and bridges | Read-only references and technical review. An accepted candidate dossier, native build or synthetic local lifecycle is not clinical or canonical admission. |
| Operations | Explicitly authorize external mutations, preserve durable state, idempotency and receipts; reconcile ambiguity rather than blindly repeat. A task completed is not a result, and a decision is not a verified outcome. |
| Planning | Costs, availability and delays matter to workflow and resource planning, not to clinical probabilities. A note, preference or generated model cannot grant policy authority. |
| Error / availability | Missing optional input, unavailable adapter or access denial is distinct from true documentary absence. Do not present stale projections as current. |

Synthetic probabilities must never be assigned as real-world disease estimates. An LLM may be an optional candidate content tool in a separately approved workflow; it is not an oracle for clinical probability, authorization, emergency threshold or admission. There is no model-independent substitute for validated clinical evidence.

## Evidence, release and operating gates

The current candidate's independent Windows test and coverage campaign must be repeated. The previous consolidated campaign's 15 PASS / 5 WARN / 3 FAIL and global coverage of 88.1526% do not meet the 90% minimum. The 205 expected Python tests and six JS tests are inventory, not current qualification.

Before patient-facing use, qualify at least:
- Reference rights, approved identity, provenance, population and coverage.
- Clinically validated contextual rules, evidence calibration, combinations and dependencies, coexistence, thresholds, abstention and risk monitoring.
- Appropriate human review and authorized protocols, clinical responsibilities, regulated use and language quality.
- Privacy, access, security, recovery, availability and operational reliability at the actual intended sites.
- Independent software, deployment, scientific and clinical review; no automatic promotion of candidate or generated content.

No publication, admission, clinical permission, real partner connection or migration is implied by the 2.9.1rc1 source. Do not remove legacy data or archives merely because the application is consolidated.

Source: [final-system engineering boundary](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/FINAL_SYSTEM_ENGINEERING_BOUNDARY.md) · [Pathos read boundary](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_INTEGRATION.md) · [qualification corrections](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/QUALIFICATION_2_9_1.md)

[Home](Home) · [Release and qualification](Release-and-Qualification) · [Consolidation and ownership](Consolidation-and-Ownership)
