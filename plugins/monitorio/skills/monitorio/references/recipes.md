# Monitor.io agent recipes

Recipes for an account that is already connected. Find the request in the table below.

Not connected, or setting up a project? Start with the [agent quick start](https://monitor.io/docs/agents.md). Its [rules](https://monitor.io/docs/agents.md#rules) apply here too. Do only what the human asked: an audit does not authorize changes, and a diagnosis does not authorize a fix.

| The human wants to… | Recipe |
| --- | --- |
| Track application exceptions | [Add error tracking](#add-error-tracking) |
| Add web analytics and Core Web Vitals | [Add web analytics](#add-web-analytics) |
| Publish a status page | [Create a status page](#create-a-status-page) |
| Send alerts to Slack, Teams, or another channel | [Connect an alert destination](#connect-an-alert-destination) |
| Understand current coverage | [Audit monitoring](#audit-monitoring) |
| Understand a failure | [Investigate a failure](#investigate-a-failure) |
| See performance, failure counts, or trends | [Query metrics](#query-metrics) |
| Change an existing resource | [Change configuration](#change-configuration) |

## Add error tracking

See the [Errors API](https://monitor.io/docs/errors-api.md) for every field. Creating apps requires the `errors:write` scope.

### 1. Reuse or create an Error App

Discover existing apps first, then create one if none matches:

```text
list_error_apps({})
create_error_app({"name": "Billing API"})
```

The response returns `key` (`app_...`), `name`, `ingest_key`, `ingest_url`, and `monitor`. By default `create_error_app` also creates a `type: "error"` monitor (`"Billing API errors"`, `error`/`fatal`, `error.new = 0`, `error.regressed = 0`, `notify: ["default"]`, `realert_interval: "every 8 hours"`). Pass `"create_monitor": false` to skip it. CLI: `monicli error app list`, `monicli error app create --name "Billing API"`. REST: `GET`/`POST https://monitor.io/api/error-apps`. Store `ingest_key` in the runtime's secret store; never paste it into chat or commit it. `ingest_url` defaults to `https://ingest.monitor.io` (`/e`).

### 2. Install and configure the Monitor.io SDK

Install the SDK and set `MONITORIO_INGEST_KEY` to the app's `ingest_key`. It also sends the service's job and heartbeat pings, so replace the account's key if you set it earlier. For browser code, create a separate app with `"allow_pings": false`. Each SDK can also take the key in code:

- **Python** (`pip install monitorio-sdk`): `monitorio.init(ingest_key=key)`; `monitorio.capture_message("...")`; `monitorio.flush()`.
- **Node.js** (`npm install @monitorio/sdk`): `require('@monitorio/sdk')({ingestKey})`; `monitorio.captureMessage("...")`; `await monitorio.flush()`.
- **Browser** (`npm install @monitorio/browser`): `Monitorio.init({ingestKey})`; `Monitorio.captureMessage("...")`.
- **Ruby** (`gem install monitorio`): `Monitorio.ingest_key`; `Monitorio.capture_message("...")`; `Monitorio.flush`.
- **PHP** (`composer require monitorio/sdk`): `new \Monitorio\Client(null, ['ingestKey' => $key])`; `$monitorio->registerErrorHandlers()`; `$monitorio->captureMessage("...")`; no flush.
- **Go** (`go get github.com/monitor-io/monitorio-go/v2`): `monitorio.IngestKey`; `defer monitorio.RecoverAndRepanic()`; `monitorio.CaptureMessage("...")`; `monitorio.Flush(time.Second)`.
- **Rust** (`cargo add monitorio`): `Client::new(Config::from_env().with_ingest_key(key))`; `client.capture_message("...", CaptureOptions::new())`; `client.flush(Duration::from_secs(2))`.
- **.NET** (`dotnet add package Monitorio.Sdk`): `new MonitorioClient(new MonitorioOptions { IngestKey = key })`; `CaptureMessage("...")`; `Flush()`.

If the installed SDK lacks these calls, upgrade it; never invent an API or install from a git URL. Each captures uncaught errors. Frameworks add:

- **Python**: Django, Flask, FastAPI: nothing more. Celery: `monitorio.celery.initialize(app)`. Other WSGI or ASGI apps: `MonitorioWSGIMiddleware(app)`, `MonitorioASGIMiddleware(app)`.
- **Node.js**: Express: `monitorio.setupExpressErrorHandler(app)` after the routes.
- **Browser**: React: import `@monitorio/browser/react`, wrap the app in `Monitorio.ErrorBoundary`. Next.js: `@monitorio/browser/nextjs` in `instrumentation-client.js`, `@monitorio/browser/nextjs/server` in `instrumentation.js`.
- **Ruby**: Rails: nothing more. Sinatra, Rack: `require 'monitorio/rack'`, `use Monitorio::Rack::CaptureExceptions`. Sidekiq: `require 'monitorio/sidekiq'`.
- **PHP**: Laravel: `MONITORIO_INGEST_KEY` in `.env`, no client code. Monolog: `Monitorio\Monolog\Handler`.
- **Go**: net/http, chi: `monitorio.Middleware`. Gin, Echo, Fiber: `New()` from `github.com/monitor-io/monitorio-go/{gin,echo,fiber}`. Laravel: `monitoriolaravel.Report`, `monitoriolaravel.Middleware{}`. slog: `monitorio.NewSlogHandler`.
- **Rust**: crate features `axum` (`monitorio::tower::MonitorioLayer`), `actix` (`monitorio::actix::Monitorio`), `tracing`, `log`. Loco, Laravel: `axum` and `tracing`.
- **.NET**: ASP.NET Core: `Monitorio.Sdk.AspNetCore`, `builder.UseMonitorio()`. Worker Service: `builder.UseMonitorio()`. Serilog: `Monitorio.Sdk.Serilog`, `WriteTo.Monitorio(client)`.

Using Sentry? Keep its SDK: set `dsn` to `https://<ingest_key>@ingest.monitor.io/1`.

### 3. Send a test event and confirm arrival

Send one unique `info`-level test message and flush it (or pass `"create_monitor": false` first) so it does not page the default `error`/`fatal` monitor. Never deliberately fail a production workload.

Poll until it appears (ingest is asynchronous, so retry a few times):

```text
list_errors({"app": "app_0123456789abcdef", "q": "monitorio-verify-1234"})
```

### 4. Verify or customize the alert monitor

Read back the default monitor with `get_monitor` (`monitor.key`) and use `update_monitor` to change notification lists, `realert_interval`, levels, or spike rules. If you reused an app without a monitor or passed `"create_monitor": false`, create one after verification (`setup_monitor` supports only `heartbeat`, `job`, and `check`):

```text
create_monitors({
  "monitors": [{
    "type": "error",
    "key": "billing-api-errors",
    "name": "Billing API errors",
    "error": {"apps": ["app_0123456789abcdef"], "level": ["error", "fatal"]},
    "assertions": ["error.new = 0", "error.regressed = 0"],
    "notify": ["default"]
  }]
})
get_monitor({"key": "billing-api-errors"})
```

One monitor per app: "<App name> errors". Spikes: `error.count < 500 over 5 minutes` or `error.group_count < 50 over 5 minutes`. REST: `POST https://monitor.io/api/monitors`.

Report `verified` only when Monitor.io listed the test event. The alert path stays `configured but unverified` until a matching error arrives after the monitor is active; ask before you send one.

**Done when:** an Error App exists, the SDK is configured with `ingest_key`, Monitor.io has listed the test event, and the `type=error` monitor is verified with `get_monitor`.

**If blocked:** report `configured but unverified` when the app and/or monitor are saved but the test event has not appeared. Report `blocked` when the key lacks `errors:write`, the installed package has no capture API, or you cannot change the runtime.

## Add web analytics

Create the site and add the tracking snippet from its response to the `<head>` of the frontend's root layout. If the frontend is a Next.js app or is bundled with npm, use the [Next.js or NPM package](https://monitor.io/docs/rum-quickstart.md#nextjs) with the site's client key instead:

```text
create_site({"name": "Example web app", "origin_allowlist": ["https://example.com"]})
```

The snippet holds the site's client key, which is meant for browsers and is not a secret. If the site sets a Content Security Policy, allow `https://sites.monitor.io` in `script-src` and `connect-src`. After the change is deployed and a person visits the site, confirm pageviews:

```text
query_site({"site": "<site key>", "type": "aggregation", "time": "1h"})
```

Automated browsers do not verify the install. Until a real visit arrives, report `configured but unverified`. Use `describe_site_query` for metrics, filters, and date boundaries. See the [Sites quickstart](https://monitor.io/docs/rum-quickstart.md).

## Create a status page

Create the page with a hosted subdomain, then add a component for each monitor the human chose. Keep `autopublish` off so monitor failures do not publish incidents until the human decides they should:

```text
create_status_page({"name": "Example Status", "hosted_subdomain": "example-status"})
create_status_page_component({"statuspage": "<status page key>", "monitor": "api-health", "autopublish": false})
get_status_page({"key": "<status page key>"})
```

The page is served at `https://<hosted_subdomain>.cronitorstatus.com`. Give the human the URL to open, and confirm it shows only the approved components. A public page is visible to anyone, so ask before creating one unless the human already approved it. Publishing an incident is a separate step: `create_issue` with `statuspages` set. See [Status pages](https://monitor.io/docs/status-pages.md).

## Connect an alert destination

Creating a notification destination requires explicit approval. The approved table in the quick start covers it. Discover first, then write.

1. Call `list_integrations({})` and reuse a matching destination. Call `get_integration_services({})` and offer only services marked `available`. Unavailable services return `plan_required`.
2. Slack or PagerDuty: call `connect_integration({"service": "slack", "add_to": ["default"]})` and give the human the `authorize_url`. Do not open it yourself. Poll `check_integration_connection` every `poll_interval` seconds until the status is `complete`, `failed`, or `expired`. The link expires after 15 minutes.
3. Services that take an API key or webhook URL: `create_integration({"service": "discord", "name": "#alerts", "add_to": ["default"]})`. Give the human the `authorize_url` and do not open it yourself. They enter the key or webhook URL in the browser. Do not ask for it in chat. Poll `check_integration_connection` the same way as Slack. They can also run `monicli connect discord --add-to default` in their own terminal.
4. Telegram: `create_integration` returns `link_required`. Send the human to the [Telegram guide](https://monitor.io/docs/using-telegram-with-cronitor.md), or have them run `monicli connect telegram`.
5. `add_to` keeps the list's other destinations. To attach an existing destination instead, the key is the integration's `service` and the value is the integration's `label`. Read the list, keep every channel already on it, add the new one, then read it back. The `notifications` map you send replaces the old one. A webhook reads back as its `identifier` rather than its label; keep that value as it is.

```text
get_notification_list({"key": "default"})
update_notification_list({"key": "default", "notifications": {"emails": ["owner@example.com"], "slack": ["#alerts"]}})
get_notification_list({"key": "default"})
```

Read [Integrations](https://monitor.io/docs/integrations.md) and [MCP server integrations](https://monitor.io/docs/mcp-server.md#integrations). Do not ask the human to paste provider tokens or webhook secrets into the conversation.

**Done when:** the connect status is `complete` (or the create succeeded) and `added_to` or a read-back shows the destination on the list.

**If blocked:** report `configured but unverified` while the session is `pending`; report `blocked` on `expired` or `failed`.

## Audit monitoring

An audit is read-only unless the human separately asks you to implement its recommendations.

Inspect the same execution boundaries as the [quick start](https://monitor.io/docs/agents.md#2-look), plus secret references, groups, and existing checks, sites, and status pages. Inspect the boundary that runs, not merely the repository's dominant language. A shell command in a Python repository is often a Monicli integration; a Python function invoked by a thin launcher may be better instrumented with the Python SDK.

Start with `get_status({})` and `list_monitors({"detail": "summary"})`. Search by stable key, tag, group, or workload name when matching code to existing resources:

```text
search_monitors({"query": "nightly-backup"})
get_monitor({"key": "nightly-backup", "with_status": true})
```

To capture the whole account at once, `export_monitors({})` returns one Monitor.io YAML document containing every monitor, in the same format `monicli sync` consumes. Commit it when the human wants monitoring as code.

Report the audit in this form:

```text
Covered
- <workload or endpoint>: <Monitor.io resource and evidence>

Gaps
- <workload or endpoint>: <failure Monitor.io cannot currently detect>

Uncertain
- <missing repository, runtime, account, or environment evidence>

Recommended next change
- <smallest change that detects the most important uncovered failure>
```

Do not equate a configured monitor with coverage. For jobs and heartbeats, look for evidence that the real runtime sends telemetry. For checks, confirm that Monitor.io is probing the intended target and assertions.

**Done when:** every conclusion is tied to repository, deployment, or Monitor.io evidence, and recommendations are clearly separated from changes actually made.

**If blocked:** report the observable portion of the audit and list the missing access or evidence. Do not guess that an unobservable runtime is covered.

## Investigate a failure

Diagnosis is read-only. Do not pause, unpause, edit, resolve, or delete anything unless the human separately asks for that change.

For an account-wide question, start with:

```text
list_failing_monitors({})
```

`list_failing_monitors` and `get_status` cover the organization's default environment unless you pass `env`. When the human names an environment ("what's failing in staging?"), pass it as a key or name:

```text
list_failing_monitors({"env": "staging"})
```

For a named monitor, start compactly:

```text
get_status({"key": "nightly-backup"})
get_monitor({"key": "nightly-backup", "with_status": true})
```

Request events or invocations only when the compact status does not answer the question and the user-approved task needs that data:

```text
get_monitor({"key": "nightly-backup", "with_status": true, "with_events": true, "with_invocations": true})
```

Compare Monitor.io's saved schedule, timezone, rules, latest event, and alert reason with the real scheduler and runtime, and separate observed facts from inference. A failing monitor can mean a real failure, a wrong schedule or environment, missing telemetry, or stale configuration.

When the failure is an application error group rather than a job or check, inspect it read-only with `list_errors`, `get_error`, `list_error_events`, and `get_error_event` (see [Errors API](https://monitor.io/docs/errors-api.md)).

**Done when:** you report the failure evidence, the most likely cause with confidence and alternatives, and the smallest next action. No remote state has changed.

**If blocked:** identify the missing event, runtime, scheduler, environment, or permission evidence. Do not clear the failure with a ping or configuration change.

## Query metrics

Metrics questions are read-only. Use `get_aggregates` for totals over a range and `get_metrics` for trends over time. Both select monitors by key, group, tag, or type, and both accept a named `time` range (`24h`, `3d`, `7d`, `14d`, `30d`, `90d`, `180d`, `365d`, `today`, or `yesterday`) or explicit `start` and `end` unix timestamps.

"How many times did nightly-import fail last week?" is a totals question:

```text
get_aggregates({"monitors": ["nightly-import"], "time": "7d"})
```

The result contains per-monitor, per-environment (per-region for checks) totals: `run_count`, `complete_count`, `fail_count`, `tick_count`, `alert_count`, `duration_mean`, `downtime_seconds`, `uptime`, and a derived `success_rate`.

For trends, pass exactly one of `fields` (built-ins), `metric` (custom), or `metric_names` (discover custom names):

```text
get_metrics({"monitors": ["nightly-import"], "time": "30d", "fields": ["duration_p90", "fail_count"]})
```

For "which of my jobs" questions, select by group, tag, or type instead of listing keys, for example `get_aggregates({"tags": ["production"], "types": ["job"], "time": "24h"})`, then rank the per-monitor results.

Always state the time range and the environment the numbers cover; pass `env` when the human names one. Aggregates and metric series are the only analytics available through MCP: row-level output such as individual run logs or invocation output is not, so point the human to the monitor's dashboard page when they need it.

**Done when:** you report the requested numbers with the range, environment, and monitor selection they cover, and clearly separate observed values from interpretation.

**If blocked:** report an empty result as "no data for this selection and range" rather than zero failures. Report `blocked` when the monitors, group, tag, or environment cannot be resolved or the range is outside the supported window.

## Change configuration

Find and read the existing resource before updating it:

```text
get_monitor({"key": "nightly-backup", "with_status": true})
```

Show the requested delta and its alerting effect. Omit fields that should remain unchanged; explicit empty relationship arrays may clear existing relationships. Preserve the stable key.

For example, after approval to extend the grace period:

```text
update_monitor({"key": "nightly-backup", "grace_seconds": 1200})
get_monitor({"key": "nightly-backup", "with_status": true})
```

Use the live schema for other resource families. Creating notification destinations, publishing status pages or incidents, changing effective recipients, and destructive operations require explicit approval unless the human's request already names that exact action and scope.

**Done when:** the saved resource is read back, the requested fields match, unrelated fields remain intact, and the effective alerting impact is reported.

**If blocked:** report the rejected field, permission, plan limit, ambiguous target, or missing approval. Do not replace an update with delete-and-recreate.
