# Klinik

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The December delivery checker compares standalone and embedded frontends and ships a read-only pinned-SBOM integrity check; qualification remains bounded.
>
> **Version/scope: ** 2.9.1rc1 (engineering candidate, not clinical authorization). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **Current engineering candidate: 2.9.1rc1** (local source snapshot, 20 December 2026). Klinik is the single active clinical-application codebase; Pathos owns medical reference knowledge. **This is a qualification candidate, not a released or clinically authorized product.**

Klinik is a modular semantic and operational system for progressively reducing uncertainty, exploring documented knowledge, supporting explainable reasoning and coordinating the work that follows an observation. It is designed to keep reference facts, private observations, formal reasoning, resource planning and human decisions separate.

The autonomous engineering profile can operate locally with fictional input, without an Internet connection, a remote AI service, a paid provider, a subscription or a mandatory kOA host. Optional reference stores and partner interfaces have explicit boundaries. The software does not require a patient's name to explore general knowledge or run fictional demonstrations. Real health information remains sensitive even when a name is absent; no real patient data is permitted in these demonstrations.

## What is already present

| Capability | Current source scope |
| --- | --- |
| Cumulative reasoning | A pure local projection engine, six fictional conditions, explicit exclusions and uncertainty, reversible observations and Konstellation visualization. |
| Private Pathos evidence | Opt-in, pinned, read-only candidate evidence and documentary navigation. No diagnosis, posterior or formal clinical exclusion. |
| Semantic Studio and corpus bridges | Read-only reference search and projection; source attribution, candidate review, synthetic native read-view and local engineering release lifecycle. Five medical corpus bridges have documented builds. |
| Operational workflow | Retained episode and intake interfaces, simulated investigation comparison, explicit orders, task receipts, results, corrections, decisions and verified outcomes. |
| Local presentation | Klinik interface, Konstellation and consolidated Studio styling; bounded data, local assets and engineering-only defaults. |

The reference index covers five sources (CIM-11, DPD, HPO, Orphadata and RxNorm) with **6,971,724 indexed source rows and 1,526,958 projected occurrences**. These are documentary engineering counts, not distinct medical facts or clinical performance. Sources, private Pathos evidence and the fictional decision corpus are different data lanes.

## Current qualification

The previous Windows candidate campaign reported 180 Python tests without failure, 88.1526% global coverage and an independent LevelUpDiag verdict of 15 PASS / 5 WARN / 3 FAIL. The 90% coverage threshold was not met. Version 2.9.1rc1 adds 25 tests and targeted corrections; 205 Python tests and six JavaScript tests are the **expected inventory**, not a result of a newly completed campaign.

See [Release and qualification](Release-and-Qualification) for the precise evidence, remaining blockers and references.

## Start here

- [Getting started](Getting-Started) — isolated autonomous demo and optional inputs.
- [Architecture](Architecture) — ownership, data lanes and source boundaries.
- [Diagnostic pruning](Diagnostic-Pruning) and [Cumulative overlay](Cumulative-Overlay) — the synthetic reasoning semantics.
- [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop) — documentary exploration.
- [Studio and semantic reference data](Studio-and-Reference-Data) — governed local knowledge operations.
- [Medical corpus bridges](Medical-Corpus-Bridges) — corpus inventory, provenance and native build observations.
- [Konstellation workspace](Konstellation-Workspace) — visual navigation and evidence.
- [API and data contracts](API-and-Data-Contracts), [Development and testing](Development-and-Testing).
- [Consolidation and ownership](Consolidation-and-Ownership), [Safety and governance](Safety-and-Governance), [Roadmap](Roadmap).

## Source authority

The application package is `klinik` at version `2.9.1rc1`; business API contract version `0.2.0` is unchanged. Technical identifiers use Klinik; independently verify external artifacts and data compatibility.

This wiki reflects the supplied local application snapshot, not a verified remote commit. It distinguishes source-observed code, historical tests and target design. No application tests were rerun and no software, references or clinical data were modified by this review.
