# CLI and REST equivalents

The hosted MCP tools, Monicli, and the REST API expose the same account resources. Use whichever path is available (see the connection triage in `SKILL.md`). Sources: https://cronitor.io/docs/monitorio-cli.md and https://cronitor.io/docs/api.md.

For interactive CLI setup, check `monicli auth login --help` for PKCE support. Use `monicli auth login` when the browser is on the same machine. Pass `--timeout 30m` so the CLI waits long enough for a relayed link. Use `--no-browser` only when the browser is on another machine: the human runs `monicli auth login --no-browser --timeout 30m` in their terminal, signs in or creates an account through the displayed browser URL, then pastes the full callback URL directly into the waiting hidden CLI prompt. Once you open the link, finish signing in within about 5 minutes. Restarting login invalidates the previous URL. Never request the callback URL in chat. `monicli signup` is an alias. Check `monicli auth status`, then make a read-only resource call. Use the same config path throughout; see `setup.md#1-connect`. Do not log out automatically: `monicli auth logout` revokes the machine credential and jobs using it stop authenticating.

REST requests use HTTP Basic auth with the API key as the username and an empty password: `curl https://cronitor.io/api/monitors -u "$CRONITOR_API_KEY:"`. Send `Cronitor-Version: 2025-11-28` for the current schema. Monicli reads its saved config or `CRONITOR_API_KEY` from the environment; explicit keys remain useful for CI and containers. Never pass a literal key as `--api-key`. The installed command's `monicli <resource> <operation> --help` is authoritative for its version.

## Discovery and status

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| Account status rollup | `get_status({})` | `monicli status` | `GET /api/monitors` |
| One monitor's status | `get_status({"key": K})` | `monicli status K` | `GET /api/monitors/K` |
| Currently failing monitors | `list_failing_monitors({})` | `monicli monitor list --state failing` | `GET /api/monitors?state=failing` |
| List monitors | `list_monitors({...})` | `monicli monitor list [--type job] [--env production] [--state failing]` | `GET /api/monitors` |
| Search monitors | `search_monitors({"query": Q})` | `monicli monitor search Q` | `GET /api/monitors?search=Q` |
| Get one monitor | `get_monitor({"key": K})` | `monicli monitor get K [--with-events] [--with-invocations]` | `GET /api/monitors/K` |
| Export monitors as YAML | `export_monitors({})` | `monicli monitor export [--format yaml] [--output monitors.yaml]` | `GET /api/monitors?format=yaml` |
| List environments | `list_environments({})` | `monicli environment list` | `GET /api/environments` |
| List notification lists | `list_notification_lists({})` | `monicli notification list` | `GET /api/notifications` |
| List groups | `list_groups({})` | `monicli group list [--with-status]` | `GET /api/groups` |
| List alert destinations | `list_integrations({})` | `monicli integration list` | `GET /api/integrations` |
| Services the plan allows | `get_integration_services({})` | `monicli integration services` | `GET /api/integrations/services` |

## Monitors

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| Create one monitor from a description | `setup_monitor({...})` | `monicli monitor create --data '{...}'` | `POST /api/monitors` |
| Create or upsert many monitors | `create_monitors({"monitors": [...]})` | `monicli monitor create --file monitors.yaml` | `PUT /api/monitors` (JSON or YAML body) |
| Update a monitor | `update_monitor({"key": K, ...})` | `monicli monitor update K --data '{...}'` | `PUT /api/monitors/K` |
| Delete monitors | `delete_monitors({"keys": [...]})` | `monicli monitor delete K` | `DELETE /api/monitors/K` |
| Clone a monitor | `clone_monitor({...})` | `monicli monitor clone K` | `POST /api/monitors/clone` |
| Pause / unpause | `pause_monitor({"key": K, "hours": H})`, `unpause_monitor({"key": K})` | `monicli monitor pause K [--hours H]`, `monicli monitor unpause K` | `GET /api/monitors/K/pause/H`, `GET /api/monitors/K/pause/0` |
| Import local cron jobs | (not available; runs on the host) | `monicli sync [--dry-run]` | `PUT /api/monitors` with YAML |
| Wrap a scheduled command | (not available; runs on the host) | `monicli exec --no-stdout K <command>` | Telemetry API `GET https://ingest.monitor.io/p/:ingestKey/K?state=run|complete|fail` |
| Send a heartbeat ping | (never through MCP) | `monicli ping K` | `GET https://ingest.monitor.io/p/:ingestKey/K` |

## Metrics

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| Totals over a range | `get_aggregates({"monitors": [K], "time": "7d"})` | `monicli metric aggregate --monitor K --time 7d` | `GET /api/aggregates?monitor=K&time=7d` |
| Time series | `get_metrics({"monitors": [K], "time": "30d", "fields": ["duration_p90"]})` | `monicli metric get --monitor K --time 30d --field duration_p90` | `GET /api/metrics?monitor=K&time=30d&field=duration_p90` |

## Alerting and organization

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| Get / update a notification list | `get_notification_list`, `update_notification_list` | `monicli notification get K`, `monicli notification update K --data '{...}'` | `GET`/`PUT /api/notifications/K` |
| Create a notification list | `create_notification_list` | `monicli notification create --data '{...}'` | `POST /api/notifications` |
| Create a key-based alert destination | `create_integration({"service": S, "name": N})`, then the human opens `authorize_url` | `monicli connect S --add-to default` (prompts for the key) | `POST /api/integrations` |
| Connect Slack or PagerDuty | `connect_integration`, `check_integration_connection` | `monicli connect slack --add-to default` | `POST /api/integrations/connect`, `GET /api/integrations/connect/:token` |
| Delete an alert destination | `delete_integration({"service": S, "label": L})` | `monicli integration delete L --service S` | `DELETE /api/integrations?service=S&label=L` |
| Groups | `list_groups`, `get_group`, `create_group`, `update_group`, `delete_group`, `pause_group`, `resume_group` | `monicli group <list|get|create|update|delete|pause|resume>` | `/api/groups[/K]` |
| Environments | `list_environments`, `get_environment`, `create_environment`, `update_environment`, `delete_environment` | `monicli environment <list|get|create|update|delete>` | `/api/environments[/K]` |

## Incidents and status

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| Issues | `list_issues`, `get_issue`, `create_issue`, `update_issue`, `resolve_issue`, `delete_issue`, `bulk_update_issues` | `monicli issue <list|get|create|update|resolve [--no-reset]|delete|bulk>` | `/api/issues[/K]` |
| Maintenance windows | `list_maintenance_windows`, `get_maintenance_window`, `create_maintenance_window`, `update_maintenance_window`, `delete_maintenance_window` | `monicli maintenance <list|get|create|update|delete>` | `/api/maintenance_windows[/K]` |
| Status pages | `list_status_pages`, `get_status_page`, `create_status_page`, `update_status_page`, `delete_status_page` | `monicli statuspage <list|get|create|update|delete>` | `/api/statuspages[/K]` |
| Status-page components | `list_status_page_components`, `create_status_page_component`, `update_status_page_component`, `delete_status_page_component` | `monicli statuspage component <list|create|update|delete> --statuspage K` | `/api/statuspage_components[/K]` |

## Real User Monitoring

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| Sites | `list_sites`, `get_site`, `create_site`, `update_site`, `delete_site` | `monicli site <list|get|create|update|delete>` | `/api/sites[/K]` |
| Query analytics | `query_site({...})` | `monicli site query --site K ...` | `POST /api/sites/query` |
| JavaScript errors | `list_site_errors`, `get_site_error` | `monicli site error list --site K`, `monicli site error get E` | see https://cronitor.io/docs/sites-api.md |

## Error tracking

| Task | MCP tool | Monicli | REST |
|------|----------|-------------|------|
| List error apps | `list_error_apps({})` | `monicli error app list` | `GET /api/error-apps` |
| Create error app | `create_error_app({"name": N})` | `monicli error app create --name N` (or `--data '{...}'`) | `POST /api/error-apps` |
| Update error app | `update_error_app({"key": K, ...})` | `monicli error app update K --data '{...}'` | `PATCH /api/error-apps/:key` |
| Rotate app ingest key / delete app | `rotate_error_app_key`, `delete_error_app` | `monicli error app rotate-key K`, `monicli error app delete K` | `POST /api/error-apps/:key/rotate-key`, `DELETE /api/error-apps/:key` |
| List / inspect error groups | `list_errors({...})`, `get_error({"key": E})` | `monicli error list [--app K] [--env production] [--status open] [--search Q]`, `monicli error get E [--env production]` | `GET /api/errors`, `GET /api/errors/:key` |
| Update error group status | `update_error({"key": E, "status": S})` | `monicli error update E --status S [--env production]` | `PATCH /api/errors/:key` |
| List / inspect error events | `list_error_events({"key": E})`, `get_error_event({"key": E, "event_id": ID})` | `monicli error event list E [--limit 20]`, `monicli error event get E ID` | `GET /api/errors/:key/events[/ID]` |
| Source maps | (not available) | `monicli error sourcemap list K`, `monicli error sourcemap upload K dist/app.js.map --release R`, `monicli error sourcemap delete K ID` | `/api/error-apps/:key/sourcemaps[/ID]` |
| Create `type=error` alert monitor | `create_monitors({"monitors": [{"type": "error", "error": {...}, "assertions": [...], ...}]})` | `monicli monitor create --data '{...}'` | `POST /api/monitors` |

`monicli error app list` masks each ingest key in its table; `--format json` prints it in full. `rotate-key` and `delete` prompt; pass `--yes` once the human has agreed. JavaScript errors from a RUM site are under `monicli site error`.

Per-resource REST documentation: https://cronitor.io/docs/monitors-api.md, https://cronitor.io/docs/metrics-api.md, https://cronitor.io/docs/groups-api.md, https://cronitor.io/docs/notifications-api.md, https://cronitor.io/docs/integrations-api.md, https://cronitor.io/docs/environments-api.md, https://cronitor.io/docs/issues-api.md, https://cronitor.io/docs/maintenance-windows-api.md, https://cronitor.io/docs/statuspages-api.md, https://cronitor.io/docs/sites-api.md, https://cronitor.io/docs/errors-api.md, https://cronitor.io/docs/telemetry-api.md.
