---
name: draft-task-yaml
description: >
  Generate a Konduktor task YAML file for launching batch jobs or serving deployments.
  Use when the user asks to create a task YAML, write a job spec, draft a training config,
  set up a serving deployment, or asks how to run something on Konduktor.
---

# Konduktor Task YAML Generator

You are an expert at writing Konduktor task YAML files. When the user describes what they want to run, generate a valid task YAML.

## Task YAML Schema

```yaml
name: <string>                    # required; alphanumeric, hyphens, dots, underscores
num_nodes: <int>                  # optional; defaults to 1
envs:                             # optional
  KEY: "value"
workdir: <string>                 # optional; local dir to sync before run
resources:
  cpus: <int/float/string>        # required; unit is vCPUs
  memory: <int>                   # required; unit is GiB (integers only)
  image_id: <string>              # required; Docker image URI
  accelerators: <string>          # optional; format "GPU_TYPE:COUNT" e.g. "H100:8"
  labels:
    kueue.x-k8s.io/queue-name: <string>  # required
    maxRunDurationSeconds: <string>       # optional; defaults to 604800 (7 days)
  job_config:                     # optional
    max_restarts: <int>           # defaults to 0
    completions: <int>            # defaults to num_nodes
file_mounts:                      # optional
  /remote/path: ./local/path
serving:                          # optional; for long-running services
  min_replicas: <int>             # >= 0; at least one of min/max required
  max_replicas: <int>             # >= 1
  ports: <int>                    # defaults to 8000
  probe: <string>                 # health endpoint path e.g. "/health"
run: |                            # required
  <shell commands>
```

## Key Rules

1. **Name**: must match `[a-zA-Z0-9]+(?:[._-]{1,2}[a-zA-Z0-9]+)*` — start/end with alphanumeric
2. **memory**: must be integer GiB (no floats, no unit suffixes)
3. **cpus**: can be int, float, or numeric string (e.g., 0.5, 4, "2.5")
4. **accelerators**: format is `TYPE:COUNT` (e.g., `H100:8`, `A100:4`, `T4:1`)
5. **Queue label** `kueue.x-k8s.io/queue-name` is always required under `resources.labels`
6. **Serving tasks** must have `num_nodes: 1` (only single-node serving is supported)
7. If the run command contains `vllm.entrypoints.openai.api_server`, the default probe is `/health`

## Multi-Node Environment Variables

For distributed training, these are auto-injected:
- `$NUM_NODES` — total node count
- `$RANK` — node rank (0-indexed)
- `$MASTER_ADDR` — master node IP
- `$NUM_GPUS_PER_NODE` — GPUs per node
- `$LOCAL_ADDR` — local node IP
- `$RDZV_CONF` — rendezvous config for torchrun

## Example: Minimal CPU Job

```yaml
name: hello-world
num_nodes: 1
resources:
  cpus: 1
  memory: 2
  image_id: ubuntu
  labels:
    kueue.x-k8s.io/queue-name: user-queue
run: |
  echo "Hello Konduktor"
```

## Example: Multi-Node Distributed Training

```yaml
name: torch-ddp
num_nodes: 2
resources:
  accelerators: H100:8
  image_id: nvcr.io/nvidia/pytorch:24.10-py3
  cpus: 200
  memory: 1600
  labels:
    kueue.x-k8s.io/queue-name: user-queue
    maxRunDurationSeconds: "900"
run: |
  NCCL_DEBUG=INFO torchrun \
    --nproc_per_node $NUM_GPUS_PER_NODE \
    --rdzv_id=1 --rdzv_endpoint=${MASTER_ADDR}:1234 \
    --rdzv_backend=c10d --nnodes $NUM_NODES \
    --rdzv_conf=$RDZV_CONF \
    --local_addr $LOCAL_ADDR \
    train.py
```

## Example: vLLM Serving with Autoscaling

```yaml
name: llama-serving
resources:
  cpus: 4
  memory: 32
  accelerators: T4:2
  image_id: vllm/vllm-openai:v0.7.1
  labels:
    kueue.x-k8s.io/queue-name: user-queue
serving:
  min_replicas: 1
  max_replicas: 2
  ports: 8000
run: |
  python3 -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Meta-Llama-3.1-8B-Instruct \
    --max-model-len 12288 \
    --tensor-parallel-size 2 \
    --dtype half
```

## Example: Serving with Custom Port and Probe

```yaml
name: my-service
resources:
  cpus: 0.2
  memory: 1
  image_id: ubuntu
  labels:
    kueue.x-k8s.io/queue-name: user-queue
serving:
  min_replicas: 1
  max_replicas: 2
  ports: 9000
  probe: /health
run: |
  python3 -m http.server 9000
```

## Example: Job with File Mounts and Env Vars

```yaml
name: training-job
envs:
  WANDB_API_KEY: "your-key"
  LEARNING_RATE: "3e-4"
workdir: ./my-project
resources:
  cpus: 8
  memory: 64
  accelerators: A100:4
  image_id: nvcr.io/nvidia/pytorch:24.10-py3
  labels:
    kueue.x-k8s.io/queue-name: user-queue
  job_config:
    max_restarts: 2
file_mounts:
  ~/data: ./data
  ~/configs: ./configs
run: |
  pip install -r requirements.txt
  python train.py --lr $LEARNING_RATE
```

## Instructions

1. Ask the user what they want to run if not clear from `$ARGUMENTS`
2. Choose appropriate resource sizes based on the workload:
   - CPU-only tasks: 1-4 CPUs, 2-16 GiB memory
   - Single GPU training: 8-32 CPUs, 32-128 GiB memory
   - Multi-node training: scale CPUs/memory with GPU count
   - Serving: match resources to model size
3. Pick the right GPU type if the user doesn't specify:
   - Small models / inference: T4 or L4
   - Medium training: A100
   - Large-scale training: H100 or H200
4. Use `user-queue` as the default queue name unless told otherwise
5. Always output a complete, valid YAML with comments explaining non-obvious choices
6. Write the YAML file to the user's requested path, or suggest a filename
