# Druttzen

Cloud agent environment for [Druttzen/Druttzen](https://github.com/Druttzen/Druttzen).

## Cursor Automations — issue resolutions

Common automation failures and how to fix them.

### 1. Automation only runs for you (not teammates)

**Cause:** Slack trigger "from" is set to **Authenticated Cursor users**.

**Fix:** [cursor.com/automations](https://cursor.com/automations) → edit automation → Slack trigger → set **from** to **Anyone in the channel**.

Also confirm `/invite @Cursor` was run in the target public channel.

### 2. Thread replies do not trigger the automation

**Cause:** Without a filter, Slack triggers only fire on top-level channel messages.

**Fix:** Add a **keyword** or **regex** filter on the Slack trigger. That also enables threaded replies.

### 3. Slack bot / monitoring alerts stopped triggering (regression)

**Cause:** As of mid-2026, bot-authored Slack messages no longer trigger "New message" automations. Manual user posts still work.

**Fix (recommended):** Switch the automation to a **Webhook** trigger and relay alerts with `scripts/relay-slack-alert-to-cursor.sh`:

```bash
export CURSOR_AUTOMATION_WEBHOOK_URL="https://api2.cursor.sh/automations/webhook/YOUR_AUTOMATION_ID"
export CURSOR_AUTOMATION_API_KEY="crsr_..."
./scripts/relay-slack-alert-to-cursor.sh "Production error: checkout timeout"
```

Structured alerts with metadata:

```bash
./scripts/relay-slack-alert-to-cursor.sh --json <<'EOF'
{"message":"checkout timeout","severity":"critical","service":"payments","environment":"production"}
EOF
```

Or pass metadata via environment variables:

```bash
ALERT_SEVERITY=critical ALERT_SERVICE=payments ALERT_ENVIRONMENT=production \
  ./scripts/relay-slack-alert-to-cursor.sh "checkout timeout"
```

```mermaid
sequenceDiagram
  actor MonitoringSystem
  participant RelayScript as relay-slack-alert-to-cursor.sh
  participant CursorWebhook as Cursor_automations_webhook

  MonitoringSystem->>RelayScript: relay-slack-alert-to-cursor.sh "Alert text"
  RelayScript->>RelayScript: validate jq, curl, and credentials
  RelayScript->>CursorWebhook: POST JSON prompt to webhook URL
  CursorWebhook-->>RelayScript: 200 OK
  RelayScript-->>MonitoringSystem: Relay confirmation
```

The relay posts a JSON body with a string `context` field so the automation agent receives the alert text. Save the automation first to get the webhook URL, then generate the webhook auth header.

**Credential handling:** Store `CURSOR_AUTOMATION_WEBHOOK_URL` and `CURSOR_AUTOMATION_API_KEY` in your platform's secrets manager (GitHub Actions secrets, AWS Secrets Manager, Vault, etc.). Avoid exporting them in shell history, committing them to git, or logging them in CI output. Rotate the API key from [cursor.com/automations](https://cursor.com/automations) if it is ever exposed.

**Timeouts:** Override relay timeouts (seconds) if needed:

```bash
export CURSOR_AUTOMATION_CONNECT_TIMEOUT=5
export CURSOR_AUTOMATION_MAX_TIME=15
```

**Temporary workaround:** Manually repost the alert from a human Slack account.

### Fail-safe bot

Use the fail-safe wrapper for retries, circuit breaking, and dead-letter logging:

```bash
# Relay with automatic retries and optional fallback webhook
./scripts/fail-safe-bot.sh relay "Production error: checkout timeout"

# Wrap any command
./scripts/fail-safe-bot.sh run ./scripts/relay-slack-alert-to-cursor.sh "alert text"

# Inspect or reset circuit breaker
./scripts/fail-safe-bot.sh status
./scripts/fail-safe-bot.sh reset
```

Optional fallback env vars:

```bash
export FAILSAFE_FALLBACK_WEBHOOK_URL="https://api2.cursor.sh/automations/webhook/YOUR_AUTOMATION_ID"
export FAILSAFE_FALLBACK_API_KEY="crsr_..."
```

**PR automation fail-safe:** When PR Automation fails, the `Auto Fail-Safe Bot` workflow:

1. Skips if the PR is already merged
2. Retries automation once and watches the dispatched run
3. If still failing, adds `fail-safe:blocked` and launches a Cursor agent

Remove `fail-safe:blocked` when the PR is safe to automate again.

**Fail-safe recovery flow:** On PR Automation failure, the bot retries once *before* adding `fail-safe:blocked`. If the retry succeeds, no label is added. If the retry still fails, it launches a **Cursor Cloud Agent** to fix the root cause on the same PR branch.

### Auto root-cause agent (required secret)

1. Create an API key at [Cursor Dashboard → API Keys](https://cursor.com/dashboard?tab=api-keys)
2. Add GitHub repository secret: `CURSOR_API_KEY`
3. Optional repository variable: `CURSOR_AGENT_MODEL` (model id)

When PR Automation fails after retry:

1. Labels: `fail-safe:blocked` + `fail-safe:agent-fixing`
2. Launches agent via Cloud Agents API (`scripts/launch-cursor-agent.sh`)
3. Agent works on the **existing PR branch**, pushes fix, removes labels, re-runs PR Automation

```bash
# Manual launch
export CURSOR_API_KEY="..."
./scripts/launch-cursor-agent.sh \
  --pr-url "https://github.com/Druttzen/Druttzen/pull/123" \
  --branch "cursor/example-a294" \
  --prompt "Fix the failing PR Automation root cause on this branch"
```

### 4. Teammates cannot follow up in automation threads

**Cause:** Known bug — Team Followups does not apply to agents created by automations.

**Workaround:** Start a new thread with `@Cursor agent [your prompt]` instead of replying in the automation thread.

### 5. `missing_scope` or bot cannot join channel

**Fix:** In the target public Slack channel, run `/invite @Cursor`.

### 6. Automation has no repo / wrong repo

**Fix:** In automation settings, attach the correct repository or multi-repo environment. For manual Slack runs use:

```text
@Cursor repo=owner/repo branch=main Fix the login bug
```

### 7. One specific Slack user is silently ignored

**Cause:** User may not be on your Cursor team.

**Fix:** Invite them to the Cursor team and have them accept. Re-test after they join.

### 8. PR comment automations ignore bot comments

**Cause:** Comments from `GITHUB_TOKEN` and GitHub Apps are filtered.

**Fix:** Post trigger comments with a PAT, or add a helper Action that reposts bot comments as a human user.

---

## Quick diagnostic

| Symptom | Likely fix |
|--------|------------|
| Only I can trigger it | Set Slack "from" → Anyone in the channel |
| Threads ignored | Add keyword/regex filter |
| Bot alerts dead | Use webhook relay script |
| Follow-up blocked | `@Cursor agent` in a new thread |
| Wrong codebase | Set repo in automation or `repo=` inline |

## Links

- [Automations dashboard](https://cursor.com/automations)
- [Automations docs](https://cursor.com/docs/cloud-agent/automations)
- [Slack integration](https://cursor.com/docs/integrations/slack)
- [Cloud Agents settings](https://cursor.com/dashboard/cloud-agents)
