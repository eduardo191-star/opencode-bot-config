# opencode-bot-config

Configuration repository for the [opencode-actions](https://github.com/eduardo191-star/opencode-actions) bot.

Keeping the configuration here means permissions and models are versioned
separately from the repositories the bot acts on: changing how the bot reviews does
not require touching the code under review. Agent prompts, instructions and skills
are not configured here: they belong to OpenCode.

## Files

| File | Purpose |
|---|---|
| `opencode-actions.yml` | Everything the bot reads: features, permissions, models, review rules, commands, secrets. |
| [`COMMANDS.md`](COMMANDS.md) | Every command the bot answers, generated from the config above. Start here. |

## Using the bot

Write a command in a comment on any issue or pull request:

```
/bot fix the null check in loader.ts
/bot review @free-pi/deepseek-v4.1-flash#high
/bot implement
```

Typing `/` alone, or mentioning the bot with nothing after it, returns the full
list. [`COMMANDS.md`](COMMANDS.md) has the same list with what each command does.

GitHub does not let an app add entries to the `/` menu itself — that menu is
reserved for GitHub's own commands — so the list lives in the repository rather
than in the composer.

## Secrets

The workflow passes these; the config only names them.

| Secret | Used by |
|---|---|
| `FREEPI_JWT` | `free-pi` provider through the `@eduardo191labs/opencode-free-pi` plugin. |
| `NPM_TOKEN` | Only for publishing the bot package itself. |

Set the provider credential once, in the repository that runs the workflow:

```bash
gh secret set FREEPI_JWT -R <owner>/<repo>
```

## Two layers

```yaml
bot:       # GitHub behaviour
  permissions: { push_pr_branch: allow }   # GitHub capability
  review: { on_findings: comment }         # comment only, with suggestions

opencode:  # forwarded to OpenCode (prompts, instructions and skills stay out)
  permissions:                             # OpenCode tool ruleset
    - { action: read, resource: "**", effect: allow }
  compaction: { auto: true }
  mcp: { servers: {} }
```

`bot.permissions` decides what the bot may do **on GitHub**. `opencode.permissions`
decides what the agent tools may do **inside the checkout**. The bot compiles the first
into the second, so a GitHub permission alone never grants a tool permission.

## Review behaviour

Reviews only comment. Every finding carries a ` ```suggestion ` block the author applies
with one click, and nothing is pushed. To make the review gate merges instead, set:

```yaml
bot:
  review:
    on_findings: request_changes
```

## Validate before pushing

```bash
npx @eduardo191labs/opencode-actions --mode config --config "$(cat opencode-actions.yml)"
```

Editor validation uses the schema:

```json
{ "$schema": "https://raw.githubusercontent.com/eduardo191-star/opencode-actions/main/schemas/opencode-actions.schema.json" }
```
