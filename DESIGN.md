# The CNC Shop-Floor Downtime Log — Design

## 1. Overview
A shop-floor PWA for capturing CNC downtime events, tagging causes, and producing shift-accurate reports with auditable sign-off. The design prioritizes glove-friendly operation, offline resilience on shared tablets, and immutable operational records.

**Stack:** Node.js + Express API, SQLite (WAL mode), Vanilla JS PWA, served on port `8080` over HTTPS (self-signed cert for LAN).  
**Primary users:** Operators (C2/C5 tablets), Supervisors, Managers/Engineering.

## 2. Goals / Non-Goals
- **Goals:** Fast 2-tap tagging; offline capture/sync; deterministic shift attribution; versioned taxonomy; auditable post-sign-off corrections.
- **Non-goals (v1):** Real-time PLC integration, SSO/AD, multi-site replication, photo attachments, advanced analytics.

## 3. Architecture
| Component | Responsibility |
|---|---|
| **PWA (Vanilla JS)** | Big-button UI, local queue, conflict/status indicators, supervisor review/sign-off screens. Service Worker caches app shell + active taxonomy only. |
| **Express API** | Auth/session, stop ingestion, tag upsert, conflict resolution, report queries, sign-off/amendment endpoints. |
| **SQLite (WAL)** | Single source of truth. WAL enables concurrent reads during tablet sync bursts. Foreign keys ON; migrations on boot. |
| **Sync layer** | Idempotent mutation API (`client_mutation_id`) for replay-safe offline uploads. |

**Deployment:** Single on-prem host on shop LAN. HTTPS required for Service Worker. Self-signed cert installed/trusted on managed tablets.

## 4. Data Model (core)
| Table | Key fields | Notes |
|---|---|---|
| `users` | `id, name, role(operator/supervisor/manager), pin_hash, active` | Role gates actions. |
| `machines` | `id, line, name, active` | Machine/line reference. |
| `taxonomy_versions` | `id, version_label, effective_from, published_by, status` | e.g., `v3`, `v4`. |
| `reason_codes` | `id, taxonomy_version_id, parent_id, code, label, sort_order, active` | Two-level tree: Reason -> Sub-reason. |
| `raw_stops` | `id, machine_id, start_ts, end_ts, source, created_by, created_at` | **Immutable** event record; never updated/deleted (corrections via segments/amendments). |
| `stop_tags` | `id, raw_stop_id, taxonomy_version_id, reason_id, subreason_id, tagged_by, tagged_at, completeness(provisional/complete), part_number?, comment?, status(active/conflict/superseded), client_mutation_id, server_received_at` | One active tag per stop normally; conflicting operator tags preserved and flagged. |
| `downtime_segments` | `id, raw_stop_id, shift_date, shift_id, start_ts, end_ts, duration_sec, reason_id, subreason_id, completeness, origin(auto/manual), supersedes_segment_id?, created_by, created_at, active` | Reportable units; manual split/merge creates new active segments and retires prior ones. |
| `shift_signoffs` | `id, shift_id, shift_date, signed_by, signed_at, snapshot_json, snapshot_sha256` | Immutable sign-off artifact. |
| `audit_amendments` | `id, signoff_id, entity_type, entity_id, field, old_value, new_value, reason, changed_by, changed_at` | Append-only; never mutates snapshot or raw stop. |

**Indexes:** `raw_stops(machine_id,start_ts)`, `stop_tags(raw_stop_id,status)`, `downtime_segments(shift_date,shift_id,machine_id)`, unique `stop_tags(client_mutation_id)`.

## 5. Key Workflows

### 5.1 Gloves vs. Accuracy (2-tap tagging)
1. Operator selects active stop -> taps **Reason** (large buttons) -> taps **Sub-reason**. Tag is saved immediately.
2. Optional fields (part number, comment) are secondary and non-blocking. If missing/partial, tag `completeness = provisional_needs_info` and shown in Supervisor "Needs Info" queue.
3. Supervisor completes missing fields before shift sign-off. Completion updates the tag/segment status to `complete` (or records an amendment if post-sign-off).

### 5.2 Offline Sync & Conflict Handling
- **Local store:** IndexedDB holds `pending_mutations` queue, app shell assets, and active taxonomy payload. **No sensitive data cached** (no credentials/PII/HR data; operator PINs never stored locally; only opaque session token in memory where possible). On logout, SW triggers IndexedDB wipe + cache clear.
- **Sync:** SW Background Sync / on-reconnect flushes queued mutations in order. Each mutation carries `client_mutation_id`, `device_id`, `local_ts`.
- **Conflict rule (same stop):**
  - Same operator re-tagging own stop: **last-write-wins** by `tagged_at` (server uses max timestamp; idempotent on mutation ID).
  - Different operators submit different reason/sub-reason for the same `raw_stop` (e.g., Ravi vs. Meena on `S-1003`): both tags retained; stop marked **`CONFLICT`**; visible in Supervisor queue. Supervisor picks/edits canonical tag; losing tag becomes `superseded` with audit metadata.
- **Network safety:** API accepts retries; unique `client_mutation_id` prevents double-apply.

### 5.3 Shift Boundaries, Splits & Merges
- `raw_stops` stores actual machine stop intervals immutably.
- **Auto-slice at report query time:** reporting engine intersects raw stop intervals with shift calendar boundaries. Example: stop `13:40–14:25` crossing 14:00 -> Shift A segment `13:40–14:00` (20m) + Shift B segment `14:00–14:25` (25m). Raw record unchanged.
- **Manual split/merge:** Supervisor can split a segment (e.g., setup vs. breakdown) or merge adjacent segments for the same stop/shift context. Actions create new `downtime_segments` rows (`origin=manual`, linked via `supersedes_segment_id`) and mark prior rows inactive. Reports use active segments; if no manual override exists, query-time auto-slice is used.
- Shift calendar is configurable (shift definitions + plant-local timezone); DST handled by storing UTC timestamps plus local shift rule evaluation.

### 5.4 Taxonomy Versioning (v3 -> v4)
- Every tag stores `taxonomy_version_id` (the version active on the device at tag time).
- Server publishes new versions (`effective_from`); PWA downloads taxonomy on sync/startup. Tablets offline at 14:00 continue using cached v3; tags submitted later include `v3` and remain valid.
- Reports resolve labels by stored `taxonomy_version_id` + `reason_id`. v4 adds/remaps codes without mutating historical tags; optional admin mapping table supports cross-version rollups.

### 5.5 Sign-Off & Audit
1. Supervisor reviews shift dashboard (conflicts resolved, provisional items completed/acknowledged).
2. **Sign-off** generates canonical `snapshot_json` (shift metadata, raw stops, active segments, tags, totals, unresolved flags) and computes `SHA-256` hash. Both stored in `shift_signoffs`.
3. Signed snapshot is immutable. UI/API marks shift as signed.
4. **Post-sign-off edits** (Supervisor/Manager only): allowed through `audit_amendments` append-only records containing `old_value`, `new_value`, user, timestamp, reason. Amendments update live reportable state (e.g., active segment/tag) but **never mutate** the signed snapshot or `raw_stops`. Reports show "signed + amended" with amendment trail.

## 6. API Surface (representative)
- `POST /api/auth/login` / `POST /api/auth/logout` (logout signals client wipe)
- `GET /api/taxonomy/active` , `GET /api/taxonomy/:version`
- `POST /api/stops` , `GET /api/stops?machine=&shift=`
- `POST /api/tags` (idempotent; accepts offline batch) , `POST /api/tags/:id/resolve-conflict`
- `GET /api/reports/shift?date=&shift_id=` (returns auto-sliced + override-applied segments)
- `POST /api/segments/split` , `POST /api/segments/merge`
- `POST /api/shifts/:id/signoff` , `POST /api/shifts/:id/amendments`

All mutating endpoints require role checks, server-side validation, and audit logging.

## 7. Operational & Security Notes
- **HTTPS/self-signed cert:** generated per deployment; installed in tablet trust store; cert rotation documented.
- **WAL mode:** `PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL; PRAGMA foreign_keys=ON;` with nightly backup.
- **Data integrity:** immutable `raw_stops`; append-only amendments; signed snapshot hash verifiable on demand.
- **Observability:** structured request logs, sync error queue, conflict count metric, backup/restore drill.
- **Performance target:** tag write < 200 ms on LAN; sync batch handles full-shift catch-up (< 500 mutations).
