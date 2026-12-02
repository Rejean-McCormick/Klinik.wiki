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
