# leihs-skill

[Agent Skill](https://agentskills.io/) for interacting with [leihs](https://github.com/leihs/leihs) equipment lending systems via REST API.

## What it does

Teaches AI coding agents (Claude Code, Cursor, OpenClaw) how to interact with the leihs REST API — authentication, endpoint discovery, URL conventions, and common operations for inventory management.

## Installation

### As a Claude Code plugin (auto-updates)

```
claude plugin install eins78/leihs-skill
```

### Via skills CLI

```bash
pnpx skills add https://github.com/eins78/leihs-skill.git --global --agent claude-code --all --yes
```

### Manual

```bash
ln -s ~/path/to/leihs-skill/skills/leihs ~/.claude/skills/leihs
```

## Prerequisites

- A running leihs instance
- An API token with appropriate scopes
- `curl` installed

## API Coverage

| API | Auth | Coverage |
|-----|------|----------|
| Admin (users, pools, groups, buildings) | Token | Full |
| Inventory (models, items, export) | Token | Full (newer instances) |
| Borrow (reservations, orders) | Session only | Not covered |
| Procure (procurement) | Session only | Not covered |

## Links

- [leihs](https://github.com/leihs/leihs) — Open source equipment lending
- [Functional GmbH](https://functional.swiss) — leihs Cloud hosting
