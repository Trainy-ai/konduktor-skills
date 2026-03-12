# Konduktor Skills

AI agent skills for working with [Konduktor](https://github.com/Trainy-ai/konduktor) — a Kubernetes-based platform for ML batch jobs and GPU cluster management.

## Install

```bash
# Universal (works with any agent)
npx skills add Trainy-ai/konduktor-skills

# Claude Code
claude plugin add https://github.com/Trainy-ai/konduktor-skills

# Cursor — install from Cursor Marketplace or copy manually
cp -r skills/* .cursor/rules/
```

## Available Skills

| Skill | Description |
|-------|-------------|
| `draft-task-yaml` | Generate Konduktor task YAML files from natural language |
| `draft-python-task` | Generate Python code using the Konduktor SDK |
| `konduktor-cli` | Help with Konduktor CLI commands |
