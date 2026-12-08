# Getting started

All commands are for an isolated engineering environment using fictional data. Never enter real patient data in the demonstration.

## Option A — Run the core without Docker

From the repository root on a POSIX shell, with Python available:

```bash
PYTHONPATH=backend python scripts/demo/pathology_overlay.py   --observe a=present --observe b=present --threshold 0.01
```

The script reads `examples/pathology-synthetic.json` and prints a JSON projection. This pure-core demo does not require a database, external provider or network connection. Thresholds are fractions: `0.01` means 1% per condition.

PowerShell equivalent:

```powershell
$env:PYTHONPATH = 'backend'
python scripts/demo/pathology_overlay.py --observe a=present --observe b=present --threshold 0.01
```

## Option B — Local Windows workspace

Prerequisites: Docker Desktop running, PowerShell 7, and the complete source checkout.

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File ./Start-Klinik.ps1
```

Alternatively run `Lancer-Klinik.cmd`. The script creates a separate Compose project named `klinik`, generates local credentials if needed and opens `http://127.0.0.1:8005/pathology-demo` after readiness succeeds. Generated configuration is stored in `.local/`; do not publish its secrets.

Optional launcher arguments:

- `-Port 8006` — use a different local port.
- `-NoBrowser` — skip automatic browser launch.
- `-PublicIndex <path>` — bind a legacy SQLite public reference index read-only. This is not a connection to the native Kristal Pathologie pruning reference.

## Option C — Reference Compose deployment

From the root (POSIX shell):

```bash
cp deploy/.env.example deploy/.env
# Replace the example application secret and database password.
cd deploy
docker compose up --build
```

The reference interface and API are on port 8000 by default. The pathology demo is disabled unless explicit development/test local-demo mode is enabled. Do not expose demo mode on a public server.

## Local routes

| Route | Purpose |
| --- | --- |
| `/pathology-demo` | Fictional cumulative pruning workspace (local demo only) |
| `/episodes` | Existing intake workflow |
| `/episodes?atelier=true` | Legacy episode workshop |
| `/console` | Existing reference console |
| `/developer/docs` | Developer API documentation |
| `/healthz` | Process health |
| `/readyz` | Database readiness |

If the workspace returns 404, verify local demo configuration and environment. If the projection is unavailable, check the bundled fixture and server logs; do not use old results as current evidence. Docker, PostgreSQL and interactive browser behavior were not requalified in the English snapshot.

[Home](Home) · [Konstellation Workspace](Konstellation-Workspace)

## Référence propriétaire — snapshot du 7 décembre 2026

Repository-reported state; no clinical deployment asserted.

### État de MediKristal au 27 novembre 2026

Contrôle du snapshot de code fourni avec l’index Smart Dumper du 27 novembre 2026. La capture regroupe trois espaces distincts : le dépôt applicatif MediKristal, LevelUpDiag-MediKristal et le wiki. Le contexte kOA est un export documentaire partiel. Les documents de ce lot décrivent le snapshot et une cible de développement.

| Contrôle | Résultat sur la capture |
| --- | --- |
| Contrats | API 0.2.0, 80 opérations déclarées, 107 définitions de schéma, 32 exigences tracées. Les copies embarquées des contrats et de l’interface correspondent aux sources de la capture, octet pour octet. |
| Validation de référence | 208 contrôles réussis, zéro échec sur une copie de la capture. Contrôles documentaires, exemples et sous-ensemble de schéma. |
| Syntaxe | 44 fichiers Python analysés et syntaxe du JavaScript de référence vérifiée. |
| Intégrité | `backend/requirements.lock` absent. Une copie de travail reconstituée à partir du SBOM retrouve les 142 octets et le SHA-256 du manifeste. Après restauration du verrou, le contrôle échoue sur `ZmartZnap.pyw`, absent de la capture et déclaré au manifeste. |
| LevelUpDiag | 22 tests unitaires exécutés, 21 réussis. Le seul échec de complétude du manifeste de la suite est lié à `ZmartZnap.pyw`. |
| Suite applicative et déploiement | Les 73 tests applicatifs et les 87,24 % de couverture globale sont des mesures documentées le 9 novembre. Les dépendances verrouillées étaient indisponibles dans l’environnement de vérification. La suite applicative, PostgreSQL et Docker restent à rejouer. Le seuil de couverture de livraison documenté est de 90 %. |
| Connecteurs | La route d’export de connaissances existe et enregistre une opération échouée avec `capability_unavailable`. Le registre déclare l’export Kristal et FHIR partenaire non configurés. |
| Usage | Les capacités observées relèvent de l’ingénierie synthétique. La qualification de contenus, fournisseurs, déploiements et usages cliniques reste à établir. |

Source du dépôt : `docs/ETAT_2026-11-27.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
