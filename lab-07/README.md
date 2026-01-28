# Lab 07 - Namespaces

## Learning Objectives

By the end of this lab, you will:
- Understand what Namespaces are and why they're important
- Create and manage Namespaces
- Deploy resources to specific Namespaces
- Switch between Namespaces
- Understand resource isolation and quotas
- Access resources across Namespaces

## What are Namespaces?

**Namespaces** provide a way to divide cluster resources between multiple users, teams, or environments. They provide:
- **Logical Separation**: Isolate resources by project, team, or environment
- **Resource Quotas**: Limit resource consumption per namespace
- **Access Control**: RBAC policies per namespace
- **Name Scoping**: Same resource names can exist in different namespaces

## Default Namespaces

Kubernetes starts with several default namespaces:
- **default**: Default namespace for resources without a namespace
- **kube-system**: Kubernetes system components
- **kube-public**: Public resources, readable by all
- **kube-node-lease**: Node heartbeat information

## Prerequisites

- Completed Lab 06 (Persistent Volumes)
- Kubernetes cluster running

## Exercises

### Exercise 1: View Existing Namespaces

```bash
# List all namespaces
kubectl get namespaces
# or short form
kubectl get ns

# Describe a namespace
kubectl describe namespace default

# See all resources in kube-system namespace
kubectl get all -n kube-system
```

### Exercise 2: Create a Namespace (Imperative)

```bash
# Create a namespace using kubectl
kubectl create namespace dev

# Create another namespace
kubectl create namespace staging

# List namespaces
kubectl get ns
```

### Exercise 3: Create a Namespace (Declarative)

Create a file named `production-namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: production
    team: platform
```

Apply it:

```bash
# Create the namespace
kubectl apply -f production-namespace.yaml

# View the namespace with labels
kubectl get ns --show-labels

# Describe the namespace
kubectl describe ns production
```

### Exercise 4: Deploy Resources to a Namespace

Create a file named `dev-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: dev  # Specify namespace here
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

Apply and verify:

```bash
# Create the deployment in dev namespace
kubectl apply -f dev-deployment.yaml

# View resources in dev namespace
kubectl get all -n dev

# Try to view in default namespace (won't see it)
kubectl get deployments
```

### Exercise 5: Create Resources Using -n Flag

```bash
# Create a deployment in staging namespace
kubectl create deployment staging-app --image=nginx:latest -n staging

# Scale it
kubectl scale deployment staging-app --replicas=3 -n staging

# View it
kubectl get deployments -n staging

# Get pods in staging
kubectl get pods -n staging
```

### Exercise 6: Create a Service in a Namespace

Create a file named `dev-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
  namespace: dev
spec:
  selector:
    app: webapp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

Apply and test:

```bash
# Create the service
kubectl apply -f dev-service.yaml

# View the service
kubectl get svc -n dev

# Test connectivity from a pod in the same namespace
kubectl run test-pod --image=busybox --rm -it --restart=Never -n dev -- wget -qO- http://webapp-service
```

### Exercise 7: Access Services Across Namespaces

Create a deployment in a different namespace:

```bash
# Create a pod in default namespace
kubectl run test-pod --image=busybox --rm -it --restart=Never -- sh

# Inside the pod, try to access the service in dev namespace
# Full DNS name: <service-name>.<namespace>.svc.cluster.local
wget -qO- http://webapp-service.dev.svc.cluster.local
exit
```

**DNS naming for cross-namespace access:**
```
<service-name>.<namespace>.svc.cluster.local
```

### Exercise 8: Set Default Namespace Context

Change your default namespace to avoid typing `-n` every time:

```bash
# View current context
kubectl config current-context

# Set default namespace to dev
kubectl config set-context --current --namespace=dev

# Now commands default to dev namespace
kubectl get pods
kubectl get deployments

# Switch back to default namespace
kubectl config set-context --current --namespace=default
```

### Exercise 9: Resource Quotas

Create a file named `dev-quota.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
    pods: "10"
    services: "5"
    persistentvolumeclaims: "3"
```

Apply and test:

```bash
# Create the quota
kubectl apply -f dev-quota.yaml

# View the quota
kubectl get resourcequota -n dev

# Describe the quota (shows usage)
kubectl describe resourcequota dev-quota -n dev

# Try to create more resources than allowed
kubectl create deployment test1 --image=nginx --replicas=5 -n dev
kubectl create deployment test2 --image=nginx --replicas=5 -n dev
kubectl create deployment test3 --image=nginx --replicas=5 -n dev

# Check quota usage
kubectl describe resourcequota dev-quota -n dev
```

### Exercise 10: LimitRange (Default Resource Limits)

Create a file named `dev-limitrange.yaml`:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limitrange
  namespace: dev
spec:
  limits:
  - max:
      cpu: "1"
      memory: 1Gi
    min:
      cpu: 100m
      memory: 128Mi
    default:
      cpu: 500m
      memory: 512Mi
    defaultRequest:
      cpu: 250m
      memory: 256Mi
    type: Container
```

Apply and test:

```bash
# Create the LimitRange
kubectl apply -f dev-limitrange.yaml

# View it
kubectl get limitrange -n dev
kubectl describe limitrange dev-limitrange -n dev

# Create a pod without resource specifications
kubectl run auto-limits --image=nginx -n dev

# Check the pod - it will have default limits applied
kubectl describe pod auto-limits -n dev | grep -A 5 "Limits"
```

### Exercise 11: View All Resources in All Namespaces

```bash
# List all pods across all namespaces
kubectl get pods --all-namespaces
# or short form
kubectl get pods -A

# List all services across all namespaces
kubectl get svc -A

# List all deployments across all namespaces
kubectl get deployments -A

# Get everything in all namespaces
kubectl get all -A
```

### Exercise 12: Delete Resources in a Namespace

```bash
# Delete specific deployment
kubectl delete deployment webapp -n dev

# Delete all deployments in a namespace
kubectl delete deployments --all -n staging

# Delete everything in a namespace
kubectl delete all --all -n staging

# View what's left
kubectl get all -n staging
```

### Exercise 13: Multi-Environment Setup

Create a complete environment setup:

Create a file named `multi-env-setup.yaml`:

```yaml
---
# Development Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: development
  labels:
    environment: dev
---
# Staging Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: staging
  labels:
    environment: staging
---
# Production Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: prod
---
# Development Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: development
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        environment: dev
    spec:
      containers:
      - name: app
        image: nginx:latest
---
# Staging Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: staging
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        environment: staging
    spec:
      containers:
      - name: app
        image: nginx:latest
---
# Production Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        environment: prod
    spec:
      containers:
      - name: app
        image: nginx:latest
```

Apply and verify:

```bash
# Create all environments
kubectl apply -f multi-env-setup.yaml

# View resources in each environment
kubectl get all -n development
kubectl get all -n staging
kubectl get all -n production

# Compare replica counts
kubectl get deployments -A | grep myapp
```

## Verification

Check all namespaces and their resources:

```bash
# List all namespaces
kubectl get ns

# Count pods per namespace
kubectl get pods -A --no-headers | awk '{print $1}' | sort | uniq -c
```

## Cleanup

```bash
# Delete custom namespaces (this deletes all resources within them)
kubectl delete namespace dev
kubectl delete namespace staging
kubectl delete namespace production
kubectl delete namespace development

# Verify deletion
kubectl get ns
```

⚠️ **Warning:** Deleting a namespace deletes ALL resources within it!

## Key Takeaways

- Namespaces provide logical isolation of resources
- Use namespaces to organize by environment, team, or project
- Resources in different namespaces can have the same name
- Cross-namespace communication uses full DNS names
- ResourceQuotas limit resource consumption per namespace
- LimitRanges set default resource limits for containers
- Deleting a namespace deletes all resources within it
- Use `kubectl config set-context` to change default namespace

## Common Naming Conventions

- **Environment-based**: dev, staging, production
- **Team-based**: team-frontend, team-backend, team-data
- **Project-based**: project-alpha, project-beta
- **Customer-based**: customer-a, customer-b (multi-tenancy)

## When to Use Namespaces

✅ **Use Namespaces for:**
- Different environments (dev/staging/prod)
- Different teams or projects
- Separating customers (multi-tenancy)
- Resource quota enforcement
- Access control boundaries

❌ **Don't Use Namespaces for:**
- Version separation (use labels instead)
- Minor variations (use labels/annotations)
- Single small projects (overhead not worth it)

## Resource Scope

**Namespaced Resources:**
- Pods, Deployments, Services
- ConfigMaps, Secrets
- PersistentVolumeClaims

**Cluster-wide Resources:**
- Nodes
- PersistentVolumes
- StorageClasses
- Namespaces themselves

## Common Issues

**Resource not found:**
- Check if you're in the correct namespace
- Use `-n <namespace>` or `--all-namespaces`

**Cannot create resource (quota exceeded):**
- Check ResourceQuota: `kubectl describe resourcequota -n <namespace>`
- Request less resources or increase quota

**Service cannot be accessed:**
- Check if Service is in the same namespace
- Use full DNS name for cross-namespace access

## Challenge Exercises

1. Create three namespaces (dev, staging, prod) with different resource quotas. Deploy the same application to all three.
2. Create a frontend service in one namespace that communicates with a backend service in another namespace.
3. Set up a namespace with LimitRange and try to create a Pod that violates the limits.

## Next Steps

Proceed to [Lab 08 - Labels and Selectors](../lab-08/README.md) to learn how to organize and query resources effectively.
