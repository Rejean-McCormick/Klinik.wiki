# Diagnostic pruning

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

The future clinical design must use contextual evidence, validated exclusion rules, calibration, comorbidity models and coverage-gap assessment. A ranked preliminary diagnosis and the next best investigation are roadmap items, not validated outputs of this prototype.

Source: `backend/medikristal/pathology_overlay.py`, `docs/KLINIK.md`.

[Home](Home) · [Cumulative Overlay](Cumulative-Overlay)
