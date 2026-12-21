# Routines

**You own the setup; your human approves it. A routine is a trigger, a prompt and a read-only key.**

| Routine | Trigger | Prompt | Result |
| --- | --- | --- | --- |
| Daily sweep | `0 7 * * *` | `Run a Monitor.io sweep for production. Report to #ops.` | One message, one line when all is clear |
| When something fails | Every 5 minutes, only when a monitor has started failing | `These monitors started failing in production: KEYS. Find out why and tell #ops.` | A first notice with the cause |
| On alert | A Monitor.io alert in the channel you read, or at a URL your platform gives you | `Monitor.io alerted on MONITOR_KEY, issue ISSUE_KEY. Find out why and reply in the thread.` | A reply under the alert |
| After a deploy | The deploy script | `I deployed SHA. Run a Monitor.io sweep of the last hour. Tell me only what changed.` | Nothing, or what changed |
| Weekly review | `0 8 * * 1` | `Run a 7-day Monitor.io sweep for production.` | One message |

Every routine reads and reports. It asks before it changes anything.

## 1. A read-only key

Your human creates a custom API key in Settings → API Keys with only `monitor:read`, `issue:read` and `errors:read` (add `site:read` and `statuspage:read` if you read those) and stores it as `MONITORIO_READONLY_KEY`: a CI secret, your platform's secret store, or `~/.monitorio-agent.env` with mode 600. Monitor.io refuses a write made with it.

```bash
claude mcp add-json --scope user monitorio \
  '{"type":"http","url":"https://monitor.io/mcp","headers":{"Authorization":"Bearer ${MONITORIO_API_KEY}"}}'
```

## 2. Create the routine where you run

If your platform has its own scheduler or automations, create the routine there from the trigger and the prompt, with the key as its secret. Otherwise, on a host, `.monitorio/run-agent.sh`:

```bash
#!/bin/sh
cd "$(dirname "$0")/.." || exit 1
[ -f "$HOME/.monitorio-agent.env" ] && . "$HOME/.monitorio-agent.env"
export MONITORIO_API_KEY="$MONITORIO_READONLY_KEY"
exec claude -p "$1" --allowedTools "mcp__monitorio__*" "Read" "Bash(git log:*)" "Bash(git diff:*)"
```

```text
0 7 * * * cd /srv/app && monicli exec --no-stdout agent-sweep .monitorio/run-agent.sh "Read .monitorio/notes.md. Run a Monitor.io sweep for production. Report to #ops."
```

Codex: `codex exec "$1"`. In GitHub Actions, with this skill committed under `.claude/skills/`:

```yaml
name: monitorio-sweep
on:
  schedule: [{cron: "0 7 * * *"}]
  workflow_dispatch:
jobs:
  sweep:
    runs-on: ubuntu-latest
    env:
      MONITORIO_API_KEY: ${{ secrets.MONITORIO_READONLY_KEY }}
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @anthropic-ai/claude-code
      - run: |
          claude mcp add-json monitorio '{"type":"http","url":"https://monitor.io/mcp","headers":{"Authorization":"Bearer ${MONITORIO_API_KEY}"}}'
          claude -p "Run a Monitor.io sweep for production. Print the report." --allowedTools "mcp__monitorio__*"
```

## 3. Start when something fails

`.monitorio/watch.sh` makes one CLI call and starts you only when a monitor has joined the failing list:

```bash
#!/bin/sh
cd "$(dirname "$0")/.." || exit 1
[ -f "$HOME/.monitorio-agent.env" ] && . "$HOME/.monitorio-agent.env"
touch .monitorio/failing.last
MONITORIO_API_KEY="$MONITORIO_READONLY_KEY" monicli monitor list --state failing --env production --page-size 1000 --format json \
  > .monitorio/failing.json || exit 1
jq -r '.monitors[].key' .monitorio/failing.json | sort > .monitorio/failing.now
new="$(comm -13 .monitorio/failing.last .monitorio/failing.now | tr '\n' ' ')"
mv .monitorio/failing.now .monitorio/failing.last
[ -z "$new" ] && exit 0
exec .monitorio/run-agent.sh "Read .monitorio/notes.md. Find out why and tell #ops. These monitors started failing in production: $new"
```

```text
*/5 * * * * cd /srv/app && monicli exec --no-stdout agent-watch .monitorio/watch.sh
```

## 4. Start on an alert

Both change who is alerted, so ask first. Each call returns a link your human opens to finish.

```text
connect_integration({"service": "slack", "add_to": ["default"]})
create_integration({"service": "webhook", "name": "agent-on-alert", "add_to": ["default"]})
```

```bash
monicli connect slack --add-to default
monicli connect webhook --name agent-on-alert --add-to default
```

Slack puts alerts in the channel you read. The webhook is for a URL from your platform that starts a run: Monitor.io posts a fixed JSON body and sends no custom headers. From the payload take the keys, and read the rest from Monitor.io:

| Field | Use |
| --- | --- |
| `type` | `Alert` or `Recovery` |
| `id`, `environment` | `get_status({"key": "checkout-api", "env": "production"})` |
| `issue_url` | Its last segment is the key for `get_issue({"key": "K3xQ9"})` |
| `error.key` | `get_error({"key": "err_0123456789abcdef", "env": "production"})` |

## 5. Notes between runs

```text
.monitorio/
  run-agent.sh  watch.sh       yours; commit them
  notes.md                     what you learned; commit it
  failing.last  failing.json   what the watch saw last (add to .gitignore)
```

Read `notes.md` before investigating, add one line after:

```text
2026-12-05 checkout-api 503 from EU only: deploy renamed the health check path. Fixed in #412. After a deploy, check the balancer config first.
```

## 6. A monitor on the routine

A sweep that stops running looks the same as a sweep that finds nothing. `monicli exec agent-sweep ...` reports each run. Create the monitors it reports to, from an interactive session, after a yes:

```text
setup_monitor({"type": "job", "key": "agent-sweep", "schedule": "0 7 * * *", "timezone": "America/Los_Angeles", "notify": ["default"]})
setup_monitor({"type": "job", "key": "agent-watch", "schedule": "*/5 * * * *", "notify": ["default"]})
```

```bash
monicli monitor create --data '{"type": "job", "key": "agent-sweep", "schedule": "0 7 * * *", "notify": ["default"]}'
monicli monitor create --data '{"type": "job", "key": "agent-watch", "schedule": "*/5 * * * *", "notify": ["default"]}'
```

## Mistakes

| Mistake | Fix |
| --- | --- |
| Putting alert text into the prompt | Pass keys only. Read the rest from Monitor.io |
| Running unattended with the SDK Integration key | That key can write. Use the read-only key |
| `claude -p` reports no Monitor.io tools | Add the server with the Bearer header; a headless run cannot do browser sign-in |
| `--allowedTools "mcp__monitorio__*"` allows nothing | With the plugin's server the prefix is `mcp__plugin_monitorio_monitorio__*` |
| Exporting the read-only key around `monicli exec` | Set it inside the script. `monicli exec` needs the CLI's own login to report the run |
| Pointing the webhook at GitHub's dispatch API | It needs an auth header the webhook cannot send. Use the watch |
