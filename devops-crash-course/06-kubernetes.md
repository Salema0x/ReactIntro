# Module 6 — Container Orchestration (Kubernetes)

> Kubernetes (k8s) runs containers in production at scale: scheduling, self-healing, scaling, networking, rolling updates. It's the most-asked advanced topic. Don't start here — finish Docker ([05-containers.md](./05-containers.md)) first.

Topics: K8s fundamentals · Pods · Deployments · Services · Ingress · ConfigMaps · Secrets · StatefulSets · Helm — with architecture diagrams, YAML, and troubleshooting.

---

## 6.1 Kubernetes fundamentals

**What it is.** An open-source container orchestrator. You declare the **desired state** ("I want 3 replicas of this image"); k8s continuously **reconciles** actual state toward it (self-healing, scaling, rescheduling on node failure).

**Why companies use it.** Self-healing, horizontal autoscaling, rolling updates/rollbacks, service discovery + load balancing, declarative config, portability across clouds, huge ecosystem. It's the de-facto standard for running microservices.

### Architecture

```
                 ┌──────────────────────── CONTROL PLANE ────────────────────────┐
                 │  kube-apiserver  ── the front door (all comms go through it)    │
                 │  etcd            ── key-value store: the cluster's STATE        │
                 │  kube-scheduler  ── assigns Pods to Nodes                       │
                 │  controller-mgr  ── runs reconciliation loops (e.g. ReplicaSet) │
                 │  cloud-controller── integrates with cloud (LBs, volumes)        │
                 └────────────────────────────────┬───────────────────────────────┘
                                                   │ (API)
        ┌──────────────────────────────┬──────────┴───────────────────────┐
   ┌────┴──── WORKER NODE 1 ───────┐   ┌──── WORKER NODE 2 ───────────────┐
   │  kubelet   (node agent)        │   │  kubelet                          │
   │  kube-proxy(network rules)     │   │  kube-proxy                       │
   │  container runtime (containerd)│   │  container runtime                │
   │   ┌── Pod ──┐  ┌── Pod ──┐     │   │   ┌── Pod ──┐                     │
   │   │container│  │container│     │   │   │container│                     │
   │   └─────────┘  └─────────┘     │   │   └─────────┘                     │
   └────────────────────────────────┘   └───────────────────────────────────┘
```

**Control plane components:**
- **kube-apiserver** — the only entry point; everything talks to it (REST API).
- **etcd** — consistent key-value store holding all cluster state (back this up!).
- **kube-scheduler** — decides which node a new Pod runs on (resources, affinity, taints).
- **kube-controller-manager** — reconciliation loops (Deployment, ReplicaSet, Node controllers).
- **cloud-controller-manager** — provisions cloud LBs, volumes, etc.

**Worker node components:**
- **kubelet** — agent that runs Pods and reports health.
- **kube-proxy** — implements Service networking (iptables/IPVS rules).
- **container runtime** — containerd/CRI-O (Docker shim removed in 1.24+).

**`kubectl` essentials:**
```bash
kubectl get pods -A                      # all pods, all namespaces
kubectl get pods -o wide
kubectl get deploy,svc,ingress
kubectl describe pod <pod>               # events + details (troubleshooting #1)
kubectl logs <pod> [-c container] [-f] [--previous]
kubectl exec -it <pod> -- sh
kubectl apply -f manifest.yaml           # declarative create/update
kubectl delete -f manifest.yaml
kubectl rollout status deploy/web
kubectl rollout undo deploy/web          # rollback
kubectl scale deploy/web --replicas=5
kubectl get events --sort-by=.lastTimestamp
kubectl top pod / kubectl top node       # resource usage (needs metrics-server)
kubectl config get-contexts / use-context
kubectl explain pod.spec.containers      # built-in docs
```
> 💡 **Imperative vs declarative:** prefer `kubectl apply -f` (declarative, GitOps-friendly) over `kubectl run/create` (imperative, for quick tests).

**Practice locally:** `minikube`, `kind` (k8s in Docker), or `k3s`/`k3d` (lightweight).

**🎯 Interview questions.** "Explain k8s architecture." · "What's etcd?" · "What does the scheduler do?" · "What's the reconciliation loop / desired state?" · "kubelet vs kube-proxy?" · "What replaced Docker as the runtime?" (containerd via CRI).

---

## 6.2 Pods

**What it is.** The **smallest deployable unit** — one or more containers that share network (same IP/localhost) and storage, scheduled together on one node. Usually one main container per Pod; **sidecars** (logging, proxy) are additional containers.

> 💡 You rarely create Pods directly — you use Deployments which manage them. A raw Pod isn't rescheduled if its node dies. Pods are **ephemeral and mortal** — they get a new IP when recreated (hence Services).

`pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels: { app: web }
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports: [{ containerPort: 80 }]
      resources:
        requests: { cpu: "100m", memory: "128Mi" }   # guaranteed
        limits:   { cpu: "500m", memory: "256Mi" }   # ceiling
      livenessProbe:                                  # restart if unhealthy
        httpGet: { path: /, port: 80 }
        initialDelaySeconds: 5
      readinessProbe:                                 # don't send traffic until ready
        httpGet: { path: /, port: 80 }
```
**Probes (must know):** **liveness** (restart container if failing), **readiness** (remove from Service endpoints until ready), **startup** (for slow-starting apps).

**🎯 Interview questions.** "What's a Pod?" · "Multiple containers in a Pod — when?" (sidecar pattern: shared lifecycle/network/volume) · "Liveness vs readiness probe?" · "What are requests vs limits?" (scheduling guarantee vs hard cap; over-limit memory → OOMKill) · "Why don't you deploy bare Pods?".

---

## 6.3 Deployments

**What it is.** Manages a **ReplicaSet** which keeps N identical Pods running, and handles **rolling updates** and **rollbacks**. The workhorse for stateless apps.

`deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: { app: web }
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }   # zero-downtime
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: myregistry/web:1.4.2
          ports: [{ containerPort: 8080 }]
          readinessProbe:
            httpGet: { path: /health, port: 8080 }
```
**Rolling update flow:** new ReplicaSet scales up while old scales down, respecting `maxSurge`/`maxUnavailable`, gated by readiness probes → zero downtime. `kubectl rollout undo` reverts to the previous ReplicaSet.

**Deployment vs ReplicaSet vs Pod:** Deployment → manages → ReplicaSet → manages → Pods. You edit the Deployment.

**🎯 Interview questions.** "Deployment vs ReplicaSet vs Pod?" · "How does a rolling update work?" · "How do you roll back?" (`kubectl rollout undo`) · "maxSurge / maxUnavailable?" · "How do you scale?" (`kubectl scale` / edit replicas / HPA).

---

## 6.4 Services

**What it is.** A **stable network endpoint** (stable IP + DNS name) that load-balances across a set of Pods (selected by labels). Solves the "Pod IPs keep changing" problem.

**Types:**
- **ClusterIP** (default) — internal-only virtual IP; for service-to-service comms.
- **NodePort** — exposes on every node's IP at a static port (30000–32767); basic external access.
- **LoadBalancer** — provisions a cloud load balancer (AWS ELB/NLB) → external traffic. One LB per service (cost!).
- **ExternalName** — DNS CNAME to an external host.

`service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector: { app: web }      # matches Pod labels
  ports:
    - port: 80                 # service port
      targetPort: 8080         # container port
```
**Service discovery:** within the cluster, reach a service by DNS: `web.default.svc.cluster.local` (or just `web` in the same namespace). kube-proxy implements the load balancing.

**🎯 Interview questions.** "Service types and when to use each?" · "ClusterIP vs NodePort vs LoadBalancer?" · "How does a Service find its Pods?" (label selector → endpoints) · "How does service discovery work?" (cluster DNS) · "Why not one LoadBalancer per service?" (cost — use Ingress).

---

## 6.5 Ingress

**What it is.** L7 HTTP(S) routing into the cluster: host/path-based rules, TLS termination — all through a **single** load balancer, instead of one LoadBalancer Service per app. Requires an **Ingress Controller** (nginx-ingress, Traefik, AWS ALB Controller).

`ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  ingressClassName: nginx
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: { service: { name: api,  port: { number: 80 } } }
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```
> 💡 Ingress (the resource) is just rules; the **Ingress Controller** (the pod actually doing routing) must be installed. Newer alternative: the **Gateway API** (more expressive successor) — mention it to sound current.

**🎯 Interview questions.** "Service vs Ingress?" (L4 stable endpoint vs L7 HTTP routing) · "Why Ingress over multiple LoadBalancers?" (cost, central TLS/routing) · "What's an Ingress Controller?" · "How do you do TLS in k8s?" (cert-manager + Ingress).

---

## 6.6 ConfigMaps & Secrets

**ConfigMap** — non-sensitive config (env vars, config files) decoupled from images.
**Secret** — sensitive data (passwords, tokens); base64-encoded (⚠️ **not encrypted by default** — enable encryption-at-rest in etcd + use RBAC; this is a key interview point).

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: app-config }
data:
  LOG_LEVEL: "info"
  config.yaml: |
    feature: true
---
apiVersion: v1
kind: Secret
metadata: { name: app-secret }
type: Opaque
data:
  DB_PASSWORD: c3VwZXJzZWNyZXQ=     # base64("supersecret")
```
**Consume them** (env vars or mounted files):
```yaml
spec:
  containers:
    - name: app
      image: myapp:1.0
      envFrom:
        - configMapRef: { name: app-config }
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef: { name: app-secret, key: DB_PASSWORD }
      volumeMounts:
        - { name: cfg, mountPath: /etc/app }
  volumes:
    - name: cfg
      configMap: { name: app-config }
```

**✅ Best practice:** don't put real secrets in Git. Use **Sealed Secrets**, **External Secrets Operator** (pulls from AWS Secrets Manager/Vault), or SOPS. Enable etcd encryption-at-rest.

**🎯 Interview questions.** "ConfigMap vs Secret?" · "Are k8s Secrets encrypted?" (base64-encoded, NOT encrypted by default — enable encryption-at-rest) · "How do you inject config into a Pod?" (env / envFrom / volume mount) · "How do you manage secrets safely in GitOps?" (Sealed Secrets / External Secrets).

---

## 6.7 StatefulSets

**What it is.** Like a Deployment but for **stateful** apps (databases, Kafka, etc.) needing: **stable network identity** (`pod-0`, `pod-1`), **stable persistent storage** (each Pod gets its own PVC), and **ordered, graceful** deployment/scaling.

`statefulset.yaml` (essentials):
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres }
spec:
  serviceName: postgres            # headless service for stable DNS
  replicas: 3
  selector: { matchLabels: { app: postgres } }
  template:
    metadata: { labels: { app: postgres } }
    spec:
      containers:
        - name: postgres
          image: postgres:16
          volumeMounts: [{ name: data, mountPath: /var/lib/postgresql/data }]
  volumeClaimTemplates:            # each pod gets its OWN persistent volume
    - metadata: { name: data }
      spec:
        accessModes: [ReadWriteOnce]
        resources: { requests: { storage: 10Gi } }
```
Backed by **PersistentVolumes (PV)** / **PersistentVolumeClaims (PVC)** / **StorageClasses** (dynamic provisioning).

**Deployment vs StatefulSet:** Deployment = interchangeable, stateless Pods (random names, shared/no storage). StatefulSet = unique, ordered Pods with stable identity + dedicated storage.

**🎯 Interview questions.** "Deployment vs StatefulSet?" · "When do you need a StatefulSet?" (databases, clustered stateful apps) · "PV vs PVC vs StorageClass?" (the resource vs the request vs the dynamic provisioner) · "Should you run databases in k8s?" (can, but managed DBs often better — discuss trade-offs).

---

## 6.8 Helm

**What it is.** The **package manager for Kubernetes**. Bundles related manifests into a versioned, parameterizable **chart**; install/upgrade/rollback whole apps with one command. Solves "managing 20 YAML files across 3 environments."

**Chart structure:**
```
mychart/
├── Chart.yaml          # metadata
├── values.yaml         # default config (overridable)
└── templates/
    ├── deployment.yaml # Go-templated manifests
    ├── service.yaml
    └── ingress.yaml
```
Templated manifest snippet: `image: {{ .Values.image.repo }}:{{ .Values.image.tag }}` and `replicas: {{ .Values.replicaCount }}`.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install myapp ./mychart -f values-prod.yaml
helm upgrade myapp ./mychart --set image.tag=1.5.0
helm rollback myapp 1
helm list
helm template ./mychart        # render locally (debug)
```
**Why it matters.** Environment-specific configs (dev/staging/prod via different `values.yaml`), reuse community charts (Postgres, Prometheus), versioned releases with rollback. Pairs with GitOps (Argo CD/Flux).

**🎯 Interview questions.** "What is Helm and why use it?" · "Chart vs release vs values?" · "How do you manage env-specific config?" (separate values files / `--set`) · "Helm vs Kustomize?" (templating engine vs overlay-based patching) · "What is a Helm release rollback?".

---

## 6.9 Troubleshooting Kubernetes (the interview gauntlet)

**Golden rule:** `kubectl describe` (see **Events**) + `kubectl logs` solve ~90% of issues.

```bash
kubectl get pods                       # what state?
kubectl describe pod <pod>             # Events at the bottom = the why
kubectl logs <pod> --previous          # logs of a crashed/restarted container
kubectl get events --sort-by=.lastTimestamp
kubectl top pod                        # resource pressure
kubectl exec -it <pod> -- sh           # debug from inside
kubectl get endpoints <svc>            # is the service finding pods?
```

**Pod status → meaning → fix:**
| Status | Meaning | Common cause / fix |
|--------|---------|--------------------|
| **ImagePullBackOff / ErrImagePull** | Can't pull image | wrong image name/tag, private registry needs `imagePullSecret` |
| **CrashLoopBackOff** | Container keeps crashing | app error (check `logs --previous`), bad command, missing config/env, failing liveness probe |
| **Pending** | Not scheduled | insufficient CPU/mem on nodes, no node matches affinity/taints, unbound PVC |
| **OOMKilled** (in describe) | Exceeded memory limit | raise memory limit / fix leak |
| **CreateContainerConfigError** | Bad config reference | missing ConfigMap/Secret |
| **0/1 Running but not Ready** | Readiness probe failing | app not healthy / wrong probe path/port |
| **Terminating (stuck)** | Finalizers / graceful shutdown | check finalizers, preStop hooks |

**Service connectivity issues:** check the Service `selector` matches Pod `labels`; `kubectl get endpoints <svc>` should list Pod IPs (empty = selector mismatch or no ready pods); check NetworkPolicies; test from another pod (`kubectl run tmp --rm -it --image=busybox -- wget -qO- http://svc`).

**🎯 Interview questions.** "Pod is CrashLoopBackOff — how do you debug?" · "ImagePullBackOff causes?" · "Pod stuck Pending — why?" · "Service returns no response — how do you debug?" (endpoints, selector/labels, readiness) · "How do you check resource pressure?".

---

## Module 6 capstone
On `kind`/`minikube`:
1. Deploy a 3-replica app via a Deployment + ClusterIP Service.
2. Add ConfigMap + Secret and consume them.
3. Add an Ingress with nginx-ingress + TLS (self-signed/cert-manager) for host/path routing to two services.
4. Do a rolling update to a new image tag, watch `rollout status`, then `rollout undo`.
5. Add liveness/readiness probes + resource requests/limits; trigger and observe an OOMKill and a CrashLoopBackOff, and debug each.
6. Deploy Postgres as a StatefulSet with a PVC; confirm data survives a pod delete.
7. Package the app as a **Helm chart** with dev/prod values and do an upgrade + rollback.

## Module 6 checklist
- [ ] Explain control plane + worker components and reconciliation.
- [ ] Explain Pod, ReplicaSet, Deployment relationships.
- [ ] Use all Service types and explain service discovery.
- [ ] Configure Ingress + controller + TLS.
- [ ] Use ConfigMaps/Secrets correctly (and know secrets aren't encrypted by default).
- [ ] Explain StatefulSets, PV/PVC/StorageClass.
- [ ] Package/deploy with Helm (install/upgrade/rollback, values).
- [ ] Debug CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, and Service issues.

Next → [07-cloud-aws.md](./07-cloud-aws.md)
