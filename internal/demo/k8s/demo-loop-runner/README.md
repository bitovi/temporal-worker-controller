# Demo Loop Runner

Three long-running Kubernetes Deployments that drive the Temporal Worker Controller rainbow deployment demo:

1. **`rainbow-release`** — simulates releases by retagging the `latest` ECR image with a new random hex tag and patching the TemporalWorkerDeployment
2. **`rainbow-traffic`** — starts workflows on Temporal to create realistic in-flight traffic across versions
3. **`rainbow-cleanup`** — removes drained Temporal versions and their ECR tags once all their workflows have completed

Scripts are deployed as ConfigMaps and mounted into the pods, so changes to behavior only require a Helm upgrade — no image rebuild.

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│  Deployment: rainbow-release (every ~30s)                  │
│  ConfigMap: rainbow-release-scripts                        │
│    run_release_once.sh                                     │
│      ├─ retag ECR :latest → :<random-hex>                  │
│      └─ kubectl patch TWD image → triggers rollout         │
└────┬───────────────────────┬───────────────────────────────┘
     │                       │
     ▼                       ▼
  K8s API                  AWS ECR

┌────────────────────────────────────────────────────────────┐
│  Deployment: rainbow-traffic (every ~3s)                   │
│  ConfigMap: rainbow-traffic-scripts                        │
│    generate-traffic.sh → temporal workflow start           │
└────┬───────────────────────────────────────────────────────┘
     │
     ▼
  Temporal Cloud

┌────────────────────────────────────────────────────────────┐
│  Deployment: rainbow-cleanup (every ~120s)                 │
│  ConfigMap: rainbow-cleanup-scripts                        │
│    cleanup-drained-versions.sh                             │
│      ├─ delete drained Temporal versions (0 workflows)     │
│      └─ delete matching ECR tag after version removed      │
└────┬───────────────────────┬───────────────────────────────┘
     │                       │
     ▼                       ▼
  Temporal Cloud           AWS ECR
```

## How It Works

### Release

Each iteration:
1. Generates a random 6-character hex tag (e.g. `a3f9c1`)
2. Fetches the manifest for `ECR_REPO:latest` and pushes it as `ECR_REPO:<hex>`
3. Patches the TWD's container image to the new tag
4. The controller detects the change and begins a rainbow rollout

No git clone, no build, no Kaniko. A new ECR tag pointing at the same image is enough to trigger the controller.

### Traffic

Each iteration starts `WORKFLOWS_PER_RUN` workflows against the configured task queue. Workflows are long-running (30s sleep), so there is always live traffic spread across multiple versions during rollouts.

### Cleanup

Each iteration:
1. Describes the Temporal worker deployment to list all versions
2. For each version that is not current/target and has no running workflows:
   - If a K8s Deployment still exists for it, skips (controller manages its lifecycle)
   - If no K8s Deployment exists and 0 running workflows, deletes the Temporal version and its ECR tag
3. Catch-all: terminates any workflows pinned to versions with no remaining K8s Deployment (true orphans)

## Configuration

All values via Helm:

### Image

| Value | Default | Description |
|-------|---------|-------------|
| `image.repository` | `rainbow-release-job` | Base image with tools (no scripts baked in) |
| `image.tag` | `latest` | Image tag |
| `image.pullPolicy` | `Always` | Pull policy |

### Release

| Value | Default | Description |
|-------|---------|-------------|
| `release.intervalSeconds` | `30` | Sleep between releases |
| `release.name` | `helloworld` | TemporalWorkerDeployment name |
| `release.ecrRepo` | `025066239481.dkr.ecr.us-east-2.amazonaws.com/helloworld` | ECR repository URI |
| `release.sourceTag` | `latest` | Tag to retag from |

### Traffic

| Value | Default | Description |
|-------|---------|-------------|
| `traffic.intervalSeconds` | `3` | Sleep between traffic runs |
| `traffic.workflowType` | `HelloWorld` | Workflow type to start |
| `traffic.workflowsPerRun` | `6` | Workflows started per iteration |

### Cleanup

| Value | Default | Description |
|-------|---------|-------------|
| `cleanup.intervalSeconds` | `120` | Sleep between cleanup runs |

### AWS

| Value | Default | Description |
|-------|---------|-------------|
| `aws.roleArn` | — | IAM role ARN for IRSA |
| `aws.region` | `us-east-2` | AWS region |

### Temporal

| Value | Default | Description |
|-------|---------|-------------|
| `temporal.address` | — | Temporal server address |
| `temporal.namespace` | — | Temporal namespace |
| `temporal.taskQueue` | `<ns>/<release.name>` | Task queue |
| `temporal.workerDeployment` | `<ns>/<release.name>` | Worker deployment key |
| `temporal.apiKey.secretName` | `temporal-api-key` | K8s Secret name |
| `temporal.apiKey.secretKey` | `api-key` | Key within Secret |

## Base Image

Built from `internal/demo/Dockerfile.release-job` — Alpine with tools only (no scripts):

- `kubectl`, `temporal` CLI, `aws-cli`, `jq`

Scripts are mounted from ConfigMaps at `/opt/scripts/`.

## Scripts

Live in the chart at `scripts/`:

| Script | Deployment | Purpose |
|--------|-----------|---------|
| `run_release_once.sh` | release | Retags ECR image and patches TWD |
| `generate-traffic.sh` | traffic | Starts workflows against the task queue |
| `cleanup-drained-versions.sh` | cleanup | Deletes drained Temporal versions and ECR tags |

> `build_version_kaniko.sh`, `generate_version_cron.sh`, and `deploy_version_skaffold.sh` are unused legacy scripts kept for reference.

To change script behavior, edit the files and re-deploy the chart. No image rebuild needed.

## Deployment

```bash
skaffold run -p demo-loop-runner,eks-amd64
```

Or deploy just the chart (if base image already exists):

```bash
helm upgrade --install demo-loop-runner internal/demo/k8s/demo-loop-runner \
  --set temporal.address="$TEMPORAL_ADDRESS" \
  --set temporal.namespace="$TEMPORAL_NAMESPACE" \
  --set image.repository=025066239481.dkr.ecr.us-east-2.amazonaws.com/rainbow-release-job \
  --set image.tag=latest \
  --set aws.roleArn=arn:aws:iam::025066239481:role/rainbow-version-generator-role
```

## How Rainbow Deployments Emerge

Because workflows sleep 30s and releases happen every ~30s, there is always version overlap:

1. Version N deploys → workflows start on version N (pinned to it)
2. ~30s later, version N+1 deploys → controller begins ramping traffic
3. Version N's in-flight workflows finish draining
4. Traffic keeps starting new workflows independently (routed to the current version)
5. Cleanup removes version N from Temporal and ECR once it's fully drained
6. Meanwhile version N+2 deploys...

The decoupled traffic ensures continuous workflow pressure independent of the release cadence.
