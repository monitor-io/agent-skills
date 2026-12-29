# Set up Monitor.io

You find what to monitor, the human approves one list, and you set it up.

Account already set up? To audit, investigate, query, or change monitoring, use the [agent recipes](https://monitor.io/docs/agent-recipes.md). For every other docs page, see [llms.txt](https://monitor.io/llms.txt).

## Onboard a project

If the human asked for one thing, such as "set up job monitoring", do only that. Do not create resources or change code before the human approves the list in step 3.

### 1. Connect

Use the first path that works:

1. **Monitor.io tools are in your session.** Use them.
2. **Your client supports MCP.** Add the server `https://monitor.io/mcp` with the [steps for your client](https://monitor.io/docs/mcp-server.md#connect-your-mcp-client). The human signs in or signs up in the browser. If the Monitor.io tools do not appear, ask the human to sign in from the client's MCP panel (`/mcp` in Claude Code and Codex) or start a new session.
3. **You only have a shell.** Ask before you install Monicli, then sign in:

```bash
curl -fsSL 'https://monitor.io/install.sh?sudo=1' | sh
monicli auth login --timeout 30m
```

The human opens the link and signs in. If their browser is on another machine, follow [remote sign-in](https://monitor.io/docs/monitorio-cli.md#authentication). `monicli monitor`, `monicli notification`, and the other commands do the same work as the MCP tools below.

Then call `get_setup_context({})` and tell the human which organization you are connected to.

### 2. Look

Read the repository. Do not change anything. Look for:

- scheduled work: crontabs, systemd timers, Kubernetes CronJobs, scheduled GitHub Actions, Celery beat, Sidekiq, Laravel, Airflow, Vercel crons. These are examples, not a complete list;
- queue workers and other long-running processes;
- public URLs and health routes;
- a web frontend;
- services that throw exceptions.

Then call `list_monitors({"detail": "summary"})` and leave out what is already monitored.

### 3. Ask once

Send one message: a table of what you found and what you would set up, then these questions with your defaults.

```markdown
1. Set up everything in the table? (default: yes)
2. Do you run scheduled jobs outside this repository, such as server crontabs, Windows Task Scheduler, or Kubernetes? (default: no)
3. Alerts go to <signup email>. Add Slack or another channel? (default: email only)
```

Always ask question 2: you cannot see those jobs. For each row, the table gives the monitor type, the schedule and timezone, and the code or host change. The human's yes covers that table and nothing else.

### 4. Set up

| For | Call |
| --- | --- |
| Work that starts and finishes: cron jobs, backups, syncs, tasks | `setup_monitor` with `type: "job"` |
| A loop, worker, device, or agent that should keep checking in | `setup_monitor` with `type: "heartbeat"` |
| A website, API, or port | `setup_monitor` with `type: "check"` |
| Application errors | [Add error tracking](https://monitor.io/docs/agent-recipes.md#add-error-tracking) |
| Web analytics | [Add web analytics](https://monitor.io/docs/agent-recipes.md#add-web-analytics) |
| A status page | [Create a status page](https://monitor.io/docs/agent-recipes.md#create-a-status-page) |
| Slack, PagerDuty, or another channel | [Connect an alert destination](https://monitor.io/docs/agent-recipes.md#connect-an-alert-destination) |

```text
setup_monitor({"type": "job", "key": "nightly-backup", "schedule": "0 2 * * *", "timezone": "America/New_York"})
setup_monitor({"type": "heartbeat", "key": "queue-worker", "schedule": "every 5 minutes"})
setup_monitor({"type": "check", "key": "api-health", "url": "https://api.example.com/health", "schedule": "every 5 minutes"})
```

Jobs and heartbeats report from the code that does the work. **Set one variable in that runtime: `MONITORIO_INGEST_KEY`, with the `ingest_key` that the tool returned.** It sends pings and errors. If you set up error tracking, use the key that `create_error_app` returned: it keeps that service's errors in their own app.

Then add the SDK with the repository's package manager:

| Language | Install | Job | Heartbeat, with optional metrics |
| --- | --- | --- | --- |
| [Python](https://monitor.io/docs/sdk-python.md) | `pip install monitorio-sdk` | `@monitorio.job('nightly-backup')` | `monitorio.Monitor('queue-worker').ping(metrics={'queue_depth': 12})` |
| [Node.js](https://monitor.io/docs/sdk-javascript.md) | `npm install @monitorio/sdk` | `const m = require('@monitorio/sdk')(); await m.wrap('nightly-backup', async () => { ... })` | `new m.Monitor('queue-worker').ping({ metrics: { queue_depth: 12 } })` |
| [Ruby](https://monitor.io/docs/sdk-ruby.md) | `gem install monitorio` | `Monitorio.job('nightly-backup') { ... }` | `Monitorio::Monitor.new('queue-worker').ping(metrics: { queue_depth: 12 })` |
| [PHP](https://monitor.io/docs/sdk-php.md) | `composer require monitorio/sdk` | `$m = new \Monitorio\Client(null); $m->job('nightly-backup', fn () => ...)` | `$m->monitor('queue-worker')->ping(['metrics' => ['queue_depth' => 12]])` |
| [Go](https://monitor.io/docs/sdk-go.md) | `go get github.com/monitor-io/monitorio-go/v2` | `monitorio.Job("nightly-backup", func() (any, error) { ... })` | `monitorio.NewMonitor("queue-worker").Ping(monitorio.PingOptions{Metrics: map[string]float64{"queue_depth": 12}})` |
| [Rust](https://monitor.io/docs/sdk-rust.md) | `cargo add monitorio` | `let c = Client::from_env(); c.job("nightly-backup", run_backup)` | `c.monitor("queue-worker").ping(PingOptions::new().metric("queue_depth", 12))` |
| [.NET](https://monitor.io/docs/sdk-dotnet.md) | `dotnet add package Monitorio.Sdk` | `var m = new MonitorioClient(new MonitorioOptions()); await m.JobAsync("nightly-backup", async () => { ... })` | `await m.Monitor("queue-worker").PingAsync(new PingOptions { Metrics = new Dictionary<string, double> { ["queue_depth"] = 12 } })` |
| [Java](https://monitor.io/docs/sdk-java.md) | `io.github.monitor-io:monitorio-java` | `client.run("nightly-backup")`, then `client.complete(...)` or `client.fail(...)` | `client.tick("queue-worker")` |

Java reads `MONITORIO_API_KEY` from the environment with `new MonitorioClient()` (set it to the same `ingest_key`), or accepts the key in the constructor. For Celery, Sidekiq, Laravel, and other frameworks, use the integration on the SDK page.

For shell commands and host cron, wrap the command with Monicli. It uses its own login. In a container or CI, set `MONITORIO_INGEST_KEY` to the same `ingest_key`.

```bash
monicli exec --no-stdout nightly-backup /usr/local/bin/nightly-backup
```

For a whole crontab, use `monicli sync`. For Kubernetes, use the [agent](https://github.com/monitor-io/monitorio-kubernetes). For workflows, use the [GitHub Action](https://github.com/monitor-io/monitor-github-actions). For hosts you cannot reach, give the human the commands.

Use HTTP only when no SDK or CLI can be installed. Request `telemetry_url_base` from `get_setup_context`, followed by the monitor key. For a job, add `?state=run`, then `?state=complete` or `?state=fail`. For a heartbeat, send no `state`, or `?state=fail` on an error. Never send `state=complete` to a heartbeat.

Send a heartbeat only after the process completes useful work, never from a separate timer.

**Does the project's code or CI create monitors itself?** Most projects do not need this: you create monitors with the MCP tools or Monicli. If it does, it also needs an SDK Integration key. [Get an SDK Integration key](https://monitor.io/docs/monitorio-cli.md#get-an-sdk-integration-key) with Monicli, which puts it in a file without printing it.

### 5. Verify and report

Call `get_status({"key": "nightly-backup"})` for each monitor and report one of these for each:

- `verified`: Monitor.io received an event from the real runtime, or completed a real check.
- `configured but unverified`: saved, and waiting for a deploy, a scheduled run, or a step the human must do. Say which.
- `blocked`: not set up. Say why.

Creating a monitor is not by itself verification, and neither is a ping that you send from this session. Finish with who gets the alerts.

## Rules

- Never ask for a password, API key, or webhook URL in chat, and never print one. Browser links handle those.
- Ask before you do anything public, paid, or destructive.
- If a result has an `upgrade_url`, show the message and the URL, and stop. If it has `retry_after_seconds`, wait and retry once. If it has `monitor_quota`, the plan limit disabled those monitors: tell the human.
- The tool schemas in your session are authoritative when an example here differs.

## Install the agent skill

The skill bundles this page, the recipes, a tool reference, and playbooks for sweeps, new errors, and incidents:

```bash
npx skills add monitor-io/agent-skills
```

Claude Code and Codex users can install a plugin that adds the skill and the MCP server together: [plugin steps](https://monitor.io/docs/mcp-server.md#connect-your-mcp-client). Or copy the skill folder into `~/.claude/skills/monitorio`.
