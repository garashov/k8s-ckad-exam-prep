# CKAD Exam Preparation Notes

Condensed concepts from a Udemy CKAD course, for quick review before the exam.

## Table of Contents
1. [Kubernetes Basic Concepts (Nodes, Cluster, Master, Components)](#1-kubernetes-basic-concepts)
2. [Docker vs containerd (Container Runtimes & CLI Tools)](#2-docker-vs-containerd)
3. [Pods — Basic Concepts](#3-pods--basic-concepts)
4. [Pods — YAML Definition Files](#4-pods--yaml-definition-files)
5. [Replication Controllers & ReplicaSets](#5-replication-controllers--replicasets)
6. [Deployments](#6-deployments)
7. [Namespaces](#7-namespaces)
8. [Services — NodePort](#8-services--nodeport)
9. [Services — ClusterIP](#9-services--clusterip)
10. [Imperative Commands (Exam Tip)](#10-imperative-commands-exam-tip)
11. [kubectl explain & api-resources](#11-kubectl-explain--api-resources)
12. [Docker Images & Dockerfile](#12-docker-images--dockerfile)
13. [Docker Commands, Arguments & Entrypoint](#13-docker-commands-arguments--entrypoint)
14. [Pod Commands & Arguments](#14-pod-commands--arguments)
15. [Environment Variables in Pods](#15-environment-variables-in-pods)
16. [ConfigMaps](#16-configmaps)
17. [Secrets](#17-secrets)
18. [Encrypting Secret Data at Rest (etcd)](#18-encrypting-secret-data-at-rest-etcd)
19. [Docker Security Basics](#19-docker-security-basics)
20. [Kubernetes Security Context](#20-kubernetes-security-context)
21. [Resource Requirements — Requests, Limits & Quotas](#21-resource-requirements--requests-limits--quotas)
22. [Service Accounts](#22-service-accounts)
23. [Taints & Tolerations](#23-taints--tolerations)
24. [Node Selectors](#24-node-selectors)
25. [Node Affinity](#25-node-affinity)
26. [Taints/Tolerations + Node Affinity Combined](#26-taintstolerations--node-affinity-combined)
27. [Multi-Container Pods](#27-multi-container-pods)
28. [Observability — Readiness Probes](#28-observability--readiness-probes)
29. [Observability — Liveness Probes](#29-observability--liveness-probes)
30. [Observability — Logging](#30-observability--logging)
31. [Observability — Monitoring](#31-observability--monitoring)
32. [Labels, Selectors & Annotations](#32-labels-selectors--annotations)
33. [Deployments — Updates, Rollouts & Rollbacks](#33-deployments--updates-rollouts--rollbacks)
34. [Additional Deployment Strategies](#34-additional-deployment-strategies)
35. [Jobs](#35-jobs)
36. [CronJobs](#36-cronjobs)
37. [Network Policies](#37-network-policies)
38. [Ingress](#38-ingress)
39. [Docker Storage: Layers, Volumes & Drivers](#39-docker-storage-layers-volumes--drivers)
40. [Kubernetes Volumes](#40-kubernetes-volumes)
41. [Persistent Volumes](#41-persistent-volumes)
42. [Persistent Volume Claims](#42-persistent-volume-claims)
43. [Storage Classes](#43-storage-classes)
44. [StatefulSets — Why They Exist](#44-statefulsets--why-they-exist)
45. [StatefulSets — Creating One](#45-statefulsets--creating-one)
46. [Headless Services](#46-headless-services)
47. [Storage in StatefulSets — Volume Claim Templates](#47-storage-in-statefulsets--volume-claim-templates)
48. [Security Primitives — Overview](#48-security-primitives--overview)
49. [Authentication in Kubernetes](#49-authentication-in-kubernetes)
50. [KubeConfig](#50-kubeconfig)
51. [API Groups](#51-api-groups)
52. [Authorization — Overview](#52-authorization--overview)
53. [Role-Based Access Control (RBAC)](#53-role-based-access-control-rbac)
54. [ClusterRoles & ClusterRoleBindings](#54-clusterroles--clusterrolebindings)
55. [Admission Controllers](#55-admission-controllers)
56. [Admission Webhooks (Mutating & Validating)](#56-admission-webhooks-mutating--validating)
57. [API Versions](#57-api-versions)
58. [API Deprecation Policy](#58-api-deprecation-policy)
59. [Custom Resource Definitions (CRDs)](#59-custom-resource-definitions-crds)
60. [Developing Custom Controllers](#60-developing-custom-controllers)
61. [Operators](#61-operators)
62. [Helm — Why It Exists](#62-helm--why-it-exists)
63. [Installing Helm](#63-installing-helm)
64. [Helm Concepts & Commands](#64-helm-concepts--commands)
65. [Kustomize — Why It Exists](#65-kustomize--why-it-exists)
66. [Installing Kustomize](#66-installing-kustomize)
67. [The kustomization.yaml File](#67-the-kustomizationyaml-file)
68. [Kustomize with Multiple Directories](#68-kustomize-with-multiple-directories)
69. [Kustomize Common Transformations](#69-kustomize-common-transformations)
70. [Kustomize Image Transformer](#70-kustomize-image-transformer)
71. [Kustomize Patches](#71-kustomize-patches)
72. [Kustomize Overlays — Full Implementation](#72-kustomize-overlays--full-implementation)
73. [Kustomize Components](#73-kustomize-components)

---

## 1. Kubernetes Basic Concepts

**Node**
- A physical or virtual machine with Kubernetes installed.
- A *worker* machine where containers are actually launched.
- Formerly called a **minion**.

**Cluster**
- A set of nodes grouped together.
- Provides fault tolerance (if one node fails, app stays accessible on others) and load sharing.

**Master**
- A node configured to manage the cluster.
- Watches over worker nodes and orchestrates containers across them.

### Core Components (installed with Kubernetes)

| Component | Role |
|---|---|
| **kube-apiserver** | Frontend for Kubernetes; all interactions (CLI, UI, tools) go through it |
| **etcd** | Distributed, reliable key-value store holding all cluster data; also handles locking to avoid conflicts between multiple masters |
| **kubelet** | Agent on each worker node; ensures containers are running as expected |
| **Container runtime** | Software that runs containers (e.g. Docker, rkt, CRI-O) |
| **Controller** | "Brain" of orchestration — detects nodes/containers/endpoints going down and decides on remediation |
| **Scheduler** | Distributes/assigns newly created containers to nodes |

### Master vs Worker Node — Component Distribution

```mermaid
flowchart TB
    subgraph Master Node
        A[kube-apiserver]
        B[etcd]
        C[Controller Manager]
        D[Scheduler]
    end
    subgraph Worker Node
        E[kubelet]
        F[Container Runtime<br/>e.g. Docker]
    end
    A <-->|health info & instructions| E
    E --> F
```

- **Master** = has the `kube-apiserver` (this is what defines it as master), plus etcd, controller manager, scheduler.
- **Worker/Minion** = has `kubelet`, which talks to the master (reports health, executes actions) + container runtime to actually run containers.

### kubectl (Kube Control CLI)
Used to deploy/manage applications and inspect the cluster.

| Command | Purpose |
|---|---|
| `kubectl run` | Deploy an application on the cluster |
| `kubectl cluster-info` | View cluster information |
| `kubectl get nodes` | List all nodes in the cluster |

---

## 2. Docker vs containerd

### History / Timeline

```mermaid
flowchart LR
    A[Docker only] --> B[Kubernetes built to<br/>orchestrate Docker specifically]
    B --> C[Other runtimes want in<br/>→ CRI introduced]
    C --> D[Dockershim added<br/>as a temporary hack]
    D --> E[containerd extracted<br/>as standalone CRI runtime]
    E --> F[K8s v1.24: Dockershim removed<br/>Docker no longer supported runtime]
```

- **CRI (Container Runtime Interface)**: standard interface letting any compliant runtime plug into Kubernetes.
- **OCI (Open Container Initiative)**: defines the standards CRI relies on:
  - **Image spec** – how an image should be built.
  - **Runtime spec** – how a container runtime should behave.
- Docker predates CRI, so it never natively implemented it → Kubernetes used **Dockershim** as a bridge.
- **containerd** = the container-runtime piece inside Docker (daemon that manages `runc`), spun out as its own CRI-compliant, CNCF-graduated project. Can be installed independently of Docker.
- **Docker images still work** post-Dockershim removal, because they follow the OCI image spec — only the *runtime* (Docker Engine) was dropped, not image compatibility.

### CLI Tools Comparison

| Tool | From | Works with | Purpose | Production use? |
|---|---|---|---|---|
| `docker` | Docker | Docker Engine | Full-featured CLI (build, run, volumes, network, security) | ✅ (when Docker present) |
| `ctr` | containerd community | containerd only | Debugging containerd; very limited features | ❌ Debugging only |
| `nerdctl` | containerd community | containerd only | Docker-like CLI for containerd; general purpose, supports more features than Docker (lazy pulling, encrypted images, P2P distribution, image signing, namespaces) | ✅ Recommended replacement for `docker` |
| `crictl` | Kubernetes community | Any CRI-compatible runtime (containerd, CRI-O, etc.) | Inspect/debug containers & **pods** from Kubernetes' perspective | ❌ Debugging only |

### Key Command Equivalents

| Action | Docker | nerdctl | crictl |
|---|---|---|---|
| Run container | `docker run` | `nerdctl run` | ⚠️ possible but not recommended |
| List containers | `docker ps` | `nerdctl ps` | `crictl ps` |
| Pull image | `docker pull` | `nerdctl pull` | `crictl pull` (via `ctr images pull` too) |
| Exec into container | `docker exec -it <id> <cmd>` | `nerdctl exec -it` | `crictl exec -i -t <id> <cmd>` |
| View logs | `docker logs` | `nerdctl logs` | `crictl logs` |
| List pods | N/A (Docker unaware of pods) | N/A | `crictl pods` ✅ unique |

> ⚠️ **Don't create containers with `crictl`/`ctr` in a running cluster** — kubelet doesn't know about them and will delete them, since they're outside its managed state.

### Endpoint Resolution (crictl)
Default connection attempt order: **dockershim → containerd → CRI-O → docker.sock**

Override with:
- `crictl --runtime-endpoint <endpoint>`, or
- Environment variable `CONTAINER_RUNTIME_ENDPOINT`

### Practical Takeaway
- Old labs/docs → `docker` commands.
- Modern clusters (containerd-based) → use `crictl` for troubleshooting/debugging on nodes, `nerdctl` if you need a general-purpose Docker-like CLI.

> 📌 **Note: "Docker deprecation" ≠ Docker disappearing.** Only Docker-*as-Kubernetes-runtime* was deprecated (K8s no longer needs Docker's CLI/API/build tools since containerd handles the CRI side). Docker itself is still widely used for local dev/builds. Course examples may still use `docker` commands for teaching purposes — if you only have containerd, substitute `nerdctl` in place of `docker` in most cases.

---

## 3. Pods — Basic Concepts

- Kubernetes does **not** deploy containers directly on worker nodes — containers are encapsulated inside a **Pod**.
- A **Pod** = smallest deployable object in Kubernetes = (usually) a single instance of an application.

### Pods & Scaling

- Relationship between pods and containers is typically **1:1**.
- To scale **up**: create **new pods** (not new containers inside an existing pod).
- To scale **down**: delete existing pods.
- If a node runs out of capacity, add a **new node** and schedule additional pods there.

```mermaid
flowchart TB
    subgraph Node1[Node]
        P1[Pod: App Container]
        P2[Pod: App Container]
    end
    subgraph Node2[New Node - added when capacity runs out]
        P3[Pod: App Container]
    end
```

### Multi-Container Pods

- A pod *can* contain multiple containers, but usually **not multiple copies of the same container** (that's what extra pods are for).
- Valid use case: a **helper/sidecar container** supporting the main app (e.g. processing uploaded files, fetching data).

Containers in the same pod share:
| Shared resource | Detail |
|---|---|
| **Network namespace** | Can talk to each other via `localhost` |
| **Storage/volumes** | Can share the same volume space |
| **Lifecycle ("fate")** | Created together, destroyed together |

- Kubernetes automates what you'd otherwise do manually with plain Docker: linking containers, custom networks, shared volumes, and monitoring/restarting dependent containers.
- ⚠️ **Multi-container pods are a rare use case** — course (and most real-world basic setups) sticks to **single container per pod**.

### Deploying & Inspecting Pods

| Command | Purpose |
|---|---|
| `kubectl run <name> --image=<image>` | Creates a pod and deploys a container from the given image (pulled from Docker Hub by default, or a private repo if configured) |
| `kubectl get pods` | Lists pods and their status (e.g. `ContainerCreating` → `Running`) |

- At this stage (just a pod, no Service yet), the app is only accessible **internally from the node** — external access requires Services/networking (covered later).

---

## 4. Pods — YAML Definition Files

Every Kubernetes definition file has **4 required top-level fields**:

| Field | Type | Purpose |
|---|---|---|
| `apiVersion` | string | API version used to create the object (e.g. `v1` for pods; others: `apps/v1`, `extensions/v1beta1`) |
| `kind` | string | Type of object (`Pod`, `ReplicaSet`, `Deployment`, `Service`, ...) |
| `metadata` | dictionary | Data *about* the object: `name`, `labels` (only fields Kubernetes expects — can't add arbitrary keys here) |
| `spec` | dictionary | Object-specific configuration (structure differs per `kind` — check docs) |

### YAML Structure Rules (as applied to K8s)
- `metadata.name` → string; `metadata.labels` → a nested dictionary of **arbitrary** key-value pairs (unlike `metadata` itself).
- Siblings (e.g. `name` and `labels`) must have **equal indentation**, and **more indentation than their parent** (`metadata`).
- Labels are useful for grouping/filtering objects later (e.g. `app: front-end`, `app: back-end`, `app: database`) once you have many pods.

### Pod Spec Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    type: front-end
    app: myapp
spec:
  containers:
    - name: nginx-container
      image: nginx
      ports:
        - containerPort: 8080
```

- `spec.containers` is a **list** (pods can hold multiple containers) — each `-` denotes a list item.
- Each list item is a dictionary with (at least) `name` and `image`.
- `ports` (optional) declares the port(s) the container listens on — informational/documentation purposes; it doesn't by itself expose the port outside the pod (that's what a Service is for).

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f pod-definition.yaml` | Create object(s) from a YAML file |
| `kubectl get pods` | List pods |
| `kubectl get pods -o wide` | List pods with extra details (Node, IP, etc.) |
| `kubectl describe pod <name>` | Detailed info: creation time, labels, containers, associated events |
| `kubectl delete deployment <name>` | Remove a deployment (e.g. cleanup before creating a fresh pod) |

> 💡 **Editor tip**: An IDE with YAML support (e.g. PyCharm, VS Code) shows the document as a tree structure, which helps confirm indentation/hierarchy is correct — useful for catching sibling vs. child mistakes (e.g. `name`/`labels` both under `metadata`). Multiple items under `containers:` show as "item 1 of N", "item 2 of N", confirming it's parsed as a list.

### ✏️ Editing Existing Pods (exam tip)

- **If given a pod definition file**: edit the file, delete the old pod, recreate it (`kubectl delete pod <name>` → `kubectl create -f <file>`).
- **If not given a file**, extract it first:
  ```bash
  kubectl get pod <pod-name> -o yaml > pod-definition.yaml
  ```
  Then edit → delete → recreate.
- **`kubectl edit pod <pod-name>`** opens the live definition in an editor and applies changes directly — but **only these fields are editable in-place**:
  - `spec.containers[*].image`
  - `spec.initContainers[*].image`
  - `spec.activeDeadlineSeconds`
  - `spec.tolerations`
  - `spec.terminationGracePeriodSeconds`
- Anything else (e.g. changing the container's `name`, adding a container, changing ports) → **must delete & recreate** the pod, since pods are largely immutable.

**What actually happens if you try to `kubectl edit` a non-editable field:**
1. `kubectl edit pod <name>` opens the spec in vi.
2. You edit a non-editable field (e.g. env vars, resources, service account) and save → **save is denied**.
3. Kubernetes still writes your edited version to a **temporary file** (e.g. `/tmp/kubectl-edit-ccvrq.yaml`) — the path is shown in the error message.
4. Delete the running pod: `kubectl delete pod <name>`
5. Create a new one from that temp file: `kubectl create -f /tmp/kubectl-edit-ccvrq.yaml`

> Both this "edit → denied → use temp file" flow and the manual "get -o yaml → edit → delete → recreate" flow achieve the same result — use whichever's more convenient.

**One-step shortcut**: `kubectl replace --force -f <file>` deletes the pod and recreates it from the file in a single command.
- `kubectl replace` has **no `--now` flag** (that one belongs to `kubectl delete`). To shorten the wait, use `--grace-period=1` (what `--now` means for `delete`). `--grace-period=0` is only allowed together with `--force`, and skips the graceful shutdown, so keep it for labs.
- Or do it in two steps: `kubectl delete pod <name> --now`, then `kubectl create -f <file>`.

### ✏️ Editing Deployments (much easier!)
- A **Deployment** owns a pod *template*, so editing **any** field of the pod spec is allowed.
- `kubectl edit deployment <name>` — the Deployment controller automatically deletes the old pod(s) and creates new ones matching the updated template.
- No manual delete/recreate dance needed — this is one advantage of managing pods via Deployments rather than bare pods.

---

## 5. Replication Controllers & ReplicaSets

### Why replication?
- **High availability**: if a pod crashes, a replacement is automatically created.
- **Load sharing**: multiple pods share user load; can scale across multiple nodes.
- Works even for a **single desired replica** — it still auto-recreates a failed pod.

### ReplicationController (RC) vs ReplicaSet (RS)

| | ReplicationController | ReplicaSet |
|---|---|---|
| Status | Older, legacy | Newer, **recommended** |
| `apiVersion` | `v1` | `apps/v1` |
| `selector` required? | No (defaults to pod template's labels if omitted) | **Yes** — must be explicitly defined (`matchLabels`) |
| Can manage pre-existing pods (not created by it) | Limited | Yes, via label selector matching |
| Selector matching options | Basic | More powerful (supports `matchExpressions`, etc.) |

> ⚠️ Using `v1` instead of `apps/v1` for a ReplicaSet gives: `no matches for kind "ReplicaSet"`.

### Definition File Structure

Both RC and RS nest a **pod template** inside `spec`. Structure = parent object wrapping a pod definition:

#### ReplicationController example

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: myapp-rc
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  template:
    # All Pod's metadata and spec go here
    metadata:
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
        - name: nginx-container
          image: nginx
```

#### ReplicaSet example

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myapp-replicaset
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      type: front-end
  template:
    # All Pod's metadata and spec go here
    metadata:
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
        - name: nginx-container
          image: nginx
```

### Side-by-side diff

| | ReplicationController | ReplicaSet |
|---|---|---|
| `apiVersion` | `v1` | `apps/v1` |
| `kind` | `ReplicationController` | `ReplicaSet` |
| `spec.replicas` | ✅ | ✅ |
| `spec.selector` | ❌ not required (defaults to matching `template.metadata.labels`) | ✅ **required**, written as `matchLabels` |
| `spec.template` | ✅ | ✅ |

The only structural differences are: **`apiVersion`**, **`kind`**, and the **mandatory `selector`** block in ReplicaSet. Everything else (`metadata`, `spec.replicas`, `spec.template`) is written identically.

- `spec.template` = pod definition **minus** its own `apiVersion`/`kind` (those two lines are dropped; everything else nests under `template`).
- `spec.replicas` and `spec.template` (and `spec.selector` for RS) are **siblings** — same indentation level under `spec`.
- `selector.matchLabels` **must match** the labels in `template.metadata.labels` (and/or on any existing pods you want the RS to adopt).

### Labels & Selectors — Why They Matter
- ReplicaSet is a **monitoring process**: it watches for pods matching its selector and ensures the desired count is met.
- It can **adopt pre-existing pods** that match the selector (won't create duplicates if enough already exist) — but the `template` is still required, since it's needed if a replacement pod must be created later.

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f rc-definition.yaml` | Create RC or RS from file |
| `kubectl get replicationcontroller` | List RCs |
| `kubectl get replicaset` (or `rs`) | List RSs |
| `kubectl get pods` | Pods created show a name prefixed by the RC/RS name |
| `kubectl delete replicaset <name>` | Delete RS (also deletes its pods) |
| `kubectl replace -f <file>` | Replace/update object from file |
| `kubectl apply -f <file>` | Apply updated definition file (e.g. after editing `replicas` count) |
| `kubectl scale --replicas=6 -f <file>` | Scale via CLI using file reference |
| `kubectl scale --replicas=6 replicaset <name>` | Scale via CLI using type/name (doesn't update the YAML file) |

> 📌 Scaling via `kubectl scale` does **not** update the replica count inside the definition file — the file and live cluster state can drift out of sync.

---

## 6. Deployments

### Kubernetes Object Hierarchy

```mermaid
flowchart TB
    D[Deployment] --> RS[ReplicaSet]
    RS --> P1[Pod]
    RS --> P2[Pod]
    RS --> P3[Pod]
```

- **Pod** → single instance of an application.
- **ReplicaSet** → ensures N pods are running.
- **Deployment** → sits above ReplicaSet; provides production-grade capabilities:
  - **Rolling updates** — upgrade instances one at a time (not all at once), avoiding user impact.
  - **Rollback** — undo a problematic update.
  - **Pause & Resume** — batch multiple changes (e.g. image upgrade + scaling + resource limits) and apply them together as one rollout instead of one-by-one.

### Definition File

Nearly identical to a ReplicaSet definition — only `kind` differs:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: myapp
    type: front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      type: front-end
  template:
    metadata:
      labels:
        app: myapp
        type: front-end
    spec:
      containers:
        - name: nginx-container
          image: nginx
```

### What Happens on Creation
`kubectl create -f deployment-definition.yaml` →
1. Creates a **Deployment**
2. Which automatically creates a **ReplicaSet** (named after the deployment)
3. Which automatically creates **Pods** (named after the deployment + replica set)

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f deployment-definition.yaml` | Create a deployment |
| `kubectl get deployments` | List deployments |
| `kubectl get replicaset` | See the auto-created ReplicaSet |
| `kubectl get pods` | See the auto-created Pods |
| `kubectl get all` | See all created objects (Deployment → ReplicaSet → Pods) at once |

> At this stage, Deployment behaves just like a ReplicaSet — the real value (rolling updates, rollback, pause/resume) is covered in [Section 33](#33-deployments--updates-rollouts--rollbacks).

---

## 7. Namespaces

**Analogy**: Two people named "Mark" in different houses (Smiths, Williams) go by first name *within* their house, but need the full name (Mark Smith) when referenced from outside or across houses. Houses = namespaces; each has its own rules and resources.

### Default Namespaces (auto-created by Kubernetes)

| Namespace | Purpose |
|---|---|
| `default` | Where your objects go if you don't specify a namespace |
| `kube-system` | Internal Kubernetes pods/services (networking, DNS, etc.) — isolated to avoid accidental changes |
| `kube-public` | Resources meant to be accessible to **all** users across all namespaces |

### Why Use Namespaces
- Isolate resources between environments (e.g. `dev` vs `prod`) on the **same cluster**.
- Prevent accidental cross-environment changes.
- Apply namespace-specific **policies** and **resource quotas** (limit CPU/memory/pod count per namespace).

### Cross-Namespace Communication (DNS)

- Within the **same** namespace: reference a service simply by its name → `db-service`
- Across namespaces: `<service-name>.<namespace>.svc.cluster.local`
  - e.g. `db-service.dev.svc.cluster.local`

```mermaid
flowchart LR
    A["db-service<br/>(subdomain: svc)"] --> B[".dev<br/>(namespace)"]
    B --> C[".svc.cluster.local<br/>(default cluster domain)"]
```
Breakdown: `<service>.<namespace>.svc.cluster.local` — `cluster.local` = default cluster domain, `svc` = subdomain for services.

### Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | Lists pods in `default` namespace only |
| `kubectl get pods --namespace=kube-system` | List pods in a specific namespace |
| `kubectl create -f pod-definition.yaml --namespace=dev` | Create a pod in a specific namespace (CLI override) |
| `kubectl create namespace dev` | Create a namespace directly via CLI |
| `kubectl get pods --all-namespaces` (or `-A`) | List pods across **all** namespaces |
| `kubectl config current-context` | Show which context is currently active |
| `kubectl config set-context --current --namespace=dev` | Same as above, using `--current` instead of naming the context explicitly |
| `kubectl config set-context --current -n dev` | Same as above, using the short flag `-n` (note: no `=` with short flags) |
| `kubectl config set-context $(kubectl config current-context) --namespace=dev` | Permanently switch the **current context** to a namespace (no need to pass `--namespace` each time) |
| `kubectl config get-contexts` | List all contexts and see which one is currently active |

To permanently bind a pod to a namespace in its YAML (instead of passing `--namespace` every time):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  namespace: dev
  labels:
    app: myapp
spec:
  containers:
    - name: nginx-container
      image: nginx
```

### Creating a Namespace via Definition File

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```
`kubectl create -f namespace-dev.yaml`

### Resource Quotas (limit usage per namespace)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 5Gi
    limits.cpu: "10"
    limits.memory: 10Gi
```

> 📌 Contexts (used to manage multiple clusters/environments from one `kubectl` setup) are a related but separate topic — covered elsewhere.

---

## 8. Services — NodePort

### Purpose
A **Service** enables communication between pods, and between pods and the outside world (loose coupling between microservices). It's a Kubernetes object like Pods/ReplicaSets/Deployments.

### The Networking Problem
- Each **node** has its own IP (e.g. `192.168.1.2`), on the same network as your laptop.
- Each **pod** has an IP in a separate internal pod network (e.g. `10.244.0.2`) — **not directly reachable** from outside the cluster/node.
- SSH-ing into the node and curling the pod IP works, but isn't practical for external users.
- **Solution**: a **Service** sits in the middle and forwards traffic from an externally-reachable node port → to the pod.

### Service Types

| Type | Behavior |
|---|---|
| **NodePort** | Exposes the service on a static port on every node's IP; external traffic → node port → service → pod |
| **ClusterIP** | Creates a virtual internal IP for service-to-service communication (e.g. front-end → back-end) — default type |
| **LoadBalancer** | Provisions an external load balancer (on supported cloud providers) — e.g. to distribute traffic across front-end web servers |

### NodePort — Three Ports Involved

```mermaid
flowchart LR
    U[External User] -->|NodePort<br/>30000-32767| S[Service<br/>ClusterIP + port]
    S -->|targetPort| P[Pod<br/>e.g. port 80]
```

| Port | Meaning | Constraint |
|---|---|---|
| `targetPort` | Port the app/container listens on inside the pod | Defaults to `port` if omitted |
| `port` | Port on the Service itself (its virtual IP) | **Only mandatory field** |
| `nodePort` | Port exposed on the node's IP for external access | Valid range: **30000–32767**; auto-assigned from that range if omitted |

### Definition File

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008    # Range 30000-32767
  selector:
    # Put metadata.labels of Pod here
    app: myapp
    type: front-end
```

- `spec.ports` is a **list** (a service can expose multiple port mappings).
- `spec.selector` links the service to pod(s) — must **match the labels** on the target pod(s) (same labels/selector mechanism as ReplicaSets/Deployments). Without this, the Service has no way to know which pods to forward to.

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f service-definition.yaml` | Create the service |
| `kubectl get services` (or `svc`) | List services, their ClusterIP, and mapped ports |
| `curl http://<node-ip>:<nodePort>` | Access the app externally |

### Multi-Pod & Multi-Node Behavior (automatic — no extra config needed)

- **Multiple pods, same node**: if several pods share the label matched by the selector, the Service automatically load-balances across all of them using a **random algorithm** (built-in load balancing).
- **Multiple pods across multiple nodes**: Kubernetes automatically maps the **same nodePort** on **every node** in the cluster — so the app is reachable via *any* node's IP + that port, regardless of which node actually hosts the pod.
- Service endpoints update automatically as pods are added/removed (no manual reconfiguration needed).

---

## 9. Services — ClusterIP

### The Problem
A full-stack app typically has multiple tiers: front-end, back-end, cache (Redis), database (MySQL). These tiers need to talk to each other, but:
- Pod IPs are **ephemeral** — pods die/restart, IPs change constantly.
- With multiple pods per tier, **which one** should another pod connect to, and who decides?

### The Solution: ClusterIP
A **ClusterIP** service groups a set of pods (e.g. all backend pods) and exposes **one stable internal IP + DNS name** as the single access point. Requests to the service are forwarded to one of the grouped pods (**randomly**).

```mermaid
flowchart LR
    FE1[Front-end Pod] --> SVC1[backend service<br/>ClusterIP]
    SVC1 --> BE1[Backend Pod 1]
    SVC1 --> BE2[Backend Pod 2]
    SVC1 --> BE3[Backend Pod 3]
    BE1 --> SVC2[redis service<br/>ClusterIP]
    BE2 --> SVC2
    SVC2 --> R1[Redis Pod 1]
    SVC2 --> R2[Redis Pod 2]
```

- Enables clean microservices architecture: each tier can scale, move, or be replaced without breaking communication — other pods only ever talk to the **service name**, never pod IPs directly.
- **ClusterIP is the default service type** — if `type` is omitted, it defaults to ClusterIP.

### Definition File

```yaml
apiVersion: v1
kind: Service
metadata:
  name: back-end
spec:
  type: ClusterIP     # default type, can be omitted
  ports:
    - targetPort: 80
      port: 80
  selector:
    # Put metadata.labels of Pod here
    app: myapp
    type: back-end
```

- `targetPort` = port the backend pods expose; `port` = port on the service itself.
- `selector` links the service to pods, same pattern as NodePort — copy the labels from the target pod definition.

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f service-definition.yaml` | Create the service |
| `kubectl get services` (or `svc`) | Check status, ClusterIP, ports |

- Other pods reach it via the **service name** (DNS) or its **ClusterIP** — never via individual pod IPs.

---

## 10. Imperative Commands (Exam Tip)

Declarative (YAML files) is the standard approach, but **imperative commands save major time** on the exam — both for quick one-off tasks and for generating a YAML template to then edit.

### Key Flags

| Flag | Purpose |
|---|---|
| `--dry-run=client` | Doesn't actually create the resource — just validates the command |
| `-o yaml` | Outputs the resource definition as YAML instead of creating it |
| Combined + `>` redirect | Generates a YAML file to edit, instead of writing one from scratch |

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > nginx-pod.yaml
```

### Pod

| Task | Command |
|---|---|
| Create an nginx pod | `kubectl run nginx --image=nginx` |
| Generate pod YAML only (no creation) | `kubectl run nginx --image=nginx --dry-run=client -o yaml` |

### Deployment

| Task | Command |
|---|---|
| Create a deployment | `kubectl create deployment nginx --image=nginx` |
| Generate deployment YAML only | `kubectl create deployment nginx --image=nginx --dry-run=client -o yaml` |
| Create with 4 replicas directly | `kubectl create deployment nginx --image=nginx --replicas=4` |
| Scale an existing deployment | `kubectl scale deployment nginx --replicas=4` |
| Generate YAML to file, then edit before creating | `kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml` |

### Service

**ClusterIP** — expose pod `redis` on port 6379 as `redis-service`:
```bash
kubectl expose pod redis --port=6379 --name redis-service --dry-run=client -o yaml
```
- ✅ Automatically uses the **pod's actual labels** as selectors.

Alternative:
```bash
kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml
```
- ⚠️ Does **not** use the pod's labels — assumes selector `app=redis` and you **cannot pass in custom selectors** via CLI. Only safe if your pod's label happens to match; otherwise generate the file and edit the selector manually.

**NodePort** — expose pod `nginx` port 80 as `nginx-service`, nodePort 30080:
```bash
kubectl expose pod nginx --port=80 --name nginx-service --type=NodePort --dry-run=client -o yaml
```
- ✅ Uses pod's labels as selectors, but ⚠️ **cannot specify the nodePort** via this command — must generate the file and manually add `nodePort: 30080` before creating.

Alternative:
```bash
kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml
```
- ✅ Can specify nodePort, but ⚠️ does **not** use the pod's labels as selectors.

> 💡 **Recommendation**: prefer `kubectl expose` (keeps correct selectors). If you need a specific `nodePort`, generate the YAML with `expose` + `--dry-run=client -o yaml`, then manually add the `nodePort` field before applying.

### Output Formatting (`-o`)

```
kubectl [command] [TYPE] [NAME] -o <output_format>
```

| Format | Result |
|---|---|
| `-o json` | Full resource as JSON |
| `-o yaml` | Full resource as YAML |
| `-o name` | Just the resource name |
| `-o wide` | Plain-text table + extra columns (e.g. IP, Node) |

```bash
kubectl get pods -o wide
# NAME      READY   STATUS    RESTARTS   AGE     IP          NODE     ...
```

> Combine with `--dry-run=client` to preview a resource's YAML/JSON without creating it (see examples above).

---

## 11. kubectl explain & api-resources ⭐

Useful for exploring resources and fields **without leaving the terminal / docs**.

| Command | Purpose |
|---|---|
| `kubectl api-resources` | List **all** resource types: their name, short name, API group/version, whether namespaced. Great when you forget a resource's exact name, short name, or correct casing |
| `kubectl explain pod` | Shows **top-level** fields of a resource (`apiVersion`, `kind`, `metadata`, `spec`, `status`) with type + description |
| `kubectl explain pod.spec` | Drills into a specific field's **subfields** (still only one level deep at a time) |
| `kubectl explain pod --recursive` | Outputs the **entire nested field structure** at once — the fastest way to see everything available for a YAML file |

> 💡 Use `api-resources` to find the resource name → `explain <resource> --recursive` to see the full field tree → build your YAML confidently without needing the docs website.

---

## 12. Docker Images & Dockerfile

### Why Build Your Own Image
- No suitable image exists on Docker Hub for what you need, or
- You want to Dockerize your own application for easier shipping/deployment.

### Workflow

```mermaid
flowchart LR
    A[Write Dockerfile] --> B["docker build -t &lt;tag&gt; ."]
    B --> C[Image created locally]
    C --> D["docker push &lt;account&gt;/&lt;image&gt;"]
    D --> E[Image on Docker Hub]
```

### Dockerfile Format
Instruction (CAPS) + argument, one per line:

```dockerfile
FROM Ubuntu

RUN apt-get update
RUN apt-get install python

RUN pip install flask
RUN pip install flask-mysql

COPY . /opt/source-code

ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run
```

| Instruction | Purpose |
|---|---|
| `FROM` | **Required as the first line** — defines the base image/OS (every image must be based on another image, ultimately an OS) |
| `RUN` | Executes a command while building the image (e.g. install packages) |
| `COPY` | Copies files from local system into the image |
| `ENTRYPOINT` | Command executed when a container is run from this image |

### Layered Architecture
- Each instruction/line creates a **new layer**, storing only the **diff** from the previous layer.
- Layers are **cached** by Docker:
  - If a build step fails, fixing it and rebuilding **reuses cached layers** up to that point instead of starting over.
  - If you add new instructions, only layers **from that point onward** need rebuilding — faster iteration, especially when just updating app source code (put frequently-changing steps, like `COPY` of source code, later in the file).
- `docker history <image>` shows each layer and its size contribution.

### Commands

| Command | Purpose |
|---|---|
| `docker build -t <account>/<image-name> .` | Build image from Dockerfile in current directory |
| `docker push <account>/<image-name>` | Publish image to Docker Hub |
| `docker history <image-name>` | Show layers and their sizes |

### Running Containers — Common `docker run` Options

| Command | Purpose |
|---|---|
| `docker run <image>` | Run a container from an image |
| `docker run -d <image>` | Run in **detached** mode (background) |
| `docker run --name <container-name> <image>` | Give the container a custom name |
| `docker run -p <host-port>:<container-port> <image>` | **Port mapping** — e.g. `-p 8080:80` maps host port 8080 → container port 80 |
| `docker run -v <host-path>:<container-path> <image>` | **Volume mapping** — mount a host directory into the container |
| `docker run -e <VAR_NAME>=<value> <image>` | Set an **environment variable** inside the container |
| `docker run -it <image> <command>` | **Interactive** mode with a **terminal** attached (e.g. to get a shell: `docker run -it ubuntu bash`) |
| `docker run --rm <image>` | Automatically **remove** the container once it exits |
| `docker run --network <network-name> <image>` | Attach to a specific Docker network |

**Combined example:**
```bash
docker run -d --name myapp -p 8080:80 -v /host/data:/app/data -e APP_COLOR=blue myimage
```
Runs `myimage` in the background, named `myapp`, mapping host port 8080 to container port 80, mounting `/host/data` into `/app/data`, and setting `APP_COLOR=blue`.

### Checking the Base OS Distro of an Image

`docker inspect <image>` shows `"Os": "linux"` — this only confirms the OS **family** (Linux vs Windows), **not** the specific distro (Debian, Alpine, Ubuntu, etc.).

To find the actual base distro, run a throwaway container and check `/etc/os-release`:
```bash
docker run --rm webapp-color cat /etc/os-release
```
- `--rm` auto-removes the container once the command finishes.
- Output reveals the real distro, e.g. `Debian GNU/Linux` or `Alpine Linux`.

> 💡 Image tag variants matter: `python:3.14` (full Debian-based) and `python:3.14-slim` (same Debian base, fewer packages, smaller) are both Debian — only a tag like `python:3.14-alpine` actually switches the base OS to **Alpine** (different libc: `musl` vs `glibc`, which can affect package compatibility).

> 📌 Almost anything can be containerized — not just servers/databases, but dev tools, browsers, utilities, even desktop apps.

---

## 13. Docker Commands, Arguments & Entrypoint

> Not strictly in the CKAD curriculum, but foundational for understanding Pod `command`/`args` (next section).

### Why Containers Exit
- Containers are **not** VMs — they don't host a full OS, they run **one process/task**.
- A container's lifetime = its main process's lifetime. When that process ends (or crashes), the container exits.
- `docker run ubuntu` exits almost immediately because the Ubuntu image's default command is `bash` — a shell that needs a terminal; with no terminal attached, it exits instantly → container exits too.

### CMD vs ENTRYPOINT

| Instruction | Role | Behavior when you pass args to `docker run` |
|---|---|---|
| `CMD` | Default command **and/or default args** | Fully **replaced** by whatever you pass on the command line |
| `ENTRYPOINT` | The fixed **executable** to run | Whatever you pass gets **appended** to it |

```dockerfile
# CMD only
FROM ubuntu
CMD ["sleep", "5"]
```
`docker run ubuntu-sleeper 10` → runs `sleep 10` (CMD fully overridden)

```dockerfile
# ENTRYPOINT only
FROM ubuntu
ENTRYPOINT ["sleep"]
```
`docker run ubuntu-sleeper 10` → runs `sleep 10` (10 appended to entrypoint)
`docker run ubuntu-sleeper` (no args) → runs just `sleep` → **error: operand missing**

```dockerfile
# ENTRYPOINT + CMD combined (best of both — default value with override capability)
FROM ubuntu
ENTRYPOINT ["sleep"]
CMD ["5"]
```
- No args passed → `CMD` value used as default arg → `sleep 5`
- Args passed (`docker run ubuntu-sleeper 10`) → overrides `CMD`, appended to `ENTRYPOINT` → `sleep 10`

> ⚠️ Both `ENTRYPOINT` and `CMD` should be written in **JSON array format**, with the executable as the **first element**, for this combination to work correctly:
> ✅ `["sleep", "5"]` — correct
> ❌ `["sleep 5"]` — wrong (command+params as one string)

### Runtime Overrides

| Goal | How |
|---|---|
| One-off override of `CMD` | Append a command to `docker run <image> <new-command>` |
| Permanently change default command | Build a new image with a modified `CMD`/`ENTRYPOINT` |
| Override `ENTRYPOINT` itself at runtime | `docker run --entrypoint <new-entrypoint> <image> <args>` |

---

## 14. Pod Commands & Arguments

Maps directly onto the Dockerfile `CMD` / `ENTRYPOINT` concepts from Section 13.

| Pod field | Overrides Dockerfile instruction | Behavior |
|---|---|---|
| `spec.containers[].args` | `CMD` | Appends/replaces the default arguments |
| `spec.containers[].command` | `ENTRYPOINT` | Replaces the executable itself |

> ⚠️ **Common trap**: `command` overrides `ENTRYPOINT`, **not** `CMD`. Naming is misleading — remember the mapping, not the words.

### Example

Dockerfile (`ubuntu-sleeper` image):
```dockerfile
FROM ubuntu
ENTRYPOINT ["sleep"]
CMD ["5"]
```

Pod definition overriding both:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ubuntu-sleeper-pod
spec:
  containers:
    - name: ubuntu-sleeper
      image: ubuntu-sleeper
      command: ["sleep2.0"]   # overrides ENTRYPOINT
      args: ["10"]            # overrides CMD
```
Resulting startup command: `sleep2.0 10`

- To just change the sleep duration (override `CMD` only): set `args: ["10"]`, omit `command`.
- To change the executable itself (override `ENTRYPOINT`): set `command: [...]`.

---

## 15. Environment Variables in Pods

Set via the `env` property under a container spec:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      env:
        - name: APP_COLOR
          value: pink
```

- `env` is a **list** — each item (`-`) is a dict with `name` and `value`.

### Other Ways to Set Env Vars (preview)
Instead of a literal `value`, use `valueFrom` to pull from:
- **ConfigMap** — for regular configuration data
- **Secret** — for sensitive data (passwords, tokens, etc.)

(Covered in detail in the next sections.)

---

## 16. ConfigMaps

### Why
Managing env vars inside every Pod definition file gets unwieldy at scale. **ConfigMaps** centralize configuration data (key-value pairs) so it can be managed independently and injected into pods.

### Two-Step Process
1. **Create** the ConfigMap.
2. **Inject** it into a pod (as env vars, single value, or volume/files).

### Creating a ConfigMap — Imperative

```bash
# Inline key-value pairs
kubectl create configmap app-config --from-literal=APP_COLOR=blue --from-literal=APP_MODE=prod

# From a file (data stored under the file's name)
kubectl create configmap app-config --from-file=app_config.properties
```
- Use `--from-literal` multiple times for multiple pairs (gets unwieldy for many values).

### Creating a ConfigMap — Declarative

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: blue
  APP_MODE: prod
```
`kubectl create -f config-map.yaml`

> 📌 ConfigMap definitions have `data` instead of `spec` as the fourth top-level field.
> 💡 Name ConfigMaps meaningfully (e.g. one per app/component: `app-config`, `mysql-config`, `redis-config`) — you'll reference these names when wiring them to pods.

### Commands

| Command | Purpose |
|---|---|
| `kubectl get configmaps` | List ConfigMaps |
| `kubectl describe configmap <name>` | View ConfigMap details, including its data |

### Injecting a ConfigMap into a Pod (as env vars)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      envFrom:
        - configMapRef:
            name: app-config
```
- `envFrom` is a **list** — you can reference multiple ConfigMaps.
- Every key in the ConfigMap becomes an environment variable in the container.

### Other Injection Methods

**Single environment variable from a specific ConfigMap key:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      env:
        - name: APP_COLOR
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_COLOR
```
- `env` (not `envFrom`) is used here, since we're pulling **one specific key** rather than the whole ConfigMap.
- `valueFrom.configMapKeyRef.name` = the ConfigMap name; `.key` = the specific key to pull.

**As files in a mounted volume:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      volumeMounts:
        - name: app-config-volume
          mountPath: /opt/app-config
  volumes:
    - name: app-config-volume
      configMap:
        name: app-config
```
- Each key in the ConfigMap becomes a **file** inside the mounted directory (`/opt/app-config`), with the key's value as the file's contents.
- Useful when an app expects configuration as files rather than env vars.

---

## 17. Secrets

### Why (vs ConfigMaps)
- ConfigMaps store data in **plain text** — fine for hostnames/usernames, **not safe for passwords/keys**.
- **Secrets** store sensitive data (passwords, tokens, keys) in an **encoded** (base64) format. Same two-step workflow as ConfigMaps: create → inject.

> ⚠️ Base64 encoding is **not encryption** — it's easily reversible. Secrets are still not fully "secure" at rest by default; treat this as basic obfuscation, not real protection, unless additional encryption-at-rest is configured on the cluster.

**On "safety" of Secrets** — anyone with the base64 string can trivially decode it, so Secrets aren't inherently safe *by encoding*. They're "safer" mainly due to **practices and cluster behavior**, not the encoding itself:

- Best practices: don't commit secret definition files to source control; enable [**encryption at rest**](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets in etcd.
- Kubernetes' own handling:
  - A secret is only sent to a **node that actually needs it** (has a pod requiring it).
  - `kubelet` stores it in **tmpfs** (in-memory) on the node — never written to disk.
  - When the dependent pod is deleted, `kubelet` deletes its local copy of the secret too.
- For genuinely sensitive data at scale, consider dedicated secret-management tools: **Helm Secrets**, **HashiCorp Vault**, etc. (beyond CKAD scope, but good to know exists).

### Creating a Secret — Imperative

```bash
# Inline key-value pairs
kubectl create secret generic app-secret --from-literal=DB_HOST=mysql --from-literal=DB_PASSWORD=paswrd

# From a file
kubectl create secret generic app-secret --from-file=app_secret.properties
```

### Creating a Secret — Declarative

Values must be **base64-encoded** manually before writing them in the YAML:

```bash
echo -n 'mysql' | base64        # → bXlzcWw=
echo -n 'root' | base64         # → cm9vdA==
echo -n 'paswrd' | base64       # → cGFzd3Jk
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
data:
  DB_HOST: bXlzcWw=
  DB_USER: cm9vdA==
  DB_PASSWORD: cGFzd3Jk
```
`kubectl create -f secret-data.yaml`

> 📌 Same top-level structure as ConfigMap (`apiVersion`, `kind`, `metadata`, `data`) — only difference: `kind: Secret` and base64-encoded values.

### Commands

| Command | Purpose |
|---|---|
| `kubectl get secrets` | List secrets (includes some Kubernetes-internal secrets too) |
| `kubectl describe secret <name>` | Shows secret **attributes/keys only** — values are hidden |
| `kubectl get secret <name> -o yaml` | Shows the **base64-encoded values** |
| `echo -n '<value>' \| base64` | Encode a value |
| `echo -n '<encoded>' \| base64 --decode` | Decode a value back to plain text |

### Injecting a Secret into a Pod (as env vars)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      envFrom:
        - secretRef:
            name: app-secret
```
- `envFrom` + `secretRef` — same pattern as `configMapRef`, all keys become env vars.

### Single Env Var from a Secret

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-secret
        key: DB_PASSWORD
```

### Secret as Mounted Volume (files)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      volumeMounts:
        - name: app-secret-volume
          mountPath: /opt/app-secret
  volumes:
    - name: app-secret-volume
      secret:
        secretName: app-secret
```
- Each key in the secret becomes a **file** in the mount path, with the **decoded** value as file content (e.g. `/opt/app-secret/DB_PASSWORD` contains the plain password).

### ConfigMap vs Secret — Quick Comparison

| | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive config | Sensitive data (passwords, keys, tokens) |
| Storage format | Plain text | Base64-encoded |
| `kind` | `ConfigMap` | `Secret` |
| Create imperative | `kubectl create configmap ...` | `kubectl create secret generic ...` |
| Injection methods | `envFrom`/`env`+`configMapKeyRef`/volume | `envFrom`/`env`+`secretKeyRef`/volume |

---

## 18. Encrypting Secret Data at Rest (etcd)

### The Problem
- Secrets are only **base64-encoded**, not encrypted.
- By default, secret data is stored in **etcd in plain (unencrypted) form** — anyone with etcd access can read all secrets, even without needing to decode anything.

### Checking Whether Encryption-at-Rest Is Enabled
```bash
ps -aux | grep kube-apiserver | grep encryption-provider-config
```
- No result → encryption at rest is **not enabled**.
- Can also inspect the static pod manifest directly (kubeadm setups): `/etc/kubernetes/manifests/kube-apiserver.yaml` — look for `--encryption-provider-config`.

### Inspecting Raw Secret Data in etcd (to prove the problem)
```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret | hexdump -C
```
- etcd stores secrets under path: `/registry/secrets/<namespace>/<secret-name>`
- The `hexdump`/text output reveals the value **in plain readable text** if encryption isn't enabled.

### Enabling Encryption at Rest

**1. Create an `EncryptionConfiguration` file** (e.g. `/etc/kubernetes/enc/enc.yaml`):
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - identity: {}
```

| Field | Notes |
|---|---|
| `resources` | Which resource types to encrypt (e.g. just `secrets` — you don't have to encrypt everything) |
| `providers` | A **list** — order matters! |

- Providers include: `identity` (no encryption — the default/no-op), `aescbc`, `aesgcm`, `secretbox`, etc.
- **The first provider in the list is used for encryption.** Subsequent ones are only tried for decryption (e.g. for backward compatibility during a migration).
- ⚠️ If `identity` is listed **first**, nothing gets encrypted — put your real encryption provider (e.g. `aescbc`) first, `identity` last.
- Generate a random 32-byte base64 key: `head -c 32 /dev/urandom | base64`

**2. Store the file where the API server can reach it**, e.g. `/etc/kubernetes/enc/enc.yaml` on the control-plane node.

**3. Edit the kube-apiserver static pod manifest** (`/etc/kubernetes/manifests/kube-apiserver.yaml`):
- Add the flag: `--encryption-provider-config=/etc/kubernetes/enc/enc.yaml`
- Add a **volume mount** in the container spec pointing to that path inside the pod.
- Add the corresponding **volume** (hostPath) pointing to the local directory containing the file.
- Saving this file causes kubeadm to **automatically restart** the kube-apiserver static pod.

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    ...
    - --encryption-provider-config=/etc/kubernetes/enc/enc.yaml  # add this line
    volumeMounts:
    ...
    - name: enc                           # add this line
      mountPath: /etc/kubernetes/enc      # add this line
      readOnly: true                      # add this line
    ...
  volumes:
  ...
  - name: enc                             # add this line
    hostPath:                             # add this line
      path: /etc/kubernetes/enc           # add this line
      type: DirectoryOrCreate             # add this line
```

- `volumes[].name` and `volumeMounts[].name` must **match** (`enc`) — this is what links the mount to the volume.
- `hostPath.path` = the directory on the control-plane node's filesystem holding `enc.yaml`.
- `mountPath` = where that directory appears **inside** the kube-apiserver container (must match the path used in `--encryption-provider-config`).
- `type: DirectoryOrCreate` creates the host directory if it doesn't already exist.

**4. Verify:**
```bash
ps -aux | grep kube-apiserver | grep encryption-provider-config
# or, for containerd clusters:
crictl pods   # check kube-apiserver pod status/restart
```

### Important Behavior Notes
- ⚠️ **Encryption only applies going forward** — enabling it does **not** retroactively encrypt secrets that already existed in etcd.
- To encrypt **existing** secrets: re-save them with the same data, which forces a rewrite:
  ```bash
  kubectl get secrets -A -o json | kubectl replace -f -
  ```
  (Reads all existing secrets and replaces them with identical data — the act of writing triggers encryption under the new config.)

---

## 19. Docker Security Basics

> Foundational for understanding Kubernetes **SecurityContext** (next section).

### Process Isolation via Namespaces
- Containers are **not** fully isolated VMs — they **share the host kernel**, isolated via Linux **namespaces**.
- A process inside a container has a **different PID** depending on which namespace you view it from:
  - Inside the container: sees only its own namespace → e.g. `sleep` process shown as **PID 1**.
  - On the host: sees all processes (host's own + all containers' child namespaces) → same process appears with a **different (real) PID**.

```mermaid
flowchart TB
    subgraph Host Namespace
        H[OS processes, Docker daemon,<br/>SSH server, ...]
        subgraph Container Namespace
            C[sleep process<br/>PID 1 inside container]
        end
    end
```

### User Security
- **By default, Docker runs container processes as root.**
- Override at runtime: `docker run --user=1000 <image>`
- Or bake it into the image via the `USER` instruction in the Dockerfile:
  ```dockerfile
  FROM ubuntu
  USER 1000
  ```

### Is Container root = Host root?
**No** — Docker limits what the container's root user can actually do, via **Linux capabilities**.

- Full root normally has unrestricted power: modify any file/permissions, manage processes, set UID/GID, network operations (bind ports, broadcast), reboot host, change system clock, etc.
- Docker containers run with only a **limited default set** of these capabilities — container root can't reboot the host or disrupt other containers by default.

### Controlling Capabilities

| Flag | Purpose |
|---|---|
| `docker run --cap-add=<CAP>` | Add a specific capability beyond the default set |
| `docker run --cap-drop=<CAP>` | Remove a capability from the default set |
| `docker run --privileged` | Run with **all** capabilities enabled (removes the restrictions entirely) |

---

## 20. Kubernetes Security Context

Maps Docker security concepts (Section 19) onto Kubernetes: `securityContext` can be set at the **Pod level** and/or **container level**.

| Level | Effect |
|---|---|
| **Pod-level** (`spec.securityContext`) | Applies to **all containers** in the pod |
| **Container-level** (`spec.containers[].securityContext`) | Applies to that container only; **overrides** the pod-level setting if both are set |

### Pod-Level Example
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
spec:
  securityContext:
    runAsUser: 1000
  containers:
    - name: ubuntu
      image: ubuntu
      command: ["sleep", "3600"]
```

### Container-Level Example (with capabilities)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
spec:
  containers:
    - name: ubuntu
      image: ubuntu
      command: ["sleep", "3600"]
      securityContext:
        runAsUser: 1000
        capabilities:
          add: ["MAC_ADMIN"]
```

> 📌 **`capabilities` is only supported at the container level**, not pod level (capabilities are Linux/Docker container-level constructs).

| Field | Purpose |
|---|---|
| `runAsUser` | Sets the UID the container process runs as |
| `capabilities.add` | List of additional Linux capabilities to grant (container-level only) |

---

## 21. Resource Requirements — Requests, Limits & Quotas

### How Scheduling Uses Resources
- Each **node** has a fixed pool of CPU/memory.
- Each **pod** (really, each container) can declare how much it needs.
- The **Scheduler** places a pod only on a node with **sufficient resources**; if none qualify, the pod stays **`Pending`**.
  - `kubectl describe pod <name>` → shows event like *"Insufficient CPU"*.

### Requests vs Limits

| Concept | Meaning |
|---|---|
| **Request** | Minimum guaranteed amount of CPU/memory reserved for the container; used by the scheduler to pick a node |
| **Limit** | Maximum amount the container is allowed to consume |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp-container
      image: myapp
      resources:
        requests:
          memory: "4Gi"
          cpu: 2
        limits:
          memory: "512Mi"
          cpu: 1
```
- `requests` / `limits` are set **per container**, not per pod (multiple containers = independent settings each).

### CPU Units
- 1 (whole) CPU = 1 vCPU (AWS) = 1 core (GCP/Azure) = 1 hyperthread.
- Fractional values allowed: `0.1` CPU = `100m` (millicpu). Minimum valid unit: `1m`.

### Memory Units

| Suffix | Meaning |
|---|---|
| `M` (mega) | 1,000,000 bytes (decimal) |
| `Mi` (mebi) | 1,048,576 bytes (binary, = 1024 KiB) |
| `G` (giga) | 1000 MB (decimal) |
| `Gi` (gibi) | 1024 MiB (binary) |

> ⚠️ `G` ≠ `Gi` — decimal vs binary. Same pattern applies to K/Ki.

### What Happens at the Limit

| Resource | Exceeding limit |
|---|---|
| **CPU** | **Throttled** — container capped, cannot exceed the limit, no crash |
| **Memory** | **Cannot be throttled** — if a container tries to use more memory than its limit (persistently), it gets **killed** → `OOMKilled` (Out Of Memory Kill), visible in pod status/logs |

### Default Behavior (⚠️ important)
- **By default, Kubernetes sets NO request or limit** on any container.
- This means a single pod can consume all CPU/memory on a node and starve others.

### Requests/Limits Combinations — CPU Behavior

| Scenario | Result |
|---|---|
| No request, no limit | Any pod can consume all available CPU — can starve other pods |
| No request, limit set | Kubernetes sets request = limit automatically; pod guaranteed exactly that much, no more |
| Both request and limit set | Pod guaranteed the request amount, can burst up to the limit, no more |
| **Request set, no limit** ✅ recommended | Pod guaranteed its request; can use more if available, but **never starved** — if another pod needs its guaranteed share, it gets it |

- Setting hard `limits` makes sense when you need to **actively restrict** usage (e.g. multi-tenant public labs preventing cryptomining abuse).
- If you skip limits, **make sure every pod has a request set** — otherwise a pod with no request can still starve one that does, since scheduling guarantees only apply relative to requests.
- Same logic applies to memory, **except**: since memory can't be throttled, over-limit memory usage results in **termination**, not just slowdown.

### LimitRange (namespace-level defaults)

Sets **default** request/limit values for containers that don't specify their own, plus min/max bounds — applies **only to newly created pods** (no retroactive effect).

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-resource-constraint
spec:
  limits:
    - default:
        cpu: 500m
      defaultRequest:
        cpu: 500m
      max:
        cpu: "1"
      min:
        cpu: 100m
      type: Container
```

Memory example:
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: memory-resource-constraint
spec:
  limits:
    - default:
        memory: 1Gi
      defaultRequest:
        memory: 1Gi
      max:
        memory: 1Gi
      min:
        memory: 500Mi
      type: Container
```

### ResourceQuota (namespace-level hard cap)

Limits the **total** combined resource consumption across **all pods** in a namespace.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-resource-quota
  namespace: dev
spec:
  hard:
    requests.cpu: 4
    requests.memory: 4Gi
    limits.cpu: 10
    limits.memory: 10Gi
```

### Quick Comparison

| | Scope | Purpose |
|---|---|---|
| `resources.requests`/`limits` | Per-container | Individual container's guarantee/cap |
| `LimitRange` | Per-namespace | Default + min/max values for containers that don't specify their own |
| `ResourceQuota` | Per-namespace | Hard ceiling on **total** resources across all pods combined |

---

## 22. Service Accounts

### User Accounts vs Service Accounts

| | Used by | Example |
|---|---|---|
| **User account** | Humans | Admin/developer accessing the cluster |
| **Service account** | Machines/applications | Prometheus polling metrics, Jenkins deploying apps, a custom dashboard app querying the API |

### Creating & Using a Service Account

**Imperative:**
```bash
kubectl create serviceaccount dashboard-sa
kubectl create serviceaccount dashboard-sa -n dev           # in a specific namespace
kubectl create serviceaccount dashboard-sa --dry-run=client -o yaml > sa.yaml   # generate YAML
```

**Declarative (YAML):**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dashboard-sa
  namespace: default
```
`kubectl create -f sa.yaml`

**Inspecting / managing:**

| Command | Purpose |
|---|---|
| `kubectl get serviceaccount` (or `sa`) | List service accounts in the current namespace |
| `kubectl describe serviceaccount dashboard-sa` | Show details (and tokens/secrets on pre-1.24 clusters) |
| `kubectl delete serviceaccount dashboard-sa` | Delete a service account |
| `kubectl set serviceaccount deployment <name> dashboard-sa` | Change the service account of an existing Deployment |

- **Pre-v1.22 behavior**: creating a service account automatically created a **token** stored inside a **Secret** object (e.g. `dashboard-sa-token-kbbdm`), linked to the service account.
  - View it: `kubectl describe secret <secret-name>`
  - Use the token as a **Bearer token** in API calls: `Authorization: Bearer <token>`

### Mounting a Service Account into a Pod
- If the third-party app is **hosted on the cluster itself**, you don't need to manually copy tokens — Kubernetes can auto-mount the service account's token as a volume into the pod.
- **Every namespace has a `default` service account** automatically. Every pod that doesn't specify one gets the `default` service account + its token **auto-mounted** at:
  ```
  /var/run/secrets/kubernetes.io/serviceaccount/
  ```
  containing (among other files) a `token` file with the actual token content.
- The `default` service account is **heavily restricted** (basic API queries only).

### Using a Custom Service Account in a Pod
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-dashboard-pod
spec:
  serviceAccountName: dashboard-sa
  containers:
    - name: my-dashboard
      image: my-dashboard-image
```

> ⚠️ You **cannot edit** the service account of an existing **Pod** — must delete & recreate.
> ✅ For a **Deployment**, editing the service account is fine — a template change triggers an automatic rollout (new pods created with the right service account).

### Opting Out of Auto-Mounting

The `automountServiceAccountToken: false` field can be set in **two places**, and the location differs:

**1. On the Pod** — under `spec` (affects only that pod):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-dashboard-pod
spec:
  automountServiceAccountToken: false
  serviceAccountName: dashboard-sa
  containers:
    - name: my-dashboard
      image: my-dashboard-image
```

**2. On the ServiceAccount** — as a **top-level field** (a sibling of `metadata`, **not** under `spec` — ServiceAccounts have no `spec`). Affects every pod that uses this service account:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dashboard-sa
automountServiceAccountToken: false
```

> 📌 If both are set, the **Pod-level setting takes precedence** over the ServiceAccount-level setting.
> 📌 There's no imperative flag for this on `kubectl create serviceaccount` — generate the YAML with `--dry-run=client -o yaml`, add the field, then create it.

### Mounting the Token Manually (when auto-mount is off)

With `automountServiceAccountToken: false`, the pod gets **no token at all**. If the app still needs API access, you mount one yourself, ideally at the same standard path so the app works unchanged: `/var/run/secrets/kubernetes.io/serviceaccount`.

**Option 1 — Projected volume (recommended; short-lived, auto-refreshed token)**

This reproduces what Kubernetes does automatically, but under your control:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-dashboard-pod
spec:
  automountServiceAccountToken: false
  serviceAccountName: dashboard-sa
  containers:
    - name: my-dashboard
      image: my-dashboard-image
      volumeMounts:
        - name: sa-token
          mountPath: /var/run/secrets/kubernetes.io/serviceaccount
          readOnly: true
  volumes:
    - name: sa-token
      projected:
        sources:
          - serviceAccountToken:
              path: token
              expirationSeconds: 3600
          - configMap:
              name: kube-root-ca.crt
              items:
                - key: ca.crt
                  path: ca.crt
          - downwardAPI:
              items:
                - path: namespace
                  fieldRef:
                    fieldPath: metadata.namespace
```

| Source | File created | Purpose |
|---|---|---|
| `serviceAccountToken` | `token` | Time-bound token (via TokenRequest API), refreshed automatically by kubelet |
| `configMap: kube-root-ca.crt` | `ca.crt` | Cluster CA certificate, so the app can trust the API server (this ConfigMap exists in every namespace) |
| `downwardAPI` | `namespace` | The pod's namespace |

**Option 2 — Mount the non-expiring token Secret** (the `kubernetes.io/service-account-token` Secret from earlier):
```yaml
spec:
  automountServiceAccountToken: false
  serviceAccountName: dashboard-sa
  containers:
    - name: my-dashboard
      image: my-dashboard-image
      volumeMounts:
        - name: sa-token
          mountPath: /var/run/secrets/kubernetes.io/serviceaccount
          readOnly: true
  volumes:
    - name: sa-token
      secret:
        secretName: dashboard-sa-token
```
- This Secret already contains `token`, `ca.crt` and `namespace`, so one `secret` volume is enough.
- ⚠️ The token never expires. Prefer Option 1 unless you have a specific reason.

> 💡 Both options need `volumeMounts[].name` to match `volumes[].name` (`sa-token`), as with any volume.

### Version Changes (v1.22 → v1.24) ⭐

| Version | Change |
|---|---|
| **Pre-1.22** | Service account creation auto-creates a Secret with a **non-expiring**, non-audience-bound JWT token — security/scalability concern (checkable at [jwt.io](https://jwt.io)) |
| **v1.22** | **TokenRequestAPI** introduced (KEP-1205): pods now get a token that is **time-bound, audience-bound, object-bound** — generated on-the-fly and mounted as a **projected volume** (not a static Secret) |
| **v1.24** | (KEP-2799) Creating a service account **no longer auto-creates a Secret/token** at all. To get a token manually: |

```bash
kubectl create token <service-account-name>
```
- Prints a token to the screen with a **default 1-hour expiry** (configurable, e.g. `kubectl create token dashboard-sa --duration=2h`).
- Decoding this token (e.g. at jwt.io) shows an **expiry claim**, unlike the old-style tokens.

### Creating a Non-Expiring Token Manually (post-1.24, if truly needed)
```yaml
apiVersion: v1
kind: Secret
type: kubernetes.io/service-account-token
metadata:
  name: dashboard-sa-token
  annotations:
    kubernetes.io/service-account.name: dashboard-sa
```
- The named service account **must already exist** before creating this secret, or it won't be linked.
- ⚠️ Kubernetes docs recommendation: only do this if you **can't** use the TokenRequestAPI, and only if you're okay with the security exposure of a non-expiring credential. **Prefer `kubectl create token`** or the automatic pod-mounted projected-volume token wherever possible.

---

## 23. Taints & Tolerations

### Analogy
A **taint** = bug repellent sprayed on a person (node). A **toleration** = a bug's immunity to that specific smell. Only bugs (pods) tolerant of the specific repellent can land on that person (node). Both conditions matter: the taint on the node, and the pod's toleration to it.

> ⚠️ Taints/tolerations are **not** a security mechanism — they're purely about **scheduling restrictions**.

### Core Rule
- **Taints** are set on **nodes**.
- **Tolerations** are set on **pods**.
- By default, pods have **no tolerations** → they can't be scheduled on any tainted node unless explicitly given a matching toleration.

```mermaid
flowchart TB
    subgraph Node1["Node 1 (tainted: app=blue:NoSchedule)"]
    end
    PodA[Pod A - no toleration] -.->|repelled| Node1
    PodD["Pod D (tolerates app=blue)"] -->|accepted| Node1
```

### Taint Effects

| Effect | Behavior |
|---|---|
| `NoSchedule` | New pods without matching toleration **won't be scheduled** on the node |
| `PreferNoSchedule` | System **tries to avoid** placing non-tolerant pods there, but **not guaranteed** |
| `NoExecute` | New non-tolerant pods won't be scheduled, **AND existing non-tolerant pods already on the node get evicted** |

### Commands & Syntax

**Tainting a node:**
```bash
kubectl taint nodes node1 app=blue:NoSchedule
```
Format: `kubectl taint nodes <node-name> <key>=<value>:<taint-effect>`

**Viewing taints on a node:**
```bash
kubectl describe node node1 | grep Taints
```

**Removing a taint from a node** — repeat the exact same taint command and add a **trailing `-`** (minus) at the end:
```bash
kubectl taint nodes node1 app=blue:NoSchedule-
```
Format: `kubectl taint nodes <node-name> <key>=<value>:<taint-effect>-`

| Variant | Effect |
|---|---|
| `kubectl taint nodes node1 app=blue:NoSchedule-` | Removes that exact taint (key, value and effect) |
| `kubectl taint nodes node1 app:NoSchedule-` | Removes the taint by key + effect (value not needed) |
| `kubectl taint nodes node1 app-` | Removes **all** taints with key `app`, whatever the effect |

Example: removing the default control-plane taint so pods can be scheduled there:
```bash
kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-
```
> 📌 On older clusters the key is `node-role.kubernetes.io/master` instead of `node-role.kubernetes.io/control-plane` — check the real key first with `kubectl describe node <name> | grep Taints`.

**Adding a toleration to a pod:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: nginx-container
      image: nginx
  tolerations:
    - key: "app"
      operator: "Equal"
      value: "blue"
      effect: "NoSchedule"
```
> ⚠️ All toleration values must be in **quotes** (strings).

### Important Clarifications
- Taints/tolerations **only restrict what a node will accept** — they do **not** guarantee a tolerant pod will actually land on that specific node. If other untainted nodes exist, the tolerant pod might still be scheduled elsewhere.
- To **force** a pod onto a specific node (rather than just allow it), you need **Node Affinity** (separate concept, covered next).
- `NoExecute` on a node will **evict already-running pods** that don't tolerate it — even if they were placed before the taint existed.

### Master/Control-Plane Node Taint
- Kubernetes **automatically taints the master node** at cluster setup to prevent workloads being scheduled there (best practice: don't run application pods on the control plane).
- View it:
  ```bash
  kubectl describe node kube-master
  # look for the Taints: section
  ```
- This can be modified/removed, but generally shouldn't be for production clusters.

---

## 24. Node Selectors

### Problem
You have nodes with different hardware (e.g. 2 small nodes, 1 large node) and want certain pods (e.g. heavy data-processing jobs) to only run on the large node. By default, the scheduler can place any pod on any node.

> 📌 Note the difference from taints/tolerations: taints *repel* pods from a node unless tolerant; node selectors (and affinity) *attract/restrict* a pod *to* specific nodes. They solve related but distinct problems and are often used together.

### Step 1 — Label the Node
```bash
kubectl label nodes node1 size=large
```
Format: `kubectl label nodes <node-name> <key>=<value>`

### Step 2 — Use `nodeSelector` in the Pod Spec
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: data-processor
      image: data-processor
  nodeSelector:
    size: large
```
- The pod will now only be scheduled on nodes with the label `size=large`.

### Limitations of `nodeSelector`
- Only supports simple **exact-match** logic (single key=value).
- **Cannot express**: OR conditions ("large OR medium"), NOT conditions ("not small"), or other complex logic.
- For these more advanced requirements → **Node Affinity** (covered next).

---

## 25. Node Affinity

Same goal as `nodeSelector` (control which nodes a pod lands on), but supports **advanced expressions**: OR logic, NOT logic, existence checks, etc.

### Definition File

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: data-processor
      image: data-processor
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: size
                # ---------------
                # operator: Exists
                # ---------------
                # operator: NotIn
                # values:
                #   - small
                # ---------------
                operator: In
                values:
                  - large
                  - medium
```

- `nodeSelectorTerms` → `matchExpressions` is a **list** of `key`/`operator`/`values` objects.

### Operators

| Operator | Meaning |
|---|---|
| `In` | Node's label value must be **one of** the listed values (e.g. `large` or `medium`) |
| `NotIn` | Node's label value must **not** be any of the listed values |
| `Exists` | Node just needs the **key** to exist (no `values` needed — doesn't compare values) |
| (others) | `Gt`, `Lt`, `DoesNotExist`, etc. — check docs for full list |

### Affinity Types (the "sentence" property names)

The type name encodes **two lifecycle phases**: "during scheduling" (pod doesn't exist yet) and "during execution" (pod is already running).

| Type | During Scheduling (new pod) | During Execution (already running) |
|---|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | **Mandatory** — if no matching node exists, pod **won't be scheduled** | Changes to node labels **ignored** — running pod stays put |
| `preferredDuringSchedulingIgnoredDuringExecution` | **Best-effort** — scheduler tries to match, but places the pod anywhere if no match found | Changes to node labels **ignored** — running pod stays put |
| *(planned, not yet available at time of recording)* `requiredDuringSchedulingRequiredDuringExecution` | Mandatory at scheduling | Would **evict** a running pod if node labels later change and no longer match |

> 📌 **Currently (both available types) use "IgnoredDuringExecution"** — meaning once a pod is running, label changes on its node do **not** affect it, whether the node still matches or not.

### Choosing a Type
- Use **`required...`** when placement is critical (pod must not run anywhere else) — accepts the risk of the pod staying unscheduled if no match.
- Use **`preferred...`** when running the workload matters more than exact placement — accepts the risk of landing on a non-ideal node rather than not running at all.

---

## 26. Taints/Tolerations + Node Affinity Combined

### The Problem
Shared cluster, 3 "colored" nodes (blue/red/green) and 3 matching pods, plus **other teams' pods/nodes** in the same cluster. Goal: **perfect 1:1 dedication** —
- Blue pod → blue node only
- Red pod → red node only
- Green pod → green node only
- **No other pods** should land on these 3 nodes, and **these pods should never** land on other nodes.

### Why Neither Alone Is Enough

| Approach alone | What it solves | What it misses |
|---|---|---|
| **Taints + Tolerations** only | Keeps **other teams' pods OFF** your nodes (they lack the toleration) | Doesn't stop **your pods** from landing on **other (untainted) nodes** — e.g. red pod might land on an unrelated node since nothing forces it toward the red node specifically |
| **Node Affinity** only | Keeps **your pods ON** your intended nodes | Doesn't stop **other teams' pods** from also landing on your nodes (nothing repels them) |

### The Solution: Combine Both

```mermaid
flowchart LR
    T["Taints + Tolerations<br/>(repel other pods)"] --> Goal[Fully dedicated node]
    A["Node Affinity<br/>(attract own pods)"] --> Goal
```

1. **Taint** each node with its color (`kubectl taint nodes node1 color=blue:NoSchedule`) and add a matching **toleration** to the corresponding pod → prevents **other pods** from landing on your nodes.
2. **Label** each node with its color (`kubectl label nodes node1 color=blue`) and add matching **node affinity** to the pod → prevents **your pods** from landing on **other** nodes.

**Result**: taints/tolerations handle the "keep others out" half, node affinity handles the "keep mine in" half — together achieving full node dedication.

---

## 27. Multi-Container Pods

(Builds on the short intro in [Section 3](#3-pods--basic-concepts).)

### Why Multi-Container Pods
- Microservices split a large monolith into small, independent, reusable services — each developed, deployed and scaled separately.
- Sometimes two services must work **together**, one-to-one — e.g. a **web server paired with a main app**, or a helper alongside an app. You don't want to merge their code (they target different features), but you need **one helper instance per app instance**, scaling up and down together.
- Solution: put both containers in the **same Pod**.

### What Containers in the Same Pod Share

| Shared | Benefit |
|---|---|
| **Lifecycle** | Created together, destroyed together |
| **Network namespace** | Reach each other via `localhost` — no Service needed between them |
| **Storage volumes** | Can access the same volumes — no extra volume-sharing setup |

```mermaid
flowchart LR
    subgraph Pod
        A[web-app container] <-->|localhost| B[main-app container]
        V[(Shared volume)]
        A --- V
        B --- V
    end
```

### Definition File
`spec.containers` is a **list** precisely so a pod can hold several containers — just add another item:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    name: simple-webapp
spec:
  containers:
    - name: web-app
      image: web-app
      ports:
        - containerPort: 8080
    - name: main-app
      image: main-app
```

### Handy Commands (specifying which container)
When a pod has more than one container, `-c` selects the target container:

| Command | Purpose |
|---|---|
| `kubectl get pods` | `READY` column shows `2/2` when both containers are up |
| `kubectl logs <pod> -c <container>` | Logs of one specific container |
| `kubectl exec -it <pod> -c <container> -- sh` | Shell into one specific container |

> 📌 This basic form is the **co-located containers** pattern (first pattern below).

### Creating Multi-Container Pods Imperatively

`kubectl run` creates a pod with **one** container: it has a single `--image` and no per-container flags, so you can't add a second container with it. For a pod, use the usual **generate, edit, create** workflow (see [Section 10](#10-imperative-commands-exam-tip)):

```bash
kubectl run simple-webapp --image=web-app --port=8080 --dry-run=client -o yaml > pod.yaml
# edit pod.yaml: add another item under spec.containers
kubectl create -f pod.yaml
```

**Deployments are the exception**: `kubectl create deployment` accepts `--image` **several times**, one per container:
```bash
kubectl create deployment my-dep --image=web-app --image=main-app
```
- The flags aren't per-container, so for anything specific to one container (its own command, ports, env, ...), generate the YAML with `--dry-run=client -o yaml` and edit it.
- There are **no flags at all** for init containers or sidecars. Always generate the YAML and add the `initContainers` section by hand (see the patterns below).

### Design Patterns

| Pattern | Defined under | Startup order | Lifetime | Typical use |
|---|---|---|---|---|
| **Co-located containers** | `containers` | **No order guaranteed** — all start together | Whole pod lifecycle | Two tightly dependent services |
| **Init container** | `initContainers` | **Sequential, in listed order**; each runs to completion before the next, then the main app starts | Runs once, then **exits** | Setup/wait steps (e.g. wait for DB or API) |
| **Sidecar container** | `initContainers` + `restartPolicy: Always` | Starts **before** the main app (in listed order) | **Keeps running** for the whole pod life; stopped after the main app ends | Log shipper, anything that must be up before the app and outlive it |

**Co-located vs Sidecar** — both run for the pod's whole life. The difference is **ordering**: co-located containers are just items in an array with no startup order, while a sidecar is guaranteed to start first.

#### 1. Co-located containers
Both containers listed under `containers` (see the example above). They start together, with no startup order.

#### 2. Init containers

**Why they exist**: in a normal multi-container pod, every container is expected to keep running for the pod's whole life (e.g. a web app plus a log agent). Init containers are for processes that must **run to completion** instead, such as:
- pulling code or a binary from a repository for the main app (a **one-time** task when the pod is first created)
- waiting for an external service or database to be up before the app starts

An init container is configured like any other container, but in a separate `initContainers` list. When the pod is created, each init container runs **to completion**, and the main app starts only after all of them have finished.

**Example: one-time setup task**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  containers:
    - name: myapp-container
      image: busybox:1.28
      command: ['sh', '-c', 'echo The app is running! && sleep 3600']
  initContainers:
    - name: init-myservice
      image: busybox
      command: ['sh', '-c', 'git clone <some-repository-that-will-be-used-by-application> ;']
```

**Example: wait for dependencies (several init containers, run in order)**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  containers:
    - name: myapp-container
      image: busybox:1.28
      command: ['sh', '-c', 'echo The app is running! && sleep 3600']
  initContainers:
    - name: init-myservice
      image: busybox:1.28
      command: ['sh', '-c', 'until nslookup myservice; do echo waiting for myservice; sleep 2; done;']
    - name: init-mydb
      image: busybox:1.28
      command: ['sh', '-c', 'until nslookup mydb; do echo waiting for mydb; sleep 2; done;']
```

```mermaid
flowchart LR
    I1["init-myservice<br/>runs, then exits"] --> I2["init-mydb<br/>runs, then exits"] --> M["myapp-container<br/>runs for the pod lifetime"]
```

- Multiple init containers run **one at a time, in the order listed**. This is how you define a startup order.
- If an init container fails, Kubernetes keeps retrying it until it succeeds, and the main container does not start until then.
- While they run, `kubectl get pods` shows a status like `Init:0/2`. View an init container's logs with `kubectl logs <pod> -c <init-container>`.

> 📌 The course words the failure case as "Kubernetes restarts the Pod repeatedly". Strictly, the kubelet retries the failed **init container** (per the pod's `restartPolicy`); with `restartPolicy: Never` the pod is instead marked as failed.

#### 3. Sidecar containers
Declared as an **init container** with `restartPolicy: Always`. That makes it start before the main app but **keep running** instead of exiting.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  initContainers:
    - name: log-shipper
      image: filebeat
      restartPolicy: Always
  containers:
    - name: main-app
      image: main-app
```

```mermaid
flowchart LR
    S["sidecar starts first"] --> M["main app starts"] --> E["main app ends"] --> T["sidecar terminated"]
```

- **Example (ELK stack)**: a **Filebeat** sidecar ships logs to **Elasticsearch**, which **Kibana** visualizes. Because the sidecar starts before the app and stops after it, it captures both the **startup logs** and any **termination logs** (e.g. after a crash), which helps diagnose bugs.
- This relies on native sidecar support in Kubernetes (beta from v1.29, GA in v1.33), so check your cluster version.

---

## 28. Observability — Readiness Probes

The observability topics are readiness probes, liveness probes, logging and monitoring. This section covers **readiness probes**.

### Recap: Pod Status vs Pod Conditions

**Pod status** gives a high-level summary of where the pod is in its lifecycle (only one value at a time):

```mermaid
flowchart LR
    A["Pending<br/>scheduler is choosing a node"] --> B["ContainerCreating<br/>images pulled, containers start"] --> C["Running<br/>until it completes or is terminated"]
```

- Stuck in `Pending` (no node found)? `kubectl describe pod <name>` shows exactly why.
- Status is shown in `kubectl get pods`.

**Pod conditions** complement the status: an array of true/false values with more detail.

| Condition | Set to `True` when |
|---|---|
| `PodScheduled` | The pod has been scheduled onto a node |
| `Initialized` | The pod has been initialized |
| `ContainersReady` | All containers in the pod are ready |
| `Ready` | The pod itself is ready, meaning the app is running and **can accept user traffic** |

- View them with `kubectl describe pod <name>` (look for the **Conditions** section). The `READY` column of `kubectl get pods` also reflects it.

### The Problem
- By default, Kubernetes assumes a container is **ready as soon as it starts**, so it sets `Ready` to `True` immediately.
- Apps take different amounts of time to be truly ready: a script takes milliseconds, a database a few seconds, a web server or Jenkins can take tens of seconds to minutes.
- A **Service** routes traffic based on the pod's `Ready` condition, so it sends users to a pod whose app isn't running yet.

### The Solution: Readiness Probe
You define what "ready" means for your app, and Kubernetes only sets `Ready` to `True` once the **probe passes**. Until then, the Service sends **no traffic** to the pod.

| Probe type | Use case | Field |
|---|---|---|
| **HTTP** | Web app: does the API respond? | `httpGet` (with `path` and `port`) |
| **TCP** | Database: is the socket listening? | `tcpSocket` (with `port`) |
| **Command** | Custom script that exits successfully when ready | `exec` (with `command` as an array) |

**HTTP probe:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    name: simple-webapp
spec:
  containers:
    - name: simple-webapp
      image: simple-webapp
      ports:
        - containerPort: 8080
      readinessProbe:
        httpGet:
          path: /api/ready
          port: 8080
        initialDelaySeconds: 10
        periodSeconds: 5
        failureThreshold: 8
```

**TCP probe:**
```yaml
      readinessProbe:
        tcpSocket:
          port: 3306
```

**Command (exec) probe:**
```yaml
      readinessProbe:
        exec:
          command:
            - cat
            - /app/is_ready
```

### Extra Options

| Option | Purpose | Default |
|---|---|---|
| `initialDelaySeconds` | Wait this long before the first probe (use when you know the app needs time to warm up) | `0` |
| `periodSeconds` | How often to probe | `10` |
| `failureThreshold` | Consecutive failures before the container is marked **not ready** | `3` |

> 📌 The lecture says the probe "stops" after 3 failed attempts. Strictly, `failureThreshold` is the number of consecutive failures before the container is marked **not ready**; Kubernetes keeps probing, and the pod becomes ready again as soon as the probe passes.
> 📌 A failing readiness probe only stops traffic being sent to the pod. It does **not** restart the container (that is the job of a **liveness probe**).
> 📌 You **can't add or change a probe on a running Pod**: `readinessProbe` isn't an editable pod field (see [Section 4](#4-pods--yaml-definition-files)), and `kubectl set` has no probe option. Export the pod (`kubectl get pod <name> -o yaml > pod.yaml`), add the probe, then recreate it with `kubectl replace --force -f pod.yaml`. For a **Deployment**, `kubectl edit deployment <name>` works.

### Why It Matters with Multiple Pods (ReplicaSet/Deployment + Service)
Two pods are already serving users and a third pod is added, but it takes a minute to warm up.

```mermaid
flowchart LR
    U[Users] --> S[Service]
    S --> P1["Pod 1<br/>Ready"]
    S --> P2["Pod 2<br/>Ready"]
    S -. "no traffic until the probe passes" .-> P3["Pod 3 (new)<br/>not Ready"]
```

- **Without** a readiness probe: the Service sends traffic to the new pod immediately, so some users get a service disruption.
- **With** a readiness probe: the Service keeps using only the older pods and adds the new one once it is ready, so no users are affected.

---

## 29. Observability — Liveness Probes

### The Problem
- **Plain Docker**: if the app crashes, the container exits and **stays dead** until you manually create a new one.
- **Kubernetes**: restarts a crashed container automatically. The `RESTARTS` count in `kubectl get pods` goes up each time.
- **Gap**: what if the app is **stuck but the container is still alive** (e.g. a bug puts it in an infinite loop)? Kubernetes sees a running container and assumes the app is up, but users aren't being served.

### The Solution: Liveness Probe
A liveness probe **periodically tests whether the app is actually healthy**. If the test fails, the container is considered **unhealthy** and is **destroyed and recreated** (restarted). As the developer, you define what "healthy" means.

```mermaid
flowchart LR
    A["Probe runs every periodSeconds"] -->|passes| B["Container keeps running"]
    A -->|"fails failureThreshold times"| C["Container is killed and restarted"]
    C --> D["RESTARTS count increases"]
```

It is configured like a readiness probe, with `livenessProbe` instead of `readinessProbe`, and the same three probe types:

| Probe type | Use case | Field |
|---|---|---|
| **HTTP** | Web app: does the API respond? | `httpGet` (with `path` and `port`) |
| **TCP** | Database: is the socket listening? | `tcpSocket` (with `port`) |
| **Command** | Custom check that exits successfully when healthy | `exec` (with `command` as an array) |

**HTTP probe:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    name: simple-webapp
spec:
  containers:
    - name: simple-webapp
      image: simple-webapp
      ports:
        - containerPort: 8080
      livenessProbe:
        httpGet:
          path: /api/healthy
          port: 8080
        initialDelaySeconds: 10
        periodSeconds: 5
        failureThreshold: 8
```

**TCP probe:**
```yaml
      livenessProbe:
        tcpSocket:
          port: 3306
```

**Command (exec) probe:**
```yaml
      livenessProbe:
        exec:
          command:
            - cat
            - /app/is_healthy
```

### Extra Options (same as readiness probes)

| Option | Purpose | Default |
|---|---|---|
| `initialDelaySeconds` | Wait before the first probe | `0` |
| `periodSeconds` | How often to probe | `10` |
| `successThreshold` | Consecutive successes needed to count as healthy again | `1` (must be `1` for liveness probes) |
| `failureThreshold` | Consecutive failures before the container is declared unhealthy | `3` |

### Readiness vs Liveness

| | Readiness probe | Liveness probe |
|---|---|---|
| Question | Is the app **ready to serve traffic**? | Is the app **still healthy/alive**? |
| On failure | Pod gets **no traffic** from Services; container is **not** restarted | Container is **restarted** |
| Field | `readinessProbe` | `livenessProbe` |

They are independent and are often configured together on the same container:
```yaml
      readinessProbe:
        httpGet:
          path: /api/ready
          port: 8080
      livenessProbe:
        httpGet:
          path: /api/healthy
          port: 8080
```

> 💡 To see probe failures and restarts: `kubectl get pods` (the `RESTARTS` column) and `kubectl describe pod <name>` (the Events section).

---

## 30. Observability — Logging

### Logging in Docker
- The app writes its events to **standard output (stdout)**.
- Running detached (`docker run -d`) hides them, so you read them with `docker logs`.

### Logging in Kubernetes
Same idea: whatever the container writes to stdout is read with `kubectl logs`.

| Action | Docker | Kubernetes |
|---|---|---|
| View logs | `docker logs <container-id>` | `kubectl logs <pod-name>` |
| Stream live (follow) | `docker logs -f <container-id>` | `kubectl logs -f <pod-name>` |
| Pod with multiple containers | n/a | `kubectl logs -f <pod-name> -c <container-name>` |

### Multi-Container Pods
Logs belong to a **specific container**, so with several containers in the pod you must say which one with `-c` (`--container`).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: event-simulator-pod
spec:
  containers:
    - name: event-simulator
      image: kodekloud/event-simulator
    - name: image-processor
      image: image-processor
```

```bash
kubectl logs -f event-simulator-pod -c event-simulator
```

> 📌 In the lecture, omitting `-c` fails and asks you to name a container. Newer kubectl versions instead default to the first container (or the one set by the `kubectl.kubernetes.io/default-container` annotation) and print a `Defaulted container ...` message. Always pass `-c` so you get the container you intend.

### Handy Extras (not in the lecture, but useful for troubleshooting)

| Command | Purpose |
|---|---|
| `kubectl logs <pod> --previous` (or `-p`) | Logs of the **previous** (crashed/restarted) container instance |
| `kubectl logs <pod> --tail=20` | Only the last 20 lines |
| `kubectl logs <pod> --all-containers=true` | Logs from every container in the pod |

> 📌 This basic `kubectl logs` is all that is needed for the CKAD. Advanced logging setups and third-party tools are optional extras.

---

## 31. Observability — Monitoring

### What Is Commonly Monitored

| Level | Typical metrics | What people want to know |
|---|---|---|
| **Node** | Number of nodes; how many are healthy (`Ready`); CPU, memory, network and disk usage | Is there enough capacity? Is a node failing or overloaded? Do we need more nodes? |
| **Pod** | Number of pods; pod status and restart counts; CPU and memory usage per pod | Which pods use the most resources? Are any crash-looping or stuck in `Pending`? Are requests/limits set sensibly? |
| **Application** | Request rate, error rate, response latency | Are users being served well? (Usually needs app-level tools, e.g. Prometheus) |

Typical questions monitoring answers:
- Is the cluster healthy, and is there room to schedule more workloads?
- Which node or pod is consuming the most CPU or memory?
- Are pods restarting or failing health checks?
- Is performance degrading over time? (This needs **historical** data.)

Quick checks you already have: `kubectl get nodes` (node health), `kubectl get pods` (status and `RESTARTS`), and `kubectl top` (current CPU and memory, see below).

> 📌 The metrics server covers only **current CPU and memory** of nodes and pods. It does **not** give network or disk metrics, application-level metrics, or history.

### Monitoring Solutions

Kubernetes has no full built-in monitoring solution, so you pick a tool. The usual options:

| Solution | Type | Notes |
|---|---|---|
| **Metrics Server** | Open source | Lightweight, in-memory, current CPU/memory only (covered below). Replaced the older, now-deprecated **Heapster** |
| **Prometheus** | Open source | Collects metrics into a time-series database, so you get **history**; has its own query language (PromQL) and alerting; often paired with Grafana dashboards |
| **Elastic Stack** (Elasticsearch, Logstash, Kibana, Beats) | Open source | Mainly log collection, search and visualization (as in the Filebeat sidecar example in [Section 27](#27-multi-container-pods)) |
| **Datadog** | Proprietary (SaaS) | Hosted monitoring platform |
| **Dynatrace** | Proprietary (SaaS) | Hosted monitoring and observability platform |

> 📌 For the CKAD, the Metrics Server and `kubectl top` are what you need. The others are good to recognize by name.

### Metrics Server
- **One metrics server per cluster.**
- It collects metrics from every **node and pod**, aggregates them, and keeps them **in memory only**.
- Because nothing is written to disk, there is **no historical data**. For history, use a more advanced monitoring solution (e.g. Prometheus, Datadog).

### Where the Metrics Come From

```mermaid
flowchart LR
    subgraph Node
        P["Pods"] --> C["cAdvisor<br/>(inside the kubelet)"]
    end
    C -->|"exposed via the Kubelet API"| M["Metrics Server<br/>(in memory)"]
    M --> K["kubectl top node / pod"]
```

- The **kubelet** runs on every node (it takes instructions from the API server and runs the pods).
- Inside the kubelet is **cAdvisor** (Container Advisor). It collects performance metrics from the pods and exposes them through the **Kubelet API**, so the metrics server can read them.

### Deploying the Metrics Server

| Environment | How |
|---|---|
| **Minikube** | `minikube addons enable metrics-server` |
| **Other clusters** | Clone the metrics-server GitHub repo and create the deployment files with `kubectl create -f` |

**Method shown in the lecture:**
```bash
git clone https://github.com/kubernetes-sigs/metrics-server.git
cd metrics-server
kubectl create -f deploy/1.8+/
```

**Current method** (what the project's README documents now):
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

> 📌 `deploy/1.8+/` is the folder layout of older versions of the repo. The current README documents the release manifest above (or the official Helm chart) instead, so that folder may not exist in a fresh clone.
- This deploys a set of **pods, services and roles** (in the `kube-system` namespace) so the metrics server can poll the nodes.
- Give it a little time to collect and process data before querying.

### Viewing Performance Metrics

| Command | Shows |
|---|---|
| `kubectl top node` | CPU and memory usage of each **node** |
| `kubectl top pod` | CPU and memory usage of each **pod** |

> ⚠️ `kubectl top` **needs the metrics server**. It is only a client for the Metrics API (`metrics.k8s.io`) that the metrics server provides. Without one it fails with `error: Metrics API not available`. Quick check: `kubectl get deployment metrics-server -n kube-system`.

Example output of `kubectl top node` (illustrative values):
```
NAME     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
master   166m         8%     1337Mi          68%
```
- CPU is shown in **millicores**: `166m` = 0.166 of a core, which was **8%** of that node's CPU in the lecture.

Handy extras (not in the lecture):

| Command | Purpose |
|---|---|
| `kubectl top pod -n <namespace>` (or `-A`) | Pods in a namespace, or in all namespaces |
| `kubectl top pod --sort-by=cpu` | Sort by `cpu` or `memory` to find the heaviest pods |
| `kubectl top pod <pod> --containers` | Break usage down per container |

---

## 32. Labels, Selectors & Annotations

### The Idea
- **Labels** are properties attached to each item (e.g. `class: mammal`, `color: green`).
- **Selectors** filter items by those labels, on one criterion (`color=green`) or several (green **and** a bird).
- It's the same idea as tags on videos/blogs or filters in an online store.

In Kubernetes you can end up with hundreds or thousands of objects (pods, services, ReplicaSets, Deployments). Labels let you group them by type, application or function, and selectors let you pick them out.

### Labels on an Object
Under `metadata.labels`, as key-value pairs (as many as you like):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    app: App1
    function: Front-end
spec:
  containers:
    - name: simple-webapp
      image: simple-webapp
```

> ⚠️ Label (and annotation) **values must be strings**. Quote numbers, e.g. `version: "1.0"`, otherwise validation fails.

### Selecting with `kubectl`

| Command | Purpose |
|---|---|
| `kubectl get pods --selector app=App1` (or `-l app=App1`) | Pods matching one label |
| `kubectl get pods -l app=App1,function=Front-end` | Pods matching **all** the listed labels (AND) |
| `kubectl get pods --show-labels` | Show each pod's labels as a column |
| `kubectl get all -l env=prod` | **All objects** (pods, services, Deployments, ReplicaSets, ...) with that label, not just pods |
| `kubectl get all -l env=prod,bu=finance,tier=frontend` | Same, matching several labels at once (AND) |
| `kubectl get all -l env=prod -A` | Same, across **all namespaces** |

> 📌 `kubectl get all` covers the common workload types (pods, services, Deployments, ReplicaSets, Jobs, ...) but **not every resource**. ConfigMaps, Secrets and PersistentVolumeClaims, for example, are not included. Only the current namespace is searched unless you add `-A`.
> 📌 `k` is a common shell alias for `kubectl`, so `k get all -l env=prod` works if you have it set up.

### How Kubernetes Uses Them Internally
Objects are connected to each other through labels and selectors.

```mermaid
flowchart LR
    RS["ReplicaSet<br/>selector: app=App1"] -->|"selects"| P["Pods<br/>labels: app=App1"]
    SVC["Service<br/>selector: app=App1"] -->|"selects"| P
```

**ReplicaSet**: labels appear in **two places**, a common beginner mistake.
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-webapp
  labels:                 # labels of the ReplicaSet itself
    app: App1
    function: Front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      app: App1           # must match the POD labels below
  template:
    metadata:
      labels:             # labels on the PODS
        app: App1
        function: Front-end
    spec:
      containers:
        - name: simple-webapp
          image: simple-webapp
```

| Labels at... | Belong to |
|---|---|
| `metadata.labels` (top) | The **ReplicaSet itself** (only matter if another object needs to find the ReplicaSet) |
| `spec.template.metadata.labels` | The **pods** it creates. The `selector` must match these |

- A single label is enough if it matches correctly.
- If other pods might share that label but do a different job, list **more than one** label in the selector so only the right pods are picked up.

**Service**: works the same way, its `selector` matches the labels on the pods:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: App1
  ports:
    - port: 80
      targetPort: 8080
```

### Annotations
- Labels and selectors **group and select** objects. **Annotations** only **record extra information** and are not used for selecting.
- Typical content: tool details (name, version, build information) or contact details (phone numbers, email addresses) used for integrations.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    app: App1
    function: Front-end
  annotations:
    buildversion: "1.34"
spec:
  containers:
    - name: simple-webapp
      image: simple-webapp
```

> 📌 `annotations` lives **inside `metadata`**, as a sibling of `name` and `labels` (same indentation).

---

## 33. Deployments — Updates, Rollouts & Rollbacks

Builds on [Section 6](#6-deployments).

### Rollouts and Revisions
- Creating a Deployment triggers a **rollout**. A rollout creates a new ReplicaSet and is recorded as a **revision** (revision 1).
- When you upgrade (e.g. a new container image version), a **new rollout** runs and a new revision is created (revision 2), and so on.
- Revisions let you track changes and **roll back** to an earlier version.

| Command | Purpose |
|---|---|
| `kubectl rollout status deployment/<name>` | Watch the status of a rollout |
| `kubectl rollout history deployment/<name>` | List the revisions of a Deployment |

> 📌 Only changes to the **pod template** (`spec.template`, e.g. the image or the pod labels) trigger a new rollout and revision. Scaling (changing `replicas`) does **not**.

### Deployment Strategies

| Strategy | Behavior | Downtime |
|---|---|---|
| **Recreate** | Destroy **all** old pods, then create all the new ones | **Yes**, between old pods going down and new ones coming up |
| **RollingUpdate** (**default**) | Replace pods **one by one**: take one old pod down, bring one new pod up | No, the upgrade is seamless |

```mermaid
flowchart LR
    subgraph Recreate
        R1["Old RS: 5 pods"] --> R2["Old RS scaled to 0<br/>(app is DOWN)"] --> R3["New RS scaled to 5"]
    end
    subgraph RollingUpdate["RollingUpdate (default)"]
        U1["Old RS: 5 pods<br/>New RS: 0 pods"] --> U2["Old RS -1, New RS +1<br/>(repeat one by one)"] --> U3["Old RS: 0 pods<br/>New RS: 5 pods"]
    end
```

Set the strategy in the Deployment spec (if omitted, it is `RollingUpdate`):
```yaml
spec:
  replicas: 5
  strategy:
    type: RollingUpdate     # or: Recreate
    rollingUpdate:          # only valid with RollingUpdate (values shown are the defaults)
      maxSurge: 25%
      maxUnavailable: 25%
  selector: ...
  template: ...
```
- `maxSurge`: how many extra pods may exist above the desired count during the update.
- `maxUnavailable`: how many pods may be unavailable during the update.

### Updating a Deployment

| Way | Command |
|---|---|
| Edit the definition file (image version, labels, ...), then apply | `kubectl apply -f deployment-definition.yaml` |
| Update the image directly | `kubectl set image deployment/myapp-deployment nginx-container=nginx:1.9.1` |

- Format of `set image`: `<container-name>=<new-image>`.
- Either way, a new rollout starts and a new revision is created.

> ⚠️ `kubectl set image` changes the live Deployment but **not** your definition file, so the file no longer matches the cluster. Be careful when you re-apply that file later.

### What Happens Under the Hood
- **Create**: the Deployment creates a ReplicaSet, which creates the pods.
- **Upgrade**: the Deployment creates a **new ReplicaSet** and deploys the new pods there, while taking pods down in the **old ReplicaSet**.
- You can see the difference with `kubectl describe deployment <name>` (Events section):
  - **Recreate**: the old ReplicaSet is scaled down to 0 first, then the new one is scaled up to 5.
  - **RollingUpdate**: the old ReplicaSet is scaled down one at a time while the new one is scaled up one at a time.
- `kubectl get replicasets` after an upgrade shows the old ReplicaSet with **0 pods** and the new one with **5**.

### Rolling Back
```bash
kubectl rollout undo deployment/<name>
```
- Destroys the pods in the new ReplicaSet and brings the old ones back up in the old ReplicaSet.
- `kubectl get replicasets` before and after shows the counts **reversed**:

| | Old ReplicaSet | New ReplicaSet |
|---|---|---|
| After upgrade (before rollback) | 0 pods | 5 pods |
| After rollback | 5 pods | 0 pods |

### Command Summary

| Command | Purpose |
|---|---|
| `kubectl create -f deployment-definition.yaml` | Create the Deployment |
| `kubectl get deployments` | List Deployments |
| `kubectl apply -f deployment-definition.yaml` | Update from the definition file |
| `kubectl set image deployment/<name> <container>=<image>` | Update the image |
| `kubectl rollout status deployment/<name>` | Check rollout status |
| `kubectl rollout history deployment/<name>` | Show revision history |
| `kubectl rollout undo deployment/<name>` | Roll back to the previous revision |

Handy extras (not in the lecture):

| Command | Purpose |
|---|---|
| `kubectl rollout undo deployment/<name> --to-revision=2` | Roll back to a specific revision |
| `kubectl rollout history deployment/<name> --revision=2` | Show the details of one revision |
| `kubectl rollout pause deployment/<name>` / `kubectl rollout resume deployment/<name>` | Pause to batch several changes, then resume to roll them out together |

### Worked Example (nginx)

**Create, check the rollout, look at the history:**
```bash
kubectl create deployment nginx --image=nginx:1.16
kubectl rollout status deployment nginx
# deployment "nginx" successfully rolled out

kubectl rollout history deployment nginx
# REVISION  CHANGE-CAUSE
# 1         <none>

kubectl rollout history deployment nginx --revision=1
# shows the pod template of revision 1 (labels, container image nginx:1.16, ...)
```
- `--revision=N` shows the pod template of that one revision, including its image.

**Recording the change cause:** `CHANGE-CAUSE` is `<none>` by default. `--record` saves the command you ran against the revision:
```bash
kubectl set image deployment nginx nginx=nginx:1.17 --record
kubectl edit deployment nginx --record
```
```
REVISION  CHANGE-CAUSE
1         <none>
2         kubectl set image deployment nginx nginx=nginx:1.17 --record=true
3         kubectl edit deployments. nginx --record=true
```

> ⚠️ `--record` is **deprecated**: kubectl prints `Flag --record has been deprecated, --record will be removed in the future`, although it is reported to still work. The alternative is the `kubernetes.io/change-cause` annotation. Set it right after the update and it is recorded against the current revision:
> ```bash
> kubectl annotate deployment nginx kubernetes.io/change-cause="upgrade to nginx 1.17"
> ```

**Undoing a change:**
```bash
kubectl rollout undo deployment nginx                    # back to the previous revision
kubectl rollout undo deployment nginx --to-revision=1    # back to a specific revision
kubectl describe deployment nginx | grep -i image:       # verify which image is live
```
- In the example, `undo` took the Deployment from revision 3 (`nginx:latest`) back to revision 2 (`nginx:1.17`).
- Rolling back **re-applies the old revision as a new, latest revision number**, and the old number disappears from the history. The history then looked like:
```
REVISION  CHANGE-CAUSE
1         <none>
3         kubectl edit deployments.apps nginx --record=true
4         kubectl set image deployment nginx nginx=nginx:1.17 --record=true
```
- `--to-revision=1` restored the original image (`nginx:1.16`).

---

## 34. Additional Deployment Strategies

Builds on [Section 33](#33-deployments--updates-rollouts--rollbacks).

- **Recreate** and **RollingUpdate** are the only options you can set in a Deployment's `strategy.type`.
- **Blue-green** and **canary** are **not** options you can set. You build them yourself from Deployments and Services (or, better, with a service mesh like Istio, which has its own course).

### Blue-Green

Deploy the **new** version (green) **alongside** the **old** one (blue):
1. 100% of the traffic still goes to **blue**.
2. Run tests against **green**.
3. When the tests pass, switch **all** traffic to green **at once**.

```mermaid
flowchart LR
    U["Users"] --> S["Service<br/>selector: version=v1"]
    S --> B["myapp (blue)<br/>pods: version=v1"]
    G["myapp-green<br/>pods: version=v2<br/>(being tested, no traffic)"]
    S -. "after the switch:<br/>selector version=v2" .-> G
```

**Implementation with plain Deployments and a Service.** The Service picks pods by a `version` label, so the switch is just changing the selector.

**1. Blue Deployment (current version, `v1`):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  replicas: 5
  selector:
    matchLabels:
      app: myapp
      version: v1
  template:
    metadata:
      labels:
        app: myapp
        version: v1
    spec:
      containers:
        - name: app-container
          image: myapp-image:1.0
```

**2. Service (sends traffic to `v1` pods):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
    version: v1          # switch this to v2 to cut over to green
  ports:
    - port: 80
      targetPort: 8080
```

**3. Green Deployment (new version, `v2`).** A separate Deployment with a new name, new image and new `version` label. It gets **no traffic yet**, so you can test it:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-green
  labels:
    app: myapp
spec:
  replicas: 5
  selector:
    matchLabels:
      app: myapp
      version: v2
  template:
    metadata:
      labels:
        app: myapp
        version: v2
    spec:
      containers:
        - name: app-container
          image: myapp-image:2.0
```

**4. Switch the traffic.** Change the Service selector from `version: v1` to `version: v2` and apply it. All traffic now goes to the pods of the green Deployment.

Handy extra (not in the lecture), to switch without editing the file:
```bash
kubectl patch service myapp-service -p '{"spec":{"selector":{"version":"v2"}}}'
```

> 📌 The blue Deployment is still running after the switch, so rolling back is just changing the selector back to `v1`. The price is that you run **two full copies** of the app while both exist.

### Canary

Deploy the **new** version next to the old one and send only a **small percentage** of the traffic to it:
1. Most traffic still goes to the old version (the **primary** Deployment).
2. Test the new version (the **canary** Deployment) on that small share of traffic.
3. If it looks good, **upgrade the primary** Deployment to the new version (e.g. with a normal rolling update) and **delete the canary** Deployment.

**Implementation with plain Deployments and a Service.** Two problems to solve:

| Problem | Solution |
|---|---|
| Send traffic from **one Service** to the pods of **both** Deployments | Give all pods a **common label** (e.g. `app: front-end`) and make the Service selector use only that label |
| Send only a **small share** to the canary | Run only a **few canary pods** (e.g. 1). A Service spreads traffic equally across all its pods |

With 5 primary pods and 1 canary pod, the Service has 6 pods: the primary gets about **83%** of the traffic and the canary about **17%**.

```mermaid
flowchart LR
    U["Users"] --> S["Service<br/>selector: app=front-end"]
    S -->|"~83%"| P["myapp-primary<br/>5 pods (v1)"]
    S -->|"~17%"| C["myapp-canary<br/>1 pod (v2)"]
```

**1. Primary Deployment (5 pods, `v1`):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-primary
  labels:
    app: myapp
spec:
  replicas: 5
  selector:
    matchLabels:
      app: front-end
      version: v1
  template:
    metadata:
      labels:
        app: front-end      # common label, used by the Service
        version: v1
    spec:
      containers:
        - name: app-container
          image: myapp-image:1.0
```

**2. Service (selects the common label only):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: front-end
  ports:
    - port: 80
      targetPort: 8080
```

**3. Canary Deployment (1 pod, new image, `v2`):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
  labels:
    app: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: front-end
      version: v2
  template:
    metadata:
      labels:
        app: front-end      # same common label, so the Service picks these pods up too
        version: v2
    spec:
      containers:
        - name: app-container
          image: myapp-image:2.0
```

> 📌 Each Deployment's own `selector` includes the unique `version` label so the two Deployments don't overlap. Only the **Service** selects on the shared `app` label.

**4. Finish:** once you trust the new version, update `myapp-primary` to the new image and remove the canary:
```bash
kubectl delete deployment myapp-canary
```

**Caveat**: with plain Kubernetes, the traffic split is controlled **only by the number of pods** in each Deployment. You can't say "send 1% to the canary" without about 100 pods in total. A service mesh like **Istio** lets you set the exact percentage regardless of pod count (even 1 pod each, split 1%/99%).

### Strategy Summary

| Strategy | How | Traffic to the new version | Downtime |
|---|---|---|---|
| **Recreate** | `strategy.type: Recreate` | All at once, after all old pods are destroyed | Yes |
| **RollingUpdate** (default) | `strategy.type: RollingUpdate` | Gradually, pod by pod | No |
| **Blue-green** | Two Deployments, switch the Service selector | None until the switch, then 100% at once | No |
| **Canary** | Two Deployments sharing a Service label, few canary pods | A small share first (set by the pod ratio) | No |

---

## 35. Jobs

### Two Kinds of Workloads
- **Long-running**: web servers, applications, databases. They run until you take them down.
- **Batch**: a specific task that runs and then **finishes** (a computation, image processing, analytics on a large dataset, generating a report and emailing it).

### Why a Plain Pod Isn't Enough
- **Docker**: a container runs the task, prints the result and exits. `docker ps -a` shows it as *Exited*, with the return code in brackets (`0` = success).
- **Kubernetes pod**: the container exits and the pod shows `Completed`, but Kubernetes **starts the container again**, over and over, until a threshold is reached. Kubernetes wants apps to live forever.
- The cause is the pod's **`restartPolicy`**, which defaults to `Always`.

| `restartPolicy` | Behavior |
|---|---|
| `Always` (default) | Restart the container whenever it exits |
| `OnFailure` | Restart only if the container fails (non-zero exit) |
| `Never` | Never restart |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: math-pod
spec:
  containers:
    - name: math-add
      image: ubuntu
      command: ['expr', '3', '+', '2']
  restartPolicy: Never
```

### Job vs ReplicaSet
- A **ReplicaSet** keeps a set number of pods running **at all times**.
- A **Job** runs pods **to completion** to get a given task done, creating as many pods as needed and making sure the work finishes successfully.

### Job Definition
The pod's `spec` goes under `spec.template`, just like in a ReplicaSet or Deployment.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: math-add-job
spec:
  template:
    spec:
      containers:
        - name: math-add
          image: ubuntu
          command: ['expr', '3', '+', '2']
      restartPolicy: Never
```
- The API version is `batch/v1` today. Verify it for your cluster version (see [Section 11](#11-kubectl-explain--api-resources): `kubectl api-resources`).
- In a Job, the pod's `restartPolicy` must be `Never` or `OnFailure`. The default `Always` is rejected.

| Command | Purpose |
|---|---|
| `kubectl create -f job-definition.yaml` | Create the Job |
| `kubectl get jobs` | List Jobs (the `COMPLETIONS` column shows e.g. `1/1`) |
| `kubectl get pods` | The Job's pod shows `Completed` with 0 restarts |
| `kubectl logs <pod-name>` | The task's output (its standard output) |
| `kubectl delete job <name>` | Delete the Job (**also deletes the pods** it created) |

> 📌 The addition example is just to learn the idea. Real Jobs usually put their result elsewhere, e.g. a processed image on a persistent volume, or an email with a report.

Handy extra (not in the lecture), generate a Job quickly:
```bash
kubectl create job math-add-job --image=ubuntu --dry-run=client -o yaml -- expr 3 + 2 > job.yaml
```

### Multiple Pods: `completions` and `parallelism`

| Field | Meaning | Default |
|---|---|---|
| `completions` | How many pods must **complete successfully** | `1` |
| `parallelism` | How many pods may run **at the same time** | `1` (one after another) |

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: random-error-job
spec:
  completions: 3
  parallelism: 3
  template:
    spec:
      containers:
        - name: random-error
          image: kodekloud/random-error
      restartPolicy: Never
```

- **`completions: 3`** runs pods **one after another**: the next one starts only after the previous one finishes. `kubectl get jobs` then shows a desired count of 3 and a successful count of 3.
- **If a pod fails**, the Job creates **new pods** until it reaches the required number of successful completions. In the lecture's `random-error` image (which randomly succeeds or fails), pods 1 and 3 succeed, pods 2, 4 and 5 fail, and the Job keeps going until 3 have succeeded.
- **`parallelism: 3`** creates 3 pods **at once**. If 2 succeed and only 1 more is needed, the Job creates only the pods still required, until the total reaches 3 completed pods.

```mermaid
flowchart LR
    J["Job<br/>completions: 3"] --> P1["Pod 1<br/>Completed"] --> P2["Pod 2<br/>Completed"] --> P3["Pod 3<br/>Completed"]
```

Handy extras (not in the lecture):

| Field | Purpose | Default |
|---|---|---|
| `backoffLimit` | Retries before the Job is marked as failed | `6` |
| `activeDeadlineSeconds` | Maximum time the Job may run before it is stopped | none |
| `ttlSecondsAfterFinished` | Automatically delete the Job after it finishes, after this many seconds | none |

---

## 36. CronJobs

Builds on [Section 35](#35-jobs).

A **CronJob** is a Job that runs on a **schedule**, like `crontab` in Linux. For example, a Job that generates a report and emails it: `kubectl create` would run it **once, immediately**, while a CronJob runs it **periodically**.

```mermaid
flowchart LR
    C["CronJob<br/>(schedule)"] -->|"creates on schedule"| J["Job"] --> P["Pod(s)"]
```

### Definition File

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: reporting-cron-job
spec:
  schedule: "*/1 * * * *"
  jobTemplate:
    spec:
      completions: 3
      parallelism: 3
      template:
        spec:
          containers:
            - name: reporting-tool
              image: reporting-tool
          restartPolicy: Never
```

- `kind: CronJob` (capital **C** and **J**).
- `spec.schedule`: a cron-style string saying when to run.
- `spec.jobTemplate`: the actual Job to run. Its `spec` is the **content of the Job definition's `spec`** (from [Section 35](#35-jobs)).

> ⚠️ The lecture says the API version is `batch/v1beta1`. That is out of date: CronJob became `batch/v1` in Kubernetes v1.21, and `batch/v1beta1` was removed in v1.25. Use `batch/v1`.

### Three `spec` Sections (be careful with the nesting)

| Level | Path | Holds |
|---|---|---|
| **CronJob** | `spec` | `schedule`, `jobTemplate` |
| **Job** | `spec.jobTemplate.spec` | `completions`, `parallelism`, `template` |
| **Pod** | `spec.jobTemplate.spec.template.spec` | `containers`, `restartPolicy` |

### Cron Schedule Format

Five fields, separated by spaces:

```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-6, Sunday = 0)
* * * * *
```

| Schedule | Meaning |
|---|---|
| `*/1 * * * *` | Every minute |
| `30 21 * * *` | Every day at 21:30 |
| `0 0 * * 0` | Every Sunday at midnight |

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f cron-job-definition.yaml` | Create the CronJob |
| `kubectl get cronjob` (or `cj`) | List CronJobs |
| `kubectl get jobs` / `kubectl get pods` | The Jobs and pods the CronJob creates on each run |

Handy extras (not in the lecture):

```bash
kubectl create cronjob reporting-cron-job --image=reporting-tool --schedule="*/1 * * * *" --dry-run=client -o yaml
```

| Field (under `spec`) | Purpose | Default |
|---|---|---|
| `concurrencyPolicy` | What to do if the previous run is still going: `Allow`, `Forbid` (skip the new run) or `Replace` | `Allow` |
| `successfulJobsHistoryLimit` | How many finished Jobs to keep | `3` |
| `failedJobsHistoryLimit` | How many failed Jobs to keep | `1` |
| `suspend` | Set to `true` to pause the schedule | `false` |

---

## 37. Network Policies

### Ingress vs Egress (networking basics)
- **Ingress** = traffic **coming in** to a server. **Egress** = traffic **going out** from it.
- You only look at the **direction in which the traffic originated**. The response going back (e.g. the reply to the user) doesn't count.

Example: a web server, an API server and a database.

```mermaid
flowchart LR
    U["Users"] -->|":80"| W["Web server"]
    W -->|":5000"| A["API server"]
    A -->|":3306"| D["Database server"]
```

| Server | Ingress rule | Egress rule |
|---|---|---|
| **Web** | Accept HTTP on port **80** (from users) | Allow traffic to the API server on port **5000** |
| **API** | Accept traffic on port **5000** (from the web server) | Allow traffic to the database on port **3306** |
| **Database** | Accept traffic on port **3306** (from the API server) | none needed |

### Kubernetes Default: Allow All
- Pods get IPs on a virtual network spanning all nodes and can reach each other by **IP, pod name or Service name**, with no extra routes. This is a requirement of the cluster's network solution.
- By default Kubernetes has an **all-allow** rule: **any pod can talk to any other pod or Service** in the cluster.
- So the web pod can reach the database pod directly. If security requires that to be blocked, use a **NetworkPolicy**.

### NetworkPolicy
- A **namespaced object**, like pods, ReplicaSets or Services.
- It is linked to pods with **labels and selectors** (`podSelector`) and only affects the pods it selects.
- Once a policy selects a pod, it **blocks all other traffic** of the listed `policyTypes` to that pod and allows only what its rules match.

Goal: only the API pod may reach the DB pod, on port 3306.

**Label the DB pod** (so the policy can select it):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db
  labels:
    role: db
spec:
  containers:
    - name: mysql
      image: mysql
```

**The policy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:              # which pods the policy applies to (the DB pod)
    matchLabels:
      role: db
  policyTypes:
    - Ingress               # Ingress, Egress, or both
  ingress:
    - from:
        - podSelector:      # who may connect (the API pod)
            matchLabels:
              name: api-pod
      ports:
        - protocol: TCP
          port: 3306
```

```mermaid
flowchart LR
    A["API pod<br/>name=api-pod"] -->|"allowed :3306"| D["DB pod<br/>role=db<br/>(db-policy)"]
    W["Web pod"] -. "blocked by db-policy" .-> D
```

| Part | Purpose |
|---|---|
| `spec.podSelector` | The pods the policy protects |
| `policyTypes` | `Ingress`, `Egress`, or both. Only the listed directions are restricted |
| `ingress[].from` | Who is allowed to send traffic in (selected by labels) |
| `ingress[].ports` | Which port(s) they may use |

> ⚠️ The lecture says the API version is `networking.io/v1`. The correct value is `networking.k8s.io/v1`.

| Command | Purpose |
|---|---|
| `kubectl create -f policy-definition.yaml` | Create the policy |
| `kubectl get networkpolicy` (or `netpol`) | List policies |
| `kubectl describe networkpolicy db-policy` | Show what a policy selects and allows |

### Walkthrough: Building the DB Policy Step by Step

Requirement: protect the **DB pod** so only the **API pod** can reach it, on port **3306**. The web and API pods are unrestricted.

1. **Select the DB pod** with `podSelector.matchLabels` (`role: db`). Traffic of the listed policy types to that pod is now blocked unless a rule allows it.
2. **Pick the policy type from the DB pod's point of view.** The API pod's request comes **in** to the DB, so that's **Ingress**.
   - The **reply** to an allowed request goes back **automatically**. You don't need a rule for it.
   - Only consider the direction in which the request **originates**.
   - A single policy can have `Ingress`, `Egress` or **both**.
3. **Add the `ingress` rule**: `from` (who may connect) and `ports` (TCP 3306 on the DB pod).

### The Three Selectors (used under `from` and `to`)

| Selector | Selects | Notes |
|---|---|---|
| `podSelector` | Pods by label | |
| `namespaceSelector` | **Namespaces** by label | The namespace must **already have that label** |
| `ipBlock` | An **IP range (CIDR)** | For sources/destinations **outside the cluster**, e.g. a backup server. Pod and namespace selectors can't match those |

**Setup used in all the examples below:**
- The **DB pod** (label `role: db`) and the policy are in the `default` namespace.
- The **API pods** (label `name: api-pod`) run in the `prod` namespace.
- The `prod` namespace has the label `name: prod`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    name: prod
```
(or label an existing namespace: `kubectl label namespace prod name=prod`)

> 💡 Every namespace also gets the label `kubernetes.io/metadata.name: <namespace-name>` automatically, so you can select by that without labeling anything yourself.

> ⚠️ The lecture says a bare `podSelector` would allow matching pods from **any namespace**. According to the Kubernetes docs, a `podSelector` on its own selects pods in the **same namespace as the NetworkPolicy**. Add a `namespaceSelector` to reach pods in other namespaces.

**1. `podSelector` + `namespaceSelector` together.** Only API pods that are **in the `prod` namespace** may reach the DB pod:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
          namespaceSelector:
            matchLabels:
              name: prod
      ports:
        - protocol: TCP
          port: 3306
```

**2. `namespaceSelector` alone.** **Every pod** in the `prod` namespace may reach the DB pod (the web pod too), and pods from other namespaces may not:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: prod
      ports:
        - protocol: TCP
          port: 3306
```

**3. `ipBlock`.** Only the external backup server may reach the DB pod:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.5.1/32
      ports:
        - protocol: TCP
          port: 3306
```

### Combining Selectors: AND vs OR

| Layout | Meaning |
|---|---|
| Selectors in the **same** list item (no extra dash) | **AND**: the source must match **all** of them |
| Selectors in **separate** list items (each starts with `-`) | **OR**: matching **any** one is enough |

**Example A: AND + OR.** Two rules in `from`. Rule 1 needs **both** selectors, rule 2 is an **alternative**:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:            # rule 1: api-pod pods AND in the prod namespace
            matchLabels:
              name: api-pod
          namespaceSelector:
            matchLabels:
              name: prod
        - ipBlock:                # rule 2 (OR): the backup server
            cidr: 192.168.5.1/32
      ports:
        - protocol: TCP
          port: 3306
```
Allowed sources: (an `api-pod` in `prod`) **OR** (the backup server).

**Example B: one extra dash changes everything.** The only change from Example A is a `-` in front of `namespaceSelector`. It now becomes its own rule:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:            # rule 1: api-pod pods in the policy's own namespace (default)
            matchLabels:
              name: api-pod
        - namespaceSelector:      # rule 2: ANY pod in the prod namespace
            matchLabels:
              name: prod
        - ipBlock:                # rule 3: the backup server
            cidr: 192.168.5.1/32
      ports:
        - protocol: TCP
          port: 3306
```
Now there are **three separate rules**, so traffic from far more sources is allowed (any pod in `prod`, not just API pods). A small indentation change has a big security impact, so check the dashes.

### Egress Rules

Use egress when the **DB pod itself starts** the connection. For example, an agent on the DB pod pushes backups to an external backup server.

- Add `Egress` to `policyTypes`.
- Add an `egress` section. It is the same as `ingress` but uses **`to`** instead of `from`.
- Under `to` you can use any of the same selectors (`podSelector`, `namespaceSelector`, `ipBlock`).

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
      ports:
        - protocol: TCP
          port: 3306
  egress:
    - to:
        - ipBlock:
            cidr: 192.168.5.1/32
      ports:
        - protocol: TCP
          port: 80
```

| Direction | Section | Source/destination field | Allows traffic that... |
|---|---|---|---|
| Ingress | `ingress` | `from` | comes **into** the selected pod |
| Egress | `egress` | `to` | goes **out of** the selected pod |

> 📌 Once `Egress` is in `policyTypes`, **only** the egress traffic you list is allowed from that pod. Everything else is blocked, including DNS lookups, so you need to allow those too. See the [section below](#restricting-egress-to-specific-services-and-allowing-dns).

### Restricting Egress to Specific Services (and Allowing DNS)

A very common real-world requirement: an `internal` app may talk **only** to the `payroll` and `db` services and nothing else. Locking down egress like this has one trap: you must **also allow DNS**, otherwise the app can no longer resolve those service names.

#### Why a restricted egress breaks DNS

How a pod reaches a Service by name:

```mermaid
flowchart LR
    I["internal pod<br/>(egress restricted)"] -->|"1. DNS query, port 53 (UDP/TCP)"| D["CoreDNS pods<br/>namespace: kube-system<br/>label: k8s-app=kube-dns"]
    I -->|"2. connect, e.g. port 8080"| P["payroll pods"]
    I -->|"3. connect, e.g. port 3306"| M["db pods"]
```

- The pod's `/etc/resolv.conf` points to the cluster DNS Service (`kube-dns` in `kube-system`), which forwards to the **CoreDNS pods**.
- Before every connection by name (`payroll-service`), the app first sends a **DNS query to CoreDNS**. That query is **egress traffic from the pod** too.
- Once egress is restricted, **only the destinations you list are allowed**. If CoreDNS is not listed, step 1 is blocked, names stop resolving, and connections by name fail **even to destinations you allowed**. (Connecting by IP would still work.)
- DNS uses port **53**: **UDP** normally, and **TCP** for large answers and fallback. Allow **both**.

**Solution: always add a DNS egress rule** next to your application rules.

#### Policies select pods, not Services

A NetworkPolicy **cannot select a Service**. For each destination "service" you write the rule in terms of its **backing pods**:
- the **labels** of those pods (for `podSelector`)
- the port the **pod listens on** (`targetPort`), **not** the Service's own `port`

#### Finding the right values

**Destination pods (the `payroll` and `db` services):**
```bash
kubectl get pods --show-labels         # labels of every pod
kubectl describe svc payroll-service   # read the Selector and TargetPort lines
kubectl describe svc db-service
```

| `describe svc` shows | Use it in the policy as |
|---|---|
| `Selector: name=payroll` | `podSelector.matchLabels: name: payroll` |
| `TargetPort: 8080/TCP` | `ports: - port: 8080` |
| `Port: 80/TCP` (the Service port) | not used |

**DNS (CoreDNS):** the DNS rule needs the **namespace label** and the **pod label** of CoreDNS. Read them from the cluster instead of guessing:
```bash
# 1. Labels of the kube-system namespace
kubectl get ns kube-system --show-labels
# NAME          STATUS   AGE   LABELS
# kube-system   Active   10d   kubernetes.io/metadata.name=kube-system

# 2. Labels of the CoreDNS pods
kubectl get pods -n kube-system --show-labels
# coredns-xxxxx   1/1   Running   ...   k8s-app=kube-dns,pod-template-hash=...

# 3. Confirm your selector matches them
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

| YAML field | Value | Where it comes from |
|---|---|---|
| `namespaceSelector.matchLabels` | `kubernetes.io/metadata.name: kube-system` | `LABELS` column of `kubectl get ns kube-system --show-labels` |
| `podSelector.matchLabels` | `k8s-app: kube-dns` | `LABELS` column of `kubectl get pods -n kube-system --show-labels` (the `coredns` pods) |

- Pick a **stable** label such as `k8s-app=kube-dns`, not `pod-template-hash`, which changes with every rollout.
- The CoreDNS pods keep the old `kube-dns` label (and the Service is still named `kube-dns`) for compatibility. See it with `kubectl get svc -n kube-system`.
- Other clusters may use different labels, so always check.

#### The complete policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: internal-policy
spec:
  podSelector:                  # the pod being restricted
    matchLabels:
      name: internal
  policyTypes:
    - Egress
  egress:
    - to:                       # rule 1: the database pods
        - podSelector:
            matchLabels:
              name: mysql
      ports:
        - protocol: TCP
          port: 3306
    - to:                       # rule 2: the payroll pods
        - podSelector:
            matchLabels:
              name: payroll
      ports:
        - protocol: TCP
          port: 8080
    - to:                       # rule 3: DNS (CoreDNS in kube-system)
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

Why it is written this way:
- **One rule per destination**, each with its own `ports`. The `ports` of a rule apply to **every** `to` entry in that rule, so merging the mysql and payroll pods into one rule with ports `3306` and `8080` would allow both ports to both pods.
- In rule 3, `namespaceSelector` and `podSelector` are in the **same** list item, so it is an **AND**: pods labeled `k8s-app=kube-dns` **in** `kube-system`. With an extra dash they would become an OR and allow far more (see *Combining Selectors* above).
- The `name: mysql` and `name: payroll` labels are examples. Read your real ones as shown above.

**Simpler (looser) DNS alternative**: a rule with only `ports` and no `to` allows port 53 to **any** destination:
```yaml
    - ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

#### Ingress (what happens to incoming traffic)

The policy above lists only `Egress` in `policyTypes`, so **ingress is not affected** and stays open: other pods and users can still reach the `internal` pod.

If your policy lists `Ingress` too, ingress is **denied by default** unless a rule allows it. To allow all ingress:
```yaml
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - {}                        # one empty rule = allow all ingress
```

> 📌 Always list `policyTypes` explicitly. If you omit it, Kubernetes always assumes `Ingress`, and also `Egress` only if the policy has an `egress` section.

#### Verify it

```bash
kubectl exec -it internal -- sh
# inside the pod (if the image has these tools):
nslookup payroll-service        # DNS works?
nc -zv payroll-service 8080     # allowed destination reachable?
nc -zv some-other-service 80    # should be blocked (times out)
```

#### Common Mistakes

| Mistake | Fix |
|---|---|
| Trying to select a **Service** | Select its **pods**: use the Service's `Selector` labels |
| Using the **Service port** | Use the pod's **`targetPort`** |
| Forgetting **DNS** | Allow UDP **and** TCP 53 to CoreDNS, or names won't resolve |
| Guessing the CoreDNS/namespace labels | Read them with `kubectl get ns kube-system --show-labels` and `kubectl get pods -n kube-system --show-labels` |
| Two `to` entries sharing one `ports` list | One rule (`- to` + `ports`) per destination |
| `Ingress` in `policyTypes` with no ingress rule | Add `ingress: - {}` or leave `Ingress` out |

### Enforcement Depends on the Network Solution (CNI)
- Network policies are **enforced by the cluster's network solution**, not by Kubernetes itself.
- Solutions that **support** them: **Kube-router, Calico, Romana, Weave Net** (and Cilium).
- **Flannel** did not support network policies at the time of the lecture. Always check your network solution's documentation.

> ⚠️ On a solution that doesn't support them, you can still create network policies **without any error**, but they are **not enforced**. A policy that "isn't working" may simply not be supported.

---

## 38. Ingress

### Why Ingress? (Services vs Ingress)

How exposing an online store grows without Ingress:

| Need | Without Ingress |
|---|---|
| App talks to its database | `ClusterIP` Service (`mysql-service`) |
| Reach the app from outside | `NodePort` Service (high port, e.g. `30080`): `http://<node-ip>:30080` |
| No IP address or port in the URL | DNS pointing to the nodes **plus** a proxy in front, forwarding port 80 to `30080` |
| On a public cloud | `LoadBalancer` Service: Kubernetes also provisions a **cloud load balancer** with an external IP |
| A second app (e.g. video streaming) on the same domain | Another `LoadBalancer` (**another paid load balancer**) **plus** yet another proxy to route by URL, reconfigured for every new service |
| HTTPS/SSL | Implemented in each app, or on the load balancer or proxy, in different places and ways |

**Ingress** solves this inside the cluster, as ordinary Kubernetes objects (YAML files you keep with the rest of your deployment files):
- **One externally accessible URL** that routes to different Services by **URL path** or **host name**.
- **SSL** configured in one place.
- Think of it as a **layer 7 (HTTP) load balancer built into the cluster**.

> 📌 You still have to **expose the Ingress controller itself** outside the cluster (a `NodePort` Service or a cloud load balancer). That is a **one-time** setup. After that, all routing and SSL rules live in Ingress resources.

### The Overall Flow

Two kinds of work, done at different times, by different people:

```mermaid
flowchart TB
    subgraph Setup["One-time setup (cluster infrastructure team, done once)"]
        SA["ServiceAccount + ClusterRole + ClusterRoleBinding<br/>permission to watch Ingress/Service/Endpoint objects cluster-wide"]
        CM["ConfigMap<br/>global nginx settings"]
        IC["Ingress controller (Deployment)<br/>runs nginx-ingress-controller,<br/>uses the ServiceAccount and ConfigMap"]
        SVC["Service (NodePort/LoadBalancer)<br/>exposes the controller outside the cluster"]
        SA --> IC
        CM --> IC
        IC --> SVC
    end
    subgraph PerApp["Per application (app team, repeated for every app)"]
        D["Deployment<br/>the app's pods"]
        S["Service (ClusterIP)<br/>exposes the app inside the cluster"]
        I["Ingress resource (any namespace)<br/>rules pointing at that Service"]
        D --> S --> I
    end
    I -.->|"watched by"| IC
```

1. **One-time setup**: deploy the controller once per cluster (ServiceAccount, ConfigMap, Deployment, Service). This is infrastructure, usually done by a platform/cluster admin, not repeated per app.
2. **Per application**: for every new app, you only add three ordinary objects — a Deployment, a (`ClusterIP`) Service, and an Ingress resource pointing at that Service. The already-running controller **watches for new Ingress resources** and reconfigures itself automatically. No new load balancer, no new proxy rule to hand-configure.

### Two Parts: Controller and Resources

| Part | What it is |
|---|---|
| **Ingress controller** | The solution you **deploy** (a reverse proxy/load balancer such as nginx, HAProxy or Traefik, plus extra logic that **watches the cluster for Ingress resources** and configures itself) |
| **Ingress resources** | The **rules** you define in YAML files (routes, hosts, paths) |

> ⚠️ A cluster has **no Ingress controller by default**. If you create Ingress resources without a controller, **nothing happens**.

Controller options: GCE (Google's layer 7 HTTP load balancer), nginx, Contour, HAProxy, Traefik, Istio.

> 📌 The nginx controller developed by the Kubernetes project (**Ingress NGINX**) was **retired in March 2026**: no more releases, bug fixes or security fixes. Existing installs keep working. The Kubernetes project recommends migrating to **Gateway API** (the newer replacement for Ingress) or another Ingress controller. The Ingress API itself is still available.

### Step 1 — One-Time Setup: Deploying the Controller

Four pieces, deployed once per cluster:

| Component | Purpose |
|---|---|
| **ServiceAccount** + **ClusterRole** + **ClusterRoleBinding** | Permissions the controller needs to **watch Ingress, Service and Endpoint objects across the cluster** and react when they change (see [Section 22](#22-service-accounts)) |
| **ConfigMap** | Global nginx settings (log path, keep-alive threshold, SSL settings, session timeout), **decoupled from the image**. Can be **empty** at first; add settings later without touching nginx config files |
| **Deployment** | Runs the controller itself (a special nginx build made for this job) |
| **Service** (`NodePort` or `LoadBalancer`) | Exposes the controller to the outside world — this is the **one entry point** for all apps behind it |

**ServiceAccount** (plus the matching ClusterRole/ClusterRoleBinding, not shown — see [Section 22](#22-service-accounts)):
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nginx-ingress-serviceaccount
```

**ConfigMap** (can be empty):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-configuration
```

**Deployment** (as in the lecture; for a real cluster use the current image/version of your chosen controller):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ingress-controller
spec:
  replicas: 1
  selector:
    matchLabels:
      name: nginx-ingress
  template:
    metadata:
      labels:
        name: nginx-ingress
    spec:
      serviceAccountName: nginx-ingress-serviceaccount
      containers:
        - name: nginx-ingress-controller
          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.21.0   # image used in the lecture (old version)
          args:
            - /nginx-ingress-controller          # the program inside the image
            - --configmap=$(POD_NAMESPACE)/nginx-configuration
            - --default-backend-service=$(POD_NAMESPACE)/default-backend-service
          env:
            - name: POD_NAME                     # the controller reads its own pod name...
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE                # ...and namespace
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
          ports:
            - name: http
              containerPort: 80
            - name: https
              containerPort: 443
```

**Why `--default-backend-service` is passed here:** if a request doesn't match **any** rule in **any** Ingress resource on the cluster, nginx needs **something** to send it to instead of just failing. This flag tells the controller which Service to use as that catch-all (typically one that returns a friendly 404 page). You deploy that Service yourself (see *Default Backend* further down) — this flag just tells the controller where to find it. Without it, an unmatched request gets nginx's own bare default page/error instead of your app's 404 page.

**Service** (selector links it to the Deployment's pods):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-ingress
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
    - port: 443
      targetPort: 443
      protocol: TCP
      name: https
  selector:
    name: nginx-ingress
```

> 💡 In practice you normally install a controller from its **official manifests or Helm chart** rather than writing these files by hand.

### Step 2 — Per Application: Deploy, Expose, Route

Once the controller is running, adding a new app is just three ordinary objects, same as any app without Ingress:

1. **Deploy your app** — a normal Deployment.
2. **Expose it internally** — a `ClusterIP` Service.
3. **Create an Ingress resource** (in any namespace) pointing at that Service.

No new load balancer, no new proxy config — the controller notices the new Ingress resource and routes accordingly.

### Ingress Resources

An Ingress resource is a **set of rules** applied to the controller. Traffic is routed to **Services**, never directly to pods.

> ⚠️ The lecture says the API version is `networking.io/v1`. The correct value is `networking.k8s.io/v1`.

**1. Single backend** (send all traffic to one Service, no rules):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear
spec:
  defaultBackend:
    service:
      name: wear-service
      port:
        number: 80
```

**2. Split by URL path** (one rule for one domain, several paths):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear-watch
spec:
  rules:
    - http:
        paths:
          - path: /wear
            pathType: Prefix
            backend:
              service:
                name: wear-service
                port:
                  number: 80
          - path: /watch
            pathType: Prefix
            backend:
              service:
                name: watch-service
                port:
                  number: 80
```

**3. Split by host name** (one rule per domain, a path in each):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear-watch
spec:
  rules:
    - host: wear.my-online-store.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: wear-service
                port:
                  number: 80
    - host: watch.my-online-store.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: watch-service
                port:
                  number: 80
```

| Splitting by... | Structure |
|---|---|
| **URL path** | **One rule**, several `paths` |
| **Host name** | **One rule per `host`**, usually one path each (each host rule can also have several paths) |

- A rule **without `host`** matches traffic for **any** host.
- To make several domain names reach the cluster, add multiple DNS entries all pointing to the **same Ingress controller Service**.

**`pathType`** is **required** on every path in `networking.k8s.io/v1`:

| `pathType` | Matches |
|---|---|
| `Prefix` | The path and everything below it, e.g. `/wear` matches `/wear` and `/wear/shirts` |
| `Exact` | Only exactly that path |
| `ImplementationSpecific` | Decided by the ingress controller |

### IngressClass — Why It's Needed

A cluster can have **more than one Ingress controller** installed (e.g. nginx for some apps, a cloud load balancer controller for others). `IngressClass` says **which controller** a given Ingress resource is meant for, so the right controller picks it up and ignores the rest.

**1. The controller registers an `IngressClass` for itself** (usually done once, as part of installing the controller):
```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx
spec:
  controller: k8s.io/ingress-nginx
```

**2. Each Ingress resource picks one** with `ingressClassName`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /wear
            pathType: Prefix
            backend:
              service:
                name: wear-service
                port:
                  number: 80
```

- With only **one** controller in the cluster, you can often omit `ingressClassName` and it still works, but setting it explicitly avoids ambiguity and is required once there is more than one controller.
- List what's available with `kubectl get ingressclass` (see *Checking Everything Is Working* below).

### Annotations — `rewrite-target` Example

Ingress controllers (nginx in particular) support extra behavior through **annotations** on the Ingress resource, since these controller-specific options don't fit the generic Ingress spec.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: critical-ingress
  namespace: critical-space
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - http:
        paths:
          - path: /pay
            pathType: Prefix
            backend:
              service:
                name: pay-service
                port:
                  number: 8080
```

**Why it's needed**: your app's Service often doesn't know or care about the URL prefix used to reach it from outside. The app behind `pay-service` serves requests at `/`, not at `/pay`. Without a rewrite, nginx forwards the full path `/pay` to the backend, which doesn't recognize it and returns a 404. `rewrite-target: /` tells nginx to **strip the matched path and replace it with `/`** before forwarding, so `/pay/invoices` reaches the backend as `/invoices`.

**How it works — it's a search-and-replace**: nginx takes whatever is in `rules.http.paths.path` (what the user typed) and replaces it with the value in `rewrite-target`, like calling `replace(path, rewrite-target)`.

| Example | `path` | `rewrite-target` | User visits | Backend receives |
|---|---|---|---|---|
| Simple | `/pay` | `/` | `/pay` | `/` |
| Simple | `/watch` | `/` | `/watch/episode1` | `/watch/episode1` *(only the matched `/watch` prefix is dropped — see caveat below)* |

> ⚠️ A plain `path: /watch` with `rewrite-target: /` only rewrites an **exact match** of `/watch` to `/`. Something like `/watch/episode1` is **not** fully handled by a simple prefix path this way — for that you need a **regex with a capture group**, shown next.

**Regex capture-group form**, for preserving part of the path:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: rewrite
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  rules:
    - host: rewrite.bar.com
      http:
        paths:
          - path: /something(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: http-svc
                port:
                  number: 80
```
- `path: /something(/|$)(.*)` is a **regex** with two capture groups: group 1 matches the `/` right after `/something` (or end of string), group 2 captures **everything after that**.
- `rewrite-target: /$2` means *replace the matched path with `/` followed by capture group 2* — i.e. keep whatever came after `/something/`.
- Example: `/something/foo/bar` → group 2 is `foo/bar` → backend receives `/foo/bar`. Visiting bare `/something` → group 2 is empty → backend receives `/`.
- This pattern needs `pathType: ImplementationSpecific` (nginx interprets the path as its own regex syntax, not a plain prefix).

> 📌 Older examples (including the official docs snippet above) use the deprecated `apiVersion: extensions/v1beta1` with `backend.serviceName`/`backend.servicePort`. On a current cluster use `networking.k8s.io/v1` with `backend.service.name`/`backend.service.port.number`, as in the first `rewrite-target` example earlier in this section.

- Use this whenever your Ingress path (e.g. `/pay`, `/wear`) is just a **routing prefix** added by Ingress, and the backend app itself was built to serve from `/`.
- If the backend app is already aware of and expects the `/pay` prefix, you don't need a rewrite.

### Default Backend (unmatched URLs)

If a request matches **none** of the rules, it goes to the **default backend**. You must provide that Service yourself (for example one that serves a friendly **404 Not Found** page), e.g. for a user visiting `/listen` or `/eat` when you have no such service.

```yaml
spec:
  defaultBackend:
    service:
      name: default-http-backend
      port:
        number: 80
  rules:
    - http:
        paths:
          - path: /wear
            pathType: Prefix
            backend:
              service:
                name: wear-service
                port:
                  number: 80
```

This per-Ingress `defaultBackend` only applies to **that one Ingress resource**. The controller-level `--default-backend-service` flag (Step 1 above) is the **fallback for the whole controller** when a request doesn't match any Ingress resource at all.

### Checking Everything Is Working

| Command | Shows |
|---|---|
| `kubectl get ingress -A` | Ingress resources in every namespace (name, class, hosts, address, ports) |
| `kubectl get ingressclass -A` | Registered `IngressClass` objects and which controller each maps to |
| `kubectl get pods -A` | All pods — look for the controller's pod among them |
| `kubectl get pods -A \| grep -iE 'nginx\|traefik\|haproxy\|contour\|kong\|envoy'` | Quickly spot a running ingress controller pod by common names |
| `kubectl describe ingress <name> -n <namespace>` | Rules, backends (path → Service), and the **Default backend** for one Ingress |

Example output:
```
$ kubectl get ingress -A
NAMESPACE   NAME                 CLASS    HOSTS   ADDRESS   PORTS   AGE
app-space   ingress-wear-watch   <none>   *                 80      13m

$ kubectl get ingressclass -A
NAME    CONTROLLER             PARAMETERS   AGE
nginx   k8s.io/ingress-nginx   <none>       14m
```

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f ingress.yaml` | Create the Ingress resource |
| `kubectl get ingress` (or `ing`) | List Ingress resources |
| `kubectl describe ingress <name>` | Show the rules, the backends (path to Service), and the **Default backend** |

### TLS Termination on an Ingress

Right now an app is reached over plain HTTP (`http://app.example.com`). **TLS termination** means the **Ingress controller** handles HTTPS encryption/decryption at the edge: clients connect via `https://`, the controller **decrypts** the traffic using a certificate, and forwards the request to the backend **Service as plain HTTP internally**. The app pod itself never needs to know anything about TLS or certificates.

```
Client --HTTPS (encrypted)--> [Ingress Controller: decrypts here] --HTTP (plain)--> app pod
```

**The certificate lives in a `kubernetes.io/tls` Secret**, which always holds exactly two keys:

| Key | Holds |
|---|---|
| `tls.crt` | The certificate |
| `tls.key` | The private key |

```bash
kubectl get secrets -A
# NAMESPACE   NAME      TYPE                 DATA   AGE
# webapp      app-tls   kubernetes.io/tls    2      8m9s
```
- `DATA 2` is exactly `tls.crt` + `tls.key`.
- Creating it from existing cert/key files:
  ```bash
  kubectl create secret tls app-tls --cert=path/to/cert.crt --key=path/to/key.key -n webapp
  ```

**Wiring it into the Ingress**: add a `tls` block under `spec`, alongside `rules`. The Ingress only needs the **Secret's name** — not the certificate contents.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: webapp
spec:
  tls:
    - hosts:
        - app.kodekloud.local
      secretName: app-tls
  rules:
    - host: app.kodekloud.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-app-service
                port:
                  number: 80
```

| Field | Purpose |
|---|---|
| `spec.tls` | A **list** — you can secure several hosts, each with its own Secret |
| `tls[].hosts` | Which host name(s) this certificate covers — should **match** a `host` under `rules` |
| `tls[].secretName` | The `kubernetes.io/tls` Secret holding `tls.crt` and `tls.key`, **in the same namespace** as the Ingress |

> ⚠️ The Secret **must be in the same namespace** as the Ingress resource. A Secret in another namespace is not visible to it.
> 📌 `spec.tls` only adds HTTPS. The `rules` section still decides the routing (path/host → Service) exactly as before — TLS and routing are independent parts of the same Ingress.
> 💡 For a real cluster, certificates are usually issued automatically (e.g. via **cert-manager**) rather than created by hand — but the resulting Secret is wired into the Ingress exactly this way.

### Forcing HTTP → HTTPS Redirects

With `tls` configured, the Ingress accepts **both** `http://` and `https://`. To make plain HTTP requests **automatically redirect** to HTTPS, add an annotation under `metadata.annotations`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: webapp
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  tls:
    - hosts:
        - app.kodekloud.local
      secretName: app-tls
  rules:
    - host: app.kodekloud.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-app-service
                port:
                  number: 80
```

- `nginx.ingress.kubernetes.io/ssl-redirect: "true"` is an **nginx-controller annotation** (note it must be the **string** `"true"`, in quotes, like any annotation value — see [Section 32](#32-labels-selectors--annotations)).
- As with `rewrite-target` (above), this is controller-specific behavior exposed through an **annotation** rather than a field in the generic Ingress `spec`, because it isn't part of the standard Ingress API.
- This only makes sense **once `spec.tls` is configured** for that host — there must be an HTTPS endpoint to redirect to.
- A different controller (e.g. Traefik) uses its **own** annotation prefix/key for the same behavior, not `nginx.ingress.kubernetes.io/...`. Always check the annotation reference for whichever controller is actually running in your cluster (see *Checking Everything Is Working* above to find out which one that is).

### Creating an Ingress Imperatively (k8s 1.20+)

Format: `kubectl create ingress <ingress-name> --rule="host/path=service:port"`

```bash
# a single host and path
kubectl create ingress ingress-test --rule="wear.my-online-store.com/wear*=wear-service:80"

# multiple paths, same host (repeat --rule)
kubectl create ingress ingress-wear-watch \
  --rule="/wear*=wear-service:80" \
  --rule="/watch*=watch-service:80" \
  --dry-run=client -o yaml
```
- `host` is optional in a rule (`/wear*=wear-service:80` matches any host).
- A path ending in `*` gets `pathType: Prefix`; without it, `pathType: Exact`.
- Other flags: `--default-backend=svc:port`, `--class=<ingress-class>`, `--annotation <key>=<value>`.

---

## 39. Docker Storage: Layers, Volumes & Drivers

> Foundational for Kubernetes storage (Volumes, PV/PVC). Covers two Docker concepts: **storage drivers** (the layered filesystem) and **volume drivers** (persisting data).

### Where Docker Stores Data
Everything lives under `/var/lib/docker/`:

| Folder | Holds |
|---|---|
| `containers/` | Files related to containers |
| `image/` | Files related to images |
| `volumes/` | Volumes created by containers |

### Layered Architecture (recap from Section 12)
- Each Dockerfile instruction creates a **new layer**, storing only the diff from the one before.
- **Layers are cached and reused across images.** A second app that shares the same base OS and dependencies (same first N instructions) **reuses those layers** from the first build and only builds the layers that differ (its own source code, entry point).
- Updating only the application source code similarly reuses every earlier layer and rebuilds just the final one(s) — this is why rebuilds after a small code change are fast.

```mermaid
flowchart BT
    L1["Layer 1: base OS (ubuntu)"] --> L2["Layer 2: apt packages"] --> L3["Layer 3: pip dependencies"] --> L4A["App A: source code + entrypoint"]
    L3 --> L4B["App B: different source code + entrypoint"]
```

### Image Layers vs the Container Layer

| Layer | Created when | Writable? | Lifetime |
|---|---|---|---|
| **Image layers** | `docker build` | **Read-only** | Permanent (only changes with a new build) |
| **Container layer** | `docker run` | **Read-write** | Only as long as the **container** exists — deleted with it |

- All containers created from the same image **share** that image's read-only layers.
- The container layer stores anything the running container creates or changes: logs, temp files, user-modified files.

### Copy-on-Write
Image layers are read-only, so how can a container "edit" a file that's part of the image (e.g. app source code)? Docker uses **copy-on-write**:
1. The file requested for editing exists only in a read-only image layer.
2. Before the write happens, Docker **copies that file into the writable container layer**.
3. All further changes happen on **that copy**, in the container layer — the original in the image is untouched.

The image itself never changes; only `docker build` can do that.

> ⚠️ **Deleting the container deletes the container layer** — any files created or modified there (including copy-on-write copies) are lost. For data that must survive, use a **volume**.

### Volumes (persisting data)

**Volume mount** — Docker manages the location, under `/var/lib/docker/volumes/`:
```bash
docker volume create data_volume
docker run -v data_volume:/var/lib/mysql mysql
```
- If the volume isn't created ahead of time, `docker run -v <name>:<path> ...` **auto-creates** it under `/var/lib/docker/volumes/`.

**Bind mount** — mount an existing directory from **anywhere** on the host:
```bash
docker run -v /data/mysql:/var/lib/mysql mysql
```

| Type | Source location | Created by |
|---|---|---|
| **Volume mount** | `/var/lib/docker/volumes/<name>` (Docker-managed) | Docker (auto, or via `docker volume create`) |
| **Bind mount** | Any path on the host you specify | You (must already exist) |

**Modern syntax**: `-v` is the old, terse style. `--mount` is the **preferred**, more verbose, key=value style:
```bash
docker run --mount type=bind,source=/data/mysql,target=/var/lib/mysql mysql
```

| `--mount` key | Meaning |
|---|---|
| `type` | `bind` or `volume` |
| `source` | Path/name on the host |
| `target` | Path inside the container |

### Storage Drivers
**Storage drivers** implement the layered filesystem: maintaining layers, creating the writable container layer, and handling copy-on-write.

| Driver | Notes |
|---|---|
| AUFS | Default on Ubuntu |
| Overlay / Overlay2 | Common modern default on many distros |
| Device Mapper | Common on Fedora/CentOS (AUFS not available there) |
| Btrfs, ZFS | Available depending on host filesystem |

- Docker **auto-selects** the best available driver for the host OS.
- Different drivers have different performance/stability trade-offs — check the Docker docs when choosing deliberately.

### Volume Drivers (plugins)

**Volumes are not handled by storage drivers** — they are handled by **volume driver plugins**, a separate pluggable system.

- The **default** volume driver is `local`: it creates volumes on the Docker host, stored under `/var/lib/docker/volumes/` (exactly what the examples above used).
- Other volume driver plugins let a container's volume live on **third-party/cloud storage** instead of the local disk: Azure File Storage, Convoy, DigitalOcean Block Storage, Flocker, Google Compute Persistent Disks, GlusterFS, NetApp, REX-Ray, Portworx, VMware vSphere Storage, and others.
- Some plugins support **multiple backends** — e.g. **REX-Ray** can provision storage on AWS EBS, AWS S3, EMC storage arrays (Isilon, ScaleIO), Google Persistent Disk, or OpenStack Cinder.

**Using a specific volume driver:**
```bash
docker run --volume-driver rexray/ebs --mount src=ebs-vol,target=/var/lib/mysql mysql
```
- This creates the container with a volume **provisioned in the cloud** (e.g. an AWS EBS volume) instead of local disk.
- When the container exits (or is destroyed), the **data is still safe** in the cloud, independent of the Docker host.

> 📌 This cloud-backed volume idea is the direct ancestor of Kubernetes' own storage model (Volumes, Persistent Volumes, Storage Classes), covered next.

---


## 40. Kubernetes Volumes

### The Problem (same as Docker)
- Pods, like Docker containers, are **transient**: created to do work and then deleted.
- Data **inside** a pod is deleted along with the pod.
- **Solution**: attach a **Volume** to the pod. Data written there survives the pod's deletion.

### A Simple Example
A pod generates a random number and writes it to `/opt/number.out`. Without a volume, the number is lost when the pod is deleted.

**1. Define a volume** (here, backed by a directory on the host):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: random-number-generator
spec:
  containers:
    - name: alpine
      image: alpine
      command: ["/bin/sh", "-c"]
      args: ["shuf -i 0-100 -n 1 > /opt/number.out"]
      volumeMounts:
        - mountPath: /opt
          name: data-volume
  volumes:
    - name: data-volume
      hostPath:
        path: /data
        type: Directory
```

| Part | Purpose |
|---|---|
| `spec.volumes` | Defines the volume(s) available to the pod (here, `data-volume` backed by `/data` on the **host**) |
| `spec.containers[].volumeMounts` | **Mounts** a defined volume into a path **inside the container** (here, `/opt`) |

- The container writes to `/opt/number.out`, which (because of the mount) is actually written to `/data/number.out` **on the node**.
- When the pod is deleted, the file still exists on the host — the volume outlived the pod.
- `volumes[].name` and `volumeMounts[].name` must **match** — same pattern as every other volume usage in these notes (ConfigMap/Secret volumes in [Section 16](#16-configmaps)/[Section 17](#17-secrets), the manual service-account token volumes in [Section 22](#22-service-accounts)).

### Volume Storage Backends

**`hostPath`** (what the example above uses) stores data in a directory **on the node itself**.

> ⚠️ **Not recommended on a multi-node cluster.** A pod using `hostPath: /data` expects that data to be there regardless of which node it lands on, but each node's `/data` is **a different, unrelated directory** — there's no automatic replication between nodes. This only reliably works on a **single-node** cluster (or with external, replicated storage configured separately).

For multi-node clusters, Kubernetes supports many **external storage backends** instead, e.g.: NFS, GlusterFS, Flocker, Fibre Channel, CephFS, ScaleIO, or cloud options like **AWS EBS**, **Azure Disk/Files**, **Google Persistent Disk**.

**Example: AWS EBS instead of `hostPath`** — just swap out the backend field under `volumes`:
```yaml
  volumes:
    - name: data-volume
      awsElasticBlockStore:
        volumeID: <volume-id>
        fsType: ext4
```
Everything else (the `volumeMounts` in the container) stays the same — only **where the volume's data physically lives** changes.

> 📌 This is the plain Kubernetes **Volume** object: simple, but you configure the exact storage backend separately in **every pod** that needs it. The next lecture (**Persistent Volumes**) centralizes that configuration so pods don't need to know the storage details themselves.

---

## 41. Persistent Volumes

Builds on [Section 40](#40-kubernetes-volumes).

### The Problem
With plain Volumes, **every pod definition** has to configure its own storage backend. In a large environment with many users and many pods:
- Every pod needs the storage details duplicated in its own definition file.
- Any change to the storage configuration must be repeated across **every** pod that uses it.

### The Solution
A **PersistentVolume (PV)** is a **cluster-wide pool of storage**, configured once (usually by an **administrator**), independent of any one pod. Users then **carve out a piece of it** using a **PersistentVolumeClaim** ([Section 42](#42-persistent-volume-claims)), instead of configuring storage themselves in every pod.

```mermaid
flowchart LR
    A["Administrator"] -->|creates| PV["PersistentVolume<br/>(cluster-wide storage pool)"]
    U["User / pod"] -->|claims a piece via| PVC["PersistentVolumeClaim"]
    PVC -.->|bound to| PV
```

### Creating a PersistentVolume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-vol1
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 1Gi
  hostPath:
    path: /tmp/data
```

| Field | Purpose |
|---|---|
| `spec.accessModes` | How the volume may be mounted (see below) |
| `spec.capacity.storage` | How much storage is reserved for this PV (e.g. `1Gi`) |
| `spec.hostPath` (or another backend) | Where the storage actually lives — same backend options as plain Volumes ([Section 40](#40-kubernetes-volumes)): `hostPath`, `awsElasticBlockStore`, NFS, etc. |

### Access Modes

| Mode | Meaning |
|---|---|
| `ReadOnlyMany` | Mounted read-only by many nodes at once |
| `ReadWriteOnce` | Mounted read-write by a **single** node at a time |
| `ReadWriteMany` | Mounted read-write by many nodes at once |

> 📌 The lecture also mentions a plain "read only" mode; the actual supported value is `ReadOnlyMany` (there is no single-node-only read-only mode as a separate value).

### Backend
The example above uses `hostPath`, exactly like a plain Volume.

> ⚠️ Same caveat as [Section 40](#40-kubernetes-volumes): `hostPath` is **not suitable for production / multi-node clusters** — it ties storage to one specific node's local disk.

Swap in a real backend the same way as with plain Volumes, e.g. AWS EBS:
```yaml
  awsElasticBlockStore:
    volumeID: <volume-id>
    fsType: ext4
```

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f pv-definition.yaml` | Create the PersistentVolume |
| `kubectl get persistentvolume` (or `pv`) | List PersistentVolumes |

---

## 42. Persistent Volume Claims

Builds on [Section 41](#41-persistent-volumes).

- **PV (PersistentVolume)** and **PVC (PersistentVolumeClaim)** are **two separate objects**.
- An **administrator** creates PVs (the storage pool). A **user** creates PVCs to **claim** a piece of that storage for their application.
- Kubernetes **binds** a PVC to a PV automatically, based on the claim's requested properties.

### How Binding Works
When a PVC is created, Kubernetes looks for a PV that satisfies it:

| Matched on | Notes |
|---|---|
| **Capacity** | The PV must have **at least** the requested amount |
| **Access modes** | Must match what the claim asks for |
| Other properties | Volume modes, storage class, etc. |

- **One PVC binds to exactly one PV** (1:1) — no other claim can use the remaining space in that volume, even if there's some left over.
- If **several** PVs could satisfy a claim, **labels and selectors** can be used on the PVC to bind to a **specific** one.
- A **smaller claim can bind to a larger volume** if it's the best (or only) match available — the rest of that volume's capacity is then unusable by anyone else.
- If **no PV** currently satisfies a claim, the PVC stays in **`Pending`** until a suitable PV becomes available, at which point it **binds automatically**.

### Creating a PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myclaim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

- Using the PV from [Section 41](#41-persistent-volumes) (`accessModes: ReadWriteOnce`, `capacity: 1Gi`): this claim's access mode matches, and 500Mi fits within the PV's 1Gi, so Kubernetes binds them — even though the claim asked for less than the PV provides.

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f pvc-definition.yaml` | Create the PVC |
| `kubectl get persistentvolumeclaim` (or `pvc`) | List PVCs and see their status (`Pending` / `Bound`) and which PV they're bound to |
| `kubectl get persistentvolume` (or `pv`) | Check the PV's status too — it also shows as `Bound` |
| `kubectl delete persistentvolumeclaim <name>` (or `pvc`) | Delete the PVC |

### What Happens to the PV When Its PVC Is Deleted?

Controlled by `spec.persistentVolumeReclaimPolicy` on the **PV**:

| Policy | Behavior |
|---|---|
| **Retain** (default) | The PV **remains**, holding its data, until an **administrator manually deletes** it. It is **not** reusable by another claim in the meantime |
| **Delete** | The PV (and typically its underlying storage) is **deleted automatically** as soon as the claim is deleted |
| **Recycle** ⚠️ **deprecated** | The PV's data was wiped (`rm -rf` on the volume's contents via a short-lived recycler pod) so it could be reused by a new claim |

> ⚠️ **Why `Recycle` is deprecated**: it only did a best-effort, file-level wipe. It didn't guarantee secure erasure, didn't handle snapshots or provider metadata, and only worked for a handful of plugins (EBS, GCE PD, Azure Disk, NFS, etc.). Proper cleanup needs unmounting, detaching, filesystem reformatting, snapshot/retention handling, encryption key rotation, or provider-level delete calls — a plain `rm -rf` can leave inode metadata behind or fail on permissions.
> 📌 The modern replacement is **dynamic provisioning** with a **StorageClass** and **CSI drivers** (covered next) — storage is provisioned and cleaned up properly by the driver itself, instead of relying on a manual reclaim policy.

### Using a PVC in a Pod

Reference the PVC's **name** under `persistentVolumeClaim` in the pod's `volumes` section — same `volumes` + `volumeMounts` pattern as every other volume type in these notes:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: myfrontend
      image: nginx
      volumeMounts:
        - mountPath: "/var/www/html"
          name: mypd
  volumes:
    - name: mypd
      persistentVolumeClaim:
        claimName: myclaim
```

| Field | Purpose |
|---|---|
| `volumes[].persistentVolumeClaim.claimName` | The **name of the PVC** to use (`myclaim`, from [this section](#42-persistent-volume-claims)) |
| `volumes[].name` ↔ `volumeMounts[].name` | Must **match** (here, `mypd`) — links the volume to where it's mounted in the container |

> 📌 Same pattern in a **Deployment or ReplicaSet**: add this `volumes`/`volumeMounts` pair to the **pod template section** (`spec.template.spec`), exactly as for a plain pod.

---

## 43. Storage Classes

Builds on [Sections 41](#41-persistent-volumes) and [42](#42-persistent-volume-claims).

### The Problem: Static Provisioning
With a plain PV/PVC setup backed by cloud storage (e.g. a Google Cloud persistent disk), **you** must:
1. Manually **provision the disk** on the cloud provider first.
2. Manually create a **PV definition** that references that same disk.
3. Only then can a PVC bind to it.

Every time an app needs storage, someone repeats this by hand. This is called **static provisioning**.

### The Solution: Dynamic Provisioning
A **StorageClass** defines a **provisioner** that **automatically creates the underlying disk and the PV** whenever a PVC asks for that class. No more manually provisioning disks or writing PV definitions. This is **dynamic provisioning**.

```mermaid
flowchart LR
    SC["StorageClass<br/>(provisioner: kubernetes.io/gce-pd)"] -.->|used by| PVC["PVC<br/>storageClassName: google-storage"]
    PVC -->|"on creation, triggers"| P["Provisioner creates:<br/>1. the disk on the cloud<br/>2. a matching PV"]
    P --> B["PVC automatically bound to the new PV"]
```

### Creating a StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: google-storage
provisioner: kubernetes.io/gce-pd
parameters:
  type: pd-standard
  replication-type: none
```

- `provisioner`: which backend creates the storage. Many exist, not just GCE: AWS EBS, Azure Disk, Azure File, CephFS, Portworx, ScaleIO, and others.
- `parameters`: **provisioner-specific** options. For Google Persistent Disk: `type` (`pd-standard` or `pd-ssd`) and `replication-type` (`none` or `regional-pd`). Other provisioners have their own parameter sets.

> ⚠️ The lecture says the API version is `storage.io/v1`. The correct value is `storage.k8s.io/v1`.

### `volumeBindingMode` — When the PV Actually Gets Bound/Provisioned

An optional field on the StorageClass controlling **when** binding (and, for dynamic provisioning, the actual volume creation) happens:

| Value | Behavior |
|---|---|
| `Immediate` (default if unset) | The PV is bound/provisioned **as soon as the PVC is created** — before any pod requesting it is even scheduled |
| `WaitForFirstConsumer` | Binding/provisioning is **delayed until a pod** using the PVC is actually **scheduled** |

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: google-storage
provisioner: kubernetes.io/gce-pd
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: pd-standard
  replication-type: none
```

- **Why `WaitForFirstConsumer` matters**: with `Immediate`, a volume could get provisioned/bound in a location (e.g. an availability zone, or — for local volumes — a specific node) that the pod **can't actually use** once it's scheduled elsewhere. Delaying until the pod is scheduled lets the scheduler's node choice **inform** where the volume ends up, avoiding that mismatch.
- This is exactly why **local-volume** StorageClasses (`no-provisioner`, see above) almost always use `WaitForFirstConsumer` — the PV is tied to one specific node, so binding has to wait until it's known **which** node the pod will actually land on.
- For cloud-backed, zone-flexible storage, `Immediate` is often fine; it only becomes a real problem when the volume's location is constrained in a way the scheduler needs to account for.

### `no-provisioner` + `WaitForFirstConsumer` Together — Why This Pairing Exists

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: delayed-volume-sc
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

- `kubernetes.io/no-provisioner` is a **placeholder value, not a real plugin** — it tells Kubernetes *"no controller will dynamically create PVs for this class; an admin is handling that manually."* ([Section 43](#43-storage-classes) above, `local-storage` example.)
- This can seem pointless at first — if nothing gets dynamically provisioned, why have a StorageClass at all? Because a StorageClass isn't **only** for dynamic provisioning — it also carries **binding behavior** (`volumeBindingMode`), which matters even when every PV is pre-created by hand.

**The problem this combination solves**, specifically for manually pre-created, node-local PVs:
1. An admin pre-creates PVs, each pinned to a **specific node** (via `nodeAffinity`) — this is raw local disk, so there's no cloud API to provision it dynamically.
2. **Without** a StorageClass controlling binding mode, the default is `Immediate`.
3. With `Immediate`, a PVC binds to **any** matching PV **as soon as it's created** — regardless of which node that PV happens to live on.
4. That's broken for local storage: the PVC could bind to a PV on **Node A**, but the scheduler then places the pod on **Node B** (based on CPU/memory/other constraints) — and the pod can't reach its volume at all.

**The fix**: assign this StorageClass (with `no-provisioner`) to those manually-created PVs, and set `volumeBindingMode: WaitForFirstConsumer`. Binding is then delayed until a pod actually requests the PVC **and gets scheduled** — so Kubernetes can pick a PV that's already on **the same node** the pod landed on.

> 📌 In short: `no-provisioner` = "I'm not creating volumes for you automatically; an admin is." The StorageClass exists purely to **carry the `WaitForFirstConsumer` policy**, which is what actually makes node-local storage work correctly.

### Using a StorageClass in a PVC

Just add `storageClassName`, pointing at the StorageClass's name — **no PV definition needed at all**:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myclaim
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: google-storage
  resources:
    requests:
      storage: 500Mi
```

- You still create a **PVC** as before — that part doesn't change.
- The difference: the **PV and the disk it's backed by are created automatically** by the StorageClass's provisioner, instead of you creating them by hand ahead of time.
- The pod then uses this PVC exactly as in [Section 42](#42-persistent-volume-claims) (`volumes[].persistentVolumeClaim.claimName`).

**Some StorageClass names you'll commonly see** (the exact name depends entirely on what's installed on the cluster — these are just common defaults/examples, not fixed Kubernetes constants):

| `storageClassName` | Typically found on |
|---|---|
| `standard` | GKE (Google Kubernetes Engine) default |
| `gp2` / `gp3` | AWS EKS, backed by EBS |
| `managed-premium` / `default` | Azure AKS |
| `local-path` | Minikube, k3s, Rancher (Rancher's local-path-provisioner — dynamic, despite the name) |
| `local-storage` | A manually pre-provisioned local-volumes class ([Section 43](#43-storage-classes) above — **no dynamic provisioning**) |
| `google-storage` | A custom example name used earlier in these notes, not a real built-in class |

> 📌 Always check what actually exists on your cluster with `kubectl get storageclass` rather than assuming a name — the ones above are common in practice, but every cluster is free to name and configure its own.

### "Classes" of Storage
The name "storage **class**" reflects that you can define multiple classes representing different service tiers, e.g.:

| Class | Disk type | Replication |
|---|---|---|
| `silver` | Standard disk | None |
| `gold` | SSD | None |
| `platinum` | SSD | Regional (replicated) |

A PVC then simply requests the class of storage it needs via `storageClassName`, without the user needing to know the underlying provisioning details.

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f storageclass-definition.yaml` | Create the StorageClass |
| `kubectl get storageclass` (or `sc`) | List StorageClasses |

> 💡 A cluster can mark one StorageClass as the **default** (via the `storageclass.kubernetes.io/is-default-class: "true"` annotation). A PVC with no `storageClassName` uses that default automatically, if one exists.

### Spotting a StorageClass with NO Dynamic Provisioning

```bash
kubectl get sc
# NAME                        PROVISIONER                     RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
# local-path (default)        rancher.io/local-path           Delete          WaitForFirstConsumer   false                  17m
# local-storage               kubernetes.io/no-provisioner    Delete          WaitForFirstConsumer   false                  56s
# portworx-io-priority-high   kubernetes.io/portworx-volume   Delete          Immediate              false                  56s
```

- Check the **`PROVISIONER`** column. `kubernetes.io/no-provisioner` means exactly that: **no dynamic provisioner** is wired up for this StorageClass — nothing automatically creates a PV when a PVC requests it (contrast with `rancher.io/local-path` or `kubernetes.io/portworx-volume` above, which are **real** provisioners capable of dynamic provisioning).
- `no-provisioner` is the standard marker for **local volumes**: an administrator must **manually pre-create** PVs pointing at specific disks/paths on specific nodes. A PVC using this class just **binds to one of those pre-created PVs** — nothing gets provisioned on demand.
- This is also why such a StorageClass typically uses **`WaitForFirstConsumer`** as its `VOLUMEBINDINGMODE`: since the PV is tied to a specific **node**, binding is deliberately delayed until a pod is actually scheduled, to make sure the PVC binds to a PV that's genuinely local to that pod's node.

---

## 44. StatefulSets — Why They Exist

### The Scenario: MySQL Replication
A single-master, multi-slave MySQL setup (one common topology): writes go to the **master**, reads can go to the master **or** any **slave**.

```mermaid
flowchart TB
    M["Master<br/>(mysql-0)"]
    S1["Slave 1<br/>(mysql-1)"]
    S2["Slave 2<br/>(mysql-2)"]
    M -->|"1. initial clone"| S1
    M -->|"2. continuous replication"| S1
    S1 -->|"3. initial clone (not from master, to save its resources)"| S2
    M -->|"4. continuous replication"| S2
```

Setting this up has a required **order**:
1. The **master** must come up **first**.
2. **Slave 1** comes up, does an initial **clone from the master**, then starts **continuous replication** from the master.
3. **Slave 2** comes up, clones from **slave 1** (not the master — cloning from the master every time would strain the master's resources, especially network), then also enables continuous replication **from the master**.
4. Both slaves are configured with the **master's address**, so they know where to replicate from.

### Why a Deployment Can't Do This

| Requirement | Why a Deployment fails here |
|---|---|
| Master must start **before** the slaves, slave 1 before slave 2 | A Deployment starts **all pods at the same time**, with no ordering |
| Need to tell pods apart (which is master, which is slave 1/2) | Deployment pods get **random names** |
| Slaves need a **stable, unchanging address** for the master | Pod **IPs change** when a pod is recreated, and a replacement pod in a Deployment gets a **new random name** too |

If the "master" pod crashes and the Deployment recreates it, the replacement has a brand-new name — any slave configured to point at the old name is now pointing at nothing.

### The Solution: StatefulSet

A **StatefulSet** is similar to a Deployment (pods from a template, can scale, supports rolling updates/rollbacks), but adds:

| Feature | Behavior |
|---|---|
| **Ordered, sequential pod creation** | Pod *N* must be **Running and Ready** before pod *N+1* is created |
| **Stable, predictable names** | Pods are named `<statefulset-name>-0`, `-1`, `-2`, ... (an **ordinal index**, starting at 0) |
| **Sticky identity** | If a pod is recreated (e.g. after a crash), it comes back with the **same name** (and, with the right setup, the same storage) |

```mermaid
flowchart LR
    P0["mysql-0<br/>(created 1st, becomes Running/Ready)"] --> P1["mysql-1<br/>(created 2nd)"] --> P2["mysql-2<br/>(created 3rd)"]
```

Applied to the MySQL scenario:
- `mysql-0` is **always** the first pod created → it's the natural choice for **master**.
- `mysql-1` knows to clone from `mysql-1 - 1` = `mysql-0`. `mysql-2` clones from `mysql-1`. Scaling up to a 4th pod, `mysql-3`, it knows to clone from `mysql-2` — the pattern follows the ordinal index.
- Slaves point their replication config at `mysql-0` by name. Even if the pod behind `mysql-0` crashes and is recreated, **the name `mysql-0` stays the same**, so the slaves' configuration keeps working.

> 📌 This lecture just motivates **why** StatefulSets exist. The actual StatefulSet definition file, headless Services (needed for stable per-pod network identity), and how storage/PVCs work with StatefulSets are covered in the following lectures.

---

## 45. StatefulSets — Creating One

Builds on [Section 44](#44-statefulsets--why-they-exist).

> 📌 A StatefulSet isn't always the right choice — only use one if your app genuinely needs **ordered startup** and/or **stable, unique pod identities**. Otherwise a plain Deployment is simpler.

### Definition File
Nearly identical to a Deployment — start from a Deployment definition and change two things:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql-h       # required: name of a headless Service (see next section)
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql
```

| Change from a Deployment | Detail |
|---|---|
| `kind: StatefulSet` | Both **S**s are **uppercase** |
| `spec.serviceName` | **Required** — the name of a **headless Service** (covered in the next lecture/section) |

### Ordered Behavior (the default)

| Action | Order |
|---|---|
| **Create / scale up** | **Sequential**: pod *N* must be **Running and Ready** before pod *N+1* starts |
| **Scale down** | **Reverse sequential**: the **last** pod (highest ordinal) is removed first |
| **Delete the StatefulSet** | Pods are deleted in **reverse order** too |

```mermaid
flowchart LR
    subgraph "Scale up (0 → 1 → 2)"
        direction LR
        A0["pod-0 ready"] --> A1["pod-1 created"] --> A2["pod-1 ready"] --> A3["pod-2 created"]
    end
```
```mermaid
flowchart RL
    subgraph "Scale down / delete (2 → 1 → 0)"
        direction RL
        B2["pod-2 removed first"] --> B1["then pod-1"] --> B0["then pod-0"]
    end
```

- Each pod gets a **stable, unique DNS record** other apps can use to reach it directly (enabled by the headless Service — next section).
- This ordering is what lets a MySQL-style setup have each new replica clone from the previous one, in both directions.

### Overriding the Order: `podManagementPolicy`

You can keep the **stable identity/naming** benefits of a StatefulSet while **dropping** the ordered startup/shutdown, using `podManagementPolicy`:

```yaml
spec:
  podManagementPolicy: Parallel   # default is "OrderedReady"
  serviceName: mysql-h
  replicas: 3
  ...
```

| Value | Behavior |
|---|---|
| `OrderedReady` (default) | Sequential create/scale/delete, as described above |
| `Parallel` | All pods created/deleted **at once** — no waiting for the previous pod to be Ready. Stable names and DNS records are still kept |

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f statefulset-definition.yaml` | Create the StatefulSet |
| `kubectl get statefulset` (or `sts`) | List StatefulSets |
| `kubectl get pods` | Pods appear as `<name>-0`, `<name>-1`, ... and come up **one at a time** |
| `kubectl scale statefulset <name> --replicas=5` | Scale (ordered, unless `podManagementPolicy: Parallel`) |
| `kubectl delete statefulset <name>` | Delete (pods removed in reverse order, unless `Parallel`) |

---

## 46. Headless Services

Builds on [Sections 44](#44-statefulsets--why-they-exist) and [45](#45-statefulsets--creating-one). This is what `spec.serviceName` on a StatefulSet actually needs.

### The Problem
A normal Service (`mysql`) **load-balances** traffic across all its pods — fine for **reads** (master or any slave can serve them), but **wrong for writes**, which must go only to the **master**.

- Can't use the **pod's IP**: IPs change when a pod is recreated.
- Can't use a **normal Service's DNS**: it resolves to the Service's load-balanced ClusterIP, spreading traffic across every pod behind it, not one specific pod.

What's needed: a DNS entry that reaches **one specific pod** directly, without load balancing.

### The Solution: Headless Service

A **headless Service**:
- Is created **like a normal Service**, but has **no ClusterIP** (`clusterIP: None`).
- Does **not load-balance**.
- Only creates a **DNS entry per pod**.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-h
spec:
  clusterIP: None
  ports:
    - port: 3306
  selector:
    app: mysql
```

| Field | Purpose |
|---|---|
| `clusterIP: None` | What makes it **headless** instead of a normal Service |
| `selector` | Still used, same as a normal Service, to find the matching pods |

### DNS Record Format

| Service type | DNS resolves to |
|---|---|
| Normal Service | `<service>.<namespace>.svc.cluster.local` → the Service's **ClusterIP** (load-balanced) |
| Headless Service | `<pod-name>.<service>.<namespace>.svc.cluster.local` → **that one pod's** IP directly |

Example: with the headless Service `mysql-h`, the master pod `mysql-0` gets:
```
mysql-0.mysql-h.default.svc.cluster.local
```
The web app points its **write** traffic at exactly this address — always the master, never load-balanced.

```mermaid
flowchart LR
    W["Web app"] -->|"reads: mysql.default.svc.cluster.local<br/>(load-balanced, any pod)"| N["Normal Service: mysql"]
    W -->|"writes: mysql-0.mysql-h.default.svc.cluster.local<br/>(direct to one pod)"| H["Headless Service: mysql-h"]
    N --> P0["mysql-0 (master)"]
    N --> P1["mysql-1 (slave)"]
    N --> P2["mysql-2 (slave)"]
    H -.->|DNS only, no LB| P0
```

### What a Pod Needs for a Per-Pod DNS Record

Two **optional pod spec fields** control this, and **both** are needed:

| Field | Effect alone |
|---|---|
| `subdomain` | Set to the headless Service's name. Creates a DNS record for the **Service name** pointing at the pod, but **not** a separate record per pod |
| `hostname` | **Also required** to get a DNS record using the **pod's own name** (an individual A record per pod) |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-0
  labels:
    app: mysql
spec:
  hostname: mysql-0
  subdomain: mysql-h
  containers:
    - name: mysql
      image: mysql
```

### Why This Doesn't Work with a Plain Deployment
A Deployment just **duplicates the same pod template** for every replica. If you set `hostname`/`subdomain` in the pod template of a Deployment, **every pod gets the exact same `hostname`** — so they'd all register the **same** DNS name, defeating the purpose of addressing pods individually.

### Why StatefulSet Solves This Automatically
A StatefulSet does **not** require you to set `hostname`/`subdomain` yourself:
- It automatically sets each pod's **`hostname`** to that pod's unique name (`mysql-0`, `mysql-1`, ...).
- It automatically sets **`subdomain`** to the StatefulSet's `serviceName` — which is exactly why `spec.serviceName` is a **required** field on a StatefulSet ([Section 45](#45-statefulsets--creating-one)): it's how the StatefulSet knows which headless Service's name to use as the subdomain, since a cluster can have many headless Services for different apps.

This is why, with a StatefulSet + a headless Service, **every pod automatically gets its own stable, individually addressable DNS record** — no manual `hostname`/`subdomain` configuration needed.

---

## 47. Storage in StatefulSets — Volume Claim Templates

Builds on [Sections 41–43](#41-persistent-volumes) (PV/PVC/StorageClass) and [45](#45-statefulsets--creating-one) (StatefulSets).

### Recap: Single-Pod Storage
Plain PV/PVC flow, one pod: a PV is created (manually, or automatically via a StorageClass's provisioner) → a PVC claims it → a pod references the PVC. One PVC maps to one PV maps to one pod definition.

### What Happens with Multiple Pods (Deployment or StatefulSet)?

If a **PVC** is referenced directly in a pod template (`volumes[].persistentVolumeClaim.claimName`, [Section 42](#42-persistent-volume-claims)) and that template is used to create **several** pods, **all of those pods share the same PVC — and therefore the same underlying volume**.

| Want | Use |
|---|---|
| All pods **sharing one** volume | A PVC referenced directly in the pod template, as usual |
| **Each pod** with its **own separate** volume | **Volume claim templates** (below) |

> ⚠️ Whether multiple pods can actually read/write the **same** volume **at once** depends on the storage type and its supported **access modes** ([Section 41](#41-persistent-volumes)) — not every backend supports concurrent read-write from multiple pods (`ReadWriteMany`). Check your provisioner/backend before relying on shared access.

### The MySQL Case: Separate Storage per Pod
In the replication example ([Section 44](#44-statefulsets--why-they-exist)), each MySQL pod has its **own local database** — they don't share one disk. Data syncs at the **database level** (replication), not by sharing a filesystem. So each pod needs its **own PVC**, bound to its **own PV**.

Creating a PVC by hand for every pod doesn't scale — that's what **volume claim templates** solve.

### Volume Claim Templates
A **volume claim template** is a PVC definition, but **templated**: instead of creating the PVC yourself and referencing its name, you put the **entire PVC spec** under `volumeClaimTemplates` in the StatefulSet, and Kubernetes **creates one PVC per pod automatically**.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql-h
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql
          volumeMounts:
            - name: data-volume
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: data-volume
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: google-storage
        resources:
          requests:
            storage: 500Mi
```

| Field | Purpose |
|---|---|
| `spec.volumeClaimTemplates` | A **list** — you can define several templates (e.g. one for data, one for logs) |
| Each template's `metadata.name` | Matched against `volumeMounts[].name` in the pod template, same as a normal volume reference |
| Each template's `spec` | An ordinary PVC spec: `accessModes`, `storageClassName`, `resources.requests.storage` |

### What Happens on Creation

```mermaid
flowchart TB
    P0["pod mysql-0 created"] --> C0["PVC created for mysql-0"] --> SC0["StorageClass provisions a disk on GCP"] --> PV0["PV created, bound to the PVC"]
    PV0 --> P1["pod mysql-1 created (after mysql-0 is Ready)"] --> C1["PVC created for mysql-1"] --> SC1["new disk provisioned"] --> PV1["new PV, bound"]
    PV1 --> P2["pod mysql-2 created, same pattern..."]
```

- Pods are still created **one at a time**, in order (the usual StatefulSet behavior — [Section 45](#45-statefulsets--creating-one)).
- For **each** pod: a PVC is created → the StorageClass provisions a **new disk** → a PV is created from it → the PVC binds to that PV.
- The result: `mysql-0`, `mysql-1`, `mysql-2` each end up with their **own independent volume**.

### Stable Storage on Pod Recreation
If a pod **fails and is recreated or rescheduled**, the StatefulSet does **not** delete its PVC or provision a new one. Instead, the **same PVC** (and therefore the same underlying volume and data) is **reattached** to the replacement pod.

> 📌 This mirrors the **sticky identity** behavior from [Section 44](#44-statefulsets--why-they-exist) (stable pod names) — StatefulSets give you both **stable names** and **stable storage** for each ordinal position.

> 💡 Deleting a StatefulSet does **not** automatically delete its PVCs (by design, to protect data) — clean them up manually with `kubectl delete pvc` if you really want the storage gone too.

---

## 48. Security Primitives — Overview

> High-level map of Kubernetes security topics, before the detailed lectures on each.

### Layer 0: Securing the Hosts Themselves
Before anything Kubernetes-specific: secure the underlying machines (physical or virtual) that make up the cluster.
- Disable **root access**.
- Disable **password-based authentication** — SSH **key-based** auth only.
- General host/infrastructure hardening.

> ⚠️ If the hosts are compromised, **everything** running on them is compromised, regardless of any Kubernetes-level security. This is the foundation everything else sits on.

### Layer 1: Securing the kube-apiserver
The **kube-apiserver** is the center of all operations — `kubectl` and any direct API access both go through it. Controlling access to it is the **first line of defense**. Two separate questions:

| Question | Mechanism |
|---|---|
| **Who** can access the cluster? | **Authentication** |
| **What** can they do once in? | **Authorization** |

#### Authentication
Ways to prove identity to the API server:
- **Certificates**
- Integration with **external providers** (e.g. LDAP)
- For **machines/applications**: **ServiceAccounts** ([Section 22](#22-service-accounts))

#### Authorization
Once authenticated, what a user/account is **allowed to do**:
- **RBAC (Role-Based Access Control)** — the main mechanism: users/accounts associated with **Roles** that grant specific permissions.
- Other authorization modules exist too: **ABAC** (Attribute-Based Access Control), **Node Authorizer**, **Webhook** authorization.

### Layer 2: Securing Cluster Communication (TLS)
All communication **between cluster components** is secured with **TLS encryption**:
- etcd, kube-controller-manager, kube-scheduler, kube-apiserver (control plane)
- kubelet, kube-proxy (worker nodes)

> 📌 This involves setting up and managing **certificates** between every pair of communicating components — a significant topic on its own (mostly CKA territory, but good to know exists for CKAD).

### Layer 3: Securing Communication Between Applications (Pod-to-Pod)
By **default**, all pods can reach all other pods in the cluster (the Kubernetes all-allow default — [Section 37](#37-network-policies)). To restrict this, use **NetworkPolicies** ([Section 37](#37-network-policies)).

### Summary Map

```mermaid
flowchart TB
    H["Host security<br/>(SSH keys, no root, no password auth)"] --> A1["kube-apiserver access"]
    A1 --> AUTH["Authentication: who?<br/>certs, external providers, ServiceAccounts"]
    A1 --> AUTHZ["Authorization: what can they do?<br/>RBAC, ABAC, Node Authorizer, Webhook"]
    A1 --> TLS["TLS between all components<br/>etcd, API server, controller-manager,<br/>scheduler, kubelet, kube-proxy"]
    A1 --> NP["NetworkPolicies<br/>pod-to-pod traffic control"]
```

> 📌 Each of these ([ServiceAccounts](#22-service-accounts), [NetworkPolicies](#37-network-policies)) is covered in its own section in these notes. **Authentication, RBAC, and TLS certificate setup** are covered in upcoming dedicated lectures — add those sections here once available.

---

## 49. Authentication in Kubernetes

Builds on [Section 48](#48-security-primitives--overview) — this is the "Authentication: who?" piece.

### Who Needs to Authenticate

| User type | In scope for this section? |
|---|---|
| **Admins / developers** (humans accessing the cluster for admin/deploy tasks) | ✅ Yes |
| **Robots** (other processes, services, third-party apps accessing the cluster) | ✅ Yes |
| **End users** (people using the applications *deployed on* the cluster) | ❌ No — secured by the **application itself**, not Kubernetes |

### Kubernetes Does NOT Manage (Human) User Accounts

- There is **no `kubectl create user`**, and **no way to list users** — Kubernetes has no native user-account object.
- Kubernetes relies on an **external source** to manage human users: a static file, certificates, or a third-party identity service (LDAP, Kerberos, etc.).
- **ServiceAccounts are the exception** — Kubernetes **does** manage these natively, via the API (see [Section 22](#22-service-accounts)).

### Everything Goes Through the kube-apiserver

Whether via `kubectl` or a direct API call, every request is **authenticated by the kube-apiserver** before being processed. Supported mechanisms:

| Mechanism | Notes |
|---|---|
| **Static password/token file** | Simplest to understand, but ⚠️ **insecure** (plain text) and **deprecated since v1.19**, removed in later releases — shown here only to learn the basics |
| **Certificates** | See [Section 50](#50-kubeconfig) — covered there alongside KubeConfig, since every certificate path lives in that file |
| **Third-party identity providers** | LDAP, Kerberos, etc. |

### Static Password File (deprecated, learning purposes only)

> ⚠️ Deprecated in Kubernetes **v1.19** and **no longer available** in later releases. Not for production, shown for understanding fundamentals only.

**1. Create the user details file** (`password,username,uid[,group]`):
```csv
password123,user1,u0001
password123,user2,u0002
password123,user3,u0003
```
- An optional **4th column** can assign the user to a **group**.
- A **static token file** works the same way, but with a token instead of a password.

**2. Mount the file into the kube-apiserver static pod** (`/etc/kubernetes/manifests/kube-apiserver.yaml`):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
    - command:
        - kube-apiserver
        - --authorization-mode=Node,RBAC
        - --basic-auth-file=/tmp/users/user-details.csv
      image: k8s.gcr.io/kube-apiserver-amd64:v1.11.3
      name: kube-apiserver
      volumeMounts:
        - mountPath: /tmp/users
          name: usr-details
          readOnly: true
  volumes:
    - hostPath:
        path: /tmp/users
        type: DirectoryOrCreate
      name: usr-details
```
- `--basic-auth-file=<path>` tells the API server where to find the user file.
- `--token-auth-file=<path>` is the equivalent flag for a **static token file**.
- Same `volumes`/`volumeMounts` pattern as every other case in these notes ([Section 18](#18-encrypting-secret-data-at-rest-etcd) used this exact pattern to mount an encryption config into the same kube-apiserver pod).
- Saving this file causes kubeadm to **automatically restart** the kube-apiserver static pod (same behavior noted in [Section 18](#18-encrypting-secret-data-at-rest-etcd)).

**3. Authenticating a request**:
```bash
# with a password file
curl -v -k https://localhost:6443/api/v1/pods -u "user1:password123"

# with a token file, as a Bearer token
curl -v -k https://localhost:6443/api/v1/pods --header "Authorization: Bearer <token>"
```

**4. Authentication alone isn't enough** — the user also needs **authorization** (RBAC) to actually do anything:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
  - apiGroups: [""]   # "" = the core API group
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: user1            # case-sensitive
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role              # must be Role or ClusterRole
  name: pod-reader         # must match the Role/ClusterRole name
  apiGroup: rbac.authorization.k8s.io
```
> 📌 This is a first look at **Role** and **RoleBinding** — the full RBAC topic (authorization) is covered in its own upcoming section.

### Summary

| Step | What's needed |
|---|---|
| 1 | Create the static user/token file |
| 2 | Mount it and pass it to the kube-apiserver via `--basic-auth-file` / `--token-auth-file` |
| 3 | Authenticate requests with `-u user:pass` or a Bearer token |
| 4 | Create a **Role** + **RoleBinding** so the authenticated user is also **authorized** to do something |

> ⚠️ All of this is about **learning the concept**. For real clusters: use **certificates** or a proper external identity provider, never a static clear-text file. This mechanism is also **removed entirely** in Kubernetes v1.19+.

---

## 50. KubeConfig

Builds on [Section 49](#49-authentication-in-kubernetes) (authentication) and [Section 11](#11-kubectl-explain--api-resources) (`kubectl` basics).

### How Certificates Actually Work (not in the course, but necessary background)

Every `client-certificate` / `client-key` / `certificate-authority` path used in this section's KubeConfig examples comes from the **same small, self-made PKI** — not from a paid external authority like you'd buy for a public website.

> 💰 **These certificates are free.** They're generated locally with a tool like `openssl`, signed by a **Certificate Authority (CA) you create yourself** for the cluster. No internet connection or third party (like Let's Encrypt) is involved.

**The idea**: a CA is just a key pair. Its *private* key can **sign** other certificates, vouching for them. Anyone holding the CA's *public* certificate can then **verify** that a given certificate was really signed by that CA — pure math, no external lookup needed.

```mermaid
flowchart LR
    CA["CA key pair<br/>(ca.key = secret, ca.crt = public)"] -->|signs| U["dev-user's certificate<br/>(developer-user.crt)"]
    API["kube-apiserver<br/>(trusts ca.crt via --client-ca-file)"] -->|verifies signature using ca.crt| U
```

**1. Create the cluster's CA (done once):**
```bash
openssl genrsa -out ca.key 2048
openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA" -out ca.csr
openssl x509 -req -in ca.csr -signkey ca.key -CAcreateserial -out ca.crt
```
- `ca.key` = the CA's **private** key — kept secret, used only to sign other certificates.
- `ca.crt` = the CA's **public** certificate — distributed everywhere that needs to **verify** identities (e.g. `/etc/kubernetes/pki/ca.crt`, referenced by every component's `certificate-authority` field).

**2. Create and sign a certificate for a user** (e.g. `dev-user`):
```bash
openssl genrsa -out dev-user.key 2048
openssl req -new -key dev-user.key -subj "/CN=dev-user/O=developers" -out dev-user.csr
openssl x509 -req -in dev-user.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out developer-user.crt -days 365
```
| Field in the `-subj` | Becomes |
|---|---|
| `CN` (Common Name) | The **username** Kubernetes sees (`dev-user`) |
| `O` (Organization) | The **group** the user belongs to (`developers`) — this is exactly how kubelets get the `system:nodes` group ([Section 52](#52-authorization--overview)) |

The last command is the key step: signing `dev-user`'s request **with the CA's private key** produces `developer-user.crt` — a certificate that cryptographically proves "the CA vouches this key belongs to `dev-user`."

**3. Why the API server trusts it**: the kube-apiserver is started with `--client-ca-file=/etc/kubernetes/pki/ca.crt`. When a request arrives with `developer-user.crt`, the server checks whether it was really signed by the CA it trusts (`ca.crt`). If the signature checks out, the identity inside the cert (`CN=dev-user`, `O=developers`) is accepted — **no external call, no database lookup**, just cryptographic verification.

**4. Mapping this to a KubeConfig** (see the example file further down this section):
```yaml
users:
  - name: dev-user
    user:
      client-certificate: /etc/kubernetes/pki/users/dev-user/developer-user.crt   # dev-user's signed cert
      client-key: /etc/kubernetes/pki/users/dev-user/dev-user.key                 # dev-user's private key (proves ownership)
clusters:
  - name: my-kube-playground
    cluster:
      certificate-authority: /etc/kubernetes/pki/ca.crt                           # the CA to trust
```

> 📌 This whole trust chain is a **closed loop you create and fully control** for your own cluster — nothing like it needs to be purchased, registered, or validated externally.

### The Problem It Solves
Authenticating to the API server directly (e.g. with `curl`) requires passing the server address, client certificate, client key and CA certificate **every time**:
```bash
curl https://my-kube-playground:6443/api/v1/pods \
  --key admin.key --cert admin.crt --cacert ca.crt
```
`kubectl` needs the same info (`--server`, `--client-key`, `--client-certificate`, `--certificate-authority`). Typing all of this on every command is tedious — so it's moved into a **KubeConfig file**.

### Where kubectl Looks for It
- **Default**: `$HOME/.kube/config` — if this exists, you don't need to specify anything; that's why plain `kubectl` commands have worked without extra flags throughout these notes.
- **Override**: pass `--kubeconfig <path>` to use a different file.

### Structure: Three Sections

A KubeConfig file has **three arrays** (so each can hold multiple entries), plus a top-level `current-context`:

| Section | Holds | Example entries |
|---|---|---|
| `clusters` | The Kubernetes clusters you can reach | dev, test, prod, different cloud providers |
| `users` | The user **credentials** you can authenticate with | admin, a dev user, a prod user — each with their own privileges |
| `contexts` | **Pairs a user with a cluster** | "use the admin user to access the prod cluster" |

```mermaid
flowchart LR
    C["clusters[]<br/>my-kube-playground"] --> CTX["contexts[]<br/>my-kube-admin@my-kube-playground"]
    U["users[]<br/>my-kube-admin"] --> CTX
```

> 📌 **This file creates nothing new.** It does not create users, grant permissions, or configure authorization in the cluster — it only tells `kubectl` **which existing credentials to use against which existing cluster**. The actual user and its privileges must already exist (as set up via authentication/RBAC, [Sections 49](#49-authentication-in-kubernetes)/[48](#48-security-primitives--overview)).

### Example File

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: my-kube-playground
    cluster:
      server: https://my-kube-playground:6443
      certificate-authority: /etc/kubernetes/pki/ca.crt
users:
  - name: my-kube-admin
    user:
      client-certificate: /etc/kubernetes/pki/users/admin.crt
      client-key: /etc/kubernetes/pki/users/admin.key
contexts:
  - name: my-kube-admin@my-kube-playground
    context:
      cluster: my-kube-playground
      user: my-kube-admin
current-context: my-kube-admin@my-kube-playground
```

| Field | Purpose |
|---|---|
| `clusters[].cluster.server` | The API server address |
| `clusters[].cluster.certificate-authority` | Path to the **CA certificate**, to verify the server |
| `users[].user.client-certificate` / `client-key` | The **user's own** cert/key pair |
| `contexts[].context.cluster` + `.user` | **Which cluster** + **which user** this context combines |
| `current-context` | Which context `kubectl` uses **by default** if you don't specify one |

### Commands

| Command | Purpose |
|---|---|
| `kubectl config view` | Show the KubeConfig currently in use (clusters, users, contexts, current context) |
| `kubectl config view --kubeconfig=<path>` | **View** a specific file instead of the default — read-only, doesn't change what `kubectl` actually uses |
| `kubectl config current-context` | Show just the **current context's name** |
| `kubectl config use-context <context-name>` | **Switch** the current context — this actually **edits the file**, updating `current-context` |

### Actually Switching to a Different KubeConfig File

`--kubeconfig=<path>` on a single command only affects **that one command** — it doesn't persist. To make `kubectl` **use** a different file for every subsequent command, pick one:

| Method | How |
|---|---|
| **Replace the default file** | Copy/move your file to `$HOME/.kube/config` (the path `kubectl` reads by default) |
| **Set the `KUBECONFIG` environment variable** | `export KUBECONFIG=/path/to/other-config` — persists for the rest of the shell session |
| **Merge multiple files** | `export KUBECONFIG=~/.kube/config:/path/to/other-config` (colon-separated) — `kubectl config view` then shows a **merged** view of all contexts from every listed file, and you can `use-context` to switch between any of them |

> 📌 `KUBECONFIG` only affects the **current shell**. Add the `export` line to your shell profile (`~/.bashrc`, `~/.zshrc`) to make it permanent.

**Making it permanent, step by step** (without touching `~/.kube/config` or moving the file):

```bash
# 1. Add the export to your shell's startup file (persists across new shells/reboots)
echo 'export KUBECONFIG=/root/my-kube-config' >> ~/.bashrc

# 2. Apply it to the CURRENT shell too (new shells pick it up automatically,
#    but your existing session won't until you source it)
source ~/.bashrc

# 3. Verify it actually took effect
echo $KUBECONFIG
# → /root/my-kube-config

kubectl config view
# → should show the contents of my-kube-config, not the default ~/.kube/config

kubectl config current-context
# → the current-context value from my-kube-config
```
- If `echo $KUBECONFIG` prints nothing, the `export` wasn't added correctly or `~/.bashrc` wasn't sourced — re-check step 1 and re-run step 2.
- Opening a **new** terminal and running `echo $KUBECONFIG` again confirms it survives new sessions (and, by extension, reboots) without needing to `source` manually each time.

### `--kubeconfig` Works on Any `config` Subcommand

`--kubeconfig=<path>` isn't limited to `view` — it targets **that exact file** for whichever `kubectl config` subcommand you run, including ones that **write** to it:

```bash
kubectl config get-contexts --kubeconfig=/root/my-kube-config     # inspect contexts in that file
kubectl config use-context <context-name> --kubeconfig=/root/my-kube-config  # switch current-context IN that file
```

- This reads **and writes** `/root/my-kube-config` directly — `~/.kube/config` (the default) is left **completely untouched**.
- Useful when a task hands you a specific file and says not to touch the default config or move the given file: just point every command at it with `--kubeconfig=<path>`, including `use-context`.
- `kubectl config get-contexts` (no `--kubeconfig`) lists contexts from whatever `kubectl` would normally use (default file, or `$KUBECONFIG` if set) — add `--kubeconfig=<path>` to inspect/modify a **different** file instead.
| `kubectl config set-cluster / set-credentials / set-context` | Add or update entries from the command line instead of hand-editing YAML |
| `kubectl config delete-context <name>` | Remove a context |

### Namespaces in a Context
A context can also pin a **default namespace** to switch into automatically:
```yaml
contexts:
  - name: my-kube-admin@my-kube-playground
    context:
      cluster: my-kube-playground
      user: my-kube-admin
      namespace: finance
```
This is the same mechanism used in [Section 7](#7-namespaces) (`kubectl config set-context --current --namespace=dev`) — that command edits exactly this field.

### Certificate Paths vs Inline Data
Certificates can be referenced **two ways**:

| Field | Value |
|---|---|
| `certificate-authority` / `client-certificate` / `client-key` | A **file path** to the certificate |
| `certificate-authority-data` / `client-certificate-data` / `client-key-data` | The certificate's **contents**, base64-encoded, directly in the file |

```yaml
certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0t...
```
- Encode a cert file for the `-data` field: `cat ca.crt | base64 -w 0`
- Decode an existing `-data` value back to readable text: `echo "<value>" | base64 --decode`

---

## 51. API Groups

> Prerequisite for authorization/RBAC (next section) — RBAC rules are written in terms of API groups, resources and verbs.

### What Is the Kubernetes API?
Every interaction with the cluster — `kubectl`, direct REST calls, anything — goes through the **kube-apiserver**. Its URLs are organized into **paths/groups** by purpose:

```bash
curl https://<master-ip>:6443/version    # cluster version
curl https://<master-ip>:6443/api/v1/pods # list pods
```

| Top-level API area | Purpose |
|---|---|
| `/version` | Cluster version |
| `/metrics`, `/healthz` | Cluster health monitoring |
| `/logs` | Integration with third-party logging tools |
| `/api` and `/apis` | The **cluster functionality** APIs — this section's focus |

### Core Group vs Named Group

| Group | Path prefix | Contains |
|---|---|---|
| **Core group** | `/api/v1` | Foundational resources: namespaces, pods, replication controllers, events, endpoints, nodes, bindings, PVs, PVCs, ConfigMaps, secrets, services, etc. |
| **Named group(s)** | `/apis/<group>/<version>` | Everything newer and more organized: `apps`, `extensions`, `networking.k8s.io`, `storage.k8s.io`, `rbac.authorization.k8s.io`, etc. All new features are added here going forward |

```mermaid
flowchart TB
    API["kube-apiserver"]
    API --> CORE["Core group: /api/v1<br/>pods, services, configmaps, secrets, PV/PVC, ..."]
    API --> NAMED["Named groups: /apis/&lt;group&gt;/&lt;version&gt;"]
    NAMED --> APPS["apps<br/>deployments, replicasets, statefulsets"]
    NAMED --> NET["networking.k8s.io<br/>networkpolicies, ingresses"]
    NAMED --> CERT["certificates.k8s.io<br/>certificatesigningrequests"]
```

> 📌 This matches `apiVersion` values seen throughout these notes: `v1` → core group (Pods, Services, ConfigMaps, Secrets, PV, PVC — [Sections 4](#4-pods--yaml-definition-files), [8](#8-services--nodeport), [16](#16-configmaps), [17](#17-secrets), [41](#41-persistent-volumes)); `apps/v1` → the `apps` named group (Deployments, ReplicaSets, StatefulSets — [Sections 5](#5-replication-controllers--replicasets), [6](#6-deployments), [45](#45-statefulsets--creating-one)); `networking.k8s.io/v1` → the `networking.k8s.io` named group (NetworkPolicy, Ingress — [Sections 37](#37-network-policies), [38](#38-ingress)); `storage.k8s.io/v1` → StorageClass ([Section 43](#43-storage-classes)).

### Resources and Verbs
Within each API group are **resources** (e.g. `deployments` within `apps`), and each resource supports a set of **verbs** — the actions you can perform on it:

```
API group (e.g. apps) → Resource (e.g. deployments) → Verbs (list, get, create, delete, update, watch, ...)
```

These exact terms — **group, resource, verb** — are the building blocks of RBAC rules (next section).

### Finding Which Group a Resource Belongs To
- The **Kubernetes API reference** documentation shows each object's API group at the top of its page.
- On your **own cluster**: hit the API server root to see available groups, then drill into a named group to see its resources:
  ```bash
  curl https://<master-ip>:6443/apis -k --cert ... --key ... --cacert ...
  ```
  or more simply:
  ```bash
  kubectl api-resources   # Section 11 — lists every resource with its API group
  kubectl api-versions    # lists every group/version combination available
  ```

### Accessing the API Directly
Hitting the API server with plain `curl` gets rejected (except a few open endpoints like `/version`) because **no authentication** is provided:
```bash
curl https://<master-ip>:6443/api/v1/pods    # ❌ likely unauthorized
```

**Option 1 — pass certificates manually:**
```bash
curl https://<master-ip>:6443/api/v1/pods \
  --key admin.key --cert admin.crt --cacert ca.crt
```

**Option 2 — `kubectl proxy`:** starts a local HTTP proxy that automatically uses the credentials from your **KubeConfig** ([Section 50](#50-kubeconfig)), so you don't pass certs yourself:
```bash
kubectl proxy
# proxy now listening on localhost:8001
curl http://localhost:8001/api/v1/pods
```

> ⚠️ **`kube-proxy` ≠ `kubectl proxy`** — easy to confuse, completely different things:

| | Purpose |
|---|---|
| **kube-proxy** | A cluster networking component: enables connectivity between pods and Services across nodes (separate, deeper topic) |
| **`kubectl proxy`** | A local HTTP proxy, started by the `kubectl` CLI, to conveniently reach the API server using your KubeConfig credentials |

### Summary
```
API group → Resources → Verbs
```
This is exactly the structure RBAC rules are built from (`apiGroups`, `resources`, `verbs` — already previewed in the Role example in [Section 49](#49-authentication-in-kubernetes)) — covered in full in the next section on authorization.

---

## 52. Authorization — Overview

Builds on [Section 49](#49-authentication-in-kubernetes) (authentication = *who can get in*). **Authorization** = *what they can do once in*.

### Why It's Needed
As more people and systems get accounts (other admins, developers, testers, or apps like monitoring tools or CI/CD systems like Jenkins — via usernames/passwords, tokens, certificates, or ServiceAccounts, all from [Section 49](#49-authentication-in-kubernetes)/[Section 22](#22-service-accounts)), you don't want everyone to have the **same** level of access:
- Developers probably shouldn't modify **cluster config** (nodes, storage, networking) — but should be able to **deploy applications**.
- A ServiceAccount for an external app should get only the **minimum** access it actually needs.
- When a cluster is **shared across teams/orgs via namespaces**, users should be restricted to **their own namespace**.

### The Authorization Mechanisms

| Mechanism | What it's for |
|---|---|
| **Node Authorizer** | Special-purpose: authorizes requests **from kubelets** |
| **ABAC** (Attribute-Based Access Control) | Associates a user/group directly with permissions via a policy file |
| **RBAC** (Role-Based Access Control) | Associates a user/group with a **Role**, which holds the permissions ([Section 53](#53-role-based-access-control-rbac)) |
| **Webhook** | Outsources the authorization decision to an **external service** |
| **AlwaysAllow** / **AlwaysDeny** | Trivial modes — allow/deny everything, no checks |

### Node Authorizer
Handles requests **inside the cluster**: the kubelet on each node talks to the API server to read info about services, endpoints, nodes and pods, and to report node status back.

- These requests are authorized specifically because the requesting user is named `system:node:<node-name>` and belongs to the group **`system:nodes`** (set up via the node's certificate — see certificate-based auth, [Section 49](#49-authentication-in-kubernetes)).
- Any request matching that identity pattern is granted the specific privileges a kubelet needs.

**What this looks like in a kubelet's certificate** (the part the Node Authorizer checks):
```
Subject: CN=system:node:node01, O=system:nodes
```
- `CN` (Common Name) = `system:node:<node-name>` → this becomes the **username**.
- `O` (Organization) = `system:nodes` → this becomes the **group**.
- No separate policy file to write — the Node Authorizer is **built in**; it recognizes this exact naming pattern and grants the matching kubelet permissions automatically.

### ABAC (Attribute-Based Access Control)
Associates a **user or group directly** with a set of permissions, defined in a **policy file (JSON)** passed to the API server.

**Example policy file** (`policy.json`, one JSON object per line):
```json
{"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"user": "dev-user", "namespace": "*", "resource": "pods", "apiGroup": "*"}}
{"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"user": "admin", "namespace": "*", "resource": "*", "apiGroup": "*"}}
```

| Field | Meaning |
|---|---|
| `spec.user` (or `spec.group`) | Who the rule applies to |
| `spec.namespace` | Which namespace(s) — `*` means all |
| `spec.resource` | Which resource(s) — `*` means all |
| `spec.apiGroup` | Which API group(s) ([Section 51](#51-api-groups)) — `*` means all |
| `spec.readonly` (optional) | If `true`, restricts the user to read-only verbs (`get`, `list`, `watch`) |

Passed to the API server with two flags:
```
--authorization-mode=ABAC
--authorization-policy-file=/path/to/policy.json
```

> ⚠️ **Hard to maintain**: every permission change means **manually editing the policy file** and **restarting the kube-apiserver**. One entry per user/group, with no reuse between them — contrast with RBAC's reusable Roles, below.

### RBAC (Role-Based Access Control) — the Recommended Approach
Instead of attaching permissions directly to a user, you:
1. Define a **Role** (e.g. "developer") with the needed permissions.
2. **Associate users** with that Role.

```mermaid
flowchart LR
    R["Role: developer<br/>(permissions)"] --> U1["dev-user-1"]
    R --> U2["dev-user-2"]
    R --> U3["dev-user-3"]
```

- Updating access for every developer is now **one change to the Role** — it applies to everyone bound to it immediately.
- This is the **standard, recommended** approach and gets its own full section next ([Section 53](#53-role-based-access-control-rbac)).

### Webhook
Outsources the authorization decision entirely to an **external service** (e.g. **Open Policy Agent**). Kubernetes calls out with the user and the requested action, and the external service responds **allow/deny**.

**What Kubernetes sends** to the webhook service is a `SubjectAccessReview` object, roughly:
```json
{
  "apiVersion": "authorization.k8s.io/v1",
  "kind": "SubjectAccessReview",
  "spec": {
    "user": "dev-user",
    "resourceAttributes": {
      "namespace": "default",
      "verb": "create",
      "resource": "pods"
    }
  }
}
```
The external service inspects this and replies with `status.allowed: true` or `false`. Configured on the API server with:
```
--authorization-mode=Webhook
--authorization-webhook-config-file=/path/to/webhook-config.yaml
```
`webhook-config.yaml` is a **kubeconfig-style file** ([Section 50](#50-kubeconfig)) pointing at the external service's URL and credentials, rather than a policy file like ABAC uses.

### AlwaysAllow / AlwaysDeny
- **AlwaysAllow**: grants every request, no checks at all.
- **AlwaysDeny**: denies every request.
- **`AlwaysAllow` is the default** if `--authorization-mode` isn't set on the kube-apiserver — i.e., **no authorization at all** unless you configure it.

### Configuring Multiple Modes

Set via `--authorization-mode` on the kube-apiserver, as a **comma-separated list**:
```
--authorization-mode=Node,RBAC,Webhook
```

**How the chain works**: modes are tried **in the order listed**.
- A request goes to the **first** mode.
- If that mode **denies** (or doesn't apply, e.g. Node Authorizer only handles node requests), the request **moves to the next mode** in the list.
- As soon as **any** mode **approves**, the chain **stops** — the user is granted access immediately, with no further checks.

```mermaid
flowchart LR
    Req["Request"] --> N["Node Authorizer"]
    N -->|"not a node request → denies/skips"| RB["RBAC"]
    RB -->|"permission granted"| OK["Access granted — chain stops here"]
```

### Checking Which Modes Are Configured

On a kubeadm cluster, read the static pod manifest:
```bash
cat /etc/kubernetes/manifests/kube-apiserver.yaml | grep authorization-mode
```
- If `--authorization-mode` doesn't appear at all, the cluster is running the **default**: `AlwaysAllow`.

---

## 53. Role-Based Access Control (RBAC)

Builds on [Section 52](#52-authorization--overview) and [Section 51](#51-api-groups) (API groups, resources, verbs).

### Two Objects: Role and RoleBinding

| Object | Purpose |
|---|---|
| **Role** | Defines a set of **permissions** (API group + resource + verbs) |
| **RoleBinding** | **Links** a user (or group/ServiceAccount) to a Role |

### Creating a Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list", "get", "create", "delete"]
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["create"]
```

| Field | Purpose |
|---|---|
| `rules` | A **list** — each item is one rule |
| `apiGroups` | `""` for the **core group** ([Section 51](#51-api-groups)); named group otherwise (e.g. `"apps"`) |
| `resources` | The resource(s) this rule applies to (e.g. `pods`, `configmaps`) |
| `verbs` | The allowed actions (e.g. `list`, `get`, `create`, `delete`, `update`, `watch`) |

> 📌 `resources` always uses the **lowercase, plural API resource name** — the same name shown by `kubectl api-resources` ([Section 11](#11-kubectl-explain--api-resources)) — never the YAML `kind`. So it's `configmaps` (not `ConfigMap`), `pods` (not `Pod`), `deployments` (not `Deployment`).

`kubectl create -f role-definition.yaml`

### Creating a RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: devuser-developer-binding
  namespace: default
subjects:
  - kind: User
    name: dev-user
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

| Field | Purpose |
|---|---|
| `subjects` | **Who** gets the access (a `User`, `Group`, or `ServiceAccount`) |
| `roleRef` | **Which Role** to bind them to |

`kubectl create -f rolebinding-definition.yaml`

> 📌 **Where does `subjects[].name` (e.g. `dev-user`) actually come from?** For a client-certificate login, it's the **certificate's Subject CN (Common Name)** — e.g. a cert with `Subject: CN=dev-user` makes `dev-user` the username, whatever that cert/key pair is *labeled* as. This is **not** the same as the `name:` field under `users:` in your KubeConfig ([Section 50](#50-kubeconfig)) — that name is only a **local label** `kubectl` uses to pick which `client-certificate`/`client-key` to send; it's never sent to the API server and RBAC never sees it. People often set the KubeConfig label to match the cert's CN for clarity, but nothing enforces that — only the cert's CN matters for RBAC.

### How Role and RoleBinding Relate

- **One `Role` manifest = one Role.** Its `rules` list can hold many permission rules, but that's still a single Role object (one `metadata.name`). To define **several different Roles**, you write **several separate `Role` documents** (separate files, or separate YAML documents in one file separated by `---`).
- **One `RoleBinding` manifest = one RoleBinding**, but its `subjects` field is a **list** — so one RoleBinding **can** attach the same Role to **multiple users at once** (and even mix `User`, `Group`, `ServiceAccount` entries together).
- There's no 1:1 rule between any of these: one Role can have several RoleBindings pointing at it, and one RoleBinding can list several subjects.

**Example — defining two Roles in one file:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list", "get", "create", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tester
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list", "get"]
```

**Example — one RoleBinding, several subjects, all bound to the same Role:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-team-binding
  namespace: default
subjects:
  - kind: User
    name: dev-user-1
    apiGroup: rbac.authorization.k8s.io
  - kind: User
    name: dev-user-2
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: ci-bot
    namespace: default
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

**Example — binding a `Group` instead of individual users** (useful if your identity source already groups users — adding/removing someone from the group changes their access with no RBAC edit needed):
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-group-binding
  namespace: default
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

### Namespace Scope

> ⚠️ **Roles and RoleBindings are namespaced** — they only grant access within **one namespace**.

- The example above gives `dev-user` access to pods/configmaps in the `default` namespace only.
- To scope to a different namespace, set `metadata.namespace` on **both** the Role and the RoleBinding.

### Commands

| Command | Purpose |
|---|---|
| `kubectl get roles` | List Roles (in the current namespace) |
| `kubectl get rolebindings` | List RoleBindings |
| `kubectl describe role developer` | See the resources/verbs granted by a Role |
| `kubectl describe rolebinding devuser-developer-binding` | See the subject/Role of a RoleBinding |

### Checking Access: `kubectl auth can-i`

```bash
kubectl auth can-i create deployments
kubectl auth can-i delete nodes
```

**Impersonating another user** (admin-only) — no need to log in as that user to test their permissions:
```bash
kubectl auth can-i create deployments --as dev-user
# no → not granted

kubectl auth can-i create pods --as dev-user
# yes → granted

kubectl auth can-i create pods --as dev-user --namespace test
# no → dev-user has no access in the test namespace
```

### Restricting to Specific Resource Instances

Add `resourceNames` to a rule to limit it to **named instances** of a resource, instead of all of them:

```yaml
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "delete"]
    resourceNames: ["blue", "orange"]
```
- `dev-user` can now only `get`/`list`/`delete` the pods named `blue` and `orange` — not the other pods in the namespace.

---

## 54. ClusterRoles & ClusterRoleBindings

Builds on [Section 53](#53-role-based-access-control-rbac). Role/RoleBinding are **namespaced**; this section covers the **cluster-scoped** equivalent.

### Namespaced vs Cluster-Scoped Resources

Resources fall into two categories:

| Category | Examples | Behavior |
|---|---|---|
| **Namespaced** | pods, replicasets, jobs, deployments, services, secrets, **roles, rolebindings** | Created **within** a namespace (defaults to `default` if unspecified). Every view/update/delete needs the right namespace |
| **Cluster-scoped** | **nodes**, persistent volumes, **clusterroles, clusterrolebindings**, certificatesigningrequests, **namespaces** (the object itself) | **No namespace** at creation — they exist cluster-wide (e.g. a node can't "belong" to one namespace) |

> 💡 See the **full** list for your cluster with:
> ```bash
> kubectl api-resources --namespaced=true    # namespaced resources
> kubectl api-resources --namespaced=false   # cluster-scoped resources
> ```

### Why Role/RoleBinding Isn't Enough
Role and RoleBinding only grant access **within one namespace** — they can't authorize access to **cluster-scoped** resources like nodes or PersistentVolumes, since those don't belong to any namespace at all.

### ClusterRole and ClusterRoleBinding
Same idea as Role/RoleBinding, but **not namespaced** — used to authorize access to **cluster-scoped** resources.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-admin-role
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["list", "get", "create", "delete"]
```
`kubectl create -f clusterrole-definition.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-role-binding
subjects:
  - kind: User
    name: cluster-admin-user
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin-role
  apiGroup: rbac.authorization.k8s.io
```
`kubectl create -f clusterrolebinding-definition.yaml`

> 📌 Same structure as Role/RoleBinding ([Section 53](#53-role-based-access-control-rbac)): `rules` (apiGroups/resources/verbs) on the ClusterRole, `subjects`+`roleRef` on the ClusterRoleBinding. Note `roleRef.kind` is `ClusterRole` here, not `Role`.

**Example use cases:**
- A **cluster-admin** ClusterRole: view/create/delete **nodes**.
- A **storage-admin** ClusterRole: create **PersistentVolumes** and **PersistentVolumeClaims**.

### Commands

| Command | Purpose |
|---|---|
| `kubectl create -f clusterrole-definition.yaml` | Create the ClusterRole |
| `kubectl create -f clusterrolebinding-definition.yaml` | Create the ClusterRoleBinding |
| `kubectl get clusterroles` | List ClusterRoles |
| `kubectl get clusterrolebindings` | List ClusterRoleBindings |
| `kubectl describe clusterrole <name>` | See its rules |
| `kubectl describe clusterrolebinding <name>` | See its subject and roleRef |

### Reusing a ClusterRole via Namespaced RoleBindings (avoiding duplicate Roles)

**The problem without this:** say you want a `pod-reader` permission (`get`, `list`, `watch` on pods) in **three** namespaces: `team-a`, `team-b`, `team-c`. With plain `Role`, that means **three separate, identical `Role` objects**, one per namespace:

```yaml
# role-team-a.yaml
kind: Role
metadata:
  name: pod-reader
  namespace: team-a
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
# role-team-b.yaml — IDENTICAL rules, different namespace
kind: Role
metadata:
  name: pod-reader
  namespace: team-b
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
# role-team-c.yaml — IDENTICAL rules, different namespace again
kind: Role
metadata:
  name: pod-reader
  namespace: team-c
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```
Same rules, copy-pasted three times. Adding a new verb (e.g. `"exec"`) later means editing **three** files and keeping them in sync.

**The fix:** define the rule **once**, as a `ClusterRole` (no `namespace` field at all — it's a reusable template, not yet "placed" anywhere):
```yaml
kind: ClusterRole
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Then grant it per namespace using lightweight, **namespaced `RoleBinding`s** — each just says "who gets this, where":
```yaml
kind: RoleBinding
metadata:
  name: alice-pod-reader
  namespace: team-a
subjects:
  - kind: User
    name: alice
roleRef:
  kind: ClusterRole        # ← referencing the ClusterRole, not a Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
---
kind: RoleBinding
metadata:
  name: bob-pod-reader
  namespace: team-b
subjects:
  - kind: User
    name: bob
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
---
kind: RoleBinding
metadata:
  name: carol-pod-reader
  namespace: team-c
subjects:
  - kind: User
    name: carol
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

> 📌 **A `RoleBinding` CAN reference a `ClusterRole`** (`roleRef.kind: ClusterRole`) — this is exactly that case. Each `RoleBinding` still **lives in its own namespace**, so each grant stays scoped to **only that namespace**: alice can't see pods in `team-b`, bob can't see pods in `team-c` — behaving exactly like three separate Roles would, just without duplicating the rule itself.

**The payoff:** need to add `"exec"` to the allowed verbs later? Edit the **ClusterRole once** — all three RoleBindings automatically pick up the change, with zero risk of the copies drifting out of sync.

| | Where the **rule** lives | Where the **scope** lives |
|---|---|---|
| 3 separate `Role`s | Duplicated 3× | Each Role's own `namespace` |
| 1 `ClusterRole` + 3 `RoleBinding`s | Defined **once** | Each `RoleBinding`'s own `namespace` |

### ⚠️ Important: ClusterRole Can Also Target Namespaced Resources

ClusterRoles aren't strictly limited to cluster-scoped resources — this is **not a hard rule**:

| | Scope of access granted |
|---|---|
| **Role** (namespaced) targeting `pods` | Access to pods in **one specific namespace** only |
| **ClusterRole** targeting `pods` | Access to pods in **every namespace across the cluster** |

Use this deliberately when you want a permission to apply **cluster-wide** rather than to a single namespace (e.g. a monitoring tool that needs to read pods everywhere).

> 📌 **This is the opposite outcome from the previous subsection** — same `ClusterRole` targeting `pods`, but **what it's bound to decides the actual scope**:
> - `ClusterRole` + namespaced **`RoleBinding`** (previous subsection) → access **stays scoped** to that RoleBinding's one namespace.
> - `ClusterRole` + **`ClusterRoleBinding`** (this subsection) → access becomes **cluster-wide**, every namespace at once.
>
> The role type (`ClusterRole`) never by itself implies cluster-wide access — the **binding type** is what actually determines scope.

**Continuing the example** — the same `pod-reader` ClusterRole from the previous subsection, unchanged, bound this time with a `ClusterRoleBinding` instead of per-namespace `RoleBinding`s:
```yaml
kind: ClusterRoleBinding
metadata:
  name: monitoring-pod-reader      # <- ClusterRoleBindings have no namespace of their own
subjects:
  - kind: ServiceAccount
    name: monitoring-agent
    namespace: monitoring           # <- just locates WHO: the SA named monitoring-agent, living in ns "monitoring"
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
- Notice this binding has **no `namespace` field at all** — a `ClusterRoleBinding` is itself cluster-scoped. That's the actual mechanism: because the binding isn't tied to any one namespace, neither is the grant it creates.
- `monitoring-agent` can now `get`/`list`/`watch` pods in `team-a`, `team-b`, `team-c`, `kube-system` — **every namespace**, present and future, with one object instead of one `RoleBinding` per namespace.

### Two Different "Namespace" Questions — Don't Conflate Them

A ServiceAccount subject entry has its **own** `namespace:` field, separate from the binding's namespace (if it has one). These answer two **completely independent** questions:

| Question | Answered by |
|---|---|
| **Where does the subject (the identity) live?** | `subjects[].namespace` — just an address, used to look up *which* ServiceAccount object you mean (SA names are only unique **within** a namespace — there could be a different `monitoring-agent` SA in `team-a` too) |
| **Where does the granted access apply?** | The **binding type** (`RoleBinding` vs `ClusterRoleBinding`) and, for a `RoleBinding`, **its own** `metadata.namespace` |

These two are **independent** — the SA's home namespace and the namespace(s) it gets access to **don't have to match**, and usually don't need to.

**Same subject, two different outcomes** depending only on the binding:

```yaml
# Grants access cluster-wide (every namespace)
kind: ClusterRoleBinding
metadata:
  name: monitoring-pod-reader       # ClusterRoleBindings have no namespace field
subjects:
  - kind: ServiceAccount
    name: monitoring-agent
    namespace: monitoring           # <- same SA, still "lives" in monitoring
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
```yaml
# Grants access ONLY in team-a — same subject, different binding
kind: RoleBinding
metadata:
  name: monitoring-pod-reader
  namespace: team-a                 # <- RoleBindings DO live in a namespace: this decides WHERE access applies
subjects:
  - kind: ServiceAccount
    name: monitoring-agent
    namespace: monitoring           # <- same SA, still "lives" in monitoring — unchanged from above
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
The **exact same identity** (`system:serviceaccount:monitoring:monitoring-agent`) ends up with completely different access depending only on which binding object is used — not on anything about the subject itself.

### Why Would a Namespaced ServiceAccount Ever Need Cluster-Wide Access?

The confusing part: *"if the SA lives in one namespace, why would it ever need permissions outside that namespace — isn't it stuck there anyway?"*

**It isn't stuck there.** A ServiceAccount's namespace is only its **home address** — where the SA object and its token live, and how it's named/looked up. It has **nothing to do with** what that SA is **allowed to act on**. Those are two unrelated things:
- **Identity** (which SA this is) comes from its own namespace + name.
- **Permissions** (what it can do, and where) come entirely from whatever Role/ClusterRole it's bound to, via whatever RoleBinding/ClusterRoleBinding.

**Concrete reason this matters**: a monitoring agent (Prometheus-style) typically runs as **one pod**, in **one namespace** (e.g. `monitoring`) — but its whole job is to **scrape pods across the entire cluster**, not just its own namespace. Without cluster-wide access, it could only ever see pods in `monitoring`, making it useless for cluster-wide monitoring. A `ClusterRoleBinding` is exactly how a **single, namespaced** identity is given **cluster-wide reach** — this is the normal, intended pattern for cluster-scoped tooling (monitoring, logging agents, operators) that must run from one place but observe or manage the whole cluster.

> 💡 Kubernetes ships with a number of **built-in ClusterRoles** by default (e.g. `cluster-admin`, `admin`, `edit`, `view`) — inspect them with `kubectl get clusterroles` and `kubectl describe clusterrole <name>` on a running cluster.

---

## 55. Admission Controllers

Builds on [Sections 49](#49-authentication-in-kubernetes)–[54](#54-clusterroles--clusterrolebindings) (authentication + RBAC authorization).

### Where They Fit in the Request Pipeline

```mermaid
flowchart LR
    R["Request<br/>(e.g. kubectl create pod)"] --> AUTH["Authentication<br/>(certificates, etc.)"]
    AUTH --> AUTHZ["Authorization<br/>(RBAC: is this user allowed?)"]
    AUTHZ --> AC["Admission Controllers"]
    AC --> ETCD["Persisted to etcd<br/>→ object created"]
```

### Why RBAC Alone Isn't Enough
RBAC only answers: **can this user perform this API operation** (verb) **on this resource**? It works purely at the "who can do what" level and can't inspect or change **the content** of a request. Things RBAC **cannot** do:
- Reject a pod spec using an image from an **untrusted registry**, or using the `:latest` tag.
- Reject a container configured to **run as root**.
- Restrict which Linux **capabilities** a container may request.
- **Require** certain labels to always be present in `metadata`.

**Admission controllers** fill this gap: they inspect (and can **modify**) the actual request content, and can also trigger side effects, **after** authentication/authorization but **before** the object is persisted.

### What Admission Controllers Can Do
- **Validate** a request and **reject** it if it doesn't meet a policy.
- **Mutate** the request itself (change what's actually stored).
- Trigger **additional backend operations** as a side effect of the request.

### Built-in Admission Controllers (examples)

| Admission Controller | What it does |
|---|---|
| `AlwaysPullImages` | Forces every pod creation to **always pull** the image (ignores any cached local copy) |
| `DefaultStorageClass` | If a PVC is created with **no `storageClassName`**, automatically adds the **default** StorageClass ([Section 43](#43-storage-classes)) |
| `EventRateLimit` | Caps how many requests the API server will process at once, to prevent it being flooded |
| `NamespaceExists` ⚠️ deprecated | Rejects requests targeting a namespace that **doesn't exist** |
| `NamespaceAutoProvision` ⚠️ deprecated, not enabled by default | **Automatically creates** the namespace if it doesn't exist, instead of rejecting |
| `NamespaceLifecycle` (current, replaces both above) | Rejects requests to non-existent namespaces **and** prevents deletion of the protected `default`, `kube-system`, `kube-public` namespaces |

> 📌 `NamespaceExists` and `NamespaceAutoProvision` are **deprecated** — their behavior is now combined into **`NamespaceLifecycle`**, which is enabled by default on current clusters.

### Worked Example: `NamespaceExists` / `NamespaceLifecycle`

```bash
kubectl run mypod --image=nginx --namespace=blue
# Error: namespaces "blue" not found
```
Flow: the request authenticates → is authorized (user allowed to create pods) → reaches the `NamespaceLifecycle` (or legacy `NamespaceExists`) admission controller → it checks whether `blue` exists → it doesn't → **request rejected**, before ever reaching etcd.

If `NamespaceAutoProvision` were enabled instead, the same request would instead **auto-create** the `blue` namespace and let the pod creation proceed.

### Viewing and Changing Enabled Admission Controllers

**List what's currently enabled:**
```bash
kube-apiserver -h | grep enable-admission-plugins
```
> 📌 On a **kubeadm** cluster, the kube-apiserver runs as a **static pod**, so run this command **inside that pod**:
> ```bash
> kubectl exec -it <kube-apiserver-pod-name> -n kube-system -- kube-apiserver -h | grep enable-admission-plugins
> ```

**Enable additional admission controllers**, add/edit the `--enable-admission-plugins` flag:
```
--enable-admission-plugins=NodeRestriction,NamespaceAutoProvision
```
- Non-kubeadm setup: update the kube-apiserver **service** definition, then restart it.
- **kubeadm setup**: edit `/etc/kubernetes/manifests/kube-apiserver.yaml` directly — saving it triggers kubeadm to **automatically restart** the static pod (same pattern as [Section 18](#18-encrypting-secret-data-at-rest-etcd) and [Section 49](#49-authentication-in-kubernetes)).

**Disable** admission controllers with the equivalent flag:
```
--disable-admission-plugins=<name1>,<name2>
```

### Commands

| Command | Purpose |
|---|---|
| `kube-apiserver -h \| grep enable-admission-plugins` | Show admission controllers enabled by default |
| `kubectl exec -it <kube-apiserver-pod> -n kube-system -- kube-apiserver -h \| grep enable-admission-plugins` | Same, on a kubeadm cluster where the API server runs as a pod |

### Admission Controllers That Need Extra Configuration (not just a flag)

Most built-in admission controllers are **self-contained** — add their name to `--enable-admission-plugins` and they just work (e.g. `NodeRestriction`, `AlwaysPullImages`). But **a specific category** of built-in plugins need their **own configuration file**, because they must know things the plugin name alone can't express — e.g. **where an external service is**, **what credentials to use to reach it**, or **tunable thresholds/defaults**.

> 📌 **This is a *category* of plugins, not a one-off quirk of a single plugin.** `ImagePolicyWebhook` (used below as the worked example) needs this file chain because it calls out to an **external image-scanning webhook** and needs to be told its URL/certs. But the **same `--admission-control-config-file` → `AdmissionConfiguration` → plugin-specific-YAML mechanism** is shared by other built-in plugins that also need non-trivial config, e.g. `EventRateLimit` (rate-limit thresholds), `PodNodeSelector` and `PodTolerationRestriction` (per-namespace defaults). Any plugin needing config **beyond** a simple on/off switch uses this same chain — `ImagePolicyWebhook` is just one example of it, not the only plugin that works this way.
>
> This is also a **completely different mechanism** from [Section 56](#56-admission-webhooks-mutating--validating)'s `ValidatingWebhookConfiguration`/`MutatingWebhookConfiguration` — those need **no `--enable-admission-plugins` entry and no config-file chain at all**. `ValidatingAdmissionWebhook` and `MutatingAdmissionWebhook` are **generic, already-enabled-by-default** admission controllers; you register **your own** webhooks for **any** resource/logic simply by creating a `ValidatingWebhookConfiguration` object directly — no flag, no `AdmissionConfiguration` file. `ImagePolicyWebhook` here, by contrast, is one **specific, pre-built plugin** (written by the Kubernetes project, doing only image-policy checks) that happens to also talk to an external webhook — it just reaches that webhook through the older, file-based configuration path instead of the newer, object-based one.

```mermaid
flowchart LR
    APISERVER["kube-apiserver"] -->|"--admission-control-config-file"| AC["AdmissionConfiguration<br/>(admission-configuration.yaml)"]
    AC -->|"path: points to"| PC["Plugin config<br/>(imagepolicy-conf.yaml)"]
    PC -->|"kubeConfigFile: points to"| KC["KubeConfig-style file<br/>(kubeconf.yaml)"]
    KC -->|"server: the webhook URL<br/>+ certs to authenticate"| WH["External webhook service"]
```

**1. `AdmissionConfiguration`** — tells the API server where to find a given plugin's own config file:
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: ImagePolicyWebhook
    path: /etc/kubernetes/imgvalidation/imagepolicy-conf.yaml
```

**2. The plugin's own config file** — `ImagePolicyWebhook`'s specific settings:
```yaml
imagePolicy:
  kubeConfigFile: /etc/kubernetes/imgvalidation/kubeconf.yaml
  allowTTL: 50       # seconds to cache an "allow" response
  denyTTL: 50        # seconds to cache a "deny" response
  retryBackoff: 500  # ms between retries if the webhook is unreachable
  defaultAllow: false # fail CLOSED: if the webhook is unreachable, DENY (not allow)
```
> ⚠️ `defaultAllow: true` means **fail-open**: if the webhook backend is down/unreachable, images are **allowed anyway** — a serious gap if the whole point is to block unscanned/bad images. Set `defaultAllow: false` (fail-**closed**) unless you have a specific reason to prefer availability over security here.

**3. A KubeConfig-style file** — exactly the structure from [Section 50](#50-kubeconfig), used here purely to tell the **API server** how to reach the **webhook**, not a user's cluster:
```yaml
apiVersion: v1
kind: Config
clusters:
  - name: checker_webhook
    cluster:
      certificate-authority: /etc/kubernetes/imgvalidation/webhook.crt
      server: https://image-checker-webhook.default.svc:1323/image_policy   # the actual webhook endpoint
contexts:
  - name: checker_validator
    context:
      cluster: checker_webhook
      user: api-server
current-context: checker_validator
users:
  - name: api-server
    user:
      client-certificate: /etc/kubernetes/pki/front-proxy-client.crt
      client-key: /etc/kubernetes/pki/front-proxy-client.key
```
> 📌 This file is **not** about authenticating a *person* to the cluster — it's the API server authenticating **itself** to the external webhook, re-using the same YAML shape as a normal KubeConfig because that's a convenient existing format, not because a user context is involved.

**4. Wire it all into the kube-apiserver static pod manifest** (`/etc/kubernetes/manifests/kube-apiserver.yaml`) — **three changes**, all at once:

```yaml
spec:
  containers:
    - command:
        - kube-apiserver
        - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook   # A: enable the plugin, same as always
        - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml   # B: point at the AdmissionConfiguration
      volumeMounts:
        - mountPath: /etc/kubernetes/imgvalidation   # C: mount the config directory into the container
          name: imgvalidation
          readOnly: true
  volumes:
    - name: imgvalidation                            # C: the matching volume (hostPath, same pattern as Section 18)
      hostPath:
        path: /etc/kubernetes/imgvalidation
        type: DirectoryOrCreate
```

| Change | Purpose |
|---|---|
| **A** — `--enable-admission-plugins` | Same mechanism as any other admission controller ([Section 55](#55-admission-controllers) above) — just the plugin's name added to the list |
| **B** — `--admission-control-config-file` | **New, extra flag** — tells the API server where the `AdmissionConfiguration` object (from step 1) lives, so it knows this plugin needs extra config at all |
| **C** — `volumeMounts` + `volumes` | The config files (steps 1–3) live on the **host filesystem**, so they must be **mounted into the kube-apiserver container** to be readable — identical `hostPath` volume pattern already used for mounting an encryption config in [Section 18](#18-encrypting-secret-data-at-rest-etcd) |

> 📌 **So, to directly answer "is this different from the simple case?" — yes.** A plugin like `NodeRestriction` needs **only** step **A**. A plugin like `ImagePolicyWebhook` needs **A + B + C**, because it depends on external configuration (a webhook URL, certs, tunable behavior) that can't be expressed as a simple flag value — that extra config has to live in its own file(s), referenced via `--admission-control-config-file`, and made readable to the container via a volume mount.
> Saving the manifest, as always, triggers kubeadm to **automatically restart** the static pod — the same restart behavior as every other kube-apiserver manifest edit in these notes.

---

## 56. Admission Webhooks (Mutating & Validating)

Builds on [Section 55](#55-admission-controllers).

### Two Types of Admission Controllers

| Type | Does | Example (built in) |
|---|---|---|
| **Validating** | **Allows or rejects** a request, unchanged | `NamespaceExists`/`NamespaceLifecycle` ([Section 55](#55-admission-controllers)) — rejects requests targeting a non-existent namespace |
| **Mutating** | **Changes the request/object** itself before it's created | `DefaultStorageClass` ([Section 55](#55-admission-controllers)) — if a PVC has no `storageClassName`, it's automatically added |

- Some admission controllers can do **both**.
- **Order matters: mutating controllers run before validating ones.** This way, anything a mutation adds is available for validation to check. If it were the other way around, e.g. `NamespaceExists` (validating) would always reject a request for a missing namespace, since `NamespaceAutoProvision` (mutating) wouldn't have had a chance to create it first.
- If **any** admission controller in the chain rejects a request, the whole request is rejected with an error shown to the user.

### Custom Admission Controllers: Webhooks
Built-in admission controllers are compiled into Kubernetes itself. For **your own custom logic** (your own validation rules or mutations), Kubernetes supports **two special admission controllers**:

| Webhook type | Purpose |
|---|---|
| **MutatingAdmissionWebhook** | Calls out to your server to **change** a request |
| **ValidatingAdmissionWebhook** | Calls out to your server to **allow/reject** a request |

These run **after** all the built-in admission controllers, and call out to **your own server** (hosted inside or outside the cluster) over HTTP(S).

```mermaid
flowchart LR
    R["Request"] --> AUTH["Authentication + Authorization"]
    AUTH --> BUILTIN["Built-in admission controllers"]
    BUILTIN --> WH["Webhook admission controller"]
    WH -->|"AdmissionReview JSON"| SRV["Your webhook server<br/>(your own logic)"]
    SRV -->|"AdmissionReview response:<br/>allowed true/false (+ patch if mutating)"| WH
    WH --> ETCD["Allowed → persisted to etcd<br/>Rejected → error returned"]
```

### How the Exchange Works
1. The webhook admission controller sends an **`AdmissionReview`** object (JSON) to your server — contains the **user**, the **operation type**, the **target object**, and full details of the request.
2. Your server responds with its **own `AdmissionReview`** object:
   - `allowed: true` → request proceeds.
   - `allowed: false` → request is rejected.
   - For a **mutating** webhook, the response also includes a **JSON patch** describing the change to make.

**Example mutating response**: add a `users` label set to the requesting username.
- A JSON patch is a **list of operations**: `add`, `remove`, `replace`, `move`, `copy`, `test`.
- Example operation: `{"op": "add", "path": "/metadata/labels/users", "value": "<username>"}`
- The patch is sent **base64-encoded** inside the response.

> 📌 **Not exam-relevant to write this code yourself.** You won't be asked to develop a webhook server in the exam — the key takeaway is *what* a webhook server does (receives an AdmissionReview, returns allowed/denied and optionally a patch), not writing one from scratch.

### Setting Up a Webhook: Two Steps

**Step 1 — Deploy your own webhook server.**
- Can be written in **any language** (Go example in the official Kubernetes docs; could be Python, etc.) — the only requirement is it must accept and respond with the `AdmissionReview` JSON format the API server expects.
- Can run **outside** the cluster (your own server, reachable by URL), or **inside** the cluster as a Deployment + Service.

**The webhook server must serve HTTPS** — the API server only ever calls it over TLS, never plain HTTP. That means the server needs its own **certificate and private key**, and these need to exist **before** you can fill in `caBundle` in Step 2.

**Creating the cert/key for the webhook server** — mechanically the **same three-step `openssl` pattern** as signing a user certificate ([Section 49](#49-authentication-in-kubernetes)): generate a key, generate a CSR with a `-subj`, sign it with a CA.
```bash
openssl genrsa -out webhook-server-tls.key 2048
openssl req -new -key webhook-server-tls.key -subj "/CN=webhook-server.webhook-demo.svc" -out webhook-server-tls.csr
openssl x509 -req -in webhook-server-tls.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out webhook-server-tls.crt -days 365
```

> 📌 **This is a server certificate, not a user certificate — the `CN` answers a different question.** Same signing mechanics as [Section 49](#49-authentication-in-kubernetes)'s `dev-user` example, but what the `CN` is **for** is different:
>
> | | `dev-user`'s cert ([Section 49](#49-authentication-in-kubernetes)) | Webhook server's cert (here) |
> |---|---|---|
> | Proves | **Identity** — who is making the request | **Hostname** — which server you're actually talking to |
> | `CN` becomes | The **username** RBAC checks (`subjects[].name` must match) | The server's **hostname**, checked by TLS hostname validation |
> | Must equal | Whatever username the RoleBinding expects | The **exact** in-cluster Service DNS address the API server will connect to (e.g. `webhook-server.webhook-demo.svc`) |
>
> If the webhook server's `CN`/SAN doesn't match the address the API server actually connects to, the connection fails with a **hostname-verification error** — even if the CA signed it correctly. Same signing step, answering a completely different question.

Once the `.crt`/`.key` exist, load them into the cluster as a **TLS Secret**:
```bash
kubectl create secret tls webhook-server-tls \
  --cert=/root/keys/webhook-server-tls.crt \
  --key=/root/keys/webhook-server-tls.key \
  --namespace=webhook-demo
```
- This is the same `kubernetes.io/tls` Secret type from [Section 38](#38-ingress) (`kubectl create secret tls`, holding `tls.crt` + `tls.key`) — same command, same purpose (give a server its HTTPS certificate), just a different consumer (a webhook server pod instead of an Ingress controller).
- The webhook server's **Deployment** mounts this Secret as a volume (same `volumes`/`volumeMounts` + `secret.secretName` pattern as [Section 17](#17-secrets)) so its code can load the cert/key at startup and serve HTTPS.

**Where `caBundle` (Step 2) comes from**: it's the **CA certificate** that **signed** the webhook server's cert above, base64-encoded:
```bash
cat ca.crt | base64 -w 0
```
Paste that output as the value of `caBundle` — this is how the **API server** knows to **trust** the webhook server's certificate when it connects (it checks the server's cert was signed by this CA, the same validation principle as [Section 50](#50-kubeconfig)'s `certificate-authority-data`).

**Step 2 — Register it with a webhook configuration object.**

**In-cluster webhook server** (referenced via a Service):
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration        # or MutatingWebhookConfiguration
metadata:
  name: pod-policy-webhook
webhooks:
  - name: pod-policy.example.com
    clientConfig:
      service:
        namespace: default
        name: webhook-service
        path: "/validate"
      caBundle: <base64-encoded-CA-cert>
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
        scope: "Namespaced"
```

**External webhook server** (referenced via a plain URL instead of `service`):
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: pod-policy-webhook
webhooks:
  - name: pod-policy.example.com
    clientConfig:
      url: "https://my-webhook-server.example.com/validate"
      caBundle: <base64-encoded-CA-cert>
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
```
- `clientConfig` takes **either** `service` **or** `url`, never both — `service` for a server running **inside** the cluster, `url` for one hosted **externally**.

| Field | Purpose |
|---|---|
| `kind` | `ValidatingWebhookConfiguration` or `MutatingWebhookConfiguration` |
| `webhooks[].clientConfig` | **Where** your webhook server is: either a `url` (external server) or a `service` reference (in-cluster Service — namespace/name/path) |
| `webhooks[].clientConfig.caBundle` | The **CA certificate** (base64-encoded), since the API server talks to the webhook server over **TLS** |
| `webhooks[].rules` | **When** to call the webhook: `apiGroups`, `apiVersions`, `operations` (`CREATE`, `UPDATE`, `DELETE`, ...), `resources`, `scope` |

- In the example, the webhook is only called for **`CREATE`** requests on **`pods`** — not every request triggers it, only ones matching `rules`.

**`scope`** restricts the rule by **where the resource lives**:

| Value | Matches |
|---|---|
| `Namespaced` | Only **namespaced** resources ([Section 54](#54-clusterroles--clusterrolebindings)) — e.g. pods, deployments |
| `Cluster` | Only **cluster-scoped** resources — e.g. nodes, PersistentVolumes, Namespace objects themselves |
| `*` | No restriction — matches either (this is the **default** if `scope` is omitted) |

- For a rule targeting `pods` (always namespaced), `scope: "Namespaced"` is just being explicit — it has no practical effect since pods can't be anything else.
- `scope` matters more when a rule's `resources` could plausibly mean different things, or as a safety habit: explicitly setting `Namespaced` avoids accidentally having the webhook fire for unrelated cluster-scoped objects if the rule is ever broadened.

**Example where `scope` actually changes behavior** — a webhook validating **PersistentVolume** creation. `persistentvolumes` is a **cluster-scoped** resource ([Section 54](#54-clusterroles--clusterrolebindings)), so this rule only makes sense with `scope: "Cluster"`:
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: pv-policy-webhook
webhooks:
  - name: pv-policy.example.com
    clientConfig:
      service:
        namespace: default
        name: webhook-service
        path: "/validate-pv"
      caBundle: <base64-encoded-CA-cert>
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["persistentvolumes"]
        scope: "Cluster"
```
- With `scope: "Cluster"`, this rule only ever matches `persistentvolumes` objects themselves (cluster-scoped) — it will **never** fire for anything namespaced, even if `resources` were ever broadened to include a namespaced type by mistake.
- Using `scope: "*"` here would be harmless in practice too (since `persistentvolumes` has no namespaced variant), but `Cluster` is the more precise, self-documenting choice — it states the intent explicitly rather than leaving it implicit.

**Example where `scope` genuinely changes which requests get caught** — some built-in resource **kinds** can be requested at **two different API paths**, one namespaced and one cluster-wide, and a webhook rule matching that resource name sees **both** unless `scope` narrows it down. A clear case: listing/watching **`events`**. The `events` resource exists both as:
- a **namespaced** call — `GET /api/v1/namespaces/default/events` (events scoped to one namespace), and
- a **cluster-wide** call — `GET /api/v1/events` (events across **all** namespaces at once, no namespace in the path).

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: events-policy-webhook
webhooks:
  - name: events-policy.example.com
    clientConfig:
      service:
        namespace: default
        name: webhook-service
        path: "/validate-events"
      caBundle: <base64-encoded-CA-cert>
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["events"]
        scope: "Namespaced"       # <- try removing this line and compare
```

| `scope` value on this rule | Which `events` creation requests actually trigger the webhook |
|---|---|
| `scope: "Namespaced"` | Only requests made **within a specific namespace's path** |
| `scope: "Cluster"` | Only requests made via the **cluster-wide path** (no namespace in the request path) |
| `scope: "*"` (or omitted) | **Both** — every `events` creation, regardless of which path it came in through |

- Here, **removing** `scope: "Namespaced"` from this exact rule **does** change behavior: the webhook would start firing for the cluster-wide `events` path too, which it previously never saw.
- This is the distinction the PV example couldn't show, because `persistentvolumes` only ever has **one** path (cluster-scoped) to begin with — there was nothing for `scope` to exclude. `events` has **both**, so `scope` is doing real, visible filtering work here.

- For an in-cluster webhook server: deploy it as a **Deployment**, expose it with a **Service** (e.g. `webhook-service`), and reference that Service (namespace + name) in `clientConfig`.

---

## 57. API Versions

Builds on [Section 51](#51-api-groups) (groups, resources, verbs). This section is about the **maturity levels** within an API group.

### The Three Maturity Stages

| Stage | Name pattern | Enabled by default? | Reliability |
|---|---|---|---|
| **Alpha** | `v1alpha1`, `v1alpha2`, ... | ❌ **No** | May lack end-to-end tests, may have bugs, **may be dropped without notice** |
| **Beta** | `v1beta1`, `v1beta2`, ... | ✅ Yes | Has end-to-end tests, may still have minor bugs; project is **committed** to eventually reaching GA |
| **GA / Stable** | `v1` (no alpha/beta suffix) | ✅ Yes | Most bugs fixed; covered by **conformance tests**; reliable and supported for many releases |

```mermaid
flowchart LR
    A["Alpha<br/>v1alpha1<br/>(off by default, unstable)"] --> B["Beta<br/>v1beta1<br/>(on by default, mostly stable)"] --> G["GA / Stable<br/>v1<br/>(on by default, fully supported)"]
```

- **Alpha** is for **expert users** testing and giving early feedback — not for general/production use.
- **Beta** is for users doing **beta testing** and giving feedback on soon-to-stabilize features.
- **GA** is for **everyone** — the default expectation for production use.

> 📌 Examples at time of recording: `internal.apiserver.k8s.io` (Alpha), the **flow control** API group (Beta); most groups (`apps`, `authentication`, `authorization`, `certificates`, `coordination`, etc.) are GA. These examples will change over time — check your own cluster's versions rather than memorizing specific group names.

### Multiple Versions Can Coexist
A single API **group** can support **several versions at once** — e.g. `apps` offering `v1alpha1`, `v1beta1`, and `v1` all simultaneously. You could create the **same object** using **any** of these versions in your YAML's `apiVersion` field, and all would work (provided the version is enabled).

**Real example**: `autoscaling` has `v1`, `v2`, `v2beta1`, `v2beta2`; `node.k8s.io` has `v1`, `v1beta1`, `v1alpha1`.

### Preferred Version vs Storage Version

| Term | Meaning |
|---|---|
| **Preferred version** | The version used **by default** when retrieving objects — e.g. what `kubectl get` or `kubectl explain` ([Section 11](#11-kubectl-explain--api-resources)) queries/returns, if you don't specify one |
| **Storage version** | The version an object is **actually converted to and stored as in etcd**, regardless of which `apiVersion` you used to create it |

- Only **one** version can be the preferred version, and only **one** can be the storage version, **per group**.
- They are **usually the same**, but **don't have to be**.
- Example: if you create an object with `apiVersion: apps/v1alpha1` but the storage version is `apps/v1`, it gets **converted to `v1`** before being written to etcd.

**Finding the preferred version**: it's listed when you query the group's API directly, e.g. hitting the API server's `/apis/batch` path shows the supported versions (`v1`, `v1beta1`, ...) and marks which one is preferred.

**Finding the storage version**: there is currently **no API or `kubectl` command** that shows this directly. The only way is to inspect the object as actually stored, by **querying etcd directly**:
```bash
ETCDCTL_API=3 etcdctl get /registry/deployments/default/blue --cert ... --key ... --cacert ...
```
The output reveals the `apiVersion` the object is actually stored with (e.g. `apps/v1`) — same `etcdctl` pattern used in [Section 18](#18-encrypting-secret-data-at-rest-etcd).

### Enabling/Disabling a Specific Version

Alpha versions (and any version you want to turn on/off) are controlled via the `--runtime-config` flag on the kube-apiserver:
```
--runtime-config=<group>/<version>=true
```

**Example** — enable the `internal.apiserver.k8s.io/v1alpha1` API group/version:
```
--runtime-config=internal.apiserver.k8s.io/v1alpha1=true
```

**Multiple entries**, comma-separated:
```
--runtime-config=internal.apiserver.k8s.io/v1alpha1=true,batch/v2alpha1=true
```

On a kubeadm cluster, edit the flag directly in the static pod manifest (`/etc/kubernetes/manifests/kube-apiserver.yaml`):
```yaml
spec:
  containers:
    - command:
        - kube-apiserver
        - --runtime-config=internal.apiserver.k8s.io/v1alpha1=true
```
- After editing this flag, the kube-apiserver must be **restarted** for it to take effect (same manifest-edit pattern as [Section 18](#18-encrypting-secret-data-at-rest-etcd) / [Section 49](#49-authentication-in-kubernetes) / [Section 55](#55-admission-controllers) — on kubeadm, saving the manifest triggers an **automatic restart** of the static pod).

### Changing the Preferred and Storage Versions

> ⚠️ **For built-in API groups (`apps`, `batch`, `networking.k8s.io`, etc.): NO changes are possible, ever — full stop.** There is no flag, no config file, no `kubectl` command, nothing you as a cluster operator can set to change either the preferred or the storage version of a built-in group. Both are **hardcoded into that Kubernetes release's source code**. The **only** way either value changes is by **upgrading (or downgrading) the cluster's Kubernetes version** to a release where the Kubernetes project itself moved it — that's a side effect of the upgrade, not something you configure. As a cluster operator, you have **no lever to pull here at all** for built-in groups.

**The one exception — CRDs (Custom Resource Definitions) you own.** For a CRD with multiple versions, you **do** control both, via its `versions` list:
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
spec:
  versions:
    - name: v1alpha1
      served: true
      storage: false
    - name: v1
      served: true
      storage: true       # ← the storage version
```
- `served: true` means clients may use that version to read/write.
- The version with **`storage: true`** is the **storage version** — exactly **one** version must have this set to `true`. Flip it to a different version and **apply the updated CRD** to change it. Existing objects are **not rewritten automatically** — Kubernetes converts on next read/write, or you can force a rewrite by re-submitting all existing objects (`kubectl get <resource> -o yaml | kubectl replace -f -`, the same pattern used for re-encrypting Secrets in [Section 18](#18-encrypting-secret-data-at-rest-etcd)).
- There is no separate "preferred" flag on a CRD — for CRDs, **the first `served: true` version listed, conventionally the newest, is treated as preferred**; `kubectl` and clients typically default to interacting via whichever version the CRD author put first/marked as the main one.

---

## 58. API Deprecation Policy

Builds on [Section 57](#57-api-versions) (Alpha/Beta/GA, preferred/storage versions). This answers: **why support multiple versions at once, and when can an old one be removed?**

### The Four Rules

| Rule | Statement |
|---|---|
| **1** | API elements may only be **removed by incrementing the API version** — a field/resource can't just vanish from the *same* version |
| **2** | Objects must **round-trip** between supported versions in a release **without information loss** (except whole resources that genuinely don't exist in some version) |
| **3** | A version **cannot be deprecated until a newer, at-least-as-stable** version exists (GA can deprecate Beta/Alpha; **Alpha/Beta can never deprecate a GA version**) |
| **4a** | Once deprecated, a version must still be **supported** for: **GA** → no less than **12 months or 3 releases** (whichever is longer); **Beta** → no less than **9 months or 3 releases**; **Alpha** → **0 releases** (no guaranteed support at all) |
| **4b** | The **preferred/storage version** may not advance until a release has shipped that supports **both** the new version **and** the previous one |

### Rule 1 in Practice: Removing a Field

Say `codecloud.com/v1alpha1` has a `Webinar` resource, and it's later decided to remove it.
- ❌ Can't just delete it from `v1alpha1`.
- ✅ Must **bump to `v1alpha2`** and drop it there instead — `v1alpha1` keeps `Webinar` as it was.
- This means **both** versions must be supported for a while, and users must **migrate their YAML files** from the old `apiVersion` to the new one.

### Rule 2 in Practice: Round-Tripping

If `v1alpha2` adds a new field (e.g. `duration`) that didn't exist in `v1alpha1`:
- Converting an object **`v1alpha1` → `v1alpha2` → back to `v1alpha1`** must produce the **same** object as the original `v1alpha1` version.
- So an **equivalent field** must be added to `v1alpha1` too (even if unused there), so the round-trip doesn't silently lose data.

### Full Lifecycle Walkthrough (fictional `codecloud.com` API group)

| Kubernetes release | Versions available | Preferred/storage | Notes |
|---|---|---|---|
| **X** | `v1alpha1` | `v1alpha1` | First release — only version, so it's automatically preferred/storage |
| **X+1** | `v1alpha2` only | `v1alpha2` | `v1alpha1` **dropped** — allowed per Rule 4a (Alpha needs **0 releases** of support). Release notes must mention this |
| **X+2** | `v1beta1` only | `v1beta1` | First Beta — again, the prior Alpha version (`v1alpha2`) isn't required to carry over |
| **X+3** | `v1beta1` **+** `v1beta2` | still `v1beta1` | First Beta-to-Beta transition: **both** must now be supported (Rule 4a: Beta needs ≥9 months/3 releases). `v1beta1` is now **deprecated** (shows a warning) but **not yet removed**. Preferred/storage **can't advance yet** (Rule 4b — this is the first release supporting both) |
| **X+4** | `v1beta1` + `v1beta2` | now `v1beta2` | Second release supporting both → preferred/storage **can now advance** to `v1beta2` |
| **X+5** | `v1beta1` + `v1beta2` + `v1` (GA) | still `v1beta2` | GA ships, but preferred/storage stays `v1beta2` for one more release (Rule 4b again); `v1beta1` **and** `v1beta2` are now deprecated |
| **X+6** | `v1beta2` + `v1` | now `v1` | `v1beta1` removed (3 releases of deprecation support completed: X+3, X+4, X+5) — preferred/storage advances to `v1` |
| **X+7** | `v1beta2` + `v1` | `v1` | No change — `v1beta2` still finishing its 3-release support window |
| **X+8** | `v1` only | `v1` | `v1beta2` finally removed |

### Rule 3 in Practice: Can a New Alpha Deprecate GA?

Say `v2alpha1` is released once `v1` is GA. **Can `v1` be deprecated now?**
- ❌ **No.** Rule 3: a version can only be deprecated by one **at least as stable**. `v2alpha1` (Alpha) is **less** stable than `v1` (GA).
- `v2` must go through its **own** full lifecycle (`v2alpha1` → `v2alpha2` → `v2beta1` → `v2beta2` → `v2`) before a `v2` **GA** release can finally deprecate `v1`.

### `kubectl convert`: Migrating Old Manifests

When an old API version is removed, existing YAML files using it must be updated. The `kubectl convert` plugin automates this:

```bash
kubectl convert -f old-deployment.yaml --output-version apps/v1
```
- Takes an old manifest and outputs the equivalent definition in the **requested** `apiVersion`.
- By default this just **prints** the converted YAML to the screen — it doesn't touch the original file.

**Saving the converted output to a new file**, redirect with `>`:
```bash
kubectl convert -f /root/ingress-old.yaml --output-version networking.k8s.io/v1 > /root/ingress-new.yaml
```
- `-f` — the old manifest to convert (here, an old `Ingress` definition).
- `--output-version` — the target `apiVersion` (here, the current `networking.k8s.io/v1` — see [Section 38](#38-ingress)).
- `> /root/ingress-new.yaml` — saves the converted result to a **new** file rather than printing it, leaving `ingress-old.yaml` untouched. You'd then `kubectl apply -f /root/ingress-new.yaml` to actually create/update the object with the up-to-date version.
- ⚠️ **Not installed by default** — it's a separate **kubectl plugin**, installed the same way as `kubectl` itself.

**Installing `kubectl convert`** (Linux, amd64 — adjust the OS/arch for other platforms):
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert"
sudo install -o root -g root -m 0755 kubectl-convert /usr/local/bin/kubectl-convert
kubectl convert --help
```
- Downloads the plugin binary matching the **current stable** Kubernetes release.
- `install -o root -g root -m 0755` places it on the `PATH` as `/usr/local/bin/kubectl-convert`, owned by root with executable permissions — the standard way `kubectl` plugins (named `kubectl-<name>`) are installed so `kubectl convert` can find and run it.
- `kubectl convert --help` confirms it's installed and working.

---

## 59. Custom Resource Definitions (CRDs)

Builds on [Sections 51](#51-api-groups) and [57](#57-api-versions) (groups, versions).

### Recap: What a Controller Actually Does
A **resource** (e.g. a Deployment) is just data stored in **etcd** — creating/listing/deleting it only touches that record. The *behavior* — e.g. a Deployment actually creating a ReplicaSet, which creates pods — comes from a **controller**: a background process that continuously **watches** a resource type and makes the cluster match what's defined. Built-in examples: the Deployment controller, ReplicaSet controller, Job controller, etc. — you never had to write these; they ship with Kubernetes.

```mermaid
flowchart LR
    ETCD["Resource data in etcd<br/>(e.g. a Deployment object)"] -.->|"watched by"| C["Controller<br/>(background process)"]
    C -->|"takes action to match desired state"| R["Real changes on the cluster<br/>(e.g. creates a ReplicaSet → pods)"]
```

### The Goal: a Totally Custom Resource
Kubernetes lets you define **your own** resource types, for **anything** — the lecture's example is a `FlightTicket` object that should trigger an actual flight booking via an external API when created.

```yaml
apiVersion: flights.com/v1
kind: FlightTicket
metadata:
  name: my-flight-ticket
spec:
  from: Mumbai
  to: London
  number: 2
```
Without any setup, creating this fails:
```
error: no matches for kind "FlightTicket" in version "flights.com/v1"
```
Kubernetes has no idea what a `FlightTicket` is — it must be **defined** first.

### Two Separate Pieces Needed

| Piece | Role |
|---|---|
| **CustomResourceDefinition (CRD)** | Teaches the API server about the **new resource type** itself — its schema, its group, its versions. Lets you **create/list/delete** the object in etcd |
| **Custom Controller** | A program you write that **watches** for that resource and performs real actions (e.g. calling an external booking API) |

> 📌 A CRD **alone** does nothing beyond store data in etcd. Without a custom controller, creating a `FlightTicket` object doesn't actually book a flight — it just sits there as inert data.

### Defining the CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: flighttickets.flights.com
spec:
  scope: Namespaced
  group: flights.com
  names:
    kind: FlightTicket
    singular: flightticket
    plural: flighttickets
    shortNames:
      - ft
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                from:
                  type: string
                to:
                  type: string
                number:
                  type: integer
                  minimum: 1
                  maximum: 10
```

| Field | Purpose |
|---|---|
| `apiVersion: apiextensions.k8s.io/v1` | The CRD object's **own** API — fixed, not your custom group |
| `spec.scope` | `Namespaced` or `Cluster` ([Section 54](#54-clusterroles--clusterrolebindings) — e.g. pods/deployments are namespaced, nodes/PVs/namespaces are not) |
| `spec.group` | Your custom **API group** (`flights.com`) — this is the part before the `/` in `apiVersion` |
| `spec.names.kind` | The `kind` used in object YAML (`FlightTicket`) |
| `spec.names.singular` / `plural` | Display name in `kubectl` output, and the name used by the API/`kubectl api-resources` ([Section 11](#11-kubectl-explain--api-resources)) |
| `spec.names.shortNames` | A short alias (e.g. `ft`) usable in `kubectl` commands |
| `spec.versions` | Same Alpha/Beta/GA concept as [Section 57](#57-api-versions) — a resource can have multiple versions as it matures |
| `versions[].served` | Whether this version can actually be used to read/write objects |
| `versions[].storage` | **Exactly one** version must have this `true` — the storage version ([Section 57](#57-api-versions)) |
| `versions[].schema.openAPIV3Schema` | Defines the **allowed fields and types** under `spec` (an OpenAPI v3 schema), plus validations like `minimum`/`maximum` |

- If a value violates the schema (e.g. `number: 20` with `maximum: 10`), the API server **rejects the object** with a validation error.

`kubectl create -f crd-definition.yaml` → once the CRD exists, you can `create`/`get`/`delete` `FlightTicket` objects exactly like any built-in resource.

### What's Still Missing: the Custom Controller
The CRD only gets you storage + validation in etcd. To make something **actually happen** (call an external API, create related objects, etc.), you need a **custom controller**:
- A program (commonly written in Go, using client libraries that ship with Kubernetes) that **watches** for create/update/delete events on your custom resource.
- On each event, it performs the real action — e.g. calling `bookflight.com/api` to book or cancel a ticket.

> 📌 Writing the controller itself is **beyond CKAD scope** (it's real programming against the Kubernetes API) — the exam-relevant takeaway is understanding **what a CRD is**, **what it alone can and can't do**, and that a **controller** is the piece that gives it real behavior. The next lecture covers getting started with building one.

---

## 60. Developing Custom Controllers

Builds on [Section 59](#59-custom-resource-definitions-crds). Covers the **missing piece** from that section: how a custom controller actually gets built.

> ⭐ **Exam scope note (from the lecture itself)**: writing a custom controller is **not expected** on the CKAD exam — it needs real coding/Go knowledge. What **is** fair game: working with **CRDs** themselves ([Section 59](#59-custom-resource-definitions-crds)), and **using existing controllers/operators** already deployed on a cluster. Read this section for understanding, not for hands-on exam prep.

### What a Controller Is, Concretely
Any process/code that runs in a **loop**, continuously watching the Kubernetes API for changes to a specific object type (e.g. `FlightTicket`), and reacting to them (e.g. calling an external flight-booking API to book/edit/cancel a ticket).

### Why Not "Just" Write It in Python (or any language)?
Technically possible — query the API server, watch for changes, call out to your external system — but:
- Naively **polling** the API repeatedly is **expensive**.
- You'd have to build your **own caching and queuing** mechanisms from scratch to do it efficiently and reliably.

### Why Go Is the Usual Choice
The **Kubernetes Go client** provides libraries (e.g. **shared informers**) that already implement efficient **caching** and **queuing** for watching resources — this is why most custom controllers (and the Kubernetes source code itself) are written in **Go**.

### High-Level Build Process

```mermaid
flowchart LR
    A["Clone sample-controller<br/>(GitHub template repo)"] --> B["Customize controller.go<br/>with your own logic"]
    B --> C["Build the Go code"]
    C --> D["Run it locally<br/>(pointed at a KubeConfig)"]
    D --> E["Package as a Docker image"]
    E --> F["Deploy into the cluster<br/>as a Pod/Deployment"]
```

1. Install **Go**.
2. Clone the **`sample-controller`** GitHub repository (an official starting template).
3. Edit `controller.go` with your custom logic (e.g. calling the flight-booking API on create/update/delete).
4. **Build** and **run** the code — pass it a **KubeConfig** ([Section 50](#50-kubeconfig)) so it can authenticate to the API server, same as `kubectl` would.
5. Once running, it watches for `FlightTicket` events and performs the real action (API calls to book/cancel).
6. For ongoing use: **containerize** it (build a Docker image — [Section 12](#12-docker-images--dockerfile)) and run it **inside the cluster** as a **Pod** or **Deployment**, rather than running it manually each time.

### Takeaway
- **CRD** ([Section 59](#59-custom-resource-definitions-crds)) = defines the custom resource type.
- **Custom controller** (this section) = the code that gives that resource real behavior.
- Together, these are the foundation of **Operators** (covered next).

---

## 61. Operators

Builds on [Sections 59](#59-custom-resource-definitions-crds) and [60](#60-developing-custom-controllers) (CRD + custom controller).

> ⭐ **Exam scope note (from the lecture itself)**: no exam questions expected on Operators specifically — the curriculum focuses on **CRDs**. This section is a conceptual add-on, good to recognize but not deep hands-on material.

### The Problem Operators Solve
So far, a CRD and a custom controller are **two separate things** you set up manually:
1. Create the CRD.
2. Create resources using it.
3. Separately deploy the custom controller (as a Pod/Deployment).

The **Operator framework** packages **both** (CRD + controller) together as **one deployable unit**. Installing an operator (e.g. a "flight operator") automatically creates the CRD, lets you create its custom resources, and deploys the controller — all from one install step.

```mermaid
flowchart LR
    O["Operator<br/>(single deployable package)"] --> CRD["CRD<br/>(the custom resource type)"]
    O --> CTRL["Custom Controller<br/>(deployed as a Deployment)"]
```

### Operators Do More Than Just "Deploy the App"
A real operator typically automates the **full lifecycle** of managing an application — everything a **human operator** would otherwise do by hand:

| Task | Example (etcd Operator) |
|---|---|
| Install | Deploys an etcd cluster by watching an `EtcdCluster` CRD |
| Maintain | Keeps the cluster running/healthy |
| **Backup** | A separate **backup operator** component, triggered by creating a CRD for it |
| **Restore** | A separate **restore operator** component, same pattern |
| Fix issues | Automated remediation of common problems |

> 📌 This is the key insight: an operator isn't just "a CRD + a controller that creates pods" — it encodes **operational know-how** (backup/restore/upgrade/repair) as code, triggered by creating/updating custom resources.

### OperatorHub
A catalog of ready-made operators for popular applications: **etcd**, **MySQL**, **Prometheus**, **Grafana**, **Argo CD**, **Istio**, and many more.

Installing an operator from OperatorHub is typically:
1. Install the **Operator Lifecycle Manager (OLM)** (a one-time cluster prerequisite).
2. Install the **specific operator** you want.

That's it — the operator then manages its application's full lifecycle going forward.

### Takeaway

| Concept | What it is |
|---|---|
| **CRD** ([Section 59](#59-custom-resource-definitions-crds)) | Defines a new custom resource type |
| **Custom Controller** ([Section 60](#60-developing-custom-controllers)) | Code that watches that resource and acts on it |
| **Operator** (this section) | **CRD + Controller packaged together**, often with extra operational logic (backup, restore, scaling, upgrades) for managing a specific application's full lifecycle |

---

## 62. Helm — Why It Exists

### The Problem: A Real App Is Many Objects
Even a modest app (the lecture's example: WordPress) typically needs **several interconnected objects**:

| Object | Purpose |
|---|---|
| **Deployment(s)** | The pods to run (e.g. MySQL + the web server) |
| **PersistentVolume** + **PersistentVolumeClaim** | Storage for the database ([Sections 41](#41-persistent-volumes)/[42](#42-persistent-volume-claims)) |
| **Service** | Expose the web server ([Section 8](#8-services--nodeport)/[9](#9-services--clusterip)) |
| **Secret** | Store the admin password ([Section 17](#17-secrets)) |
| ...and possibly more | Backups, extra config, etc. |

Each object usually means its **own YAML file**, each applied separately with `kubectl apply`. That alone is tedious but manageable. The **real pain** shows up afterward:

- **Customizing**: downloaded YAMLs have defaults you don't want (e.g. a `20Gi` PV when you need `100Gi`) — you have to **hunt through every file** and edit the right one.
- **Upgrading**: months later, upgrading a component means editing multiple YAMLs again, carefully, to avoid changing the wrong thing in the wrong place.
- **Deleting**: removing the app means **remembering every object** that belongs to it and deleting them one by one — nothing tracks "these N objects are one app."
- **One giant YAML file isn't really a fix either**: merging everything into a single file avoids juggling multiple files, but now you're searching through a long, undifferentiated document instead — multiple well-organized files are arguably easier to navigate than one large one.

### The Core Insight: Kubernetes Doesn't Know What an "App" Is
Kubernetes only ever sees **individual objects** — a Deployment here, a Secret there. It has **no concept** that a given PV, Deployment, Service and Secret are all part of one logical thing called "WordPress." Each object is managed completely independently.

### Helm: A Package Manager for Kubernetes
**Helm** is built specifically to understand **the app as a whole** — a collection of related Kubernetes objects treated as **one package**.

```mermaid
flowchart LR
    subgraph Without Helm
        Y1[deployment.yaml] & Y2[pv.yaml] & Y3[pvc.yaml] & Y4[service.yaml] & Y5[secret.yaml]
        Y1 & Y2 & Y3 & Y4 & Y5 --> K1["kubectl apply (x5, individually)"]
    end
    subgraph With Helm
        P["WordPress package<br/>(Helm chart)"] --> H["helm install"]
        H --> K2["All 5 objects created together"]
    end
```

**Analogy**: installing a video game. The game is made of thousands of files (executable, audio, graphics, config) — but you don't download each one manually. An **installer** handles placing every file correctly with one action. Helm does the equivalent for a Kubernetes app's YAML/objects.

### What You Get With Helm

| Capability | What it replaces |
|---|---|
| **Install** the whole app with **one command** | Running `kubectl apply` on every individual YAML file |
| **Customize settings in one place** — a single `values.yaml` file (e.g. PV size, site name, admin password, DB engine settings) | Editing the relevant field inside many separate YAML files |
| **Upgrade** the app with **one command** | Manually figuring out which objects need to change and updating each carefully |
| **Roll back** to a previous **revision** | No equivalent without Helm — you'd have to manually revert each object |
| **Uninstall** with **one command** | Manually remembering and deleting every object that belonged to the app |

### Helm's Two Roles
- **Package manager**: install/uninstall an app as a single unit (like an installer/uninstaller wizard).
- **Release manager**: track **revisions** of an installed app, so you can **upgrade** or **roll back** as a whole — conceptually similar to how a Deployment tracks revisions for rolling updates/rollbacks ([Section 33](#33-deployments--updates-rollouts--rollbacks)), but at the level of an **entire multi-object app**, not just one Deployment.

> 📌 **Core idea to take away**: Helm lets you manage a Kubernetes app **as an app**, not as a loose pile of individual objects you have to track and edit by hand. The next lectures cover the actual Helm commands and chart structure in detail.

---

## 63. Installing Helm

Builds on [Section 62](#62-helm--why-it-exists).

### Prerequisite
A **working Kubernetes cluster**, with `kubectl` **installed and configured** on your machine (i.e. a working **KubeConfig** — [Section 50](#50-kubeconfig)) pointed at that cluster. Helm doesn't replace `kubectl`'s connection setup — it **uses** the same credentials/config already in place.

### Installing on Linux

| Package system | Command |
|---|---|
| **Snap** | `sudo snap install helm --classic` |
| **apt** (Debian/Ubuntu) | Add Helm's signing key and apt source first (see below), then `sudo apt-get install helm` |
| **pkg** (FreeBSD) | `pkg install helm` |

**apt-based install** (Debian/Ubuntu) — current official method, from Helm's own documentation:
```bash
HELM_BUILDKITE_APT_KEY_ID="DDF78C3E6EBB2D2CC223C95C62BA89D07698DBC6"

sudo apt-get install curl gpg --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey > "${TMPDIR:-/tmp}/helm.asc"

# Ensure that the key ID matches to prevent a repository compromise from establishing an attacker controlled key
if [ "$(gpg --import --import-options=show-only --with-colons "${TMPDIR:-/tmp}/helm.asc" \
        | awk -F: '$1 == "fpr" {print $10}' | head -n 1)" != "${HELM_BUILDKITE_APT_KEY_ID}" ]; then
    echo "ERROR: Unexpected Helm APT key ID: potential key compromise"
    exit 1
fi

# Remove configuration left by earlier versions of these instructions
sudo rm -f /etc/apt/sources.list.d/helm-stable-debian.list /usr/share/keyrings/helm.gpg

sudo install -m 0644 -Dt /etc/apt/keyrings/ "${TMPDIR:-/tmp}/helm.asc"
sudo tee /etc/apt/sources.list.d/helm-stable-debian.sources > /dev/null <<EOF
Types: deb
URIs: https://packages.buildkite.com/helm-linux/helm-debian/any/
Suites: any
Components: main
Signed-By: /etc/apt/keyrings/helm.asc
EOF

sudo apt-get update
sudo apt-get install helm
```

| Step | Purpose |
|---|---|
| `HELM_BUILDKITE_APT_KEY_ID="..."` | Helm's **published key fingerprint**, set as a named variable so it's easy to see what's being checked against and to update later if the key ever rotates |
| `curl ... > helm.asc` | Downloads Helm's **signing key** |
| The `if [ ... ]` fingerprint check | Confirms the downloaded key's fingerprint matches `HELM_BUILDKITE_APT_KEY_ID` — guards against a compromised or spoofed repo |
| `rm -f .../helm-stable-debian.list .../helm.gpg` | Cleans up leftover config from the **old, deprecated** apt-key-based instructions, if present |
| `install -m 0644 -Dt /etc/apt/keyrings/` | Places the verified key in apt's **keyrings** directory |
| `tee .../helm-stable-debian.sources` | Adds Helm's **package repository** as a new apt source, in the modern `.sources` format, referencing the keyring for signature verification (`Signed-By`) |
| `apt-get update` | Refreshes apt's package index to pick up the new source |
| `apt-get install helm` | Installs Helm itself |

> 📌 **Source**: [helm.sh/docs/intro/install/#from-apt-debianubuntu](https://helm.sh/docs/intro/install/#from-apt-debianubuntu) — check this page directly for the latest version of these instructions, since package repos and key IDs can change over time.

> 📌 **Why `--classic` with snap**: by default, snap packages run in a **strict, isolated sandbox** with limited access to the host filesystem. `--classic` installs Helm with **relaxed confinement**, giving it normal access to the host — specifically so it can **read your KubeConfig** (`~/.kube/config`) to know how to reach your cluster. Without it, Helm might not be able to see that file.

- Helm is also installable on **Windows** and **macOS** — always check the **official Helm documentation** for the current install instructions for your OS, as package manager commands/sources can change over time.

---

## 64. Helm Concepts & Commands

Builds on [Sections 62](#62-helm--why-it-exists)/[63](#63-installing-helm).

### Templates + Values = a Chart

Starting point: separate YAML files for WordPress's components (`deployment.yaml`, `secret.yaml`, `pvc.yaml`, `service.yaml`, etc.) — each defining one object, as usual.

**Step 1 — Turn hardcoded values into variables (templates).** Anything likely to change between deployments (image version, disk size, admin password) gets replaced with a `{{ }}` placeholder:
```yaml
# deployment.yaml (templated)
spec:
  containers:
    - image: "wordpress:{{ .Values.image.tag }}"
```
```yaml
# pvc.yaml (templated)
spec:
  resources:
    requests:
      storage: "{{ .Values.storageSize }}"
```

**Step 2 — Define the actual values in one place: `values.yaml`.**
```yaml
image:
  tag: "5.8"
storageSize: "20Gi"
wordpressPassword: "changeme"
```

- Anyone deploying the app now customizes it by editing **one file** (`values.yaml`) instead of hunting through every template.
- **Templates + `values.yaml`, together, form a Helm Chart.**

### Chart Structure

A chart also includes a **`Chart.yaml`** — metadata **about the chart itself**, not the app's runtime config:

```yaml
apiVersion: v2
name: Wordpress
version: 9.0.3
description: Web publishing platform for building blogs and websites.
keywords:
  - wordpress
  - cms
  - blog
  - http
  - web
  - application
  - php
home: http://www.wordpress.com/
sources:
  - https://github.com/bitnami/bitnami-docker-wordpress
maintainers:
  - email: containers@bitnami.com
    name: Bitnami
```

| Field | Holds |
|---|---|
| `apiVersion` | The Chart API version (`v2` for current Helm 3 charts) |
| `name` | The chart's name |
| `version` | The chart's own version |
| `description` | What the chart does |
| `keywords` | Tags for discovery |
| `home` | The project's homepage |
| `sources` | Links to the source code |
| `maintainers` | Who maintains it |

A Helm Chart, as a whole, bundles **three parts** together: `Templates`, `values.yaml`, and `Chart.yaml`.

> 📌 A single chart can bundle **everything** needed for a whole application (all its templates + the shared `values.yaml`) — e.g. one `wordpress` chart covering the Deployment, Service, PVC and Secret together.

### Finding Existing Charts: Repositories

You don't have to write every chart yourself — **Artifact Hub** (`artifacthub.io`) is the main community-driven chart **repository**, with thousands of charts contributed by others (e.g. 5,700+ at time of recording — treat that number as illustrative, not current).

| Searching | Command |
|---|---|
| **Artifact Hub** (default, no setup needed) | `helm search hub <keyword>` |
| **Another repo** (e.g. Bitnami) | First add it: `helm repo add bitnami https://charts.bitnami.com/bitnami`, then `helm search repo <keyword>` |
| List repos you've added | `helm repo list` |

> 📌 `search hub` queries Artifact Hub directly, with no setup. `search repo` only searches repos you've **explicitly added** with `helm repo add` first.

### Installing a Chart: Releases

```bash
helm install <release-name> <chart-name>
```
- Downloads the chart package from the repo, extracts it, and installs it onto the cluster.
- Each **installation** of a chart is called a **release**, identified by the **release name** you choose.
- You can install the **same chart multiple times** (different release names) — each release is **completely independent** of the others (its own objects, its own values, upgraded/removed separately).

```mermaid
flowchart LR
    C["Chart: wordpress"] -->|"helm install blog wordpress"| R1["Release: blog"]
    C -->|"helm install my-site wordpress"| R2["Release: my-site"]
```

### Command Summary

| Command | Purpose |
|---|---|
| `helm search hub <keyword>` | Search Artifact Hub for charts |
| `helm repo add <name> <url>` | Add a chart repository (e.g. Bitnami) |
| `helm repo list` | List added repositories |
| `helm search repo <keyword>` | Search within added repositories |
| `helm install <release-name> <chart-name>` | Install a chart as a new release |
| `helm list` | List installed releases |
| `helm uninstall <release-name>` | Remove a release |
| `helm pull <chart-name> --untar` | **Download only** (no install) — fetches the chart (normally a `.tar` archive) and extracts it with `--untar` so you can inspect/edit it |

### Customizing a Downloaded Chart Before Installing

```bash
helm pull wordpress --untar
# edit the extracted folder's values.yaml as needed
helm install my-release ./wordpress
```
- `helm pull ... --untar` downloads **and extracts** the chart into a folder named after the chart.
- Edit `values.yaml` inside that folder to customize (image version, storage size, password, etc.).
- Install from the **local folder path** instead of a repo/chart name — this uses your edited values instead of the chart's defaults.

**Useful extra flags on `helm pull`:**
```bash
helm pull bitnami/apache --version 10.1.1 --untar --destination /root
```

| Flag | Purpose |
|---|---|
| `--version <chart-version>` | Pull a **specific** chart version instead of the latest (matches a `version` value in that chart's `Chart.yaml`) |
| `--untar` | Extract the downloaded `.tar` archive instead of leaving it packaged |
| `--destination <path>` | Extract into a **specific directory** (here, `/root`) instead of the current working directory |

> ⭐ **Exam scope note (from the lecture itself)**: this is everything CKAD requires about Helm. Helm has much more depth (its own full course exists) — hooks, subcharts, template functions, etc. — but is **beyond exam scope**.

---

## 65. Kustomize — Why It Exists

### The Problem
Say an `nginx-deployment.yaml` needs **different replica counts per environment**: `dev` (1 — low-power local machine), `staging` (2–3), `production` (5–10). Right now, there's just **one** deployment file, so it can't vary by environment.

**A simple, workable-but-flawed fix**: create **three separate directories** (`dev/`, `staging/`, `production/`), **duplicate** the full config into each, and just change `replicas` in each copy:
```bash
kubectl apply -f dev/          # 1 replica
kubectl apply -f staging/      # 2 replicas
```

This **works**, but doesn't **scale**:
- Add a new resource (e.g. a `service.yaml`)? You must remember to **copy it into all three directories**.
- Change something shared? You must **edit it identically in every directory**.
- With more environments and more resources, it becomes **increasingly likely** someone forgets to update one copy, causing **configuration drift** between environments.

> 📌 This is exactly the kind of duplication problem Helm solves with templates+values ([Section 64](#64-helm-concepts--commands)) — **Kustomize solves the same underlying problem with a different approach**: no templating language, just plain YAML.

### The Goal
Reuse the same Kubernetes config across environments, and **only specify what's different** per environment — **without duplicating** the whole config.

### Kustomize's Two Key Concepts: Base and Overlays

| Term | Meaning |
|---|---|
| **Base** | The config that's **identical across all environments** — the shared resources and **default values** |
| **Overlay** | **Per-environment** customizations — only the fields that differ from the base, for one specific environment |

**Base** (`base/deployment.yaml`) — the default, e.g. `replicas: 1`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
```

**Overlays** — only the fields that need to change, per environment:
- `dev`: **no overlay needed at all** — the base's default (`replicas: 1`) is already correct.
- `staging`: overlay changes `replicas` to `2`.
- `production`: overlay changes `replicas` to `5`.

### Folder Structure

```
├── base/
│   ├── deployment.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    ├── staging/
    │   ├── kustomization.yaml
    │   └── replica-patch.yaml
    └── production/
        ├── kustomization.yaml
        └── replica-patch.yaml
```

- **`base/`** — shared resources and configs, common across all environments.
- **`overlays/<environment>/`** — one folder **per environment**, containing only:
  - the **values to override** from the base, and
  - any **brand-new resources** that should exist **only** in that one environment.

```mermaid
flowchart LR
    B["Base config<br/>(shared defaults)"] --> K["Kustomize"]
    O["Overlay<br/>(per-environment changes)"] --> K
    K --> M["Final Kubernetes manifest<br/>→ kubectl apply"]
```

### Kustomize vs Helm — How Helm Solves the Same Problem

Helm solves the exact same per-environment customization problem ([Section 64](#64-helm-concepts--commands)), but with a fundamentally different mechanism: **Go templating syntax**, instead of plain-YAML overlays.

**A Helm template** — same deployment, but values become `{{ }}` variables:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: nginx
          image: "nginx:{{ .Values.image.tag }}"
```

**The values are supplied from a `values.yaml`** (one per environment):
```yaml
# values.dev.yaml
replicaCount: 1
image:
  tag: "2.4.4"
```
At deploy time, Helm inserts `1` for `replicaCount` and `2.4.4` for `image.tag` into the template — same end result as Kustomize's overlay patching, just reached differently.

**Typical Helm project layout** for per-environment values:
```
├── templates/
│   └── deployment.yaml        # has {{ .Values.* }} placeholders
└── environments/
    ├── values.dev.yaml
    ├── values.staging.yaml
    └── values.prod.yaml
```
At install time, you specify **which** values file to use for that environment (e.g. `helm install -f environments/values.prod.yaml`), and Helm inserts those values into the shared templates.

### Kustomize vs Helm — Key Differences

| | Helm ([Section 64](#64-helm-concepts--commands)) | Kustomize |
|---|---|---|
| Customization mechanism | **Go templating language** (`{{ }}` placeholders + per-environment `values.yaml` files) | **Patching** plain YAML with overlays — no templating syntax at all |
| Learning curve | Must learn the templating language | Just plain, standard YAML throughout |
| Readability | Complex charts can get hard to read because of the templating — a templated file is **not valid YAML** on its own (the `{{ }}` syntax breaks YAML parsing until Helm renders it), making it harder to tell what a chart actually does or which values can be changed | Everything stays **plain YAML** — readable, and can be validated/processed as ordinary YAML with no special tooling |
| Scope | A **full package manager** for Kubernetes apps (like `apt`/`yum`, but for Kubernetes) — install/upgrade/rollback/uninstall as a unit ([Section 62](#62-helm--why-it-exists)) | Focused specifically on **config customization** — no install/release/rollback concept of its own |
| Extra features | Supports **conditionals, loops, functions, and hooks** — genuinely more powerful for complex logic | No equivalent features — deliberately kept simple |
| Installation | Separate tool to install ([Section 63](#63-installing-helm)) | **Built into `kubectl`** already (`kubectl kustomize` / `kubectl apply -k`) |

**The trade-off in one line**: Kustomize is **simpler and easier to read**, but has fewer features; Helm is **more powerful** (templating logic, full package management), at the cost of **more complexity** and templates that are harder to read at a glance. Which to use depends on the project's actual needs — there's no universally "correct" choice between them.

> 📌 Kustomize ships bundled with `kubectl`, so **no separate install is required** to get started. However, the bundled version isn't always the **latest** release — installing Kustomize **separately** may still be worthwhile for newer features (covered in later lectures).

---

## 66. Installing Kustomize

Builds on [Section 65](#65-kustomize--why-it-exists).

### Prerequisite
Same as Helm ([Section 63](#63-installing-helm)): a **working Kubernetes cluster**, with **`kubectl` installed and configured** on your machine (KubeConfig — [Section 50](#50-kubeconfig)) to connect to it.

### Installing (Linux, Windows, macOS)

Kustomize provides an **install script** that auto-detects your OS and installs the right version — no need to pick a package manager or run multiple commands yourself:
```bash
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash
```
- Downloads and runs the script in one step; it handles the entire install.

### Verifying the Install
```bash
kustomize version
```
- If this doesn't show expected output, the most common causes are:
  1. The install had an issue, or
  2. The current terminal session's **environment variables/PATH** weren't refreshed after install.
- **First thing to try**: close the terminal and open a **new session** — this picks up the updated `PATH` and usually resolves it.
- If the problem persists after that, **re-run the install script**.

> 📌 Same note as [Section 65](#65-kustomize--why-it-exists): Kustomize also comes **bundled inside `kubectl`** already (no install needed to use `kubectl apply -k`), but installing it **standalone** (as above) gets you a more current version and the full `kustomize` CLI with extra commands beyond what's bundled.

---

## 67. The kustomization.yaml File

Builds on [Section 65](#65-kustomize--why-it-exists)/[66](#66-installing-kustomize).

### The Core File Kustomize Looks For

Say you have a directory `k8s/` with plain Kubernetes manifests:
```
k8s/
├── nginx-deployment.yaml
└── nginx-service.yaml
```
You point Kustomize at this **folder**, but Kustomize **never reads these files directly**. Instead, it looks for one specific, must-be-named-exactly-this file: **`kustomization.yaml`**, which **you create yourself**.

### Two Things a kustomization.yaml Contains

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - nginx-deployment.yaml
  - nginx-service.yaml

commonLabels:
  company: KodeKloud
```

> 📌 `apiVersion` and `kind`, like on any other Kubernetes-style manifest, are **technically optional** here — Kustomize falls back to default values if they're omitted. Still, it's **recommended to set them explicitly**, as a safeguard against any breaking changes to those defaults in future Kustomize versions.

| Section | Purpose |
|---|---|
| `resources` | A **list** of every Kubernetes manifest file that Kustomize should manage |
| (everything else) | The **customizations/transformations** to apply to those resources |

- `resources` is required — it's how Kustomize knows **which files** to even look at.
- The example here uses `commonLabels` — a simple transformation that **adds a label** (`company: KodeKloud`) to **every** resource it manages. This is just **one example** of many possible transformations (patches, name prefixes/suffixes, namespace injection, image overrides, etc.) — the lecture keeps it simple on purpose.

### Running Kustomize: `kustomize build`

```bash
kustomize build k8s/
```
- Point it at the **folder containing `kustomization.yaml`** (here, `k8s/`), not at individual files.
- It finds `kustomization.yaml`, reads the `resources` list, **imports** those manifests, applies every listed **transformation**, and **prints the final, combined configuration** to the terminal.
- In this example, the output shows **both** the Service and Deployment, each now carrying the extra `company: KodeKloud` label that wasn't in the original files.

```mermaid
flowchart LR
    R["resources:<br/>nginx-deployment.yaml<br/>nginx-service.yaml"] --> B["kustomize build"]
    T["commonLabels:<br/>company: KodeKloud"] --> B
    B --> O["Final merged YAML<br/>(printed to terminal)"]
```

### ⚠️ Important: `kustomize build` Does NOT Deploy Anything

`kustomize build` only **prints** the resulting YAML — it does **not** create/update any objects on the cluster. To actually deploy, **pipe the output into `kubectl apply`**:
```bash
kustomize build k8s/ | kubectl apply -f -
```
- `-f -` tells `kubectl apply` to read the manifest from **standard input** rather than a file.
- This two-step separation (build → apply) is deliberate: it lets you **inspect** the final config before applying it.

> 📌 This mirrors `--dry-run=client -o yaml` from [Section 10](#10-imperative-commands-exam-tip) in spirit — see the full result **before** committing it to the cluster.

### How the Pipe Actually Works (and the Native `-k` Shortcut)

```bash
kustomize build k8s | kubectl apply -f -
```
- This uses the standard Linux/shell **pipe (`|`)** — nothing Kubernetes-specific. A pipe takes the **output** of the command on its left and feeds it in as the **input** of the command on its right.
- Here: `kustomize build k8s` produces the final merged YAML → that output is **piped directly into** `kubectl apply -f -`, which reads it from **standard input** (`-f -`) instead of a file, and creates the resources.

**`kubectl` has this built in natively**, via the **`-k`** flag — no separate `kustomize` command or pipe needed at all:
```bash
kubectl apply -k k8s/
```
- `-k` points at the **directory containing `kustomization.yaml`** (same as `kustomize build` does), and `kubectl` runs Kustomize **internally** before applying — equivalent to the piped version above, just shorter.

### Deleting Resources Managed by Kustomize

Deleting mirrors creating almost exactly — just swap `apply`/`create` for `delete`:

```bash
# via pipe
kustomize build k8s | kubectl delete -f -

# native kubectl shortcut
kubectl delete -k k8s/
```
- Both remove the same resources that `resources:` in `kustomization.yaml` describes (here, the nginx Deployment and Service).

> 📌 Think of `-k` as meaning **"Kustomize"** — it works the same way across `apply`, `delete`, and other `kubectl` subcommands that accept `-f`/`-k`.

---

## 68. Kustomize with Multiple Directories

Builds on [Section 67](#67-the-kustomizationyaml-file).

### The Problem: Configs Split Across Subdirectories

Starting point — a flat `k8s/` directory:
```
k8s/
├── api-deployment.yaml
├── api-service.yaml
├── database-deployment.yaml
└── database-service.yaml
```
A plain `kubectl apply -f k8s/` handles this fine — no Kustomize needed at all.

As the number of files grows (20, 30, 50+), it gets reorganized into subdirectories:
```
k8s/
├── api/
│   ├── api-deployment.yaml
│   └── api-service.yaml
└── database/
    ├── database-deployment.yaml
    └── database-service.yaml
```
Now a single `kubectl apply -f k8s/` **no longer works** — you'd have to `cd`/target **each subdirectory separately**:
```bash
kubectl apply -f k8s/api/
kubectl apply -f k8s/database/
```
This gets painful fast: every change, every apply, every delete, and every CI/CD pipeline step now has to loop over **every subdirectory individually**.

### The Fix: One Root kustomization.yaml Referencing Subdirectory Files

Create a single `kustomization.yaml` at the **root** of `k8s/`, listing the **relative paths** to every file across every subdirectory:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - api/api-deployment.yaml
  - api/api-service.yaml
  - database/database-deployment.yaml
  - database/database-service.yaml
```
Now **one command**, run from the root, handles everything:
```bash
kustomize build k8s | kubectl apply -f -
# or, natively:
kubectl apply -k k8s
```
No more going into each subdirectory individually — Kustomize reads the root `kustomization.yaml`, follows each relative path, and applies everything in one pass.

### Scaling Further: Nested kustomization.yaml Files per Subdirectory

As more subdirectories get added (e.g. `cache/`, `kafka/`, alongside `api/` and `database/`), listing **every single file** from **every directory** in one root `kustomization.yaml` becomes long and cluttered — potentially hundreds of entries.

**Better structure**: give **each subdirectory its own `kustomization.yaml`**, listing just that directory's own files:
```yaml
# k8s/database/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - database-deployment.yaml
  - database-service.yaml
```
(Same pattern repeated in `k8s/api/kustomization.yaml`, `k8s/cache/kustomization.yaml`, `k8s/kafka/kustomization.yaml` — each only listing its own files.)

**Then the root `kustomization.yaml` just references the directories themselves**, not individual files:
```yaml
# k8s/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - api/
  - database/
  - cache/
  - kafka/
```
When a `resources` entry is a **directory**, Kustomize looks **inside it for that directory's own `kustomization.yaml`**, and imports whatever that one lists. This keeps the **root** file short and clean, no matter how many files live inside each subdirectory.

```mermaid
flowchart TB
    Root["k8s/kustomization.yaml<br/>resources: [api, database, cache, kafka]"]
    Root --> API["k8s/api/kustomization.yaml<br/>resources: [api-deployment.yaml, api-service.yaml]"]
    Root --> DB["k8s/database/kustomization.yaml<br/>resources: [database-deployment.yaml, database-service.yaml]"]
    Root --> Cache["k8s/cache/kustomization.yaml"]
    Root --> Kafka["k8s/kafka/kustomization.yaml"]
```

**Applying still stays a single command**, run from the root — regardless of how many nested `kustomization.yaml` files exist underneath:
```bash
kustomize build k8s | kubectl apply -f -
# or:
kubectl apply -k k8s
```

> 📌 Both structures (one flat root `kustomization.yaml` listing every file, vs. nested per-directory `kustomization.yaml` files) are **valid** — the nested approach is simply the **more maintainable** one as the number of subdirectories/files grows, since each directory's config stays self-contained and the root file never needs to change when files are added *within* an existing subdirectory.

---

## 69. Kustomize Common Transformations

Builds on [Section 67](#67-the-kustomizationyaml-file). `commonLabels` was already introduced there as an example — this section covers the full family it belongs to.

### The Problem
Applying the same change **across every Kubernetes resource** — e.g. a shared label, a `-dev` suffix on every name, a shared namespace — by **manually editing every YAML file** doesn't scale. In production, with far more than two files, hand-editing each one is **slow and error-prone**.

### Transformers, and the "Common Transformations" Subgroup
Kustomize has several built-in **transformers** (and supports custom ones). **Common Transformations** are a specific subgroup: each applies **one consistent change across every resource** listed in that `kustomization.yaml`.

| Transformation | Field | Effect |
|---|---|---|
| **Common Label** | `commonLabels` | Adds the given label(s) to **every** resource |
| **Namespace** | `namespace` | Places **every** resource into the given namespace |
| **Name Prefix** | `namePrefix` | Prepends text to **every** resource's name |
| **Name Suffix** | `nameSuffix` | Appends text to **every** resource's name |
| **Common Annotations** | `commonAnnotations` | Adds the given annotation(s) to **every** resource |

> 📌 "Every resource" here means every resource **imported by that specific `kustomization.yaml`** — in a multi-directory setup ([Section 68](#68-kustomize-with-multiple-directories)), a transformation set in a **subdirectory's** `kustomization.yaml` only applies to that subdirectory's resources, not the whole tree, unless set at the **root**.

### Example: All Four, in One kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

commonLabels:
  org: KodeKloud

namespace: dev

namePrefix: dev-

nameSuffix: "-v1"

commonAnnotations:
  owner: platform-team
```

Applied to a plain `Deployment` named `nginx-deployment`, after `kustomize build`:
- Gets the label `org: KodeKloud` added to its metadata (and to its pod template's labels, so selectors still match).
- Gets placed into the `dev` namespace.
- Its name becomes `dev-nginx-deployment-v1` (prefix **and** suffix both applied).
- Gets the annotation `owner: platform-team` added.

> 📌 `namePrefix`/`nameSuffix` change the **object's name**, but Kustomize automatically updates any **internal references** to that name too (e.g. a Service's `selector` still matches the renamed Deployment's pods) — you don't have to fix cross-references by hand.

### Why This Matters
Instead of manually editing **N** files to add the same label, namespace, prefix/suffix, or annotation to each one, you declare it **once** in `kustomization.yaml`, and Kustomize applies it **consistently** to every managed resource when you run `kustomize build` / `kubectl apply -k` ([Section 67](#67-the-kustomizationyaml-file)).

---

## 70. Kustomize Image Transformer

Builds on [Section 69](#69-kustomize-common-transformations). The **image transformer** changes which image a container uses, **without editing the deployment YAML itself**.

### Changing the Image Name

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml

images:
  - name: nginx
    newName: haproxy
```

| Field | Purpose |
|---|---|
| `images` | A **list** — each item describes one image substitution |
| `name` | The **image name to search for**, across all managed resources (e.g. `nginx`) |
| `newName` | The image name to **replace it with** (e.g. `haproxy`) |

Original `deployment.yaml`:
```yaml
spec:
  containers:
    - name: web
      image: nginx
```
After `kustomize build`:
```yaml
spec:
  containers:
    - name: web
      image: haproxy
```

> ⚠️ **Common point of confusion**: `name` under `images` in `kustomization.yaml` refers to the **image name** (`nginx`), **not** the container's own `name` field (`web`) in the deployment. These are two **completely unrelated** fields that just happen to both be called `name` — the image transformer only ever looks at `image:` values, never at `containers[].name`.

### Changing Only the Tag

Use `newTag` instead of (or alongside) `newName`:

```yaml
images:
  - name: nginx
    newTag: "2.4"
```
Original: `image: nginx` → After build: `image: nginx:2.4`

### Changing Both Image and Tag Together

```yaml
images:
  - name: nginx
    newName: haproxy
    newTag: "2.4"
```
Original: `image: nginx` → After build: `image: haproxy:2.4`

### Summary

| Fields set | Result |
|---|---|
| `newName` only | Replaces the **image name**, keeps the original tag (if any) |
| `newTag` only | Keeps the **image name**, replaces/sets the tag |
| `newName` **+** `newTag` | Replaces **both** — full control over the final `image:` value |

---

## 71. Kustomize Patches

Builds on [Sections 69](#69-kustomize-common-transformations)/[70](#70-kustomize-image-transformer).

### Patches vs Common Transformers

| | Common Transformers ([Section 69](#69-kustomize-common-transformations)) | Patches |
|---|---|---|
| Scope | Apply to **every** managed resource, the same way | **Surgical** — target **one specific object** (or a specific few), change just that |
| Use case | A label, namespace, prefix/suffix, annotation — for **all** resources | Update **this one Deployment's** replica count, rename **this one object**, etc. |

### Anatomy of a Patch: Three Parts

| Part | Answers |
|---|---|
| **Operation** | *What* do we want to do? |
| **Target** | *Which* object(s) do we want to change? |
| **Value** | *What* should it become? (not needed for `remove`) |

### Operation Types

| Operation | Meaning |
|---|---|
| `add` | Add something that isn't there — e.g. add a new container to a list |
| `remove` | Remove something — e.g. delete a container or a label |
| `replace` | Swap an existing value for a new one — e.g. change `replicas: 5` to `replicas: 10` |

> 📌 A few other, less commonly used operation types exist beyond these three, per the JSON Patch spec.

### Target: Matching the Right Object(s)

Match on any combination of:
- `kind` (e.g. `Deployment`)
- API `version`
- `name` (the object's name)
- `namespace`
- a **label selector** or **annotation selector**

> 📌 You can combine **several of these at once** to pin down exactly the object(s) you mean — not limited to matching on just one property.

### Method 1: JSON 6902 Patch

Named after the format it follows (RFC 6902 — a link to the actual RFC is worth looking up for the full spec). Structure: `target` + `patch` (operation + path + value).

**Example — rename a Deployment:**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml

patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: replace
        path: /metadata/name
        value: web-deployment
```

| Part | Meaning |
|---|---|
| `target.kind` / `target.name` | Match the Deployment named `api-deployment` |
| `patch: \|-` | The **vertical bar + dash** marks this as an **inline patch** (the patch content is written directly here, rather than in a separate file) |
| `op: replace` | We're swapping an existing value |
| `path: /metadata/name` | The **YAML-tree path** to the field being changed — follow the nesting with `/`, same way you'd navigate the object by hand (`metadata` → `name`) |
| `value: web-deployment` | The new value |

**Example — change replica count:**
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 5
```
- `path: /spec/replicas` follows the nesting `spec` → `replicas`. Any field, at any depth, is reached by chaining `/` segments the same way.
- Original `replicas: 1` → after `kustomize build`, `replicas: 5`.

### Method 2: Strategic Merge Patch

A patch written as **ordinary Kubernetes YAML**, containing only the fields you want to change — Kustomize **merges** it with the original, field by field.

```yaml
patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: api-deployment
      spec:
        replicas: 5
```
- Looks like the **start of a normal Deployment manifest** — because it is one. Take the original file and delete everything you *don't* want to change, keeping only the identifying fields and the one(s) you want to update.
- **No separate `target:` block here** — unlike the JSON 6902 example above. Identifying **which object** to patch is done entirely through `metadata.name` (and `kind`/`apiVersion`) **inside the patch body itself**, the same way those fields identify an object in any ordinary manifest.
- Kustomize **merges** this with the existing config, detects what differs (`replicas: 1` → `replicas: 5`), and updates just that field — everything else on the Deployment stays untouched.

### JSON 6902 vs Strategic Merge — Which to Use?

| | JSON 6902 Patch | Strategic Merge Patch |
|---|---|---|
| Syntax | `op` / `path` / `value` — a distinct patch language | Plain Kubernetes YAML — looks like a normal (partial) manifest |
| Readability | More explicit about *what kind* of change (add/remove/replace) | Often more **readable**, since it's just familiar YAML |
| Functionality | Both are **fully valid** — **no functional difference** for the kinds of changes covered here | Same |

> 📌 **Purely a matter of preference** — both work, and you can even **mix and match** between the two across different patches in the same `kustomization.yaml`.

### Inline vs Separate-File Patches

For **either** patch method (JSON 6902 or strategic merge), the patch content itself can be written **two ways**:

| Way | What it looks like |
|---|---|
| **Inline** | The patch is written directly **inside** `kustomization.yaml`, under `patch: \|-` (the examples above) |
| **Separate file** | `kustomization.yaml` just points to a **path**, and the actual patch content lives in its own `.yaml` file |

**JSON 6902, as a separate file:**
```yaml
# kustomization.yaml
patches:
  - path: replica-patch.yaml
    target:
      kind: Deployment
      name: nginx-deployment
```
```yaml
# replica-patch.yaml
- op: replace
  path: /spec/replicas
  value: 5
```
- `target` still stays in `kustomization.yaml` (same as the inline version) — only the **patch operations themselves** move out to `replica-patch.yaml`.
- `replica-patch.yaml` is a **list** of patch operations (you can have more than one `op` entry in the same file).

**Strategic merge, as a separate file:**
```yaml
# kustomization.yaml
patches:
  - path: replica-patch.yaml
```
```yaml
# replica-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  replicas: 5
```
- Same as the inline version — no `target:` block, since `metadata.name` inside the file identifies the object — just moved to its own file.

**Why use a separate file**: with only a handful of patches, inline is fine. As the number of patches grows, keeping them all inline **clutters `kustomization.yaml`** — moving each one to its own file keeps the main file clean and each patch easy to find.

### Patching Keys Inside a Dictionary (e.g. Labels)

Both patch methods work the same way for **replace**, **add**, and **remove** when the target is a **key inside a nested dictionary**, such as a label under `spec.template.metadata.labels`. Starting deployment has one label, `component: api`.

**Replace a key's value** (`component: api` → `component: web`):

*JSON 6902:*
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: replace
        path: /spec/template/metadata/labels/component
        value: web
```
- `path` walks the full nesting down to the **dictionary itself** (`/spec/template/metadata/labels`), then adds **one more segment** — the specific **key** inside that dictionary (`component`) — to target just that entry.

*Strategic merge* (as a separate file, `label-patch.yaml`):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  template:
    metadata:
      labels:
        component: web
```
- Same pattern as before: copy the original manifest, delete everything that isn't changing, keep `metadata.name` plus the one field (`component`) you're updating.

**Add a new key** (keep `component: api`, add `org: kodekloud`):

*JSON 6902:*
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: add
        path: /spec/template/metadata/labels/org
        value: kodekloud
```
- Same `path` pattern as replace, just with `op: add` instead — the new key name (`org`) is the **last path segment**, and `value` supplies what it should hold.
- Result: **both** labels now exist — `component: api` (untouched) and `org: kodekloud` (newly added).

*Strategic merge* (`label-patch.yaml`):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  template:
    metadata:
      labels:
        org: kodekloud
```
- Only the **new** key needs to be listed — Kustomize merges this in **alongside** the existing `component: api`, rather than replacing the whole `labels` dictionary. Nothing you omit gets deleted.

**Remove a key** (delete `org: kodekloud`, keep `component: api`):

*JSON 6902:*
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: remove
        path: /spec/template/metadata/labels/org
```
- `op: remove` needs **no `value`** at all — only `path`, pointing at exactly the key to delete (`org`).

*Strategic merge* (`label-patch.yaml`):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  template:
    metadata:
      labels:
        org: null
```
- ⚠️ **Key difference from JSON 6902**: a strategic merge patch has **no `remove` operation**. To delete a key, set its value to **`null`** instead — this tells Kustomize "remove this key from the merged result" rather than merging in a literal value.

### Summary: Path Segments for Nested Dictionary Keys

| Goal | `path` (JSON 6902) |
|---|---|
| Target the whole `labels` dictionary | `/spec/template/metadata/labels` |
| Target **one key** inside it | `/spec/template/metadata/labels/<key-name>` |

| Operation | JSON 6902 | Strategic Merge |
|---|---|---|
| Replace a key's value | `op: replace` + `path` to the key + `value` | Include the key with its **new value** |
| Add a new key | `op: add` + `path` to the new key + `value` | Include the key with its value — merges in **alongside** existing keys |
| Remove a key | `op: remove` + `path` to the key (**no `value`**) | Set the key's value to **`null`** |

### Patching Items Inside a List (e.g. Containers)

`spec.template.spec.containers` is a **list** (shown by the `-` before each item), so it can hold more than one container — patching a specific **item** in a list works a bit differently than patching a dictionary key.

**Replace an existing item** (change the nginx container's `name`/`image` to `haproxy`):

*JSON 6902:*
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0
        value:
          name: haproxy
          image: haproxy
```
- The `path` ends in a **numeric index**, not a key name — `/containers/0` means "the **first** item in the `containers` list."
- **Lists are zero-indexed**: the 1st item is index `0`, the 2nd is `1`, the 3rd is `2`, and so on — same convention as arrays in most programming languages.
- `value` here is a **whole object** (`name` + `image`), replacing the **entire list item** at that index, not just one field inside it.

*Strategic merge* (`label-patch.yaml`):
```yaml
spec:
  template:
    spec:
      containers:
        - name: nginx
          image: haproxy
```
- No index needed — strategic merge matches list items **by name** (`name: nginx` identifies which container to merge into), then applies just the field(s) listed (here, only `image` actually changes).

**Add a new item to the list** (add a second container, `haproxy`):

*JSON 6902:*
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: add
        path: /spec/template/spec/containers/-
        value:
          name: haproxy
          image: haproxy
```
- The path ends in a **dash (`-`)** instead of a number — this means **"append to the end of the list"**, regardless of how many items it currently has.
- To insert at a **specific position** instead of the end, use a numeric index there: `/containers/0` inserts it as the **new first** item, `/containers/1` as the second, etc. (existing items shift back to make room).
- Result: **two** containers now exist — the original `nginx` plus the new `haproxy`.

*Strategic merge* (`label-patch.yaml`):
```yaml
spec:
  template:
    spec:
      containers:
        - name: haproxy
          image: haproxy
```
- Just list the **new** container. Kustomize sees it's a **different `name`** than any existing container, so it's **merged in alongside** the original rather than replacing it — same "merge, don't overwrite" behavior seen with dictionary keys above.

**Remove an item from the list** (two containers, `web` and `database` — delete `database`):

*JSON 6902:*
```yaml
patches:
  - target:
      kind: Deployment
      name: api-deployment
    patch: |-
      - op: remove
        path: /spec/template/spec/containers/1
```
- `web` is index `0`, `database` is index `1` — `path: /containers/1` targets the **second** item (`database`) for removal.
- `op: remove` needs **no `value`**, same as removing a dictionary key.

*Strategic merge* — needs a special **`$patch: delete`** directive:
```yaml
spec:
  template:
    spec:
      containers:
        - $patch: delete
          name: database
```
> ⚠️ **Strategic merge has no implicit way to express "delete this list item."** Simply omitting an item from the patch file means "don't change it" — not "remove it." To actually delete a list item, you must **explicitly** include it with `$patch: delete` underneath its identifying field(s) (here, `name: database`).

### Summary: Patching Lists vs Dictionaries

| | Dictionary key (e.g. a label) | List item (e.g. a container) |
|---|---|---|
| **JSON 6902 path ending** | The key's **name** (`/labels/component`) | A numeric **index** (`/containers/0`), or `-` to append |
| **JSON 6902 remove** | `op: remove`, no `value` | `op: remove`, no `value` |
| **Strategic merge identifies the target by** | The key's **name** matching | The item's **`name`** field matching (not position) |
| **Strategic merge "add"** | List just the new key | List just the new item — merged in alongside existing ones |
| **Strategic merge "delete"** | Set the value to **`null`** | Use **`$patch: delete`** under the item's identifying field |

---

## 72. Kustomize Overlays — Full Implementation

This is Kustomize's **original, central use case** ([Section 65](#65-kustomize--why-it-exists)): customizing a shared base config **per environment** (dev/staging/production), without duplicating it. Everything needed to do this was already covered in [Sections 67](#67-the-kustomizationyaml-file)–[71](#71-kustomize-patches) ([resources](#67-the-kustomizationyaml-file), [common transformations](#69-kustomize-common-transformations), [patches](#71-kustomize-patches)) — overlays just **combine** those pieces.

### Folder Structure

A concrete worked example — `base/` holds three shared resources, and each environment overlay only adds a `config-map.yaml` (no deployment-replica patch shown here, just to illustrate the file layout and imports clearly):

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── nginx-depl.yaml
│   ├── service.yaml
│   └── redis-depl.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── config-map.yaml
    ├── stg/
    │   ├── kustomization.yaml
    │   └── config-map.yaml
    └── prod/
        ├── kustomization.yaml
        └── config-map.yaml
```

- **`base/`** — shared/default config, same for every environment.
- **`overlays/<environment>/`** — one folder per environment, each with its **own** `kustomization.yaml`.

### Base `kustomization.yaml` — Nothing New

```yaml
# k8s/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - nginx-depl.yaml
  - service.yaml
  - redis-depl.yaml
```
Just a normal `resources` list, as in [Section 67](#67-the-kustomizationyaml-file) — importing all three base manifests.

**`base/nginx-depl.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
```

> 📌 The rest of this section continues with the **simpler single-file example** (`base/` with just one `nginx-deployment.yaml`, overlays named `dev`/`staging`/`production`) to keep the patch walkthrough focused on one change at a time. The folder tree above shows the **fuller, more realistic picture** — multiple base resources (`nginx-depl.yaml`, `service.yaml`, `redis-depl.yaml`) plus an overlay adding its **own** `config-map.yaml` ([Section 67](#67-the-kustomizationyaml-file)'s `resources` list again, just scoped to one environment) — same underlying mechanism, just more files involved.

### Overlay `kustomization.yaml` — the New Part: `bases`

```yaml
# k8s/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

bases:
  - ../../base

patches:
  - target:
      kind: Deployment
      name: nginx-deployment
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 2
```

| Field | Purpose |
|---|---|
| `bases` | A **list of relative paths** to base director(ies) to import — tells this overlay **where to find** the shared config |
| `patches` | Per-environment changes, using exactly the patch syntax from [Section 71](#71-kustomize-patches) |

**Reading the relative path `../../base`:**
- `../` = go up **one directory**.
- From `overlays/dev/kustomization.yaml`: first `../` → up to `overlays/`; second `../` → up to `k8s/`; then into `base/`.
- Kustomize then looks **inside that base directory** for **its own** `kustomization.yaml`, and imports everything it lists — same mechanism as the nested multi-directory structure in [Section 68](#68-kustomize-with-multiple-directories).

**Per environment, only the patch value differs:**

| Environment | Patch value for `replicas` |
|---|---|
| `dev` | `2` |
| `staging` | *(whatever staging needs — a separate patch value)* |
| `production` | `3` |

```mermaid
flowchart LR
    B["base/<br/>nginx-deployment.yaml<br/>(replicas: 1)"]
    B --> D["overlays/dev<br/>bases: [../../base]<br/>patch → replicas: 2"]
    B --> S["overlays/staging<br/>bases: [../../base]<br/>patch → replicas: ..."]
    B --> P["overlays/production<br/>bases: [../../base]<br/>patch → replicas: 3"]
```

> 📌 **This is the entire concept of overlays** — nothing new to learn beyond `bases` (a relative path) plus the patches already covered. It's just **composition**: import the shared base, then apply environment-specific patches on top.

### Overlays Can Also Add Brand-New Resources

An overlay isn't limited to **patching** the base — it can also introduce resources that exist **only** in that one environment:

```yaml
# k8s/overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

bases:
  - ../../base

patches:
  - target:
      kind: Deployment
      name: nginx-deployment
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 3

resources:
  - grafana-deployment.yaml
```
- `resources` here works exactly as in a normal `kustomization.yaml` ([Section 67](#67-the-kustomizationyaml-file)) — it just imports files **local to this overlay folder**.
- `grafana-deployment.yaml` doesn't exist anywhere in `base/` — it's added **only** for `production`, alongside the patched/imported base resources.
- `bases`, `patches`, and `resources` can all appear **together** in the same overlay `kustomization.yaml`.

### Directory Structure Is Flexible — Not a Fixed Template

There's no single "correct" folder layout Kustomize forces on you:
- `base/` can be broken into **its own subdirectories** (e.g. by feature/component), same as the multi-directory pattern from [Section 68](#68-kustomize-with-multiple-directories).
- `overlays/` can similarly be organized however makes sense (by feature, by team, etc.).
- The **base** and **overlay** substructures **don't need to mirror each other** — they can follow completely independent organizing patterns.
- The only real requirement: make sure every resource ends up correctly referenced in the right `kustomization.yaml` file(s) (via `resources`, `bases`, and/or nested directory references).

**Worked example — both `base/` and each overlay broken out by feature** (`db` and `api`):
```
k8s/
├── base/
│   ├── kustomization.yaml       # resources: [db, api]
│   ├── db/
│   │   ├── db-depl.yaml
│   │   ├── db-service.yaml
│   │   └── kustomization.yaml   # resources: [db-depl.yaml, db-service.yaml]
│   └── api/
│       ├── api-depl.yaml
│       ├── api-service.yaml
│       └── kustomization.yaml   # resources: [api-depl.yaml, api-service.yaml]
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml   # bases: [../../base], resources: [db, api]
    │   ├── db/
    │   │   ├── db-patch.yaml
    │   │   └── kustomization.yaml
    │   └── api/
    │       ├── api-patch.yaml
    │       └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml   # bases: [../../base], resources: [db, api]
        ├── db/
        │   ├── db-patch.yaml
        │   └── kustomization.yaml
        └── api/
            ├── api-patch.yaml
            └── kustomization.yaml
```
- This combines **two patterns already covered**: `base/` nested by feature ([Section 68](#68-kustomize-with-multiple-directories) — a `kustomization.yaml` per subdirectory, referenced by directory name from the parent), **and** each overlay (`dev/`, `prod/`) similarly broken into its own `db/`/`api/` feature folders, each with its own patch file and `kustomization.yaml`.
- The **overlay's root `kustomization.yaml`** (e.g. `overlays/dev/kustomization.yaml`) combines `bases: [../../base]` (import the shared base) with `resources: [db, api]` (pull in this environment's own `db/` and `api/` feature folders, each contributing its patches).
- Nothing conceptually new here — it's **composition**: directory-based resource importing ([Section 68](#68-kustomize-with-multiple-directories)) applied **inside** both `base/` and each overlay, at the same time.

---

## 73. Kustomize Components

Builds on [Section 72](#72-kustomize-overlays--full-implementation).

### The Problem: Optional Features Needed Only in Some Overlays

A config that should apply to **every** overlay goes in `base/` ([Section 72](#72-kustomize-overlays--full-implementation)). But what about a feature needed only in **some** overlays, not all of them?

Example: an app deployable in **three variations** — `dev`, `premium`, `self-hosted` — each its own overlay. Two optional features:

| Feature | Needed by |
|---|---|
| **Caching** (Redis) | `premium`, `self-hosted` — **not** `dev` |
| **External database** (Postgres) | `dev`, `premium` — **not** `self-hosted` |

- Putting either feature's config in `base/` is wrong — it would apply to **all three** overlays, including the one(s) that shouldn't have it.
- **Copying the feature's config into just the overlays that need it** works, but reintroduces the exact duplication problem Kustomize exists to avoid ([Section 65](#65-kustomize--why-it-exists)): edit one copy, forget the other, and configs drift apart. Adding more variations later means remembering to copy into each new one too.

### The Solution: Components

A **Component** is a **reusable block of Kubernetes config** (resources, patches, ConfigMaps, Secrets — anything) written **once**, that any overlay can **choose to import**. Define the feature's logic in **one place**; each overlay that needs it just **references** it.

```mermaid
flowchart TB
    subgraph Components["components/"]
        Cache["caching/<br/>(Redis + config)"]
        DB["database/<br/>(Postgres + config)"]
    end
    Cache -.->|imported by| Premium["overlays/premium"]
    Cache -.->|imported by| Self["overlays/self-hosted"]
    DB -.->|imported by| Dev["overlays/dev"]
    DB -.->|imported by| Premium
    Base["base/"] --> Dev
    Base --> Premium
    Base --> Self
```

- `base/` → shared by **all** overlays, as always.
- `components/<feature>/` → written **once**, imported only by the overlays that need that specific feature.

### Folder Structure

```
k8s/
├── base/
│   ├── kustomization.yaml
│   └── api-depl.yaml
├── components/
│   ├── caching/
│   │   ├── kustomization.yaml
│   │   └── ... (Redis resources, etc.)
│   └── database/
│       ├── kustomization.yaml
│       ├── postgres-depl.yaml
│       └── deployment-patch.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml       # imports base + database component
    ├── premium/
    │   └── kustomization.yaml       # imports base + database + caching components
    └── self-hosted/
        └── kustomization.yaml       # imports base + caching component
```

### A Component's kustomization.yaml

Looks much like a normal `kustomization.yaml`, with **one key difference**: a different `apiVersion`/`kind`.

```yaml
# k8s/components/database/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component

resources:
  - postgres-depl.yaml

secretGenerator:
  - name: db-secret
    literals:
      - password=changeme

patches:
  - path: deployment-patch.yaml
    target:
      kind: Deployment
      name: api-deployment
```

| Field | Purpose |
|---|---|
| `apiVersion: kustomize.config.k8s.io/v1alpha1` | **Different from a normal `kustomization.yaml`** (`kustomize.config.k8s.io/v1beta1`) — this is what marks the file as a component rather than a regular Kustomization |
| `kind: Component` | Also different — `Component`, not `Kustomization` |
| `resources` | The feature's **own** new resources — here, `postgres-depl.yaml` (a Postgres Deployment) |
| `secretGenerator` | Generates a Secret for this feature — here, the database password |
| `patches` | Changes to make to **base** resources, so the feature actually gets wired in — here, patching `api-deployment` (from `base/`) to add a `DB_PASSWORD` environment variable |

**`deployment-patch.yaml`** (a strategic merge patch, [Section 71](#71-kustomize-patches)) — adds an env var to the base API deployment so it knows how to reach the new database:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
spec:
  template:
    spec:
      containers:
        - name: api
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
```

### Importing a Component into an Overlay

```yaml
# k8s/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

bases:
  - ../../base

components:
  - ../../components/database
```

| Field | Purpose |
|---|---|
| `bases` | As in [Section 72](#72-kustomize-overlays--full-implementation) — import the shared base config |
| `components` | A **list of relative paths** to the component(s) this overlay should include |

- The `dev` overlay imports only the **database** component (since `dev` needs the external DB but not caching).
- `premium` would import **both** `../../components/database` and `../../components/caching`.
- `self-hosted` would import only `../../components/caching`.

> 📌 **Components vs Overlays — don't confuse them**: an overlay represents **one deployment variation** (dev/premium/self-hosted) and is the thing you actually build/apply. A component represents **one optional feature** that can be mixed into **multiple** overlays. Overlays *consume* components; components don't exist independently on their own.

---