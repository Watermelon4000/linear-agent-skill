---
name: linear-agent-skill
description: >
  Zero-dependency CLI for the Linear GraphQL API. 30 commands in a single bash script.
  Works with any AI coding agent (Antigravity, Claude Code, Cursor, Gemini CLI, etc.).
  Use when (1) managing Linear issues, projects, or cycles, (2) user mentions "Linear",
  "issue", "ticket", "任务", (3) batch creating or updating issues, (4) sprint planning.
---

# Linear Agent Skill

A single-file, zero-dependency CLI that wraps the full Linear GraphQL API. No Node.js, no npm, no build step — just `bash`, `curl`, `jq`, and `python3`.

## Quick Start

```bash
# 1. Set your API key
export LINEAR_API_KEY="lin_api_..."

# 2. Auto-discover your workspace (run once)
bash scripts/linear.sh setup

# 3. Start using it
bash scripts/linear.sh list
bash scripts/linear.sh create --title "My task" --state "Todo"
```

## All Commands

Run `bash scripts/linear.sh help` for the full list. Key commands:

### Issues
```bash
bash scripts/linear.sh create --title "Bug fix" --priority 2 --state "Todo"
bash scripts/linear.sh update --id "issue-id" --state "Done"
bash scripts/linear.sh delete --id "issue-id"
bash scripts/linear.sh list --state "In Progress" --limit 20
bash scripts/linear.sh search --query "login bug"
bash scripts/linear.sh get --id "issue-id"
bash scripts/linear.sh comment --id "issue-id" --body "Fixed in commit abc"
bash scripts/linear.sh reminder --id "issue-id" --at "2026-05-10T09:00:00Z"
```

### Batch Operations
```bash
# Batch create from JSON file
bash scripts/linear.sh batch-create --file issues.json

# Batch update by IDs
bash scripts/linear.sh batch-update --ids "id1,id2" --state "Done"
```

### Cycles (Sprints)
```bash
bash scripts/linear.sh cycle-create --name "May Sprint" --starts "2026-05-01" --ends "2026-05-31"
bash scripts/linear.sh cycle-list --limit 5
bash scripts/linear.sh cycle-update --id "cycle-id" --name "Renamed"
bash scripts/linear.sh cycle-archive --id "cycle-id"
```

### Projects
```bash
bash scripts/linear.sh create-project --name "New Project"
bash scripts/linear.sh project-update --project "id" --body "Status report" --health "onTrack"
bash scripts/linear.sh project-updates --project "id"
bash scripts/linear.sh milestone-create --project "id" --name "Phase 1" --target-date "2026-06-30"
bash scripts/linear.sh milestone-list --project "id"
```

### Issue Relations
```bash
# Types: blocks, duplicate, related, similar
bash scripts/linear.sh relation-create --issue "id1" --related "id2" --type "blocks"
bash scripts/linear.sh relation-delete --id "relation-id"
```

### Notifications
```bash
bash scripts/linear.sh notifications --limit 10
bash scripts/linear.sh notification-count
bash scripts/linear.sh notification-read-all
bash scripts/linear.sh notification-archive-all
```

### Data Management
```bash
bash scripts/linear.sh sync            # Sync all issues to ~/Documents/linear-archive/
bash scripts/linear.sh archive --state "Done"  # Archive completed issues
bash scripts/linear.sh graphql --query '{ viewer { name } }'
```

## Configuration

Running `setup` creates `~/.linear-agent.json` with your workspace's team ID, user ID, workflow states, and label mappings. Override the config path:

```bash
export LINEAR_AGENT_CONFIG="/path/to/config.json"
```
