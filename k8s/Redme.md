# SprintDesk – Kubernetes Deployment

This directory contains Kubernetes manifests for deploying the SprintDesk application using Kubernetes.

The deployment includes Frontend, Backend, MySQL StatefulSet, Persistent Storage, Metrics Server, Horizontal Pod Autoscaler (HPA), and Role-Based Access Control (RBAC).

## 1. Project Architecture

SprintDesk uses the following Kubernetes resources:

| Component | Kubernetes Resource | Replicas |
|---|---|---:|
| Frontend | Deployment | 2 |
| Backend | Deployment | 2 |
| MySQL | StatefulSet | 1 |
| Frontend | Service (ClusterIP) | 1 |
| Backend | Service (ClusterIP) | 1 |
| MySQL | Headless Service | 1 |
| Frontend | HPA | 1–5 |
| Storage | Persistent Volume | 1 |
| Access Control | Roles and RoleBinding | As configured |

**Namespace:** `sprintdesk`

## 2. Kubernetes YAML Files

| File | Description |
|---|---|
| `namespace.yml` | Creates the SprintDesk namespace |
| `config.yml` | Stores application configuration in a ConfigMap |
| `secrets.yml` | Stores sensitive application configuration |
| `frontend-deployemt.yml` | Frontend Deployment |
| `frontend-service.yml` | Frontend Service |
| `frontend-hpa.yml` | Frontend Horizontal Pod Autoscaler |
| `backend-deployemnt.yml` | Backend Deployment |
| `backend-service.yml` | Backend Service |
| `mysql-pv.yml` | MySQL Persistent Volume |
| `mysql-service.yml` | MySQL Headless Service |
| `mysql-statefulset.yml` | MySQL StatefulSet and volume claim template |
| `admin-role.yml` | Admin Role permissions |
| `intern-role.yml` | Intern Role permissions |
| `intern-role-binding.yml` | Binds the Intern Role to its configured subject |

## 3. Prerequisites

Make sure you have:

- Linux / Ubuntu environment
- Docker
- Kubernetes cluster
- `kubectl`
- Metrics Server
- Access to the SprintDesk container images

Check Kubernetes:

```bash
kubectl version --client
kubectl get nodes
```

Check Docker:

```bash
docker --version
```

## 4. Create Kubernetes Namespace

Move to the Kubernetes directory:

```bash
cd SprintDesk/k8s
```

Create the namespace:

```bash
kubectl apply -f namespace.yml
```

Verify:

```bash
kubectl get namespaces
```

## 5. Configure ConfigMap and Secrets

Apply ConfigMap:

```bash
kubectl apply -f config.yml
```

Apply Secrets:

```bash
kubectl apply -f secrets.yml
```

Verify:

```bash
kubectl get configmaps -n sprintdesk
kubectl get secrets -n sprintdesk
```

**Security:** Never commit real passwords, database credentials, API keys, or production secrets to a public GitHub repository. Use placeholders in committed manifests and manage actual credentials securely.

## 6. Deploy MySQL Using StatefulSet

SprintDesk uses a MySQL StatefulSet for stable Pod identity and persistent storage.

### Step 1: Create Persistent Volume

```bash
kubectl apply -f mysql-pv.yml
```

Check PV:

```bash
kubectl get pv
```

### Step 2: Create MySQL Headless Service

```bash
kubectl apply -f mysql-service.yml
```

Verify:

```bash
kubectl get svc -n sprintdesk
```

### Step 3: Create MySQL StatefulSet

```bash
kubectl apply -f mysql-statefulset.yml
```

Check StatefulSet:

```bash
kubectl get statefulset -n sprintdesk
```

Check Pods:

```bash
kubectl get pods -n sprintdesk
```

Check PVC:

```bash
kubectl get pvc -n sprintdesk
```

Check PV:

```bash
kubectl get pv
```

**Note:** The StatefulSet uses `volumeClaimTemplates` to automatically create its PVC. A separate `mysql-pvc.yml` is not required for this configuration.

The PV must match the claim's storage class, access mode, and requested capacity.

If using `hostPath`, remember that the data is stored on the Kubernetes node. This is suitable for a learning environment but is not a reliable shared-storage solution for a multi-node production cluster.

## 7. Deploy Backend

Apply Backend Deployment:

```bash
kubectl apply -f backend-deployemnt.yml
```

Apply Backend Service:

```bash
kubectl apply -f backend-service.yml
```

Verify:

```bash
kubectl get deployments -n sprintdesk
kubectl get pods -n sprintdesk
kubectl get svc -n sprintdesk
```

Backend Service:

```text
backend-service
Port: 5761
Type: ClusterIP
```

## 8. Deploy Frontend

Apply Frontend Deployment:

```bash
kubectl apply -f frontend-deployemt.yml
```

Apply Frontend Service:

```bash
kubectl apply -f frontend-service.yml
```

Verify:

```bash
kubectl get deployments -n sprintdesk
kubectl get pods -n sprintdesk
kubectl get svc -n sprintdesk
```

Frontend Service:

```text
frontend-service
Port: 8092
Type: ClusterIP
```

## 9. Install Metrics Server

Metrics Server collects CPU and Memory usage from Kubernetes nodes and Pods.

It is required for CPU-based Horizontal Pod Autoscaling.

### Step 1: Download and Install Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Step 2: Check Metrics Server

```bash
kubectl get deployment metrics-server -n kube-system
```

```bash
kubectl get pods -n kube-system | grep metrics-server
```

### Step 3: Fix Kubelet TLS Certificate Error

In some local or learning clusters, kubelet certificates do not contain the node IP in their IP Subject Alternative Names (SANs).

You may see an error like:

```text
tls: failed to verify certificate
x509: cannot validate certificate for node IP
because it doesn't contain any IP SANs
```

For a local learning cluster, edit the Metrics Server Deployment:

```bash
kubectl edit deployment metrics-server -n kube-system
```

Find the container's `args` section and add:

```yaml
- --kubelet-insecure-tls
```

Save and exit.

**Security Warning:** This option disables kubelet TLS certificate verification. Use it only as a temporary workaround in a trusted learning environment. For production, configure valid kubelet serving certificates instead.

### Step 4: Verify Metrics Server

```bash
kubectl rollout status deployment/metrics-server -n kube-system
```

Check node metrics:

```bash
kubectl top nodes
```

Check Pod metrics:

```bash
kubectl top pods -n sprintdesk
```

Check container metrics:

```bash
kubectl top pods -n sprintdesk --containers
```

## 10. Configure Horizontal Pod Autoscaler (HPA)

SprintDesk uses HPA to automatically scale the Frontend Deployment based on CPU utilization.

Manifest:

```text
frontend-hpa.yml
```

Configuration:

| Setting | Value |
|---|---|
| Target Deployment | frontend-deployment |
| Minimum Replicas | 1 |
| Maximum Replicas | 5 |
| CPU Target | 50% |

Before applying HPA, ensure the Frontend containers have CPU resource requests configured.

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

Apply HPA:

```bash
kubectl apply -f frontend-hpa.yml
```

Check HPA:

```bash
kubectl get hpa -n sprintdesk
```

Detailed information:

```bash
kubectl describe hpa frontend-hpa -n sprintdesk
```

HPA automatically adjusts the number of Frontend replicas based on observed CPU utilization, within the configured minimum and maximum.

## 11. Configure RBAC

RBAC (Role-Based Access Control) manages permissions for users and service accounts.

SprintDesk includes:

- `admin-role.yml`
- `intern-role.yml`
- `intern-role-binding.yml`

Apply Admin Role:

```bash
kubectl apply -f admin-role.yml
```

Apply Intern Role:

```bash
kubectl apply -f intern-role.yml
```

Apply Intern RoleBinding:

```bash
kubectl apply -f intern-role-binding.yml
```

Verify:

```bash
kubectl get roles -n sprintdesk
kubectl get rolebindings -n sprintdesk
```

Check configured permissions:

```bash
kubectl describe role sprintdesk-admin-role -n sprintdesk
kubectl describe role sprintdesk-intern-role -n sprintdesk
```

## 12. Verify Complete Deployment

Check all application resources:

```bash
kubectl get all -n sprintdesk
```

Check Persistent Volume Claims:

```bash
kubectl get pvc -n sprintdesk
```

Check Persistent Volumes:

```bash
kubectl get pv
```

Check HPA:

```bash
kubectl get hpa -n sprintdesk
```

Check RBAC:

```bash
kubectl get roles,rolebindings -n sprintdesk
```

Check node resource usage:

```bash
kubectl top nodes
```

Check application Pod resource usage:

```bash
kubectl top pods -n sprintdesk
```

## 13. Troubleshooting Commands

### Check Pod Status

```bash
kubectl get pods -n sprintdesk -o wide
```

### Describe a Pod

```bash
kubectl describe pod <POD_NAME> -n sprintdesk
```

### Check Pod Logs

```bash
kubectl logs <POD_NAME> -n sprintdesk
```

### Follow Live Logs

```bash
kubectl logs -f <POD_NAME> -n sprintdesk
```

### Check Events

```bash
kubectl get events -n sprintdesk --sort-by=.metadata.creationTimestamp
```

### Check Metrics Server Logs

```bash
kubectl logs deployment/metrics-server -n kube-system
```

## 14. Useful Kubernetes Commands

| Operation | Command |
|---|---|
| Get Pods | `kubectl get pods -n sprintdesk` |
| Get Deployments | `kubectl get deployments -n sprintdesk` |
| Get Services | `kubectl get svc -n sprintdesk` |
| Get StatefulSets | `kubectl get statefulsets -n sprintdesk` |
| Get HPA | `kubectl get hpa -n sprintdesk` |
| Get PVC | `kubectl get pvc -n sprintdesk` |
| Get PV | `kubectl get pv` |
| Get Node Metrics | `kubectl top nodes` |
| Get Pod Metrics | `kubectl top pods -n sprintdesk` |

## 15. Deployment Architecture Flow

```text
                 Kubernetes Cluster
                         |
                  sprintdesk namespace
                         |
             +-----------+-----------+
             |                       |
         Frontend                 Backend
        Deployment              Deployment
          2 Pods                   2 Pods
             |                       |
       Frontend Service        Backend Service
             |                       |
             +-----------+-----------+
                         |
                    MySQL Service
                         |
                  MySQL StatefulSet
                         |
                    MySQL Pod
                         |
                    PVC / PV
                         |
                  Persistent Data

              Metrics Server
                    |
              CPU / Memory
                    |
              Frontend HPA
                    |
            Scale 1 to 5 Pods

                 RBAC
           Admin and Intern Roles
```

## 16. Important Notes

- Always create the namespace before applying namespaced resources.
- Apply ConfigMap and Secrets before application Deployments.
- MySQL Service should exist before creating the StatefulSet.
- The StatefulSet automatically creates its PVC through `volumeClaimTemplates`.
- Keep the Persistent Volume and its data safe when deleting or recreating Pods.
- Use Metrics Server to monitor CPU and Memory.
- HPA requires CPU resource requests to calculate CPU utilization.
- Avoid using `--kubelet-insecure-tls` in production.
- Never push real credentials to GitHub.

---

**Project:** SprintDesk

**Repository:** https://github.com/fahadkh14/SprintDesk

**Kubernetes Directory:** `k8s/`

**Purpose:** Container orchestration, persistent storage, autoscaling, resource monitoring, and access control using Kubernetes.