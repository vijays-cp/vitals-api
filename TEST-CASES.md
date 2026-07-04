# Vitals API — Test Case Document

| | |
|---|---|
| **System under test** | `https://radar.staging.cloudphysicianworld.com/api/vitals` (radar-platform, NestJS) |
| **Author** | Vijay (QA), generated with Claude Code |
| **Date** | 2026-07-04 |
| **Collection** | `Radar-Vitals-API.postman_collection.json` (test IDs map 1:1 to requests) |
| **Environment** | `Radar-Staging.postman_environment.json` — requires `bearer_token`, `patient_id`, `encounter_id` |

## Contract summary (source of truth: `radar-platform/src/modules/vitals`)

- **Write endpoint is `PATCH /api/vitals`** (body-based upsert). There is **no** POST or GET on the bare path.
- Auth: Keycloak **JWT bearer token**, enforced globally → 401 without it.
- Body: `{ patient: {patient_id, encounter_id}, vitals: {...}, patient_therapy_status?: {...} }`. Legacy identifiers (`cpmrn`/`encounters`, `mrn`/`hospital_name`) → **501** (resolver not implemented yet).
- `vitals.timestamp` (ISO8601) is the only required vitals field. Ranges: hr 0–350, rr 0–200, spo2 0–100, fio2 21–100, temperature 0–125, map 0–500, cvp −50–150, sbp/dbp integers ≥ 0.
- Strict whitelist validation: **any unknown key → 400** (e.g. GCS, Braden, RASS are deferred fields).
- **Minute-level upsert**: rows are keyed on (encounter, timestamp-truncated-to-minute). Second write in the same minute **updates** the row; omitted columns are preserved.
- **Auto-verify**: if `is_verified` omitted → set `true` when any clinical field (hr, rr, sbp, dbp, spo2, fio2, temperature, avpu, map, cvp) is non-null in the **merged** row; explicit `false` clears `verified_by_name/email/at`.
- **`patient_type` is NOT an API field.** Adult/pediatric/neonatal scenarios are expressed through the vital *values* (thresholds below) and the CRIB-2 (neonatal) / SNAP-2 (pediatric) score endpoints. Abnormality classification itself is computed by the external EMR-AI service; this API stores `is_abnormal` + `abnormal_list`.

### Patient-type threshold reference (from abnormal-vitals-calculator)

Format `[extremely_low ≤, low <, normal ≤, extremely_high ≥]`:

| Group | HR | RR | SBP | SpO2 |
|---|---|---|---|---|
| adult | 49 / 80 / 120 / 140 | 8 / 10 / 28 / 45 | 80 / 100 / 150 / 190 | 88 / 95 / — / — |
| nicu_preterm (<34w) | 80 / 100 / 160 / 180 | 20 / 40 / 60 / 80 | 34 / 40 / 70 / 75 | 85 / 90 / 95 / 98 |
| nicu_term (≥35w) | 80 / 100 / 160 / 180 | 20 / 40 / 60 / 80 | 40 / 48 / 82 / 88 | 88 / 90 / — / — |
| picu_infant (1mo–1yr) | 60 / 80 / 160 / 180 | 20 / 30 / 60 / 80 | 50 / 70 / 105 / 115 | 88 / 92 / — / — |
| picu_child (>1yr) | 60 / 70 / 140 / 160 | 10 / 15 / 30 / 45 | 70 / 90 / 130 / 150 | 88 / 92 / — / — |

“—” = SpO2 has no upper abnormal band for that group (nicu_preterm is the exception: SpO2 ≥98 is extremely_high).

---

## 00 Auth & Smoke

| ID | Title | Steps / Request | Expected result | Actual | Status |
|---|---|---|---|---|---|
| AUTH-01 | No token rejected | PATCH `/api/vitals`, valid body, **no** Authorization header | **401** Unauthorized | | |
| AUTH-02 | Invalid token rejected | PATCH with `Authorization: Bearer not.a.real.jwt` | **401** Unauthorized | | |
| AUTH-03 | Minimal valid payload | PATCH with only `timestamp` in vitals + valid token | **200**; `vital.vital_id` matches `V_*`; `is_verified` **false** (no clinical field); `is_abnormal` false; `abnormal_list` `[]` | | |

## 01 Happy path — normal vitals per patient type

All expect **200**, values echoed back (numeric columns return as **strings** — known quirk, compare numerically), `is_verified` auto-set **true**, `verified_by_email` = token user, `verified_at` stamped.

| ID | Patient type | Payload values (all in-normal-range per thresholds) | Expected | Actual | Status |
|---|---|---|---|---|---|
| HP-01 | adult | hr 90, rr 16, sbp 120, dbp 80, spo2 98, temp 36.8 C, avpu A, supine | 200 + echo + auto-verified | | |
| HP-02 | neonatal — nicu_preterm | hr 140, rr 50, sbp 55, spo2 93, temp 36.8 C | 200 + echo + auto-verified | | |
| HP-03 | neonatal — nicu_term | hr 140, rr 50, sbp 65, spo2 97, temp 36.9 C | 200 + echo + auto-verified | | |
| HP-04 | pediatric — picu_infant | hr 120, rr 40, sbp 90, spo2 98, temp 37.0 C | 200 + echo + auto-verified | | |
| HP-05 | pediatric — picu_child | hr 100, rr 22, sbp 110, dbp 70, spo2 98, temp 36.7 C | 200 + echo + auto-verified | | |

## 02 Abnormality — `is_abnormal` & `abnormal_list`

All expect **200** with `is_abnormal: true` and `abnormal_list` stored/echoed with the sent items (`{type, value, timestamp}`).

| ID | Scenario | Payload | Expected | Actual | Status |
|---|---|---|---|---|---|
| ABN-01 | adult, extreme both directions | hr 145 (ext-high ≥140), spo2 85 (ext-low ≤88) + list [HR, SPO2] | 200; flag true; 2 list items round-trip | | |
| ABN-02 | adult, low band | hr 70 (low), rr 9 (low) + list [HR, RR] | 200; flag true; 2 items | | |
| ABN-03 | neonatal preterm — SpO2 upper band | spo2 99 (ext-high, **preterm-only rule**), hr 185 (ext-high) | 200; flag true; 2 items | | |
| ABN-04 | pediatric infant | sbp 45 (ext-low ≤50), rr 85 (ext-high ≥80) | 200; flag true; 2 items | | |
| ABN-05 | pediatric child | hr 55 (ext-low ≤60), sbp 155 (ext-high ≥150) | 200; flag true; 2 items | | |
| ABN-06a/b | `abnormal_list` on same-minute update | Seed list [HR], then same-minute PATCH with list [SPO2] | Same `vital_id`; list **replaced** (1 item, SPO2). Per-type merge exists only on `/emr-ai/abnormalList`, not on PATCH `/vitals` | | |

## 03 `is_verified` matrix (auto-verify semantics)

| ID | Title | Request | Expected | Actual | Status |
|---|---|---|---|---|---|
| VER-01 | Explicit true | hr 88, `is_verified: true` | 200; verified true; `verified_by_email` = token user; `verified_at` set | | |
| VER-02 | Explicit false wins over auto | hr 92, `is_verified: false` | 200; verified false; `verified_at` **null**; `verified_by_email` **null** | | |
| VER-03 | Omitted + clinical field | hr 76, no `is_verified` | 200; auto-verified **true** | | |
| VER-04 | Omitted + non-clinical only | `pat_position` only | 200; verified stays **false** (pat_position not in clinical list) | | |
| VER-05a/b | Merged-row rule (divergence from legacy emr-server) | Seed minute with hr 81; then same-minute PATCH with only `pat_position`, `is_verified` omitted | Second response still verified **true** (merged row contains hr); hr preserved = 81 | | |

## 04 Validation & negative — all expect **400**

| ID | Input | Expected | Actual | Status |
|---|---|---|---|---|
| NEG-01 | vitals without `timestamp` | 400 | | |
| NEG-02 | `timestamp: "not-a-date"` | 400 | | |
| NEG-03 | timestamp = now + 2 min | 400, message mentions “future” (limit is now+60s) | | |
| NEG-04 | `hr: 351` | 400 (max 350) | | |
| NEG-05 | `hr: -1` | 400 (min 0) | | |
| NEG-06 | `spo2: 101` | 400 (max 100) | | |
| NEG-07 | `fio2: 20` | 400 (min 21 = room air) | | |
| NEG-08 | `temperature: 126` | 400 (max 125) | | |
| NEG-09 | `cvp: -51` | 400 (min −50) | | |
| NEG-10 | `rr: 201` | 400 (max 200) | | |
| NEG-11 | `sbp: 120.5` | 400 (must be integer) | | |
| NEG-12 | `temperature_unit: "K"` | 400 (enum C/F) | | |
| NEG-13 | unknown key `gcs: 15` | 400 (`forbidNonWhitelisted`; GCS is a deferred field) | | |
| NEG-14 | `hr: "eighty"` | 400 (type) | | |
| NEG-15 | `patient_id: "not-a-uuid"` | 400 (`@IsUUID`) | | |
| NEG-16 | **missing `patient` block** | 400 — **BUG PROBE**: DTO uses `@ValidateNested` without `@IsDefined`, so the resolver may receive `undefined` and throw → **500**. Any 5xx here is a defect. | | |
| NEG-17 | **missing `vitals` block** | 400 — **BUG PROBE**: same gap; `input.vitals.timestamp` on `undefined` → TypeError → 500. Any 5xx here is a defect. | | |

## 05 Boundary values — all expect **200**

| ID | Input | Expected | Actual | Status |
|---|---|---|---|---|
| BND-01 | all minimums: hr 0, rr 0, sbp 0, dbp 0, spo2 0, fio2 21, temp 0 C, cvp −50, map 0 | 200, exact echo | | |
| BND-02 | all maximums: hr 350, rr 200, spo2 100, fio2 100, temp 125 F, cvp 150, map 500 | 200, exact echo | | |
| BND-03 | adult HR exactly 49 (extremely_low boundary) | 200 stored unchanged (classification is EMR-AI's job) | | |
| BND-04 | adult HR exactly 140 (extremely_high boundary) | 200 stored unchanged | | |

## 06 Identifier resolution — legacy paths

| ID | Input | Expected | Actual | Status |
|---|---|---|---|---|
| ID-01 | `patient: {cpmrn, encounters}` | **501** Not Implemented (resolver placeholder) | | |
| ID-02 | `patient: {mrn, hospital_name}` | **501** | | |
| ID-03 | `patient_id` without `encounter_id` | **501** (resolver requires both) | | |

## 07 Upsert & minute-dedup semantics

| ID | Title | Steps | Expected | Actual | Status |
|---|---|---|---|---|---|
| UPS-01 | Insert | PATCH minute M sec 10 with hr 95 + temp 37.2 | 200; capture `vital_id`; `created_at` seconds zeroed (`…:00Z`) | | |
| UPS-02 | Same-minute update preserves omitted columns | PATCH minute M sec 50 with **only** rr 20 | 200; **same** `vital_id`; rr 20; hr still 95; temp still 37.2 | | |
| UPS-03 | New minute inserts | PATCH minute M+1 with hr 96 | 200; **different** `vital_id` | | |

## 08 `patient_therapy_status`

| ID | Input | Expected | Actual | Status |
|---|---|---|---|---|
| THR-01 | all four statuses (`is_intubated/is_niv/is_trach/is_hfnc`) with `{value, timestamp}` | 200 | | |
| THR-02 | entry missing required `timestamp` | 400 | | |
| THR-03 | `value: "yes"` (must be boolean) | 400 | | |

## 09 Reads & scores (pediatric/neonatal endpoint surface)

| ID | Request | Expected | Actual | Status |
|---|---|---|---|---|
| RD-01 | GET `/api/vitals/cpmrn/{cpmrn}/encounters/1` | **501** while resolver is a placeholder (becomes 200 + vitals array with `day_num` later) | | |
| RD-02 | GET `/api/vitals/cpmrn/{cpmrn}/encounters/1/snap2` | **501** (same resolver) | | |
| SCR-01 | POST `/api/vitals/get/crib-2` `{gender M, gestation 28, weight 1200, temperature 36.5, baseExcess −4}` | **200** `{score: …}` | | |
| SCR-02 | CRIB-2 with `gestation: 35` | 400 (valid range 22–32 weeks) | | |
| SCR-03 | CRIB-2 missing `gender` | 400 | | |

---

## Known behaviors & quirks to watch (not bugs, but easy to misreport)

1. **Numeric vitals come back as strings** (`"hr": "80"`) because of the Drizzle `numeric` column type; `sbp`/`dbp` come back as integers. Assertions must compare via `Number()`.
2. **Minute-level dedup**: two writes in the same minute are ONE row. When testing manually, vary the minute or you'll silently update instead of insert.
3. **Auto-verify uses the merged row** — deliberately different from legacy emr-server (request-only). A no-clinical-field update to a row that already has vitals still re-verifies.
4. **PATCH replaces whole columns** — `abnormal_list` sent on PATCH replaces the stored list; per-type merge only happens via `POST /api/emr-ai/abnormalList`.
5. **`day_num` may be `null`** while the admission-date module is a placeholder.
6. **FK constraints are not enforced yet** on `patient_id`/`encounter_id` — writes with random UUIDs will succeed and NOT 404. This is itself worth logging as a data-integrity risk.
7. **Legacy emr-server endpoints** (`/vitals/update_vitals/...`) currently have token validation **commented out** — out of scope here but a security finding worth raising.

## Out of scope / follow-up

- `POST /api/vitals/upload/image` + `GET /api/vitals/image/:fileName` (multipart; needs a sample image and storage placeholder behavior confirmed).
- `/api/emr-ai/*` abnormal-vital notification endpoints (fan-out: FCM/WhatsApp/task) — need mock-safe environment.
- Trend-based (Case-2 weighted-average) abnormality classification — lives in the EMR-AI service, not this API.
- Load/perf testing.
