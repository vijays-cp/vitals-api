# Vitals API QA Suite

Postman collection + Newman runner for `https://radar.staging.cloudphysicianworld.com/api/vitals`.

## Files

| File | Purpose |
|---|---|
| `Radar-Vitals-API.postman_collection.json` | 56 requests across 10 folders, assertions baked in |
| `Radar-Staging.postman_environment.json` | environment (base_url, token, patient IDs) |
| `TEST-CASES.md` | test case document (IDs map 1:1 to collection requests) |

## Setup (5 minutes)

1. **Import into Postman**: File → Import → drop both JSON files.
2. **Select the "Radar Staging" environment** (top-right dropdown).
3. **Fill in environment values**:
   - `bearer_token` — your Keycloak JWT. Easiest way: log into the Radar staging web app, open DevTools → Network tab, click any API request, copy the value after `Authorization: Bearer `. (Tokens expire — refresh it when you start seeing 401s.)
   - `patient_id` / `encounter_id` — UUIDs of your designated **test** patient/encounter. Note: FK checks aren't enforced yet, so the suite also runs with the placeholder UUIDs — but use real test IDs so you can verify data in the UI.
4. Run: right-click the collection → **Run collection**. Order matters within folders (seed → verify pairs like VER-05a/b, UPS-01/02/03), so keep the default order and don't shuffle.

## Run from CLI (Newman)

```bash
cd "/home/cloudphysician/radar 2026/vitals-api-testing"
npx -y newman run Radar-Vitals-API.postman_collection.json \
  -e Radar-Staging.postman_environment.json \
  --reporters cli,json --reporter-json-export newman-results.json
```

Optional HTML report: add `-r htmlextra` with `npx -y -p newman -p newman-reporter-htmlextra newman ...`.

## Design notes

- **The write endpoint is `PATCH /api/vitals`** — not POST/GET.
- Every write test generates a **unique past-minute timestamp** in its pre-request script, because the API upserts on (encounter, minute). Re-runs are collision-safe as long as runs are ≥ ~45 minutes apart or you use a fresh encounter_id.
- `patient_type` is not an API field: adult/pediatric/neonatal coverage is via threshold-derived vital values (see TEST-CASES.md) and the CRIB-2 / SNAP-2 score endpoints.
- NEG-16 / NEG-17 are **bug probes**: they assert the API never returns 5xx for a missing `patient`/`vitals` block. A 500 there is a real defect (missing `@IsDefined` on nested DTOs).
- Tests expecting 501 (legacy cpmrn/mrn identifiers, cpmrn-based GETs) document the current placeholder-resolver behavior; they will start failing — intentionally — when the real patient resolver ships, at which point update them to expect 200/404.
