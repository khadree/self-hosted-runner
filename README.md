## **Self-Hosted Runner on Kubernetes Documentation**

Comprehensive guide for  self-hosted Kubernetes runner  platform CI/CD pipeline.

## **Architecture Overview**

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Actions                           │
│                                                             │
│  service-repo/.github/workflows/ci-cd.yml                  │
│         │                                                   │
│         │  uses: (reusable workflow)                        │
│         ▼                                                   │
│  devops-platform-ci/.github/workflows/ci.yml               │
│         │                                                   │
│         │  uses: (composite action)                         │
│         ▼                                                   │
│  devops-platform-ci/.github/actions/docker-build-push/     │
└─────────────────────────────┬───────────────────────────────┘
                              │  runs-on: self-hosted (EKS)
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      EKS Cluster                            │
│                                                             │
│  arc-systems namespace                                      │
│  ├── arc-gha-rs-controller (ARC operator)                   │
│  ├── kadiri-rider-runner-listener                           │
│  ├── kadiri-driver-runner-listener                          │
│  └── kadiri-trip-runner-listener                            │
│                                                             │
│  kadiri-runner namespace                                    │
│  └── runner pods (ephemeral, spawned per job)               │
│      ├── container: runner (GitHub Actions runner)          │
│      └── container: dind   (Docker daemon)                  │
└─────────────────────────────┬───────────────────────────────┘
                              │  push image
                              ▼
                      ┌──────────────┐
                      │   AWS ECR    │
                      │  (per svc)   │
                      └──────────────┘

```

## **Self-Hosted Runner on Kubernetes**

Prerequisites

| Tools | Version | Purpose |
| ----------- | ----------- | ---------- |
| kubectl | 1.28+ | Kubernetes CLI |
| helm | 3.0+ | Package manager |
| AWS EKS cluster | 1.28+ | Runner host |
| GitHub PAT | Fine-grained | Runner authentication |

How It Works
The runner infrastructure uses Actions Runner Controller (ARC) — the official GitHub Kubernetes operator.

```
Job queued on GitHub
        │
        ▼
ARC listener pod detects job
        │
        ▼
Spawns ephemeral runner pod (runner + dind containers)
        │
        ▼
Runner registers with GitHub, executes job
        │
        ▼
Pod terminates after job completes

```

**Key components:**

* ARC Controller (arc-systems namespace) — watches for jobs and manages runner lifecycle
* Listener pods (arc-systems namespace) — one per runner scale set, maintains GitHub connection
* Runner pods (kadiri-runner namespace) — ephemeral pods that execute jobs
* DinD sidecar — Docker-in-Docker container that provides Docker daemon inside runner pods



**Installation**

Step 1: Install ARC Controller

```
helm install arc \
  --namespace arc-systems \
  --create-namespace \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller

```
# Verify controller is running
kubectl get pods -n arc-systems | grep controller


```
Step 2: Create GitHub PAT
Go to GitHub → Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens

Required permissions:


Repository permissions:
  ✅ Actions          → Read and Write
  ✅ Administration   → Read and Write
  ✅ Metadata         → Read-only
```

Step 3: Create Kubernetes Secret

```
# Create namespace
kubectl create namespace kadiri-runner

# Label for privileged pods (required for DinD)
kubectl label namespace kadiri-runner \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/warn=privileged \
  pod-security.kubernetes.io/audit=privileged

# Store PAT as secret
kubectl create secret generic github-pat-secret \
  --namespace=kadiri-runner \
  --from-literal=github_token=github_pat_YOUR_TOKEN_HERE
```

Step 4: Deploy Runner Scale Set
Create rider-runner.yml:
```
helm install arc-runner-set \
  --namespace kadiri-runner \
  --values rider-runner.yml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set

```
Step 5: Verify Installation

```

# Controller running
kubectl get pods -n arc-systems | grep controller

# Listener running
kubectl get pods -n arc-systems | grep listener

# Runner set registered
kubectl get autoscalingrunnerset -n kadiri-runner

# Verify on GitHub
# → repo → Settings → Actions → Runners

```

Runner Configuration

| Parameter | Value | Description |
| ----------- | ----------- | ---------- |
| minRunners | 0 | No idle pods — runners only spawn on demand |
| maxRunners | 0 | Maximum concurrent jobs per service |
| DOCKER_HOST | tcp://localhost:2375 | TCP connection to DinD sidecar |
| --tls=false | dind arg | Disables TLS to avoid startup delay |
| privileged: true | dind security | Required for Docker-in-Docker |

Why minRunners: 0?
EKS nodes have a limited number of IP addresses per instance type. With multiple services each having their own runner scale set, keeping minRunners: 0 prevents idle pods from consuming IPs and node resources.
Why DinD over host socket?
EKS nodes use containerd as the runtime — /var/run/docker.sock does not exist on the host. DinD runs a full Docker daemon as a sidecar container, making Docker available to the runner without depending on the host.

Troubleshooting
Listener pod keeps crashing

```
# Catch listener logs before crash
while true; do
  POD=$(kubectl get pods -n arc-systems --no-headers | grep listener | grep -v "Terminating\|Error" | awk '{print $1}')
  [ -n "$POD" ] && kubectl logs -n arc-systems $POD --tail=20 && break
  sleep 0.2
done

```
Common causes:

| Error | Cause | Fix |
| ----------- | ----------- | ---------- |
| Bad credentials | PAT expired or invalid | Regenerate PAT, update secret |
| ephemeralrunnerset not found | Stale listener after reinstall | helm uninstall and reinstall |
| ContainerCreating stuck | Image pull or resource issue | kubectl describe pod for details |


Runner pod crashes immediately



# Check events for failed pods
kubectl get events -n kadiri-runner --sort-by='.lastTimestamp' | tail -20

Common causes:

| Error | Cause | Fix |
| ----------- | ----------- | ---------- |
| FailedCreatePodSandBox | Node IP exhaustion | Reduce maxRunners, add nodes |
| 1/2 NotReady → Error | Runner starts before Docker ready | Wait loop in runner command (already configured) |
| Pods complete in 1-2s | No job assigned, minRunners > 0 | Set minRunners: 0 |\

Helm upgrade conflict

```
# Force Helm to take ownership
helm upgrade arc-runner-set \
  --namespace kadiri-runner \
  --values rider-runner.yml \
  --force \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set

# If still failing, clean reinstall
helm uninstall arc-runner-set -n kadiri-runner
helm install arc-runner-set \
  --namespace kadiri-runner \
  --values rider-runner.yml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
  
```


**Author**: Kadiri George 
**Version**: 1.0.0  
**Last Updated**: May 2026