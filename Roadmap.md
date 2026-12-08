# Roadmap

This roadmap summarizes the delivered source scope and documented next steps. It is not a release schedule or commitment to clinical readiness.

| Capability | Status |
| --- | --- |
| Synthetic logical and probabilistic pruning | Implemented |
| Reference compilation and bounded cache | Implemented for synthetic JSON |
| Branch aggregation and threshold filter | Implemented |
| Orbital workspace and local undo/redo | Implemented; browser qualification pending |
| Legacy intake and episodes | Retained |
| Native Kristal Pathologie adapter | Planned |
| Persistent private pathology overlay | Planned |
| Hierarchical large-corpus projection | Planned |
| Validated probabilistic and clinical models | Not qualified |
| Discriminating investigation selection | Planned |
| Ranked preliminary diagnosis with abstention | Target clinical design |
| Docker/PostgreSQL and interactive browser qualification | Incomplete |
| Clinical, security and regulatory qualification | Incomplete |

## Proposed sequence

### 1. Establish the external reference boundary

Qualify the public Kristal Pathologie format, stable identifiers, coverage, release metadata and licensing. Build a native adapter with explicit validation and no implicit changes to public knowledge.

### 2. Integrate durable observations

Connect the pure projection core to versioned observations and corrections under the application's authorization and audit model. Bind each evaluation to a reference release.

### 3. Scale the visual projection

Use progressively loaded hierarchical aggregates rather than displaying tens of thousands of individual SVG nodes. Measure reference load, inference, API payload and rendering independently.

### 4. Qualify diagnostic inference

Use documented evidence and appropriate statistical models; assess clinical exclusion semantics, calibration and uncertainty, and develop a justified selection policy for further information. Support abstention rather than forcing a preliminary diagnosis when evidence is inadequate.

### 5. Complete independent qualification

Perform deployment, concurrency, browser, security, privacy and clinical validation before any authorized real-world use.

The first three workstreams are engineering objectives; none authorizes clinical use on its own. No delivery date is asserted.

Source: `docs/KLINIK.md`, `docs/KLINIK_OPTIMISATION.md`, `docs/FINAL_SYSTEM_ENGINEERING_BOUNDARY.md`.

[Home](Home)

## Référence propriétaire — snapshot du 7 décembre 2026

Final-system backlog, not implemented capability.

### Backlog de réalisation du système final

Les identifiants `MK-SF` servent à ordonner les changements dans le dépôt actuel. Ils complètent les lots L0–L13 et les tickets TKT historiques. Les références AT relient chaque livraison aux scénarios du chapitre 33 (`33-acceptance.md`). À l’ouverture d’un ticket, vérifier les comportements déjà couverts et limiter le changement à l’écart observé.

| Ticket | Dépendances | Livraison | Exigences et acceptation |
| --- | --- | --- | --- |
| **MK-SF-01** | Checkout complet ou écart documenté | Intégrité du socle et exécution reproductible | MK-001, MK-019, MK-032 · AT-001, 019, 032 |
| **MK-SF-02** | MK-SF-01 | Campagne PostgreSQL et reprise locale | MK-010, MK-016, MK-027 · AT-010, 016, 027 |
| **MK-SF-03** | MK-SF-01 pour les tests, MK-SF-02 pour la qualification | Fiche de cas et reprise de l’opération | MK-003, MK-007, MK-015, MK-028, MK-031 · AT-003, 007, 015, 028, 031 |
| **MK-SF-04** | MK-SF-02, MK-SF-03 | Commande distante simulée, réconciliation et protection des claims | MK-010, MK-027, MK-031 · AT-010, 027, 031 |
| **MK-SF-05** | MK-SF-01 et choix du profil consommateur | Premier export local de savoir synthétique | MK-004, MK-014, MK-024, MK-025 · AT-004, 014, 024, 025 |
| **MK-SF-06** | MK-SF-03, MK-SF-05 pour les projections | Revue, révocation et projection bilingue | MK-004, MK-005, MK-012, MK-024 · AT-004, 005, 012, 024 |
| **MK-SF-07** | MK-SF-02 à MK-SF-04 par tranche | Comparaison et ordonnanceur sous concurrence | MK-008, MK-009, MK-022, MK-026, MK-029 · AT-008, 009, 022, 026, 029 |
| **MK-SF-08** | MK-SF-04, contrat partenaire et droits | Connecteurs réseau et modes | MK-002, MK-013, MK-017, MK-023 · AT-002, 013, 017, 023 |
| **MK-SF-09** | MK-SF-02 à MK-SF-08 selon le profil | Exploitation, restauration et régression de performance | MK-019, MK-020, MK-032 · AT-019, 020, 032 |

Le parcours synthétique unifié (`LIVRAISON_UNIFIEE.md`) démontre une tranche complète via un faux Orgo local. Les contrats partenaires et l’admission des protocoles réels restent des lots distincts.

### MK-SF-01 — Reproduire le socle

- **Entrées** · Checkout propriétaire, SBOM, manifeste, verrou, procédure CI, archives fournies. Lire l’audit (`ETAT_2026-11-27.md`).
- **Travail** · Vérifier présence et SHA-256 du verrou. Comparer les fichiers déclarés aux fichiers suivis. Pour `ZmartZnap.pyw`, établir si le fichier fait partie de la livraison dans le checkout propriétaire avant de corriger les règles d’inclusion. Comparer les actifs source aux actifs embarqués. Inventorier les versions de Python, des dépendances et de pytest effectivement utilisées.
- **Tests** · Intégrité, syntaxe, suite applicative, parité des routes, vérification documentaire et tests unitaires du diagnostic sur sa propre révision. Une archive incomplète produit un état bloqué pour la preuve d’intégrité.
- **Sortie** · Commandes rejouables et rapport d’écart avant/après. Le ticket se ferme quand les artefacts et contrôles du checkout complet concordent. Références : démarrage (`DEMARRAGE_IA.md`), qualification (`PROFIL_QUALIFICATION.md`).

Source du dépôt : `docs/BACKLOG_SYSTEME_FINAL.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
