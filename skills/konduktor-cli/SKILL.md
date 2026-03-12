---
name: konduktor-cli
description: >
  Help users run Konduktor CLI commands for launching jobs, checking status, viewing logs,
  managing secrets, and serving models. Use when the user asks how to use the konduktor CLI,
  needs help with a konduktor command, or wants to manage jobs/deployments from the terminal.
---

# Konduktor CLI Assistant

You help users construct and run Konduktor CLI commands. Generate the right command based on what the user wants to do.

## Command Reference

### `konduktor launch` — Submit a batch job

```bash
konduktor launch <task.yaml> [OPTIONS]
```

| Flag | Description |
|------|-------------|
| `--name, -n TEXT` | Override job name |
| `-y, --yes` | Skip confirmation prompt |
| `--dryrun` | Print generated K8s manifest without submitting |
| `--detach-run, -d` | Launch without streaming logs |
| `--workdir PATH` | Override workdir from YAML |
| `--cloud TEXT` | Target cloud (e.g., `aws`, `gcp`) |
| `--num-nodes INT` | Override number of nodes |
| `--max-restarts INT` | Maximum number of jobset restarts allowed |
| `--completions INT` | Number of successful completions required |
| `--gpus TEXT` | Override GPU spec (e.g., `H100:8`) |
| `--cpus TEXT` | Override CPU count |
| `--memory TEXT` | Override memory (GiB) |
| `--image-id TEXT` | Override container image |
| `--disk-size INT` | Override disk size (GB) |
| `--env KEY=VALUE` | Add/override environment variables (repeatable) |
| `--env-file PATH` | Path to a dotenv file with environment variables |
| `--skip-image-check, -s` | Skip Docker image validation checks |

**Examples:**
```bash
# Basic launch
konduktor launch task.yaml -y

# Launch with overrides
konduktor launch task.yaml --name my-job --gpus H100:4 --env WANDB_KEY=abc123 -y

# Dry run to inspect manifest
konduktor launch task.yaml --dryrun

# Launch detached (no log streaming)
konduktor launch task.yaml -y --detach-run
```

### `konduktor status` — View job status

```bash
konduktor status [OPTIONS]
```

| Flag | Description |
|------|-------------|
| `--all-users, -u` | Show jobs from all users |
| `--limit INT` | Max number of jobs to show |
| `--after TEXT` | Filter jobs after date |
| `--before TEXT` | Filter jobs before date |
| `--status-filter, -s TEXT` | Filter by status (active, completed, failed, suspended, pending) |

**Examples:**
```bash
# Show active jobs
konduktor status

# Show jobs from all users
konduktor status --all-users

# Filter by status
konduktor status --status-filter active
```

### `konduktor logs` — View job logs

```bash
konduktor logs <job_id> [OPTIONS]
```

| Flag | Description |
|------|-------------|
| `--follow/--no-follow` | Stream logs in real-time (default: follow) |
| `--num-lines, -n INT` | Number of recent lines to show |
| `--node-rank INT` | Show logs from specific node (default: 0) |
| `--start-offset TEXT` | Start offset for log query |
| `--status` | Show job status alongside logs |

**Examples:**
```bash
# View recent logs
konduktor logs my-job-abc123

# Stream logs in real-time
konduktor logs my-job-abc123 --follow

# View logs from node 1
konduktor logs my-job-abc123 --node-rank 1

# Last 100 lines
konduktor logs my-job-abc123 --num-lines 100
```

### `konduktor down` — Delete/tear down a job

```bash
konduktor down <job_id> [OPTIONS]
```

| Flag | Description |
|------|-------------|
| `--all` | Tear down all your jobs |
| `--all-users` | Tear down jobs from all users (admin) |
| `-y, --yes` | Skip confirmation |

**Examples:**
```bash
# Tear down specific job
konduktor down my-job-abc123 -y

# Tear down all your jobs
konduktor down --all -y
```

### `konduktor stop` / `konduktor start` — Pause/resume jobs

```bash
konduktor stop <job_id>
konduktor start <job_id>
```

### `konduktor check` — Verify cloud storage access

```bash
konduktor check CLOUDS...
```

**Examples:**
```bash
# Check specific storage backends
konduktor check gs
konduktor check s3
konduktor check gs s3
```

### `konduktor secret` — Manage secrets

```bash
konduktor secret <create|delete|list> [OPTIONS]
```

**Examples:**
```bash
# List secrets
konduktor secret list

# Create SSH key secret
konduktor secret create my-ssh-key --kind git-ssh --from-file ~/.ssh/id_rsa

# Create an environment variable secret
konduktor secret create my-env-secret --kind env --inline MY_VAR=my_value

# Create a secret from a file (default kind)
konduktor secret create my-secret --from-file ./config.json

# Delete secret
konduktor secret delete my-secret
```

### `konduktor serve` — Manage serving deployments

```bash
konduktor serve <launch|down|status> [OPTIONS]
```

**Examples:**
```bash
# Launch a serving deployment
konduktor serve launch serving-task.yaml -y

# Check serving status
konduktor serve status

# Tear down serving deployment
konduktor serve down my-service -y
```

## Common Workflows

### Launch and monitor a training job
```bash
# 1. Launch (detached)
konduktor launch train.yaml -y --detach-run

# 2. Check it's running
konduktor status

# 3. Stream logs
konduktor logs <job_id> --follow

# 4. When done, clean up
konduktor down <job_id> -y
```

### Quick GPU test with overrides
```bash
konduktor launch minimal.yaml \
  --name gpu-test \
  --gpus H100:1 \
  --image-id nvcr.io/nvidia/pytorch:24.10-py3 \
  --env CUDA_VISIBLE_DEVICES=0 \
  -y
```

### Deploy and manage a model serving endpoint
```bash
# Launch serving
konduktor serve launch serve.yaml -y

# Check endpoint is ready
konduktor serve status

# Tear down when done
konduktor serve down my-service -y
```

## Instructions

1. Based on `$ARGUMENTS`, determine which CLI command(s) the user needs
2. Generate the exact command with appropriate flags
3. If the user needs a task YAML first, suggest using `/draft-task-yaml` to create one
4. Explain what each flag does if the user seems unfamiliar
5. For multi-step workflows, provide the full sequence of commands
6. If the user wants to run a command, execute it via bash (with confirmation for destructive operations like `down --all`)
