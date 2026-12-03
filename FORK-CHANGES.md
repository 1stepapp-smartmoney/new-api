# Fork Customizations vs Upstream

This document tracks **local-only changes** in this fork that are not yet in
the upstream `QuantumNous/new-api` repository. It exists to help future
upstream merges decide whether a local patch can be **dropped in favour of an
official upstream solution** that solves the same problem.

> Workflow on each upstream merge
>
> 1. After `git fetch upstream && git merge upstream/main`, open this file.
> 2. For every entry below, run the listed "Upstream adoption check" command.
> 3. If upstream now ships an equivalent solution, **drop the local patch**
>    (revert the local commit, prefer upstream's implementation) and remove
>    the row from this file. Note the removal in the commit message so the
>    change is auditable.
> 4. If the local fix is still unique, leave the row in place.
>
> Keep entries sorted by the date the local change first landed (oldest first).

> **Recent upstream merges:**
>
> - **2026-12-02 → upstream rc.52** (62 commits, merged tag by tag rc.51 →
>   rc.52). Adoption check: **none of the active fork entries were adopted
>   upstream — all retained** (each entry's probe output is identical at rc.50
>   and rc.52). rc.51 merged clean. rc.52's only conflict was the tail of all
>   seven `web/src/i18n/locales/*.json` files, where §9's five
>   client-disconnect keys and upstream's new `Plugin routes` /
>   `{{on}} of {{total}} on` were appended at the same spot. Both sets were
>   kept; the two sign-in agreement keys on the fork side of the hunk were
>   dropped there because rc.52 moved them elsewhere in the file (keeping them
>   would duplicate the keys). Upstream also touched files the fork shares
>   (`controller/misc.go`, `router/api-router.go`,
>   `middleware/access_token_routes.go`, `router/access_token_scope_test.go`,
>   the usage-log columns and details dialog); §1/§4/§9/§10/§11 code survived
>   the auto-merge. rc.52 splits the plugin API into a third independent module,
>   `pluginkit/`, which also has to build on its own with `GOWORK=off`.
>   *Tooling note:* `bun run typecheck` is `bun check -b` and needs bun 1.4.4
>   (`packageManager`); the `oven/bun:1` image (1.3.x) has no `check`
>   subcommand, and `bunx tsc` there fetches an unrelated `tsc` package.
> - **2026-11-13 → upstream rc.50** (150 commits, tag `v1.0.0-rc.50`, direct
>   merge; rc.45–rc.50 skipped as tags). Adoption check: **none of the active
>   fork entries were adopted upstream — all retained.** Only one textual
>   conflict: `model/usedata.go` (§1) — upstream added `cache_read_tokens`/
>   `cache_creation_tokens` aggregation to the four quota_data queries; the
>   fork's conditional `model_name = ?` structure was kept with upstream's new
>   columns layered in. Notable auto-merges verified by marker counts:
>   §8 telemetry survived upstream's stream_scanner rewrite (the new ping
>   goroutine adds its own disconnect watch; the main-loop `Context.Done()` case
>   still carries `MarkClientGone`), §1's `models-filter-dialog.tsx` moved to
>   `components/models/` and the rename carried `min-w-[20rem]`/
>   `getQuotaDataModels`/`ALL_MODELS_VALUE` with it, §3 moved to
>   `dashboard/lib/charts.ts` (`expandPalette` intact), §10's
>   `platform_request_id` column and middleware untouched. Six fork i18n keys
>   (All Modes / Data Filters / Filter by IP / Filter by model / Non-Stream
>   Only / Stream Only) were missing from `zh-TW.json` since earlier merges and
>   are now added, completing all seven locale files. OOM context: rc.50 brings
>   upstream's own body-pipeline memory work (`common/body_storage.go` disk
>   mode, moego zero-copy parse, per-attempt outbound cursors, h2 health
>   checks) — Tokyo heap profile re-measure pending before deciding whether the
>   `Content`-boxing fix is still needed.
> - **2026-10-17 → upstream rc.44** (219 commits, merged tag by tag rc.37 →
>   rc.44). Adoption check: **none of the 9 active fork entries were adopted
>   upstream — all retained.** rc.37/rc.40/rc.41 merged clean; the rest needed
>   the fork re-applied on top of upstream refactors:
>   - **rc.44 replaced the positional `GetAllLogs`/`GetUserLogs` parameters with
>     a shared `model.LogFilter` + `LogFilter.apply`**, and added a streaming
>     log export (`ExportAllLogs`/`ExportUserLogs` → `StreamAllLogs`/
>     `StreamUserLogs`). §4's IP filter and §7's `is_stream` filter became
>     `LogFilter.Ip`/`LogFilter.IsStream`, read in `logFilterFromQuery`, so the
>     list and the export honour them alike. **Security fix needed by the
>     merge:** the export marshals whole `Log` rows, `ip` included. Upstream
>     records an IP only on a user's opt-in, but §4 records every request's IP
>     and reserves it for root, so `exportLogs` now strips `ip` for non-root
>     callers too — otherwise a non-root admin (export all) or a user (export
>     own) could collect IPs by exporting instead of listing. Covered by the
>     upstream export DB matrix, extended with §4/§7 cases and verified on
>     SQLite 3.50.4, MySQL 8.0.46, PostgreSQL 16.15 and ClickHouse 26.8.29.10.
>   - **rc.44 also requires every `/api` panel route to declare an
>     access-token scope** (`router/access_token_scope_test.go`). §1's
>     `GET /api/data/models` is declared `usage:read` in
>     `middleware/access_token_routes.go`; §10's `POST /api/v3/consumes` and
>     `GET /api/v1/balance` are listed as exempt (they authenticate a dedicated
>     API key through `ReconciliationAuth`, never a dashboard credential).
>   - rc.39 rewrote `common-logs-columns.tsx` (columns now built inside a
>     `useMemo`); §4's root-only IP column and §9's client-disconnect icon
>     were grafted onto the new structure. §9 picked up upstream's new
>     `isSyncTask` prop on `StreamTpsCell`.
>   - rc.42 null-guarded `scheme?.scheme` in `getDashboardChartColors`; §3
>     keeps `expandPalette` on top of it.
>   - rc.43 switched server log lines to `common.LogText` (i18n of server logs
>     by `DEFAULT_LANGUAGE`); §11's audit-log hook adopted it there. §11's own
>     report lines stay plain `fmt.Sprintf` — `LogText` only translates, and
>     nothing enforces it.
>   - `upstream/main` was 22 commits past rc.44 at merge time; they were left
>     for the next release, as production only runs tagged releases.
>
>   *Tooling notes:* run frontend tests under **Node**, not the `oven/bun`
>   image: without a `node` binary Bun executes `vitest` itself and four suites
>   fail to load (`undefined is not an object (evaluating 'z.object')`), while
>   the same suites pass under `node:22`. `bun run lint` reports ~165 errors
>   that all predate the fork (identical code upstream); only lint findings in
>   fork-touched files are ours to fix.
>
> - **2026-09-09 → upstream rc.36** (105 commits). Adoption check: the fork's
>   substantive entries were **not** adopted upstream and are all retained, but
>   upstream did land its own **root-scoped log views**, so part of §4's frontend
>   plumbing was dropped in its favour: `useLogsViewScope()` now returns
>   `isRootView` / `viewAccess`, which replaces the fork-only `useIsRoot` hook —
>   `web/src/hooks/use-root.ts` was deleted and both the IP column and the IP
>   filter now gate on `isRootView`. Note the behaviour nuance: gating moved from
>   "user is root" to "the current log view is the root view", so a root user
>   looking at the personal view no longer sees the IP column/filter. The backend
>   remains the security boundary and still gates on `role >= RoleRootUser`.
>   Other churn: upstream replaced the log `other` map with a visibility-scoped
>   `*model.LogOther` (`SetPublic`/`SetAdmin`/`SetRoot`) and moved audit logs to a
>   separate table, so §8's telemetry now writes via `other.SetPublic(...)`, and
>   `controller/log.go` combines the fork's IP stripping with upstream's
>   `FormatAdminLogs`/`FormatRootLogs`. §9 kept its client-disconnect indicator
>   and picked up upstream's new `isTask` prop on `StreamTpsCell`.
>
>   *Tooling note:* the frontend typecheck must be run with the **repo root**
>   mounted, not just `web/` — `web/src/features/pricing/lib/__tests__/` imports a
>   fixture from `pkg/billingexpr/testdata/`, so a `web/`-only mount reports two
>   bogus TS errors.
>
> - **2026-08-15 → upstream rc.24** (37 commits). Adoption check: **none of the
>   active fork entries were adopted upstream — all retained.** The merge itself
>   was conflict-free. One upstream defect had to be fixed locally: upstream
>   bumped `dompurify` 3.4.11 → 3.4.13 in `web/package.json` **without
>   regenerating `web/bun.lock`** (their lockfile still pins 3.4.11), which
>   breaks `bun install --frozen-lockfile` — used by `Dockerfile:5` and every
>   CI workflow, so the production image build fails. Fixed by regenerating
>   `web/bun.lock`. Re-check on the next merge: if upstream ships its own
>   lockfile fix, drop ours in favour of theirs.
>
> - **2026-08-05 → upstream rc.23** (69 commits). **Breaking upstream change:
>   the frontend was restructured** — `web/classic/` was deleted outright and
>   the default frontend was promoted from `web/default/` to `web/` (bun
>   workspace collapsed to a single package). Adoption check: **none of the
>   remaining fork entries were adopted upstream — all retained**; git's rename
>   detection carried §1/§3/§4/§7/§9 into `web/src/` automatically. **§2 was
>   retired** (its host, the classic UI, no longer exists upstream and
>   production had already stopped serving it). Other churn: §9's stream-status
>   section adopted upstream's `84834eee8 feat(logs): expose stream status to
>   log owners` (dropped the `props.isAdmin` gate) while keeping the fork's
>   `client_gone` display condition and disconnect detail rows; `.dockerignore`
>   updated for the single-package layout. All `web/default/` paths in this
>   file were rewritten to `web/`.
>
> - **2026-06-24 → upstream rc.14** (86 commits: ClickHouse log DB, dashboard
>   traffic-flow sankey, compact `<Dialog>` wrapper, log-deletion refactor,
>   audit auth-method tracking). Adoption check: **none of the 9 fork entries
>   were adopted upstream — all retained.** Notable churn that required
>   re-applying fork code on top of upstream refactors: §1 (dashboard sankey +
>   aggregated quota queries + new Dialog wrapper), §3 (`getVChartDefaultColors`
>   → `getDashboardChartColors`), §5 (`common.UsingMySQL` removed → log-DB-type
>   flag), §7 (filter-bar `CommonLogDraft` rework), §9 (details-dialog +
>   columns restructure). The §8 drain-mode feature was already dropped in the
>   prior rc.11 merge.

---

## Active local customizations

### 1. Dashboard data filter — `model_name` parameter

- **Why**: Upstream's data dashboard (both classic and default UI) supports
  filtering quota statistics by username (admin only) but not by model name.
- **Local commits**:
  - `86766be4 feat(dashboard): support model filter on data dashboard` (classic UI + backend)
  - `a2bc1850 feat(default-dashboard): add model filter to dashboard analytics` (default UI)
- **Touched files**:
  - Backend: `model/usedata.go` (`GetDistinctModelNames`, `model_name` filter
    on `GetAllQuotaDates` / `GetQuotaDataByUsername` / `GetQuotaDataByUserId`
    / `GetQuotaDataGroupByUser`), `controller/usedata.go`
    (`GetQuotaDataModels`), `router/api-router.go` (`GET /api/data/models`),
    `middleware/access_token_routes.go` (declares that route `usage:read`,
    like `/api/data/self`, since rc.44 requires every panel route to).
  - Classic UI: `web/classic/src/components/dashboard/modals/SearchModal.jsx`,
    `web/classic/src/hooks/dashboard/useDashboardData.js`,
    `web/classic/src/components/dashboard/index.jsx`.
  - Default UI: `web/src/features/dashboard/{api.ts,types.ts,constants.ts}`,
    `web/src/features/dashboard/lib/filters.ts`,
    `web/src/features/dashboard/components/models/models-filter-dialog.tsx`.
  - i18n: keys `"条件筛选"` / `"模型"` / `"全部模型"` (classic);
    `"Filter by model"` / `"Data Filters"` (default).
- **Upstream adoption check**:
  ```bash
  # If any of these show output, upstream may have added equivalent support.
  git log upstream/main -- model/usedata.go controller/usedata.go \
    | grep -iE "model_name|GetDistinctModelNames"
  git grep -n "model_name" upstream/main -- 'web/src/features/dashboard/*'
  ```

### 2. ~~Classic UI dashboard — "条件筛选" labeled filter button~~ (RETIRED — rc.23)

- **Status**: **Removed in the rc.23 merge (2026-08-05).** Upstream deleted the
  entire classic frontend and promoted the default frontend from `web/default/`
  to `web/` (bun workspace collapsed from multi-package to a single package).
  With `web/classic/` gone upstream, this customization has no host file left;
  production had already stopped serving the classic UI, so it was dropped
  rather than maintained as a fork-only frontend.
- **What was removed**: `web/classic/` in its entirety (the 12 conflicted files
  were resolved by accepting upstream's deletion), including
  `DashboardHeader.jsx` and the 7 classic i18n locale files.
- **Numbering**: section number **2** is retained (not renumbered), consistent
  with [[§5]]; code comments elsewhere reference the fork numbering.

### 3. Default-UI charts — distinct colors when series > theme palette

- **Why**: Theme exposes only 5 chart colors (`--chart-1` .. `--chart-5`).
  Upstream's `getVChartDefaultColors` and `processUserChartData` extend the
  palette with `colors[index % colors.length]`, so the 6th model/user is
  rendered with the **exact same color** as the 1st. With 10+ models or
  10+ top users the four model charts (distribution bar/area, pie, trend,
  ranking) and both user charts become unreadable.
- **Local commit**: `fd70fd71 fix(default-dashboard): avoid duplicate model/user colors when series > palette`
- **Touched files**: `web/src/features/dashboard/lib/charts.ts` only.
- **Fix approach**: new helpers `generateDistinctColors()` (golden-angle hue
  rotation + 4 saturation/lightness bands) and `expandPalette()`. The first N
  slots keep the brand theme colors (so the ≤5-series case is unchanged);
  beyond that the helpers emit non-colliding HSL colors. Used by both
  `getDashboardChartColors` (model charts; upstream renamed this from
  `getVChartDefaultColors` in rc.14) and the `userColorRange` branch in
  `processUserChartData`.
- **Upstream adoption check**:
  ```bash
  # If upstream changes the palette-extension logic, compare diff.
  git log upstream/main --oneline -- web/src/features/dashboard/lib/charts.ts
  git show upstream/main:web/src/features/dashboard/lib/charts.ts \
    | grep -nE "index % .*\.length|generateDistinct|expandPalette|HSL|getDashboardChartColors"
  ```
  If upstream introduces an equivalent palette generator (regardless of
  algorithm), drop the local `generateDistinctColors` / `expandPalette`
  helpers and adopt theirs.

### 4. Force-record client IP for every request log + IP filter on log search

- **Why**: Upstream gates IP recording on a per-user `record_ip_log` opt-in
  (default off, set in the user's notification preferences). Operators who
  need IP for audit / abuse / risk-control on every request can't get it
  unless every user toggles the switch. The log search API and UI also had
  no `ip` filter, so even when IP was recorded, admins could not search by
  it.
- **Local commits**:
  - `feat(log): force-record IP + add ip filter to log search`
  - `feat(log): restrict IP visibility and filter to root role`
- **Touched files**:
  - Backend: `common/constants.go` (new `ForceRecordIpLog` global),
    `common/init.go` (read `FORCE_RECORD_IP_LOG` env var),
    `model/log.go` (`RecordErrorLog` / `RecordConsumeLog` honour the global
    before consulting the per-user setting; `LogFilter.Ip`, applied in
    `LogFilter.apply` with exact-match or wildcard `1.2.*` LIKE, so the list
    and the export share it),
    `controller/log.go` (`logFilterFromQuery` reads `?ip=` only when
    `role >= RoleRootUser`, for `/api/log/`, `/api/log/self` and both
    exports; strips `Log.Ip` for non-root callers from the list responses
    **and from every exported row**, and unconditionally for the token-auth
    `GetLogByKey` endpoint).
  - Default UI: root gating comes from upstream's
    `useLogsViewScope().isRootView` (the fork's own `web/src/hooks/use-root.ts`
    was retired in the rc.36 merge once upstream shipped root-scoped log views),
    `web/src/features/usage-logs/types.ts` (`CommonLogFilters.ip`),
    `…/lib/filter.ts`, `…/lib/utils.ts`, `…/lib/columns.ts`
    (column factory now takes `isRoot`),
    `…/components/common-logs-filter-bar.tsx` (IP input wrapped in
    `{isRoot && …}`, `expandedFilterCount` only counts `ip` for root),
    `…/components/columns/common-logs-columns.tsx`
    (`useCommonLogsColumns` accepts `isRoot`, threads it into the details
    dialog, and renders a root-only `id: 'ip'` column with truncated
    monospace cell + tooltip + sensitive-visible masking),
    `…/components/dialogs/details-dialog.tsx`
    (`showAdminIp` simplified to `!!log.ip && isRoot`),
    `…/components/usage-logs-table.tsx` (takes `isRootView` from
    `useLogsViewScope()` and passes it through), `web/src/routes/_authenticated/usage-logs/$section.tsx`
    (`ip` in search-params zod schema).
  - i18n: new key `"Filter by IP"` across all 6 default-UI locale files.
- **Behaviour**:
  - When `FORCE_RECORD_IP_LOG=true` is set in `.env`, every consume/error
    log row gets `c.ClientIP()` regardless of the user's preference. With
    `false` (default) the upstream behaviour is preserved exactly.
  - Viewing and filtering IPs is **root-only**. Non-root admins and
    regular users:
    1. don't see the "Filter by IP" input at all in the usage-logs UI,
    2. don't see an "IP Address" column in the log table,
    3. don't see the "IP Address" row in the log details dialog,
    4. receive log payloads with the `ip` field empty,
    5. can't bypass via URL: `?ip=` is silently ignored, and the field
       is stripped from the response,
    6. can't bypass via the log export: exported rows carry an empty `ip`
       (an admin's "export all" and a user's "export own" alike).
  - Root sees: input filter accepting exact (`157.15.200.38`),
    suffix (`*.108.196`), prefix (`192.169.*`) or arbitrary wildcard
    (`192.169.*`) — the wildcard `*` is converted to a SQL `LIKE %`.
    The `logs.ip` column already has a DB index, so filtering is fast.
- **Privacy note**: Forcing IP recording is a deliberate operator decision;
  document it in your privacy policy before flipping the switch. Even with
  recording on, only the operator (root) can read IPs through the UI/API.
- **Upstream adoption check**:
  ```bash
  # If upstream adds an operator-level IP recording toggle or an ip filter,
  # both can be dropped.
  git log upstream/main --oneline -- model/log.go controller/log.go \
    common/constants.go common/init.go \
  | grep -iE "record_ip_log|RecordIpLog|FORCE_RECORD_IP|filter.*ip|ip.*filter"
  git grep -n '"ip"' upstream/main -- controller/log.go model/log.go
  git grep -n "filter.*ip\\|placeholder.*[Ii][Pp]" upstream/main \
    -- 'web/src/features/usage-logs/*'
  ```
  If upstream lands an equivalent operator toggle and an `ip` query
  parameter, drop the local diff and switch to the upstream knob.

### 5. ~~MySQL USE INDEX hint for log queries filtered by username~~ (RETIRED — rc.21)

- **Status**: **Removed in the rc.21 merge (2026-07-14).** Production moved its
  log database to ClickHouse (`LOG_SQL_DSN=clickhouse://…`). The MySQL optimizer
  mis-estimation this hint worked around does not exist on ClickHouse, and
  ClickHouse does not accept `USE INDEX` syntax. The helper was already gated to
  MySQL-only (`UsingLogDatabase(MySQL)`), so it was already a no-op on ClickHouse;
  with no MySQL log DB in use, the whole mechanism became dead code and was dropped.
- **What was removed**: the `logsTableExprForUsername(username)` helper in
  `model/log.go` and its two call sites in `GetAllLogs` / `SumUsedQuota`, which
  now use plain `LOG_DB.Table("logs")` (matching upstream). Upstream's
  `COALESCE(sum(...), 0)` NULL-guards in `SumUsedQuota` are preserved.
- **Orphaned MySQL indexes**: the manually-created `idx_username_created_type`
  (username, created_at, type) and `idx_user_created` (user_id, created_at) on
  any legacy MySQL `logs` table are no longer referenced by code. They are
  harmless if left; drop at leisure. ClickHouse handles these queries via its
  `(created_at, request_id)` primary key + monthly partitioning — see §4/§8 notes
  and the ClickHouse log store.
- **Numbering**: section number **5** is retained (not renumbered); code comments
  and later sections reference the fork numbering, so §6–§9 keep their numbers.

### 6. Multi-header fallback for `upstream_request_id`

- **Why**: Upstream's relay layer only reads `X-Oneapi-Request-Id` from
  the upstream response when populating the `upstream_request_id` log
  column. That header is set only when the upstream is itself another
  new-api instance. Real providers (Anthropic, OpenAI, Azure) and edge
  proxies (Cloudflare) use different header names, so the column stayed
  empty for >99% of production traffic, making post-hoc reconciliation
  with upstream invoices impossible.
- **Local commit**: `fix(log): try multiple upstream trace headers when
  populating upstream_request_id`.
- **Touched files**: `relay/channel/api_request.go` only.
- **Behaviour**: After the upstream response arrives, try
  `X-Oneapi-Request-Id`, `X-Request-Id`, `Request-Id`, `Cf-Ray`,
  `Apim-Request-Id` in order; first non-empty value wins. No DB schema
  change required — `upstream_request_id` is already `VARCHAR(128)` with
  an index, easily fits all known trace-id formats (longest UUID is
  ~36 chars).
- **Upstream adoption check**:
  ```bash
  git grep -n "Cf-Ray\|X-Request-Id\|Request-Id\|Apim-Request-Id" \
    upstream/main -- relay/channel/api_request.go
  ```
  If upstream picks up the same fallback chain (or implements an
  equivalent), drop the local diff.

### 7. `is_stream` query filter on log search APIs

- **Why**: Operators frequently need to scope log queries to streaming
  or non-streaming requests separately when triaging timeout/abort
  patterns (streaming has different lifecycle and failure modes). The
  underlying column already exists; only the query/filter plumbing
  was missing.
- **Local commit**: same as §6 — single commit `feat(log): add
  is_stream filter ...`.
- **Touched files**:
  - Backend: `model/log.go` adds `parseIsStreamFilter()` helper and the
    `LogFilter.IsStream` field, applied in `LogFilter.apply` (so the log
    export honours it too). `controller/log.go`'s `logFilterFromQuery`
    reads `?is_stream=` from the query string.
    Accepted values: `""`/`"all"` (no filter), `"stream"`/`"1"`,
    `"non_stream"`/`"0"`.
  - Default UI: `web/src/features/usage-logs/types.ts` adds
    `isStream` to `CommonLogFilters`; `lib/filter.ts` and `lib/utils.ts`
    propagate the value; `routes/.../$section.tsx` widens the search
    schema; `components/common-logs-filter-bar.tsx` renders a new
    Select (`All Modes` / `Stream Only` / `Non-Stream Only`) next to
    the existing IP input.
  - i18n: 3 new keys (`All Modes`, `Stream Only`, `Non-Stream Only`)
    in all 6 default-UI locale files.
- **Upstream adoption check**:
  ```bash
  git grep -n "is_stream" upstream/main -- model/log.go controller/log.go
  git grep -n "isStream" upstream/main -- \
    'web/src/features/usage-logs/*'
  ```

### 8. Annotate logs with client disconnect timing (stream + non-stream)

- **Why**: Support reconciliation needs to know *when* a client
  abandoned a request — not just *that* it did. For streams, the bare
  `end_reason='client_gone'` boolean can't answer "did the user get 2
  tokens or 200 before bailing?", which is the first question every
  refund / invoice ticket asks. For non-streaming, upstream's
  `http.NewRequest` uses `context.Background()` so `client.Do` finishes
  the call regardless of the downstream socket state — without
  annotation, the log row gives zero hint that the client wasn't
  around to read the answer.
- **Local commit**: `feat(log): record client-disconnect timing in
  stream and non-stream paths`.
- **Touched files**:
  - `relay/common/stream_status.go`: `MarkClientGone` now also takes
    an `atMs int64` arg and stores it in `ClientGoneAtMs`.
  - `relay/helper/stream_scanner.go`: small `elapsedMs(info)` helper
    derives the value from `info.StartTime`; passed at the
    MarkClientGone call site.
  - **Upstream churn note (rc.18 merge, 2026-07-07)**: upstream
    `153d7f01a fix: avoid stale stream writes after client disconnect
    (#5710)` rewrote this file (~137 lines): goroutine-lifecycle fix
    (unconditional `wg.Wait` via `cleanup()`, close `resp.Body` in
    cleanup), a bounded per-write `streamWriteTimeout`, and — matching
    this fork's own §8/dropped-drain conclusion — it **independently
    dropped drain-on-disconnect** (client gone ⇒ immediate cleanup, no
    billing for post-disconnect tokens). The scanner-loop no longer has
    its own client-disconnect case (upstream handles it via the main
    select + cleanup). The fork's `MarkClientGone(...)` telemetry was
    re-applied to the **main-loop** `c.Request.Context().Done()` case
    only (the single-shot select replaces the old `waitLoop`), where
    `info.ReceivedResponseCount` still reflects chunks delivered at
    disconnect.
  - `relay/common/relay_info.go`: new top-level `ClientDisconnected`
    + `ClientDisconnectedAtMs` fields on RelayInfo. Independent of
    stream/non-stream.
  - `relay/compatible_handler.go`: after `adaptor.DoResponse` returns
    (i.e. when the upstream is fully consumed), check
    `c.Request.Context().Err() != nil` and populate the RelayInfo
    fields. Works for both streaming and non-streaming code paths.
  - `service/log_info_generate.go`: new `appendClientDisconnectStatus`
    emits `other.client_disconnected = true` and
    `other.client_disconnected_at_ms = N` unconditionally when the
    flag is set. Streaming requests additionally get
    `stream_status.client_gone_at_ms` (the stream-scoped version),
    which is slightly redundant but lets a single log row be read
    self-sufficiently regardless of which code path produced it.
- **Effect on log row**:
  - **Non-stream** + client disappeared mid-wait: `other` gains
    `client_disconnected: true, client_disconnected_at_ms: 8420`.
    Billing fields reflect the full upstream response (provider
    finished generating before we knew the client was gone).
  - **Stream** + client_gone: `stream_status` carries
    `{end_reason: "client_gone", status: "error", client_gone: true,
    client_gone_at_chunks: 142, client_gone_at_ms: 12480}`. Billing
    reflects what the client received before disconnecting (matches
    upstream invoice — providers stop billing the moment our HTTP
    connection closes). The `client_gone_at_*` fields let support
    answer "how much did they actually get" without re-running the
    request.
  - **Frontend rendering**: §9 makes the log-details dialog surface
    these fields whenever `client_gone` (or top-level
    `client_disconnected`) is true, independent of `status`. An amber
    `Unplug` icon also appears in the timing column.
- **Upstream adoption check**:
  ```bash
  git grep -n "ClientDisconnected\|client_disconnected_at_ms\|ClientGoneAtMs" \
    upstream/main
  git log upstream/main --oneline -- relay/compatible_handler.go \
    relay/common/relay_info.go service/log_info_generate.go \
  | grep -iE "client.disconnect|client.gone|drain|abort"
  ```

### 9. Surface client_gone / client_disconnected in log details UI

- **Why**: §8 makes the backend record disconnect timing on every
  affected log row, but the default-UI details dialog (`details-
  dialog.tsx`) only revealed `stream_status` when `status !== 'ok'`.
  That gate is correct for upstream-side errors but hides the
  client-gone marker when a stream cleanly ends after the client had
  already disconnected (rare but observed in practice — e.g. when
  upstream finished generating before noticing the dead socket).
  Operators reading log details for refund / reconciliation tickets
  need to see the disconnect fields independent of the upstream-side
  status.
- **Local commit**: `feat(ui): surface client_gone / client_disconnected
  in log details` (5b4a3fbb5).
- **Touched files** (all under `web/src/features/usage-logs/`):
  - `types.ts`: extend `LogOtherData.stream_status` with
    `client_gone`, `client_gone_at_chunks`, `client_gone_at_ms`,
    `client_gone_error`; add top-level `client_disconnected` and
    `client_disconnected_at_ms` on `LogOtherData`. All optional.
  - `components/dialogs/details-dialog.tsx`: open the Stream Status
    section whenever `client_gone === true` (in addition to the
    existing `status !== 'ok'` trigger). Section header switches
    between danger (red) and default styling based on `status`.
    Renders `Client Disconnected: Yes` + `Disconnect at Chunks` +
    `Disconnect at` (formatted via `formatUseTime`) + optional
    `Disconnect Error`. Adds a separate `Client Disconnect` section
    for non-stream rows that carry top-level `client_disconnected`.
  - `components/columns/common-logs-columns.tsx`: in the Timing column
    cell, add an amber `Unplug` tooltip whenever either
    `stream_status.client_gone` or top-level `client_disconnected`
    is true. Coexists with the existing red `CircleAlert` (gated on
    `stream_status.status !== 'ok'`) — both can appear on the same
    row, conveying "stream errored AND client was already gone".
  - i18n: `Client Disconnect`, `Client Disconnected`, `Disconnect Error`,
    `Disconnect at`, `Disconnect at Chunks` in all seven locale files.
    These were missing until 2026-11-16, so every language showed the
    English labels.
- **Effect**: Historical rows automatically benefit — every
  `end_reason='client_gone'` row now shows disconnect timing in the
  UI without DB migration.
- **Upstream churn note (rc.21 merge, 2026-07-14)**: upstream refactored the
  timing/stream cell into `<TimingMetricsCell>` + `<StreamTpsCell>`
  (`timing-metrics-cell.tsx`) and moved the red `CircleAlert` stream-error mark
  *inside* `StreamTpsCell`. The §9 amber `Unplug` client-disconnect indicator
  was re-grafted as a sibling next to `<StreamTpsCell>` in the is_stream cell
  (adopting upstream's component instead of the old inline JSX); the inline
  `CircleAlert` was dropped since `StreamTpsCell` now renders it. Coexistence
  with the error mark still holds. Separately, §5 (MySQL `USE INDEX`) was retired
  this merge — logs now live in ClickHouse (see §5).
- **Upstream adoption check**:
  ```bash
  # Skip this entry if upstream adopts both the backend annotation
  # (§8) and a frontend that renders client_gone / client_disconnected
  # independently of stream_status.status.
  git grep -n "client_gone\|client_disconnected" upstream/main \
    -- 'web/src/**'
  ```

#### ⚠ Operational trap — DO NOT delete `idx_logs_username`

The `Log` struct in `model/log.go` declares `Username string
\`gorm:"index;..."\``. GORM's AutoMigrate runs on every container
start and **automatically recreates** any indexes declared on the
struct that are missing from the live schema. On the production
~10 M-row `logs` table, recreating `idx_logs_username` takes
**~130 seconds** and blocks `/api/status`, marking the container
unhealthy during the rebuild.

Rules of thumb:
- **Do not** `ALTER TABLE logs DROP INDEX idx_logs_username` on any
  environment that has accumulated significant log volume.
- The single-column index can safely coexist with
  `idx_username_created_type` (~1.5 GB extra space). The Go-side
  `USE INDEX` hint above forces the correct index for the hot path
  regardless of which indexes are present.
- If you ever need to drop it (e.g. disk pressure), also strip the
  `index` tag from the `Username` struct field in the same commit;
  otherwise the next container start will silently rebuild it.

The compose file's healthcheck has `start_period: 180s` to make
this scenario survivable: if the index ever does need to rebuild,
the container won't be reported unhealthy and traffic-routing /
orchestrator behaviour stays normal during the migration.

### 10. Supplier reconciliation API (`/api/v3/consumes`, `/api/v1/balance`)

- **Why**: A customer platform reconciles the billing it recorded for its own
  users against ours, per "对账业务供应商渠道接口规范 V1.0". That spec puts this
  gateway on the **supplier** side: it must expose a paginated consume-detail
  feed and a balance endpoint, authenticated by a dedicated key, and every
  billed row must carry a correlation id the caller can match against its own
  ledger.
- **Touched files**:
  - `common/constants.go` / `common/init.go`: `PlatformRequestIdKey` context key,
    the configurable `PLATFORM_REQUEST_ID_HEADER` (default `X-Platform-Request-Id`),
    `MaxPlatformRequestIdLength`, and an independent
    `RECONCILIATION_RATE_LIMIT` / `_DURATION` bucket.
  - `middleware/request-id.go`: captures and sanitizes the caller-supplied
    correlation id (trimmed, control characters stripped, truncated by rune to
    the column width). Empty header name disables capture.
  - `model/log.go`: new indexed `platform_request_id` column, written by both
    `RecordConsumeLog` and `RecordErrorLog` so a failed call is reconcilable as
    "no charge" too.
  - `model/main.go`: the column in the ClickHouse `CREATE TABLE` plus an
    idempotent `ALTER TABLE logs ADD COLUMN IF NOT EXISTS` — `CREATE TABLE IF
    NOT EXISTS` never alters a table that an earlier deployment already created.
  - `model/reconciliation.go`, `dto/reconciliation.go`,
    `controller/reconciliation.go`, `middleware/reconciliation.go`,
    `router/api-router.go`: the endpoints themselves.
  - `router/access_token_scope_test.go`: both endpoints listed as exempt
    from the access-token scope table (rc.44 requires every `/api` panel
    route to declare a scope; these accept only a reconciliation API key).
- **Kill switch**: the endpoints are **off by default**. Set
  `RECONCILIATION_API_ENABLED=true` to expose them; anything else refuses every
  caller with HTTP 403 / code 1002 before the credential is read, so a disabled
  deployment performs no authentication and touches no billing data. 1002 (not
  authorized for this resource) is used rather than the retryable 3001 so the
  caller contacts the operator instead of backing off and retrying forever.
  Capture of the inbound `platform_request_id` is **not** gated by this switch:
  it costs nothing, and pausing it would leave a permanent hole in the
  correlation ids once reconciliation is switched back on.
- **Design notes**:
  - **Correlation id**: three ids now coexist and must not be conflated —
    `request_id` (this gateway's), `upstream_request_id` (the provider's, §6),
    and `platform_request_id` (the caller's). The API returns the caller's id
    when present and falls back to ours, which is exactly the primary/secondary
    anchor the spec defines.
  - **Cursor**: `beginCursor` is an **offset**, not a row id — the spec itself
    calls it 起始偏移. Row ids are unusable here because the ClickHouse log
    database synthesizes them at query time. Ordering is
    `created_at asc, request_id asc`, which matches the ClickHouse table's
    `ORDER BY (created_at, request_id)` so paging stays index-ordered.
  - **usageDetail is re-projected per protocol, not passed through.** The
    gateway normalizes provider usage into its own counters instead of storing
    the vendor payload, and an upstream that is itself a new-api instance never
    returns the original structure, so a byte-for-byte passthrough is not
    obtainable. Instead the counts are rendered in the wire shape of the API
    family the caller used, keyed off `other.request_path`: `/v1/messages` →
    Anthropic, `/v1/responses` → OpenAI Responses, native `/v1beta/**` → Gemini,
    everything else (including `/v1beta/openai/**`) → OpenAI chat.
  - **Two input-token conventions.** The stored counts carry the *upstream*
    provider's semantics, which is independent of the caller's protocol:
    the Claude adaptor keeps Anthropic's `input_tokens` (cache reads and writes
    excluded), while OpenAI-shaped upstreams store `prompt_tokens` with
    `cached_tokens` as a subset. `other.claude` marks the Anthropic-semantic
    rows, so `collectUsageFacts` derives both readings once and each renderer
    picks the one its format expects. Getting this wrong under-reports input by
    the cache size on cross-protocol traffic.
  - **`apiKeyId` is the key name**, not the internal token id — that is the
    identifier shown in the API-keys console and the one the caller configures.
    Filtering matches `token_name` exactly. Names are not enforced unique per
    user, so a duplicated name reconciles as one logical key.
  - **Money** is emitted as `json.Number` computed with `decimal`, so amounts
    stay exact JSON numbers with no float error and no scientific notation.
  - **priceType** is `token` for metered models and `per_call` for a fixed
    per-request price; `resolution` / `quantity` stay empty because this
    deployment sells no image or per-unit models.
  - **Reconciliation key is an ordinary key created with zero quota**, and that
    shape is both the capability boundary and the marker — no new permission
    flag, no schema change:
    - It cannot call a model: the relay path rejects a token whose remaining
      quota is exhausted, and these endpoints consume no quota.
    - It is identifiable: the middleware admits only
      `!UnlimitedQuota && RemainQuota <= 0 && UsedQuota == 0`, so an ordinary
      relay key is refused with 1002 and a leaked AI key cannot enumerate the
      account's ledger or balance. Queries are additionally scoped to the
      token's own user, so a key never sees another account's rows.
    - `UsedQuota == 0` separates "created without quota" from "relay key that
      ran out": a key that ever billed anything has a non-zero used quota, so
      exhausting a normal key never silently grants ledger access.
    - The middleware therefore does its own validation rather than calling
      `model.ValidateUserToken`, which treats a zero-quota token as invalid —
      precisely the token that must be admitted here. A zero-quota token may
      also carry the exhausted status, so enabled and exhausted are both
      accepted while disabled and expired are not.
  - **Rejected alternative:** gating on "model allow-list enabled but empty"
    looks equivalent at the backend (`tokenModelLimitAllows` then denies every
    model) but is **not constructible in the console** —
    `web/src/features/keys/lib/api-key-form.ts` derives
    `model_limits_enabled: data.model_limits.length > 0`, so an empty list means
    *allow all*, exactly as the form's help text says. Gating on it would have
    rejected every key an operator can actually create.
- **Upstream adoption check**:
  ```bash
  # If upstream ships its own reconciliation/billing-export API, compare before
  # keeping this one.
  git grep -n "consumes\|reconciliation" upstream/main -- router/ controller/
  git grep -n "platform_request_id" upstream/main
  ```

### 11. Log database write-health signal (`log_db` on `/api/status/test`)

- **Why**: On 2026-09-18 the ClickHouse log volume filled up and **all three
  production sites stopped recording billing logs for two days before anyone
  noticed**. The code was not silent — `createLog` already logged every failure
  — but on a deployment serving ~340 req/s that produced 12,130 identical
  per-request lines inside an access-log firehose whose container log retained
  only the last ~25 minutes. The failure was *logged* but not *observable*, and
  there was nothing for external monitoring to poll. Log writes are
  best-effort by design (a failure never fails the user's request), so nothing
  else surfaces the gap. The root cause was ClickHouse's own `system.text_log`
  (114.89 GiB), not our data.
- **Touched files**:
  - `model/log_db_health.go` (new): `LogDBWriteHealth` plus `noteLogDBWrite`,
    which folds a sustained outage into one report per 30s instead of one per
    dropped request, and logs a recovery line stating how many writes were lost
    and for how long. Reporting rearms on recovery so a second outage is not
    silenced by the first one's rate limit.
  - `model/log.go`: `createLog` reports each write outcome. This is the single
    choke point for every `Record*Log` entry point.
  - `model/audit_log.go`: the direct `audit_logs` insert reports too, since it
    targets the same `LOG_DB`.
  - `controller/misc.go`: `TestStatus` returns the health under `log_db`.
    `/api/status/test` is already `AdminAuth()`-gated and is referenced nowhere
    in `web/`, so it is a pure ops endpoint.
- **Deliberately not done**: `TestStatus` still returns 200 when only the log
  database is failing. It already returns 503 for a main-database failure, but
  the node keeps serving relay traffic correctly during a log outage, and a 503
  here would let a liveness probe or load balancer evict a healthy node.
  Monitoring should alert on `log_db.healthy == false` in the body instead.
- **Verification**: no schema, SQL, GORM tag, or migration change — the write
  path is untouched and only the already-returned `error` value is inspected,
  so the three-database matrix does not apply. `go build ./model/...
  ./controller/... ./router/...`, `go vet`, and `go test ./model/
  ./controller/` all pass; the regression case lives in
  `model/clickhouse_log_test.go` (`TestLogDBWriteHealthTracksOutageAndRecovery`).
- **Upstream adoption check**:
  ```bash
  # If upstream adds its own log-write health/metrics surface, prefer it.
  git grep -n "log_db\|LogDBWriteHealth\|noteLogDBWrite" upstream/main
  git grep -n "prometheus\|/metrics" upstream/main -- router/ controller/
  ```

---

## Tooling / packaging customizations (kept regardless of upstream)

These are not upstream-mergeable — they describe **how this fork is built and
deployed**. They should remain even if upstream adds similar tooling.

- `.dockerignore` — extended for the upstream `web/{classic,default}` split
  plus secrets/runtime data exclusion.
- `docker-compose.build.yml` — dedicated build-only compose file with the
  `build-only` profile, only used to publish to Docker Hub.
- `scripts/build.sh` — hardcodes `DOCKERHUB_USER` / `DOCKERHUB_REPO` /
  `APP_VERSION` and writes the version into the `VERSION` file before
  invoking the build. `APP_VERSION` should be bumped to the latest upstream
  release tag on every upstream merge.
- `scripts/redeploy.sh` — one-command release: pulls the latest code on the
  build host and runs `scripts/build.sh` there (build + push to Docker Hub),
  then rolls the new image out to every production instance — Tokyo
  (`~/nexapi-docker`, container `new-api`, :3000) and the two us-west-2 sites
  (`~/nexapi-a` :3000, `~/nexapi-b` :3001). Per host it runs `docker compose
  pull` + `up -d`, waits up to 240 s for `healthy` (AutoMigrate can be slow on
  large tables), then probes `/api/status`; any failure exits non-zero, and a
  failed build aborts the rollout. Targets: `all` (default) / `build` / `deploy`
  / `tokyo` / `usw2`. Host and build-dir addresses can be overridden with
  `BUILD_HOST` / `BUILD_DIR` / `TOKYO_HOST` / `USW2_HOST`. See `deploy/README.md`
  for the site table and the per-site compose deltas.
- `scripts/disk-alert.sh` — disk-usage watchdog that pushes to a Telegram bot,
  the proactive half of fork §11. §11 only makes an *ongoing* log outage
  visible; this fires **before** the volume fills, which is the only point at
  which expanding it is still cheap. Checks every local ext*/xfs/btrfs mount
  (or the ones named as arguments), alerts at `DISK_ALERT_THRESHOLD` (default
  90%), repeats at most every `DISK_ALERT_REPEAT_H` hours while still over, and
  sends one recovery message when it drops back. Each message carries the
  hostname plus the private and public IP (the latter from EC2 IMDSv2, skipped
  off-EC2) so the alert names a host you can ssh to — an AWS hostname such as
  `ip-172-31-15-54.<region>.compute.internal` only embeds the private address
  by convention and never shows the public one. Credentials come from
  `/etc/nexapi-disk-alert.conf` (`chmod 600`) or the environment, never from
  arguments, and the bot token is passed to `curl` through a stdin config so it
  never appears in `ps`. `--test` verifies the bot wiring, `--dry-run` prints
  without sending. Install on each host with a systemd timer:
  ```bash
  sudo install -m 755 scripts/disk-alert.sh /usr/local/bin/nexapi-disk-alert
  sudo install -m 600 /dev/stdin /etc/nexapi-disk-alert.conf <<'CONF'
  TELEGRAM_BOT_TOKEN=<token>
  TELEGRAM_CHAT_ID=<chat id>
  ADMIN_CHAT_ID=<chat id>   # only needed where the alert bot runs
  CONF
  sudo systemctl enable --now nexapi-disk-alert.timer   # unit + timer: see below
  ```
  The unit is a plain `Type=oneshot` running the script, with an
  `OnUnitActiveSec=5min` timer. Deployed on the ClickHouse host
  (`/var/lib/clickhouse`, the volume that filled on 2026-09-18; reachable
  over ssh at its public address only) since 2026-09-20, and on the Tokyo app
  host since 2026-11-13. The us-west-2 host has the script and units
  installed but disabled. Both enabled hosts broadcast to every subscriber:
  Tokyo reads the alert bot's list directly, and the ClickHouse host receives
  a copy through `alert-targets-sync.sh` below. The shared conf also carries
  `ADMIN_CHAT_ID` where the alert bot runs. Note this is
  host-level tooling: it is deliberately **not** wired into the Go binary, so
  it keeps working when new-api itself is down.
- `scripts/alert_bot.py` — subscription-code distributor for the same Telegram
  bot (@nexapi_infra_bot), installed as `/usr/local/bin/nexapi-alert-bot` with
  an `nexapi-alert-bot.service` systemd unit. Alerts broadcast to every
  subscriber, but subscribing requires a one-time code: the admin
  (`ADMIN_CHAT_ID` in the shared conf) runs `/newcode [备注]`, hands the code
  to the recipient, and the code dies on first use (`/codes`, `/subs`, `/rm`,
  `/broadcast` manage the pool). State lives in
  `/var/lib/nexapi-alert-bot/`; `targets.txt` there (admin + subscribers, one
  chat_id per line) is the broadcast contract — `disk-alert.sh` and the
  per-host `oom-telegram-notify` both read it and fall back to the single
  `TELEGRAM_CHAT_ID` when the bot is not deployed. Same credentials file and
  ps-safe sending as disk-alert; added 2026-11-13 after the Tokyo OOM loop
  showed alerts needed more than one recipient. Every state file, and
  `targets.txt` above all, is written to a temp file and renamed into place:
  the notifiers read the list at arbitrary moments, and a reader that caught a
  truncated file would send to nobody. Codes are matched case-insensitively,
  and an unused code is never written to the journal in full.
- `scripts/oom-telegram-notify.sh` — daemon that watches `docker events` for
  an OOM kill of the `new-api` container and broadcasts it to the same
  `targets.txt` (fallback `TELEGRAM_CHAT_ID`), at most once per 60 s
  (`OOM_ALERT_THROTTLE`), reconnecting if the event stream drops. Added
  2026-11-13: the Tokyo container was being OOM-killed every 1–3 minutes and
  `restart: always` hid it until the dashboard and the logs disagreed. Same
  conf and ps-safe sending as disk-alert (the first deployed copy put the bot
  token in curl's argv; fixed 2026-11-16). Both notifiers report an error when
  they end up with no target at all, rather than succeeding silently. Runs on
  the Tokyo app host as a plain long-running unit:
  ```ini
  # /etc/systemd/system/oom-telegram-notify.service
  [Unit]
  Description=Telegram notify on new-api container OOM kill
  After=docker.service
  Wants=docker.service

  [Service]
  Type=simple
  ExecStart=/usr/local/bin/oom-telegram-notify.sh
  Restart=always
  RestartSec=5
  User=root

  [Install]
  WantedBy=multi-user.target
  ```
- `scripts/alert-targets-sync.sh` — copies the alert bot's `targets.txt` to
  hosts that only run notifiers, so their alerts reach every subscriber and
  not just `TELEGRAM_CHAT_ID`. Added 2026-11-16 for the ClickHouse host, whose
  disk filling up on 2026-09-18 is exactly the alert that must not reach a
  single person only. A second bot process there is not an option: Telegram
  delivers a bot's updates to one poller only. The bot host **pushes**
  (`push`); the receiver never pulls, since pulling would put a credential for
  the bot host — which holds every production secret — on the receiver. The
  receiver runs `receive` as an ssh forced command under a dedicated locked
  account and accepts only a list of chat ids (≤200 lines, ≤8 KiB, nothing
  else), replacing its copy atomically; anything else is rejected and the old
  list kept. Setup:
  - ClickHouse host: `nexapi-alert-targets-sync` in `/usr/local/bin`; system
    user `alertsync` (shell `/bin/sh`, password locked) owning
    `/var/lib/nexapi-alert-bot`; its `~/.ssh/authorized_keys` holds one line,
    `restrict,from="172.31.6.19",command="/usr/local/bin/nexapi-alert-targets-sync receive" ssh-ed25519 …`.
    Verified that arbitrary commands, port forwarding and a malformed list
    are all refused.
  - Tokyo: push key `/root/.ssh/nexapi-alert-sync` (ed25519, root, 600); the
    receiver's host key pinned in `/root/.ssh/known_hosts` after comparing its
    fingerprint with the one read over the already-trusted public-address
    session (`StrictHostKeyChecking=yes`, a new key is never accepted
    silently). `nexapi-alert-targets-push.service` (oneshot, `push`) is
    started by `nexapi-alert-targets-push.path`
    (`PathChanged=/var/lib/nexapi-alert-bot/targets.txt`, which also fires on
    the bot's write-and-rename) and re-run hourly by
    `nexapi-alert-targets-push.timer` (`OnBootSec=5min`,
    `OnUnitActiveSec=1h`) in case a push was missed while the receiver was
    down. If Tokyo itself is down the receiver keeps its last list, which is
    when its alerts matter most.
- `deploy/docker-compose.prod.yml` — tracked copy of the **production**
  compose file (nexapi.org, AWS RDS MySQL + ClickHouse logs + Valkey cache).
  The root `docker-compose.yml` is the upstream demo template with bundled
  postgres + redis containers and is NOT what production uses. Each host keeps
  its own copy (Tokyo `~/nexapi-docker`, us-west-2 `~/nexapi-a` / `~/nexapi-b`);
  the tracked file matches Tokyo verbatim, and the us-west-2 sites differ only
  in `container_name`, published port and `mem_limit`. Sync whenever either
  side changes. See `deploy/README.md` for the site table, the drift-check
  command and the `.env` key reference.

---

## How to use this file in a merge

```bash
git fetch upstream
git checkout main
BACKUP="backup/pre-upstream-merge-$(date +%Y%m%d-%H%M%S)"
git branch "$BACKUP"
git merge upstream/main

# Open FORK-CHANGES.md, walk through every entry under "Active local
# customizations", run its "Upstream adoption check" command.
# For each entry where upstream now solves the problem:
#   - revert the local commit referenced in the entry
#   - delete that entry from this file
#   - commit with message: "chore(fork): drop local <X>, adopted upstream"

# Always bump APP_VERSION in scripts/build.sh to the latest upstream tag:
git tag --sort=-creatordate | head -5
```
