# API and data contracts

## Local synthetic projection endpoint

```http
GET /api/v2/pathology-demo?a=present&b=present&b_repeat=unknown&threshold=0.01
```

For a running local Windows launcher:

```bash
curl 'http://127.0.0.1:8005/api/v2/pathology-demo?a=present&b=present&b_repeat=unknown&threshold=0.01'
```

| Parameter | Accepted values | Default |
| --- | --- | --- |
| `a`, `b`, `b_repeat` | `present`, `absent`, `unknown`, `not_assessed` | `unknown` |
| `threshold` | Fraction from 0 to 1 | `0.01` |

This GET endpoint is restricted to explicit local demonstration mode in development/test. Do not put personal or clinical data in its query parameters. It is intentionally outside the stable legacy clinical contract.

### Response fields

| Field | Meaning |
| --- | --- |
| `format` | `klinik.pathology-overlay/1` |
| `scope` / `coverage` | `synthetic` / `synthetic_only` |
| `clinical_use` | `false` |
| `reference_version` / `reference_sha256` | Package version and HTTP adapter digest |
| `threshold` / `observations` | Projection input snapshot |
| `conditions` | Ranked condition records with explanations |
| `branches` | Flat branch aggregates (`count`, `formally_excluded`, `visible`) |
| `counts` | Counts by status; statuses with no rows may be omitted |

A condition row includes `id`, `label`, `branch`, `probability`, `status`, `critical`, `visible`, `formal_exclusions`, `missing_rules`, `dependent_features`, `applied_rules`. The probability is a fraction or null. No joint distribution is returned.

### Errors

| HTTP code | Meaning |
| --- | --- |
| 404 | Local demonstration not enabled |
| 422 | Invalid overlay or query validation failure |
| 503 | Synthetic reference unavailable or invalid |

## Legacy contracts

The existing `/api/v1` reference implementation is driven by `contracts/openapi.json`, with schemas in `contracts/domain.schema.json`. The source describes 80 method/route pairs and 107 schema definitions. It includes authenticated case, observation, evaluation and operational workflows, HMAC bearer authentication, tenant isolation, permissions, revisions, `ETag`/`If-Match` and idempotency.

These inherited capabilities are not proof that the new pathology overlay persists clinical observations. The application exposes its checked-in OpenAPI contract at `/openapi.json` and developer documentation at `/developer/docs`; the synthetic demo route is excluded from that schema.

## Configuration

| Environment variable | Purpose |
| --- | --- |
| `MEDIKRISTAL_ENV` | Environment selection |
| `MEDIKRISTAL_LOCAL_EPISODE_DEMO` | Enables local fictional workspace only in development/test |
| `MEDIKRISTAL_DATABASE_URL` | Database connection |
| `MEDIKRISTAL_AUTH_SECRET` | Authentication secret; at least 32 characters outside development/test |
| `MEDIKRISTAL_PUBLIC_INDEX` | Optional legacy public-reference index |

Source: `backend/medikristal/app.py`, `config.py`, `contracts/openapi.json`, `IMPLEMENTATION.md`.

[Home](Home) · [Architecture](Architecture)
