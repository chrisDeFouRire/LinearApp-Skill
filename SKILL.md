---
name: "linear_access"
description: "Access Linear via GraphQL (teams, projects, issues) using curl+jq. Provides a small bash CLI (linearctl)."
version: "1.0.0"
author: "Agent Zero (custom)"
tags: ["linear", "graphql", "cli", "project-management"]
trigger_patterns:
  - "linear"
  - "linear projects"
  - "linear issues"
  - "create linear issue"
  - "list linear"
---

# linear_access

Automate Linear (projects, teams, issues) from Agent Zero via Linear's GraphQL API.

This skill provides a tiny, dependency-light CLI (`linearctl`) implemented in bash + `curl` + `jq`.

## Requirements

- A Linear Personal API Token available as one of:
  - `LINEAR_PAT` (recommended; can be stored as a secret), or
  - `LINEAR_TOKEN`
- Packages: `curl`, `jq`

Install deps (Kali/Debian):

```bash
apt-get update -y
apt-get install -y jq curl
```

## Authentication

The CLI reads:

- `LINEAR_TOKEN` if set, otherwise
- `LINEAR_PAT`

Example:

```bash
export LINEAR_TOKEN="$LINEAR_PAT"
```

## Default team

If you need a default team key for your workspace, use:

- `GC` (Gone Coding)

(Override by passing a different team key to commands that require it.)

## Files

- `scripts/linearctl` – main CLI

## Usage

Make executable:

```bash
chmod +x /a0/skills/linear_access/scripts/linearctl
```

Run:

```bash
export LINEAR_TOKEN="$LINEAR_PAT"
/a0/skills/linear_access/scripts/linearctl whoami
/a0/skills/linear_access/scripts/linearctl teams
/a0/skills/linear_access/scripts/linearctl projects
/a0/skills/linear_access/scripts/linearctl issues "search" 20
/a0/skills/linear_access/scripts/linearctl create-issue GC "Title" "Description" [projectId]
```

## Notes / Troubleshooting

- If you see `jq: command not found`, install `jq`.
- If you get GraphQL errors, inspect raw JSON from the API and adjust the query.
- Linear API endpoint: `https://api.linear.app/graphql`
