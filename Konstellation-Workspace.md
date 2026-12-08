# Konstellation workspace

> **December 7, 2026 update:** Klinik now includes opt-in private Pathos candidate read and documentary workshop paths in addition to the six-condition fictional overlay. None is clinical authorization. See [Pathos Private Evidence Workshop](Pathos-Private-Evidence-Workshop). Dated evidence below retains its original scope.

The primary local demonstration at `/pathology-demo` places observations and explanations around a stable orbital projection. The intention is to make progressive pruning visible without losing the context of withdrawn possibilities.

## Interaction

1. Set fictional observation A or B, or the correlated repeat observation.
2. Wait for the current projection to be returned; previous results are hidden while recalculating.
3. Inspect node statuses, branch filters and condition explanations.
4. Adjust the probability threshold independently of the observations.
5. Undo or redo an observation revision to compare states, or reset the demonstration.

Positions are ordered by identifier. Visibility affects emphasis, and formally excluded nodes are marked with a cross. Critical and unquantified conditions remain identifiable. The detailed list supports filtering by status and branch. The prototype is a six-condition SVG view, not a scalable renderer for a complete pathology corpus.

## Failure behavior

The frontend aborts the previous request, applies a five-second client timeout, rejects unexpected scope and ignores responses from superseded revisions. An unavailable projection is hidden; observations are retained and retry is offered. This does not guarantee cancellation of server computation.

## Reused engine

`frontend/konstellation-layout.mjs` is the original orbital layout module from Konstellation 1.0.0-rc.2, as supplied in `znapshot_Konstellation_12012056.zip`. It provides `layoutConstellation` and `splitLabel` without a Konstellation server or Svelte dependency.

The source documentation records the SHA-256 digest as `de5b91bb77a97c5d94befa9889a84225c87b300cc5058b6ccc4b730c952e6d54`. The licensing decision for this reuse was not supplied; confirm it before external distribution.

The legacy episode constellation is distinct: it shows reachable outcomes in fictional rule-based workflows, not disease probabilities. Interactive browser rendering has not been qualified in the delivered snapshot.

Source: `docs/CONSTELLATION_PARCOURS.md`, `docs/KLINIK_OPTIMISATION.md`, `frontend/pathology-demo.js`.

[Home](Home) · [Development and Testing](Development-and-Testing)
