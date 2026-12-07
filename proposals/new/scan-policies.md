# Proposal: Scan Policies (selective scheduled vulnerability scanning)

Author: [@beobeodev](https://github.com/beobeodev)

Discussion: this pull request

## Abstract

This proposal adds **scan policies** to Harbor. A scan policy is a named, system-level rule that selects a subset of artifacts with filters (projects, repository pattern, tag pattern, labels, pushed or pulled within N days) and scans them on a cron schedule or on demand. Policies sit next to the existing global "Scan All" schedule and do not change it, so existing installations behave exactly as before.

## Background

Today Harbor offers two ways to scan artifacts automatically:

1. **Scan on push**, configured per project (`auto_scan`).
2. **Scan All**, a single system-wide schedule (`/api/v2.0/system/scanAll/schedule`) that scans every artifact in the registry.

On large registries, Scan All is expensive. One run can take hours, compete with replication, GC and other jobs for jobservice workers, and put heavy load on the database. Many teams only need to rescan a part of the registry on a schedule, for example production projects, release tags, or images that were pushed or pulled recently. The only options today are to scan everything or nothing.

Harbor already models scheduled bulk work as policies (replication, tag retention, P2P preheat). This proposal brings selective vulnerability scanning into the same policy model, while keeping full backward compatibility with Scan All.

Related, but out of scope here: community#212 (scan continuously based on the last scan time) and harbor#24197 (a dedicated bulk queue for Scan All jobs). See [Open issues](#open-issues).

## Proposal

### Concepts

A **scan policy** has:

| Field | Description |
|---|---|
| `name` | Unique, required. |
| `description` | Optional. |
| `enabled` | A disabled policy keeps its configuration but never runs: it is not scheduled, and "run now" returns `412 Precondition Failed`. |
| `filters` | Selects which artifacts are scanned (see below). |
| `trigger` | `manual`, or `scheduled` with a cron expression (same format as the Scan All schedule). |

Policies are **system-level** and managed by system administrators, like Scan All today.

### Filters

All filters are optional and are combined with **AND**. An unset filter, an empty list or a `0` day count means "no constraint". A policy with no filters selects the same artifacts as Scan All.

| Filter | Type | Semantics |
|---|---|---|
| `project_ids` | list of IDs (max 100) | Artifacts in any of these projects. Unset means all projects. |
| `repository` | doublestar pattern | Repository name without the project prefix, for example `team-a/**`. |
| `tag` | doublestar pattern | The artifact has at least one tag that matches. **Untagged artifacts are excluded** when this filter is set. |
| `label_ids` | list of IDs (max 20) | The artifact has **all** of these labels. |
| `pushed_within_days` | int (0-3650) | The artifact was pushed within the last N days. `0` (the default) disables this filter. |
| `pulled_within_days` | int (0-3650) | The artifact was pulled within the last N days. `0` (the default) disables this filter. It requires pull-time updates to be enabled (see below). |

**Fail closed on deleted references.** Projects and labels can be deleted after a policy is saved. A deleted reference must never make a policy select more artifacts than it did when it was saved:

* **Projects** are an OR list, so dropping one narrows the selection. When some referenced projects are gone, the run uses the remaining ones and records the missing IDs in the execution summary. When **all** of them are gone, the run ends with an `Error` status and the policy is automatically disabled. It never widens to "all projects".
* **Labels** are an AND list, so dropping one would widen the selection (a policy requiring A and B would match artifacts with only A). When **any** referenced label is gone, the run ends with an `Error` status, records the missing IDs, and the policy is automatically disabled until an administrator updates its labels.

### Triggers and executions

Each run of a policy is an **execution**. Every scanned artifact is a **task** of that execution, using the existing task/execution framework.

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler (cron)
    participant A as Admin / API
    participant C as Scan policy controller
    participant SC as Scan controller
    participant J as Jobservice
    S->>C: scheduled trigger (policy id)
    A->>C: POST /system/scanPolicies/{id}/executions (run now)
    C->>C: guards: exists, enabled, not already running (per-policy lock)
    C->>C: resolve filters → SQL query + in-memory matcher (fail closed)
    C->>SC: ScanArtifacts(vendor=SCAN_POLICY, vendor_id=policy id, query, matcher)
    SC->>SC: iterate matching artifacts in batches
    SC->>J: submit one scan job per artifact (existing IMAGE_SCAN path)
    J-->>SC: task status updates → execution status + summary
```

* **One run per policy at a time.** A cron trigger fires while the policy is still running: the trigger is skipped and logged. "Run now" on a running policy returns `409 Conflict`.
* **Overlap between policies.** An artifact already being scanned by another policy, by Scan All, or by a manual scan is counted as `conflict` in the summary, as Scan All does today. It is not scanned twice.
* **Stop.** A running execution can be stopped, as Scan All executions can today.
* **Summary.** Each execution records `total`, `submit`, `conflict`, `precondition`, `unsupport` and `unknown` counts, and the IDs of deleted references in `missing_refs`.
* **Retention.** Old policy executions are cleaned up by the existing execution sweeper. The default is to keep 1 per policy (configurable with `SCAN_POLICY_EXECUTION_RETENTION_COUNT`). The sweeper keeps any task that still owns an artifact's current scan report. This matters because a scan report's status comes from the task that produced it, and deleting that task would show the report as `Error`. Policies with time-based filters leave artifacts behind whose latest report came from an older run, so this case is common.

### API (draft)

All paths are under `/api/v2.0`. Names are open for discussion.

| Method & path | Description |
|---|---|
| `GET /system/scanPolicies` | List policies (pagination, `q` on name) |
| `POST /system/scanPolicies` | Create |
| `GET /system/scanPolicies/{policy_id}` | Get |
| `PUT /system/scanPolicies/{policy_id}` | Update (reschedules when the cron or `enabled` changes) |
| `DELETE /system/scanPolicies/{policy_id}?force=false` | Delete. `409` while a run is active, unless `force=true`, which stops the run first |
| `POST /system/scanPolicies/{policy_id}/executions` | Run now |
| `GET /system/scanPolicies/{policy_id}/executions` | List executions |
| `GET /system/scanPolicies/{policy_id}/executions/{execution_id}` | Execution detail |
| `PATCH /system/scanPolicies/{policy_id}/executions/{execution_id}` | Stop (`{"status":"Stopped"}`), like preheat executions |

Execution endpoints return `404` unless the execution belongs to the policy in the path.

Example policy:

```json
{
  "name": "prod-weekly",
  "description": "Weekly rescan of production release images",
  "enabled": true,
  "filters": {
    "project_ids": [3, 7],
    "repository": "**",
    "tag": "release-*",
    "label_ids": [],
    "pushed_within_days": 0,
    "pulled_within_days": 0
  },
  "trigger": { "type": "scheduled", "cron": "0 0 2 * * 0" }
}
```

Validation (`400`):
* missing name
* bad pattern
* day value out of range
* too many project or label IDs
* `scheduled` without a valid cron
* the per-instance policy limit (proposed: 100) is reached

A name conflict returns `409`.

The default-scanner requirement applies only to actions that start scans: run now, and enabling a scheduled policy. Listing, disabling and deleting policies keep working without a scanner, so admins can clean up after removing one.

### RBAC

A new **system** resource `scan-policy`, with actions `create`, `read`, `update`, `delete`, `list`, `stop`, granted to system administrators.

* It is **not** robot-assignable in this first version.
* Existing `scan-all` permissions, including those already granted to system robot accounts, are unchanged and do **not** grant access to policies.

### Audit log

Creating, updating and deleting a policy is recorded in the audit log, with the operator, via the existing audit-log extension mechanism.

### UI

Under **Interrogation Services › Vulnerability**, the existing "Schedule to scan all" block stays as it is. A new **Scan policies** section is added below it.

![Scan policies list](images/scan-policies/scan-policy-list.svg)

![Create / edit scan policy](images/scan-policies/scan-policy-edit.svg)

* **List:** a datagrid with name, filter summary, trigger, enabled state, last execution, and row actions (edit, run now, executions, stop, delete).
* **Create / edit modal:**
  * fields: name, description, project multi-select, repository and tag patterns, label multi-select, pushed/pulled within N days, trigger (reusing the existing cron editor), enabled
  * client-side validation that mirrors the API caps
  * inline warnings for coverage gaps (see below)
* **Executions view:** status, trigger, start and end time, summary counts, and stop.

### Coverage gaps admins should know

Policies select a **subset** by design. These cases are documented and shown in the UI:

* With a `tag` filter, untagged artifacts (pushed or pulled by digest only) are **not** scanned.
* `pulled_within_days` relies on the artifact pull time. When `pull_time_update_disable` is on, pull times are not updated, so the filter cannot match recently pulled images. The API accepts the filter and documents this limitation; the UI disables the field and explains why.
* Accessories (signatures, SBOMs and similar) are not scanned by policies, the same as Scan All.
* Scan on push is unaffected. Per-project `auto_scan` still scans new pushes.

## Non-Goals

* Changing, deprecating or migrating the existing Scan All schedule or its API.
* Project-level policies managed by project admins (possible follow-up).
* Event triggers. Scan on push already covers new pushes.
* Filters on vulnerability data (for example "only rescan artifacts with critical CVEs") or on the last scan time (see community#212).
* Changing scanner adapters or the scan job itself.

## Rationale

**Why policies instead of a scope on Scan All?** Harbor already models scheduled bulk work as policies: replication, tag retention, P2P preheat. Each has filters, a trigger, and executions with tasks. Scan policies follow the same model:
* Admins can keep several independent schedules, for example weekly for production and hourly for recent pushes.
* Every run is visible per policy.
* The design reuses proven building blocks: the scheduler, the task/execution framework, and doublestar filters.

A single scope attached to Scan All, for example via a request header or an extra field, would allow only one scope at a time. A header would also be invisible in the API schema and limited by header size.

**Why system-level first?** Scan All is a system-admin feature (`scan-all` resource), and scanning cost is a system-wide concern: shared scanner capacity and jobservice workers. Project-level policies can come later on the same model.

**Why a new vendor type (`SCAN_POLICY`)?** Each policy needs its own schedule and its own execution history. Schedules are unique per `(vendor_type, vendor_id)`, and Scan All uses `SCAN_ALL` with vendor ID 0. Using `SCAN_POLICY` with `vendor_id = policy id` keeps the Scan All APIs, metrics and their single-schedule assumption untouched.

**Why a new RBAC resource?** Mapping policy operations onto `scan-all` would silently give every existing robot account with a `scan-all` grant the power to create recurring scans, or to disable policies. A new resource keeps existing grants meaning exactly what they mean today.

**Alternatives considered:**
* **Replace Scan All with a built-in "all artifacts" policy now.** This is closer to "scan all should be replaced with scan policies", but it needs data migration of existing schedules and a compatibility facade for `/system/scanAll/*`, and it is riskier for a first version. This proposal keeps both side by side and leaves the end state open (see below).
* **Continuous scanning based on the last scan time (community#212).** This spreads load over time and fits well with policies. It could become a later trigger type.

## Compatibility

* **API:** additive only. `/system/scanAll/*`, its schedule, metrics and behavior are unchanged.
* **Database:** one new table, `scan_policy`. Existing data is not migrated. No existing columns change.
* **RBAC:** a new `scan-policy` resource. Existing roles and robot permissions are unchanged.
* **Upgrade:** no action needed. Installations without policies behave exactly as before.
* **Downgrade:** Harbor has no down migrations. **Before** downgrading, on the newer version, disable or delete every scan policy and stop any running policy execution. This goes through the scheduler, which stops the periodic Jobservice job before it deletes the schedule record. Deleting `schedule` rows directly with SQL is not enough, because it skips that step and leaves periodic jobs behind. The `scan_policy` table can then be dropped or left in place.
* **Selection:** a policy with no filters selects the same artifacts as Scan All. Both skip accessories.

## Implementation

[@beobeodev](https://github.com/beobeodev) implements this in three PRs, after this proposal is accepted:

1. **Backend**
   * migration (`scan_policy` table), model, DAO, manager and filter matcher (`src/pkg/scan/policy`)
   * policy controller with scheduling, guards, fail-closed filters, per-policy lock, and ownership-checked execution APIs
   * a behavior-preserving refactor of the Scan All loop into a shared `ScanArtifacts`; list errors now mark an execution as Error instead of Success
   * the `SCAN_POLICY` vendor type and report-aware sweeping
   * swagger, handlers, the `scan-policy` RBAC resource and the audit-log resolver
   * unit tests, including a Scan All regression test
2. **Portal:** list, create/edit modal, executions view, i18n keys and component specs.
3. **Tests and docs:** Python API e2e tests for scoped runs, stop, disable, fail-closed and permissions. Admin documentation goes to goharbor/website.

Because the Scan All loop is refactored, the backend PR will be rebased on harbor#24197 (bulk queue) if that lands first. Policy scans would then use the same queue.

## Open issues

1. **End state of Scan All.** Should Scan All eventually become a built-in "all artifacts" policy, with `/system/scanAll/*` as a facade, as the original review suggested? This proposal keeps them separate for the first version. Maintainer guidance is welcome.
2. **API naming.** Are `/system/scanPolicies` and `scan-policy` acceptable, or is another convention preferred (for example `/system/scan/policies`)?
3. **RBAC.** Should `scan-policy` be robot-assignable from the start, or later?
4. **Report-aware sweeping for `SCAN_ALL`.** Scan All has the same latent issue: sweeping a task that owns a report's current UUID makes the report show `Error`. It is masked today because every run rescans everything. Should the report-aware sweeper apply to `SCAN_ALL` too?
5. **Limits.** Are the proposed caps reasonable (100 policies, 100 projects and 20 labels per policy)? Should there be a minimum cron interval?
6. **Bulk queue (harbor#24197).** Should policy scans always use the bulk queue when it exists?
7. **Future scope.** Project-level policies, CVE-based filters, and a continuous trigger (community#212).
