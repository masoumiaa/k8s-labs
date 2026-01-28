# Lab 08 - Labels and Selectors

## Learning Objectives

By the end of this lab, you will:
- Understand the purpose of labels and annotations
- Add labels to resources
- Use label selectors to query resources
- Understand equality-based and set-based selectors
- Use labels for organizing and managing resources
- Understand the difference between labels and annotations

## What are Labels?

**Labels** are key-value pairs attached to Kubernetes objects (Pods, Services, Deployments, etc.). They are used to:
- **Organize** resources
- **Select** subsets of objects
- **Group** related resources
- Enable **loose coupling** between resources

**Annotations** are similar but used for non-identifying metadata (not for selection).

## Prerequisites

- Completed Lab 07 (Namespaces)
- Kubernetes cluster running

## Exercises

### Exercise 1: View Existing Labels

```bash
# View labels on pods
kubectl get pods --show-labels

# View labels on all resources
kubectl get all --show-labels

# View specific label columns
kubectl get pods -L app,environment
```

### Exercise 2: Create Resources with Labels

Create a file named `labeled-pods.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  labels:
    app: frontend
    environment: dev
    tier: frontend
    version: v1
spec:
  containers:
  - name: nginx
    image: nginx:latest
---
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
  labels:
    app: backend
    environment: dev
    tier: backend
    version: v1
spec:
  containers:
  - name: nginx
    image: nginx:latest
---
apiVersion: v1
kind: Pod
metadata:
  name: database-pod
  labels:
    app: database
    environment: prod
    tier: database
    version: v2
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

Apply and view:

```bash
# Create the pods
kubectl apply -f labeled-pods.yaml

# View all labels
kubectl get pods --show-labels

# View specific label columns
kubectl get pods -L app,environment,tier,version
```

### Exercise 3: Add Labels to Running Resources

```bash
# Add a label to a pod
kubectl label pod frontend-pod owner=john

# Add multiple labels
kubectl label pod backend-pod owner=jane team=backend-team

# View the updated labels
kubectl get pods --show-labels
```

### Exercise 4: Modify Existing Labels

```bash
# Try to change an existing label (will fail)
kubectl label pod frontend-pod environment=staging

# Use --overwrite flag to change it
kubectl label pod frontend-pod environment=staging --overwrite

# Verify the change
kubectl get pod frontend-pod --show-labels
```

### Exercise 5: Remove Labels

```bash
# Remove a label (note the minus sign)
kubectl label pod frontend-pod owner-

# Verify the label is removed
kubectl get pod frontend-pod --show-labels
```

### Exercise 6: Equality-Based Selectors

Query resources using equality-based selectors:

```bash
# Select pods with app=frontend
kubectl get pods -l app=frontend

# Select pods with environment=dev
kubectl get pods -l environment=dev

# Select pods where environment is NOT prod
kubectl get pods -l environment!=prod

# Multiple conditions (AND)
kubectl get pods -l app=backend,environment=dev
```

### Exercise 7: Set-Based Selectors

Use more advanced selection criteria:

```bash
# Select pods where environment is dev OR staging
kubectl get pods -l 'environment in (dev,staging)'

# Select pods where tier is NOT database
kubectl get pods -l 'tier notin (database)'

# Select pods that have the version label (any value)
kubectl get pods -l version

# Select pods that don't have the team label
kubectl get pods -l '!team'
```

### Exercise 8: Labels in Deployments and Services

Create a file named `app-with-labels.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
  labels:
    app: web
    component: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
      component: frontend
  template:
    metadata:
      labels:
        app: web
        component: frontend
        version: v1.0
    spec:
      containers:
      - name: nginx
        image: nginx:latest
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
  labels:
    app: web
spec:
  selector:
    app: web
    component: frontend
  ports:
  - port: 80
    targetPort: 80
```

Apply and explore:

```bash
# Create resources
kubectl apply -f app-with-labels.yaml

# View deployment with labels
kubectl get deployment web-deployment --show-labels

# View pods created by deployment
kubectl get pods -l app=web

# View service endpoints (selected by labels)
kubectl get endpoints web-service

# Describe service to see selector
kubectl describe service web-service | grep Selector
```

### Exercise 9: Update Deployment with Label Selector

Create a file named `updated-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: versioned-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        version: v1
    spec:
      containers:
      - name: app
        image: nginx:1.19
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  ports:
  - port: 80
```

Apply and test:

```bash
# Create resources
kubectl apply -f updated-deployment.yaml

# View pods with version label
kubectl get pods -l app=myapp -L version

# Update deployment to v2
kubectl set image deployment/versioned-app app=nginx:1.20
kubectl label pods -l app=myapp version=v2 --overwrite

# Service continues to route to all pods with app=myapp
kubectl get endpoints myapp-service
```

### Exercise 10: Complex Label Queries

Create more pods for testing:

```bash
# Create pods with various labels
kubectl run prod-web-1 --image=nginx --labels="app=web,env=prod,tier=frontend"
kubectl run prod-web-2 --image=nginx --labels="app=web,env=prod,tier=frontend"
kubectl run dev-web-1 --image=nginx --labels="app=web,env=dev,tier=frontend"
kubectl run prod-api-1 --image=nginx --labels="app=api,env=prod,tier=backend"
kubectl run dev-api-1 --image=nginx --labels="app=api,env=dev,tier=backend"

# Complex queries
# All production resources
kubectl get pods -l env=prod

# All frontend tier resources
kubectl get pods -l tier=frontend

# Production frontend resources
kubectl get pods -l env=prod,tier=frontend

# Web or API apps
kubectl get pods -l 'app in (web,api)'

# Production resources that are NOT backend
kubectl get pods -l env=prod,'tier notin (backend)'
```

### Exercise 11: Labels for Node Selection

Label nodes and schedule pods on specific nodes:

```bash
# View node labels
kubectl get nodes --show-labels

# Add a custom label to a node
kubectl label nodes <your-node-name> disktype=ssd

# View the updated label
kubectl get nodes -L disktype
```

Create a file named `node-selector-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ssd-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
  nodeSelector:
    disktype: ssd
```

Apply:

```bash
kubectl apply -f node-selector-pod.yaml
kubectl get pod ssd-pod -o wide
# Pod will be scheduled on the node with disktype=ssd label
```

### Exercise 12: Recommended Labels

Kubernetes recommends standard labels for better organization:

Create a file named `recommended-labels.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  labels:
    app.kubernetes.io/name: myapp
    app.kubernetes.io/instance: myapp-prod
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/component: frontend
    app.kubernetes.io/part-of: ecommerce
    app.kubernetes.io/managed-by: kubectl
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: myapp
      app.kubernetes.io/instance: myapp-prod
  template:
    metadata:
      labels:
        app.kubernetes.io/name: myapp
        app.kubernetes.io/instance: myapp-prod
        app.kubernetes.io/version: "1.0.0"
        app.kubernetes.io/component: frontend
        app.kubernetes.io/part-of: ecommerce
    spec:
      containers:
      - name: app
        image: nginx:latest
```

Apply and view:

```bash
kubectl apply -f recommended-labels.yaml
kubectl get deployment myapp --show-labels
```

### Exercise 13: Annotations

Annotations store non-identifying metadata:

Create a file named `annotated-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: annotated-pod
  labels:
    app: myapp
  annotations:
    description: "This is a test pod for annotations"
    owner: "john.doe@example.com"
    jira-ticket: "PROJ-1234"
    last-updated: "2026-01-28"
    build-version: "1.0.0-build.123"
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

Apply and view:

```bash
# Create the pod
kubectl apply -f annotated-pod.yaml

# View annotations
kubectl describe pod annotated-pod | grep -A 10 Annotations

# Add annotation to running pod
kubectl annotate pod annotated-pod approved-by="jane.doe@example.com"

# Verify
kubectl describe pod annotated-pod | grep -A 10 Annotations
```

### Exercise 14: Delete Resources Using Labels

```bash
# Delete all pods with env=dev label
kubectl delete pods -l env=dev

# Delete all pods with app=web label
kubectl delete pods -l app=web

# Delete multiple resources by label
kubectl delete pods,services -l app=myapp

# Verify deletion
kubectl get pods --show-labels
```

## Verification

Check all labeled resources:

```bash
# List all pods with labels
kubectl get pods --show-labels

# List all resources with specific label
kubectl get all -l app=myapp
```

## Cleanup

```bash
# Delete all resources created in this lab
kubectl delete -f labeled-pods.yaml
kubectl delete -f app-with-labels.yaml
kubectl delete -f updated-deployment.yaml
kubectl delete -f node-selector-pod.yaml
kubectl delete -f recommended-labels.yaml
kubectl delete -f annotated-pod.yaml

# Delete pods created with kubectl run
kubectl delete pod prod-web-1 prod-web-2 dev-web-1 prod-api-1 dev-api-1

# Remove node label
kubectl label nodes <your-node-name> disktype-

# Verify cleanup
kubectl get all
```

## Key Takeaways

- Labels are key-value pairs for identifying and selecting resources
- Use equality-based selectors for simple queries (=, !=)
- Use set-based selectors for complex queries (in, notin, exists)
- Services and ReplicaSets use labels to select Pods
- Labels enable loose coupling between components
- Annotations store non-identifying metadata
- Follow recommended label conventions for better organization
- Node labels enable pod placement control

## Recommended Label Keys

Kubernetes recommends these standard labels:

| Label | Purpose | Example |
|-------|---------|---------|
| app.kubernetes.io/name | Application name | mysql |
| app.kubernetes.io/instance | Unique instance | mysql-prod |
| app.kubernetes.io/version | Version | 5.7.21 |
| app.kubernetes.io/component | Component role | database |
| app.kubernetes.io/part-of | Application group | wordpress |
| app.kubernetes.io/managed-by | Tool managing resource | helm |

## Labels vs Annotations

| Feature | Labels | Annotations |
|---------|--------|-------------|
| Purpose | Identify and select | Store metadata |
| Selection | Yes | No |
| Size limit | 63 chars (value) | 256 KB (total) |
| Use case | Grouping, routing | Documentation, config |

## Label Naming Conventions

✅ **Good practices:**
- Use lowercase
- Use hyphens, not underscores
- Use namespaced format: `domain.com/key`
- Be descriptive but concise

❌ **Avoid:**
- Special characters (except `-`, `_`, `.`)
- Very long labels (>63 chars)
- Spaces
- Inconsistent naming

## Common Issues

**Selector doesn't match Pods:**
- Check labels on Pods: `kubectl get pods --show-labels`
- Verify selector syntax in Service/Deployment

**Cannot modify label:**
- Use `--overwrite` flag to change existing labels

**Resource not found with selector:**
- Labels are case-sensitive
- Check for typos

## Challenge Exercises

1. Create a multi-tier application (frontend, backend, database) with appropriate labels. Create Services that select each tier.
2. Create 10 pods with different combinations of environment (dev/staging/prod) and tier (frontend/backend/database) labels. Write queries to find specific combinations.
3. Implement a blue-green deployment using version labels and Service selectors.

## Next Steps

Proceed to [Lab 09 - Health Checks](../lab-09/README.md) to learn how to implement liveness and readiness probes.
