# Development and testing

## Local development

Use an isolated virtual environment and the checked-in dependency pins. CI declares Python 3.12 and Node 22. The direct-dependency pin file was reconstructed from the delivered SBOM; it is not evidence of a fully qualified supply chain.

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -r backend/requirements.lock
python -m pip install pytest==9.0.2 httpx==0.28.1
PYTHONPATH=backend:. python -m pytest -q
```

Targeted tests:

```bash
PYTHONPATH=backend:. python -m pytest -q tests/test_pathology_overlay.py
node --check frontend/pathology-demo.js
node --check frontend/konstellation-layout.mjs
python tools/validate_reference.py
python tools/check_delivery_integrity.py
```

When deliberately changing source artifacts, use the repository's documented `make validate` workflow to rebuild contracts, synchronize runtime assets and regenerate the SBOM and manifest. Do not regenerate a manifest merely to hide unexplained integrity failures.

## Recorded engineering evidence

| Check | Latest English Edition documentation |
| --- | --- |
| Python tests | 111 passed locally |
| Documentary checks | 218 passed in optimization delivery |
| Fixture combinations | 256 state/threshold combinations covered within one test |
| JavaScript syntax | Checked in optimization delivery |
| Browser | Navigation blocked by environment policy; interactive validation incomplete |
| Docker/PostgreSQL | Not requalified for the English Edition |

These are recorded source-snapshot results, not a fresh test run performed for this wiki. The CI workflow specifies PostgreSQL migration and episode smoke tests, but the existence of the workflow does not prove a successful remote run.

## Performance

Recorded local Python 3.13.5 benchmark: 20,000 cloned fictional conditions, 1,000 branches, two active observations, five repetitions.

| Implementation | Median projection time |
| --- | ---: |
| Earlier Klinik | 989.32 ms |
| Compiled core | 179.31 ms |
| Improvement | 5.52× / 81.9% less time |

The optimized measurement excludes compilation, network, database and rendering time. It is not a benchmark on real disease data. Aggregation changed from `O(B × N)` to an `O(N)` pass plus `O(B log B)` branch sorting; ranking remains `O(N log N)` and evidence evaluation depends on the number of active observations.

```bash
PYTHONPATH=backend python scripts/demo/benchmark_pathology.py
```

## Contribution checklist

- Add synthetic tests for changes to pruning semantics or edge cases.
- Preserve contract identifiers and distinguish fixture labels from data keys.
- Test invalid inputs, missing priors, correlated evidence and corrections.
- Synchronize packaged assets when changing frontend source.
- Document changed assumptions, measured performance and known blockers.
- Keep real clinical evidence and data outside unqualified demonstration fixtures.

Source: `AGENTS.md`, `.github/workflows/ci.yml`, `docs/KLINIK_OPTIMISATION.md`, `docs/LOCALIZATION.md`.

[Home](Home) · [Safety and Governance](Safety-and-Governance)

## Référence propriétaire — snapshot du 7 décembre 2026

Repository qualification profile; not clinical validation.

### Profil de qualification du premier déploiement autonome

**Statut** protocole d’ingénierie proposé. Les objectifs chiffrés sont des hypothèses de départ à confirmer sur le matériel retenu. Les mesures restent à exécuter. Les données, comptes, modèles et établissements des essais sont synthétiques.

### Dossier de preuve à conserver

Identifiant de campagne, date, révision, versions et digests, hôte, configuration filtrée, fixtures, commandes, taille et concurrence, résultat attendu, résultat observé, écarts, verdict et responsable. Les preuves incomplètes portent le statut `NOT_RUN` ou `BLOCKED` pour les scénarios concernés.

Source du dépôt : `docs/PROFIL_QUALIFICATION.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
