# Getting started

> These instructions describe the **Klinik 2.9.1rc1 source candidate**. Use a complete, isolated checkout and a compatible local environment. Do not enter real patient data. A startup command is not installation qualification.

## 1. Isolate the candidate

Preserve the installed Klinik application, legacy MediKristal data, Git histories, reference indexes, native workspace receipts and configuration. Place the candidate alongside the existing checkout. Never put the candidate on top of the only installation or use a real case database.

Prepare the declared Python 3.12+ environment from the exact lock in the candidate; the packaged metadata identifies `medikristal` 2.9.1rc1. Verify pinned dependencies and delivery integrity independently. The normal local engineering profile does not need a subscription, Internet access after dependencies and local artifacts are provisioned, or a remote AI provider. Installation from a package index itself may need network access unless the exact dependencies are already available.

From the candidate repository root, in a configured environment:

```bash
python tools/check_delivery_integrity.py
```

## 2. Run the pure fictional core

No database, paid provider or network connection is needed by this demonstration.

POSIX shell:

```bash
PYTHONPATH=backend python scripts/demo/pathology_overlay.py --observe a=present --observe b=present --threshold 0.01
```

PowerShell:

```powershell
$env:PYTHONPATH = 'backend'
python scripts/demo/pathology_overlay.py --observe a=present --observe b=present --threshold 0.01
```

The reference contains six imaginary conditions. Thresholds are fractions used for display; they do not imply diagnostic certainty. See [Diagnostic pruning](Diagnostic-Pruning).

## 3. Run the consolidated local engineering host

The current source includes a loopback-only launcher using its own SQLite simulation store, random temporary auth secret and local worker. Run from the candidate root using an **empty dedicated** data directory:

```bash
python scripts/demo/run_local.py --port 8010 --data .local/consolidation-demo-291
```

Open `http://127.0.0.1:8010/studio`. The launcher uses synthetic data and enables the local engineering demo; stop the process when finished. Never point it at the installed application's data directory. It creates the synthetic schema and does not perform a clinical migration.

### Optional existing inputs

Only supply owner-verified, immutable local artifacts. Omit them to run the core without those capabilities.

```text
python scripts/demo/run_local.py --port 8010 --data NEW_SIMULATION_DIR --index INDEX --projection PROJECTION --corpus-bridge-root VERIFIED_BRIDGE_ROOT --kristal-workspace SYNTHETIC_NATIVE_WORKSPACE --kristal-receipt-sha256 EXACT_RECEIPT_SHA256
```

- `--index` and `--projection` enable the existing source index and matching derived projection.
- `--corpus-bridge-root` points to existing bridge observations. Do not initiate a medical corpus rebuild for normal startup.
- Native workspace and receipt digest are required together. The reader verifies the exact pinned synthetic content.
- The private Pathos workshop is disabled by default. To enable the explicitly controlled review profile, supply **both** `--pathos-medical MEDICAL_02` and `--pathos-staging STAGING_01` as owner-controlled release directories. The launcher verifies the inputs, prints a temporary local one-hour review token and binds to loopback. Do not share credentials or put them in screenshots/logs. See [Pathos private evidence workshop](Pathos-Private-Evidence-Workshop).

An unavailable optional input is not a negative reference result or evidence of clinical failure. Do not bypass hash or presence checks.

## 4. Existing local application launchers

The original Klinik Windows launcher is retained. With Docker Desktop and PowerShell 7, run from an isolated configured checkout:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\Start-Klinik.ps1
```

The separate `klinik` Compose project opens the fictional overlay at `http://127.0.0.1:8005/pathology-demo`; `/episodes` opens the synthetic intake. `Lancer-Klinik.cmd` is the alternate documented launcher. Do not assume an existing installation or old volumes are automatically migrated. Docker/PostgreSQL and Windows/browser validation of the new candidate remain separate gates.

For the dedicated Pathos local engineering host, the documented `Start-Pathos-Workshop.ps1` (or `Start-Pathos-Workshop.cmd`) launcher uses loopback port 8016 by default. It is separate from the synthetic pathology overlay and requires pinned candidate roots; see its owning repository guide.

## Local surfaces

| Route | Purpose |
| --- | --- |
| `/studio` | Engineering knowledge, source projection, bridge status, review and synthetic lifecycle. |
| `/pathology-demo` | Six-condition fictional cumulative pruning (local development/test only). |
| `/episodes`, `/episodes?atelier=true` | Synthetic episodic workflow and workshop. |
| `/pathos-workshop` | Explicit opt-in protected documentary workshop. |
| `/console`, `/developer/docs` | Existing engineering API console and contract documentation. |
| `/healthz`, `/readyz` | Process and database readiness. |

Do not expose development flags or local review mode through a public server. If a readiness or projection check fails, correct the configured inputs and retry; do not display stale results as current.

## Further qualification

See [Development and testing](Development-and-Testing), [Release and qualification](Release-and-Qualification) and [Consolidation and ownership](Consolidation-and-Ownership). This wiki update did not run the application or change local configuration.

Sources: [current launcher source](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/scripts/demo/run_local.py) · [repository README](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/README.md) · [Pathos workshop guide](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_WORKSHOP.md)

[Home](Home) · [Safety and governance](Safety-and-Governance)
