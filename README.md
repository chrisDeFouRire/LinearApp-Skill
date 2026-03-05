# LinearApp-Skill

Agent Zero skill for accessing Linear via the Linear GraphQL API.

## Contents

- `SKILL.md` – skill definition (with YAML frontmatter for discovery)
- `scripts/linearctl` – tiny CLI (bash + curl + jq)

## Requirements

- `jq`, `curl`
- A Linear token via `LINEAR_PAT` or `LINEAR_TOKEN`

## Quick start

```bash
apt-get update -y && apt-get install -y jq curl
export LINEAR_TOKEN="$LINEAR_PAT"
./scripts/linearctl whoami
./scripts/linearctl teams
./scripts/linearctl projects
```
