# The CNC Shop-Floor Downtime Log — Assumptions

## 1. Users, Roles, and Devices
- **Roles:** `Operator` can create/view own machine stops and apply tags; `Supervisor` can resolve conflicts, complete provisional fields, split/merge segments, and sign off shifts; `Manager` can view reports and issue post-sign-off amendments (Supervisor may also amend if policy allows).
- **Authentication:** Shared tablets use fast operator identification (PIN/badge ID) with short session timeout. A visible "active user" indicator prevents accidental tagging as the wrong person.
- **Devices:** C2/C5 tablets are managed Android/Windows devices with modern browser support for Service Worker, IndexedDB, and Background Sync (or reconnect-triggered sync fallback).
- **Gloves UX:** Primary tagging actions use large tap targets (min ~48px, preferably larger), minimal typing, and no required multi-field forms for the initial tag.

## 2. Network & Offline Behavior
- Shop-floor Wi-Fi is intermittent but available often enough for shift-level reconciliation; server is reachable on LAN at `https://<host>:8080`.
- Tablets trust the deployment self-signed certificate; certificate expiry/rotation is handled by IT.
- Offline mode supports creating stops/tags and queuing edits. Queued mutations are replayed in order when connectivity returns.
- "Zero sensitive data cached locally" means no passwords/PINs, no personnel records, no exported reports, and no PII beyond minimal operational identifiers needed for the queue (e.g., opaque user/machine IDs). Cached data is limited to app shell, active taxonomy, and pending mutation payloads.
- On logout (and on explicit "Clear device data" action), the app wipes IndexedDB, Cache Storage, and local session state.

## 3. Stops, Tags, and Conflict Semantics
- A `raw_stop` is a machine downtime interval reported by system/manual entry; it is the immutable source event.
- A stop may receive one canonical tag, but offline/concurrent operation can produce multiple tag submissions.
- **Last-write-wins (LWW)** applies only to the same operator's tag updates for the same stop, using client `tagged_at` plus server receipt order as tie-breaker.
- **Conflict** is flagged when two different operators submit different `reason_id`/`subreason_id` for the same `raw_stop` within the unresolved window (example: Ravi vs. Meena on `S-1003`). Conflicts are never silently overwritten; Supervisor resolves them.
- "Provisional/Needs Info" tags are valid stored records: reason/sub-reason is captured, but required contextual fields (e.g., part number/comment per reason rule) are incomplete. Provisional tags are included in live dashboards but highlighted for completion before sign-off.

## 4. Shifts, Slicing, and Reporting
- Shifts are predefined per plant calendar (e.g., Shift A 06:00–14:00, Shift B 14:00–22:00) in local plant timezone; shift configuration changes are versioned/effective-dated.
- Timestamps are stored in UTC; shift assignment is computed using plant timezone rules.
- Auto-slicing at report query time means the reporting engine deterministically splits any raw stop crossing a shift boundary into per-shift segments (e.g., 13:40–14:25 => 20 min Shift A + 25 min Shift B). No manual data entry is required for boundary-crossing stops.
- Manual split/merge is supervisor-only, applies to reportable segments, and preserves linkage to the immutable raw stop. Manual adjustments are reflected in current reports and included in audit/sign-off evidence.
- If a stop is still open at report/sign-off time, the report marks it as "open/in-progress" and uses current time or shift end (per configured policy) for provisional duration.

## 5. Taxonomy Versioning
- Reason codes are versioned (`v3`, `v4`, etc.); each version is an immutable published set.
- Each tag stores `taxonomy_version_id` so historical meaning is preserved even after new versions deploy.
- Tablets cache the latest known taxonomy for offline use. If a device misses the v4 deployment at 14:00, it may tag using v3 until next sync; server accepts v3 tags as valid for their tag timestamp.
- New taxonomy versions do not rewrite existing tags. Cross-version reporting uses stable code mappings where available; unmapped codes are reported under their original version label.

## 6. Sign-Off, Amendments, and Audit
- Shift sign-off is performed by a Supervisor after reviewing conflicts and provisional items. Sign-off can proceed with unresolved items only if an explicit "sign off with exceptions" permission/policy is enabled (default: blocked).
- The sign-off snapshot is the immutable record of what was signed: JSON payload + SHA-256 hash stored in `shift_signoffs`.
- Post-sign-off corrections do not rewrite the snapshot or raw stops. They are recorded as append-only rows in `audit_amendments` with old/new value, user, timestamp, and reason.
- Amendment permissions are restricted to Supervisor/Manager roles and are always visible in shift audit view and exports.
- System clocks on tablets may drift; server time is authoritative for `server_received_at`/audit timestamps, while client timestamps are retained for sync/LWW context.

## 7. Operational & Reliability
- SQLite runs in WAL mode with foreign keys enabled; regular file-level backups are scheduled during low-traffic windows.
- Single-node deployment is acceptable for v1 (one plant/cell). Recovery objective: restore last backup + replay available logs.
- The application exposes health/logging sufficient to diagnose sync failures, conflict backlog, and failed sign-offs.
- This design assumes moderate data volume (hundreds to low thousands of stops/day) suitable for SQLite on local hardware.