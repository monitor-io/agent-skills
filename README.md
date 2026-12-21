# Monitor.io agent skill

One skill that lets the agent you already use run [Monitor.io](https://monitor.io) for you: set up monitoring, watch what comes back, and act on it the way you say. [Agent Skills](https://agentskills.io) format. Works with Claude Code, Codex, Cursor, Antigravity and any agent that reads `SKILL.md`.

## Two steps

1. Install it.

   ```bash
   npx skills add monitor-io/agent-skills
   ```

2. Ask your agent.

   ```text
   Set up Monitor.io monitoring for this project.
   Run a Monitor.io sweep for the last 24 hours.
   What is this error and why did it start? err_0123456789abcdef
   checkout-api is alerting. Find out why and tell #ops.
   Sweep every morning at 7 and start yourself when a monitor fails.
   ```

Or install the plugin, which adds the skill and the MCP server at `https://monitor.io/mcp`:

```bash
claude plugin marketplace add monitor-io/agent-skills && claude plugin install monitorio@monitor-io   # Claude Code
codex plugin marketplace add monitor-io/agent-skills && codex plugin add monitorio@monitor-io         # Codex
agy plugin install https://github.com/monitor-io/agent-skills                                         # Antigravity
```

## What your agent sets up

Your agent picks the tool for each thing it finds. One key, `MONITORIO_INGEST_KEY`, sends pings and errors.

| In your project | Your agent uses |
|-----------------|-----------------|
| Code that runs jobs, workers or loops | A [Monitor.io SDK](https://monitor.io/docs/sdks): Python, Node.js, Ruby, PHP, Go, Rust, .NET, Java |
| Shell commands, crontabs and CI steps | [Monicli](https://monitor.io/docs/monitorio-cli): `monicli exec` wraps a command, `monicli sync` reads a crontab |
| Exceptions | The same SDK, reporting to an Error App |
| Websites, APIs and ports | Checks that Monitor.io runs. Nothing to install |

Monicli also does everything the MCP server does, for an agent that only has a shell:

```bash
curl -fsSL 'https://monitor.io/install.sh?sudo=1' | sh
monicli auth login
```

## What is in it

[`monitorio/SKILL.md`](monitorio/SKILL.md) is the entry. It connects, sets monitoring up, and sends your agent to one playbook when the request needs it. Each playbook is a list of Monitor.io MCP calls and CLI commands, with an example of the reply.

| Playbook | Your agent uses it to |
|----------|-----------------------|
| [`sweep.md`](monitorio/playbooks/sweep.md) | Check the whole account in six reads and report what changed |
| [`new-error.md`](monitorio/playbooks/new-error.md) | Take a new error from alert to cause to a four-line report, then close it when the fix is live |
| [`incident.md`](monitorio/playbooks/incident.md) | Decide who to tell and how fast, say what broke and why, keep the issue current, draft status page updates |
| [`routines.md`](monitorio/playbooks/routines.md) | Run itself: a daily sweep, a watch that starts it when a monitor fails, notes between runs |

A sweep is these commands:

```bash
monicli monitor list --state failing --env production
monicli issue list --state unresolved --env production
monicli metric aggregate --type job,check,heartbeat --time 24h --env production
monicli monitor list --state paused --env production
monicli maintenance list --ongoing --with-monitors
```

## Routines

A routine is a trigger, a prompt and a read-only key. `routines.md` has the commands for each.

| Routine | Trigger | Runs |
|---------|---------|------|
| Daily sweep | `0 7 * * *` in cron, CI or your agent platform's scheduler | A sweep |
| When something fails | `*/5 * * * *` | One CLI call, and the agent only when a monitor has started failing |
| On alert | A Monitor.io alert in the channel your agent reads | The agent, with the monitor, issue and error keys |
| After a deploy | Your deploy script | A sweep of the last hour |
| Weekly review | `0 8 * * 1` | A 7-day sweep |

```text
0 7 * * * cd /srv/app && monicli exec --no-stdout agent-sweep claude -p "Run a Monitor.io sweep for production. Report to #ops."
```

`monicli exec` reports each sweep to a Monitor.io job monitor, so you hear about it when the sweep itself stops running.

## Make it yours

1. **Write settings** in your project's `AGENTS.md` or `CLAUDE.md`. Every line is optional.

   ```markdown
   ## Monitor.io agent settings

   - Action level: 2
   - Allowed production actions: rerun a failed job once
   - Report to: #ops in Slack
   - Wake a person: a production monitor tagged critical failing for 10 minutes with nobody on it
   - Environments to watch: production
   - Quiet hours: 22:00 to 07:00 America/Los_Angeles
   ```

   Action levels: 0 report only, 1 propose and ask (the default), 2 open a pull request, 3 change production, limited to the actions you list.
2. **Edit or delete a playbook.** Copy the `monitorio` folder into `<project>/.claude/skills/` and change it. Your copy wins.
3. **Limit it by key.** Give an unattended agent an API key with read scopes only. Monitor.io refuses its writes, whatever the prompt says.

Whatever you set, the agent asks before anything public, paid or destructive and before changing who is alerted.

## Connect or sign up

Ask your agent to connect Monitor.io. It reuses an existing connection or walks you through browser sign-in to the hosted MCP server. With the CLI it can run `monicli auth login --no-browser` and show you the verification URL. No API key or password is pasted into chat. Details: the [hosted MCP server docs](https://monitor.io/docs/mcp-server) and the [agent quick start](https://monitor.io/docs/agents.md).

## Contributing

The skill is maintained alongside Monitor.io's documentation and published here. Open an issue for corrections or requests.
