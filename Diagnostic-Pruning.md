# Diagnostic pruning

> **Scope at 2.9.1rc1:** the original synthetic pruning core has been retained. The private Pathos workshop and Studio reference lanes are separate consumers; neither supplies clinical priors, likelihoods or exclusions to this core. No phase of the consolidation establishes clinical validation.

## Principle

The intended architecture reduces the space of hypotheses by evaluating a cumulative overlay against a common pathology universe. The current engine implements this concept on a synthetic fixture; no real disease-specific exclusions or probability estimates are supplied.

## Four distinct outcomes

| Status | Meaning in the current engine |
| --- | --- |
| `formally_excluded` | At least one active observation matches an explicit formal exclusion rule; probability is set to zero by the model. |
| `below_threshold` | A quantified probability is strictly below the selected display threshold. |
| `retained` | A quantified probability meets or exceeds the threshold. |
| `unquantified` | A prior, applicable rule or dependency model is missing; no numerical probability is reported. |

An explicit formal exclusion is a logical statement within the reference model, not a claim that any real test is infallible. Branches are formally excluded only if all their packaged members are formally excluded. Taxonomic ancestry alone never implies an exclusion. Critical conditions can remain visible even when excluded or below the threshold; visibility and status are separate.

## Probabilistic updating

For a condition with a prior probability `p` and applicable likelihood ratios `LR_i`, the synthetic model computes:

```text
prior_odds     = p / (1 - p)
posterior_odds = prior_odds × product(LR_i)
posterior_p    = posterior_odds / (1 + posterior_odds)
```

The implementation accumulates log-odds and bounds numerical saturation away from exact zero and one. A statistical result never becomes a formal exclusion merely through floating-point rounding. Likelihood ratios must be positive and finite; priors must be strictly between zero and one or missing.

### Fictional calculation

A prior of 10% and two independent likelihood ratios of 3 and 4 give posterior odds of 4/3, or approximately 57.14%. This illustrates the calculation only; the values are not clinical estimates.

The fixture declares dependency groups. When multiple active features belong to a single group, likelihood-ratio evidence from that group is not multiplied; if no formal exclusion applies, the affected hypothesis becomes unquantified. The engine does not implement a joint probability model or real-world calibration.

## Thresholds are not diagnostic certainty

A 1% display threshold is not 99% test sensitivity, a 99% coverage guarantee, or a clinical rule-out criterion. Probabilities are marginal per condition and need not sum to 100%, because conditions may coexist. Do not renormalize them as a mutually exclusive list.

The future clinical design must use contextual evidence, validated exclusion rules, calibration, comorbidity models and coverage-gap assessment. Real calibrated preliminary diagnosis, clinical abstention and the next-best investigation remain qualification targets. The separate synthetic episode workflow can compare fictional investigations, but no real medical protocol or exam selection is thereby authorized.

Source: `backend/medikristal/pathology_overlay.py`, `docs/KLINIK.md`.

[Home](Home) · [Cumulative overlay](Cumulative-Overlay) · [Release and qualification](Release-and-Qualification)

## Historical owner design reference — snapshot of 7 December 2026

Engineering design; not clinical advice or a validated diagnostic instrument.

### Séparer recherche d'hypothèses et calcul

La recherche d'hypothèses utilise des relations médicales, règles d'entrée ou modèles de retrieval. Elle produit des candidats et raisons. Elle ne produit pas de pourcentages. Le calcul probabiliste nécessite un modèle distinct, applicable à la population et aux entrées du cas. L'absence d'un modèle n'empêche pas de montrer une relation sourcée, mais impose `not_estimable`.

Types de sorties : `probability`, `score`, `qualitative`. Afficher un score avec unité `%` est interdit. Une probabilité déclare l'événement cible (maladie présente maintenant, événement futur, etc.), horizon, modèle, population et calibration. Un ensemble d'hypothèses non exclusives ne somme pas nécessairement à 1. Le modèle doit déclarer `mutually_exclusive` ou `multi_label`; ne pas forcer une normalisation sur une liste incomplète.

### Types de modèle autorisables

Régression/statistique validée, réseau bayésien, modèle de vraisemblance, règle prédictive publiée, modèle ML calibré et autres adaptateurs qualifiés. Un LLM n'est pas accepté comme oracle de probabilités. Il peut proposer extraction ou hypothèses non exécutoires, marquées comme telles. L'entraînement et le réentraînement sont hors runtime clinique ; ils produisent des candidats révisables.

Source du dépôt : `docs/07-inference.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
