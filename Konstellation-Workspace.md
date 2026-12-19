# Konstellation workspace

Klinik retains Konstellation as the visual engine; it is not a clinical inference or data ownership component. The 2.9.1rc1 consolidated candidate preserves the original fictional constellation and the separately gated Pathos documentary renderer. The Studio uses its own consolidated presentation. See [Architecture](Architecture).

## 1. Fictional cumulative workspace

The local `/pathology-demo` displays six fictional conditions in stable orbital positions, with observation controls and explanations:

1. Set observation A, B or the synthetic correlated repeat to an explicit state.
2. Wait for the current projection; older results are hidden while recalculating.
3. Inspect node statuses, branch filters, formal rules and unknown states.
4. Change the threshold independently of the evidence.
5. Undo/redo a revision or reset to unknown observations.

Positions are ordered by identifier; visibility affects emphasis. Critical and unquantified conditions remain identifiable, and formal exclusions are explicitly marked. Threshold is a display filter, not diagnostic certainty. The six-condition view does not establish scalability for all pathology references.

The frontend aborts a previous request, uses a five-second client timeout and ignores superseded or wrong-scope responses. When invalid or unavailable, it hides the projection and retains observations for retry; this does not guarantee server-side cancellation.

## 2. Documentary Pathos workspace

The opt-in [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop) retains the local orbital engine and native Konstellation comparison, multi-scale grouping and trace views. One bounded documentary response and shared selection drive the views.

The original integration rehearsal used the supplied Konstellation 1.0.0-rc.2 Svelte components and pinned Svelte 5.57.1 compiler/runtime. `kv-projection.mjs` transforms documentary responses into local renderer input, not a qualified generic NavigationProjection 1.0 contract. No fabricated source assertion ID is assigned to missing or aggregate cells; traces originate from explicit source records only.

The later source-classification navigation supports root selection, occurrence-parent drill-down, breadcrumbs and bounded branch/detail pages. It preserves set-based counts and overlapping memberships; a family narrows the presentation, not the global retained universe. The comparison matrix shows source polarity, mixed and missing evidence, not diagnostic probabilities. The visual page is a selection of source keys, not a disease ranking, and all retained entries remain searchable.

No Konstellation server, remote asset fetch or runtime npm installation is required for the supplied local renderer rehearsal. Owner licensing, release-grade bundle, full browser interactions, generic navigation contracts and Koreograph replay remain separately qualified work.

## 3. Episode constellation and Studio

The legacy episode constellation shows reachable outcomes in fictional rule-based workflows; it is not a pathology probability chart. Studio is the governed knowledge/engineering surface described in [Studio and semantic reference data](Studio-and-Reference-Data). The candidate inherits Studio Facet styling, not a replacement of the Konstellation renderer or legacy Klinik interfaces. Browser review for the exact consolidated candidate remains pending.

## Provenance and verification

The historical original orbital layout file `frontend/konstellation-layout.mjs` is derived from the supplied Konstellation source. The original integration recorded its hash and provenance; see the pinned documents below. Do not infer a license or clinical qualification from code reuse. Independent qualification should exercise the existing JS renderer tests and Pathos visual assets/endpoint tests on approved source inputs, then review real browser interactions.

Sources: [Konstellation integration and classification navigation](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_KONSTELLATION.md) · [historical layout provenance](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/CONSTELLATION_PARCOURS.md) · [consolidation decision](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/CONSOLIDATION.md)

[Home](Home) · [Development and testing](Development-and-Testing) · [Diagnostic pruning](Diagnostic-Pruning)
