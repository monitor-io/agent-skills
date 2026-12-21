# Monitor.io

Monitor.io monitors cron jobs, background workers, heartbeats, websites, APIs, MCP servers, and application errors, and alerts you when they fail. This plugin connects Antigravity to Monitor.io so your agent can set that monitoring up with you.

## What it installs

- **Monitor.io MCP server** at `https://monitor.io/mcp`. Your agent uses it to read and change your Monitor.io monitors, checks, sites, status pages, notification lists, and alert integrations. You sign in through your browser with OAuth; no API key is stored in the plugin.
- **Monitor.io skill.** Task recipes for onboarding a project, auditing coverage, adding monitoring, investigating failures, querying metrics, and changing configuration, plus a tool reference and two helper scripts.
- **Playbooks**, inside the skill's `playbooks/` folder: what to check on a schedule, what to do when a new error comes in, what to tell people during an incident, and how to run your agent unattended. Each is a list of Monitor.io MCP calls and CLI commands. Remove or edit any of them.

With your approval, your agent adds a [Monitor.io SDK](https://monitor.io/docs/sdks) to code that runs jobs and workers, and wraps shell commands and crontabs with [Monicli](https://monitor.io/docs/monitorio-cli). The plugin itself installs neither.

## What runs on your machine

The skill includes two read-only shell scripts. Your agent runs them only when a recipe calls for it.

- `plugins/monitorio/skills/monitorio/scripts/doctor.sh` checks whether Monicli is installed, whether `MONITORIO_API_KEY` is set (without printing it), and whether `https://monitor.io/mcp` is reachable. It makes one HTTPS request to that URL and sends no data.
- `plugins/monitorio/skills/monitorio/scripts/find-schedulers.sh` lists scheduled work on the host and in the current project, such as crontabs, systemd timers, Kubernetes CronJobs, and scheduled GitHub Actions. It reads local files only and makes no network requests.

Neither script changes anything on your machine.

## Install

```bash
agy plugin install https://github.com/monitor-io/agent-skills
agy plugin validate --strict https://github.com/monitor-io/agent-skills
```

Then sign in to the MCP server from Antigravity (`/mcp`) and ask your agent to set up Monitor.io monitoring for your project.

## Privacy and support

Your agent sends Monitor.io only the requests it makes through the MCP server, under your account. Privacy policy: https://monitor.io/privacy. Terms: https://monitor.io/terms. Documentation: https://monitor.io/docs/agents. Support: https://monitor.io/help.
