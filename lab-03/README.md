# Lab 03 - Deployments

## Learning Objectives

By the end of this lab, you will:
- Understand what Deployments are and why they're important
- Create and manage Deployments
- Perform rolling updates
- Rollback to previous versions
- Scale Deployments
- Understand the relationship between Deployments, ReplicaSets, and Pods

## What is a Deployment?

A **Deployment** is a higher-level abstraction that manages ReplicaSets and provides declarative updates to applications. Key features:
- **Rolling Updates**: Update applications with zero downtime
- **Rollback**: Easily revert to previous versions
- **Versioning**: Maintains revision history
- **Self-Healing**: Inherits ReplicaSet capabilities
- **Declarative Management**: Define desired state, Kubernetes handles the rest

## Prerequisites

- Completed Lab 02 (ReplicaSets)
- Kubernetes cluster running

## Exercises

### Exercise 1: Create Your First Deployment

Create a file named `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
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
        image: nginx:1.19
        ports:
        - containerPort: 80
```

Apply and inspect:

```bash
# Create the Deployment
kubectl apply -f nginx-deployment.yaml

# View the Deployment
kubectl get deployments
# or use short form
kubectl get deploy

# View the ReplicaSet created by the Deployment
kubectl get rs

# View the Pods
kubectl get pods

# Get detailed information
kubectl describe deployment nginx-deployment
```

**What to observe:**
- The Deployment created a ReplicaSet
- The ReplicaSet created 3 Pods
- All resources are linked together

### Exercise 2: Understanding the Hierarchy

Visualize the relationship:

```bash
# See all resources together
kubectl get all

# Check the ownership chain
kubectl get deployment nginx-deployment -o yaml | grep -A 5 "uid:"
kubectl get rs -o wide
kubectl describe pod <one-pod-name>
```

**Hierarchy:**
```
Deployment → ReplicaSet → Pods
```

### Exercise 3: Scaling a Deployment

Scale the Deployment using multiple methods:

**Method 1: kubectl scale**

```bash
# Scale to 5 replicas
kubectl scale deployment nginx-deployment --replicas=5

# Verify
kubectl get deployment
kubectl get pods
```

**Method 2: Edit the YAML**

```bash
# Edit directly
kubectl edit deployment nginx-deployment

# Change 'replicas: 5' to 'replicas: 4' and save
# Verify
kubectl get deployment
```

**Method 3: Update the file and apply**

Edit `nginx-deployment.yaml`, change replicas to 6, then:

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployment
```

### Exercise 4: Performing a Rolling Update

Update the nginx version from 1.19 to 1.20:

```bash
# Update the image
kubectl set image deployment/nginx-deployment nginx=nginx:1.20

# Watch the rollout status
kubectl rollout status deployment/nginx-deployment

# Check the ReplicaSets
kubectl get rs

# Check Pods during the update
kubectl get pods
```

**What to observe:**
- A new ReplicaSet was created for nginx:1.20
- Pods are gradually replaced (rolling update)
- The old ReplicaSet still exists but with 0 Pods
- No downtime during the update

**Alternative method using YAML:**

Edit `nginx-deployment.yaml` and change `image: nginx:1.19` to `image: nginx:1.21`, then:

```bash
# Apply the update
kubectl apply -f nginx-deployment.yaml

# Watch the rollout
kubectl rollout status deployment/nginx-deployment
```

### Exercise 5: Viewing Rollout History

```bash
# View rollout history
kubectl rollout history deployment/nginx-deployment

# View details of a specific revision
kubectl rollout history deployment/nginx-deployment --revision=2

# Check current ReplicaSets and their images
kubectl get rs -o wide
```

### Exercise 6: Rolling Back a Deployment

Rollback to the previous version:

```bash
# Undo the last rollout
kubectl rollout undo deployment/nginx-deployment

# Watch the rollback
kubectl rollout status deployment/nginx-deployment

# Verify the image version
kubectl describe deployment nginx-deployment | grep Image

# Check ReplicaSets
kubectl get rs
```

**Rollback to a specific revision:**

```bash
# Rollback to revision 1
kubectl rollout undo deployment/nginx-deployment --to-revision=1

# Verify
kubectl rollout history deployment/nginx-deployment
```

### Exercise 7: Pausing and Resuming Rollouts

Useful when making multiple changes:

```bash
# Pause the deployment
kubectl rollout pause deployment/nginx-deployment

# Make multiple changes
kubectl set image deployment/nginx-deployment nginx=nginx:1.22
kubectl set resources deployment/nginx-deployment -c=nginx --limits=cpu=200m,memory=512Mi

# Verify changes haven't rolled out yet
kubectl get rs

# Resume the rollout
kubectl rollout resume deployment/nginx-deployment

# Watch the rollout
kubectl rollout status deployment/nginx-deployment
```

### Exercise 8: Deployment with Update Strategy

Create a file named `webapp-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Maximum number of Pods above desired during update
      maxUnavailable: 1  # Maximum number of Pods unavailable during update
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: httpd:2.4
        ports:
        - containerPort: 80
```

Apply and test:

```bash
# Create the Deployment
kubectl apply -f webapp-deployment.yaml

# Update the image and watch closely
kubectl set image deployment/webapp-deployment webapp=httpd:2.4.52

# In another terminal, watch Pods
kubectl get pods -w
```

### Exercise 9: Recreate Strategy

Create a file named `recreate-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: recreate-deployment
spec:
  replicas: 3
  strategy:
    type: Recreate  # Kills all old Pods before creating new ones
  selector:
    matchLabels:
      app: recreate-app
  template:
    metadata:
      labels:
        app: recreate-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
```

Apply and test:

```bash
# Create the Deployment
kubectl apply -f recreate-deployment.yaml

# Update the image
kubectl set image deployment/recreate-deployment nginx=nginx:1.20

# Watch what happens
kubectl get pods -w
```

**Difference from RollingUpdate:**
- All Pods are terminated first
- Then new Pods are created
- There will be downtime

## Verification

Check all Deployments:

```bash
# List all Deployments
kubectl get deployments

# Check that all are running and up-to-date
kubectl get deploy -o wide
```

## Cleanup

Delete all resources:

```bash
# Delete Deployments
kubectl delete deployment nginx-deployment
kubectl delete deployment webapp-deployment
kubectl delete deployment recreate-deployment

# Or use files
kubectl delete -f nginx-deployment.yaml
kubectl delete -f webapp-deployment.yaml
kubectl delete -f recreate-deployment.yaml

# Verify cleanup (should show no resources)
kubectl get deployments
kubectl get rs
kubectl get pods
```

## Key Takeaways

- Deployments are the standard way to run applications in Kubernetes
- Deployments manage ReplicaSets, which manage Pods
- Rolling updates enable zero-downtime deployments
- Rollback capability provides safety for updates
- Two update strategies: RollingUpdate (default) and Recreate
- Deployment history allows rollback to any previous revision
- Always use Deployments instead of creating ReplicaSets directly

## Deployment Strategies Comparison

| Strategy | Downtime | Resource Usage | Use Case |
|----------|----------|----------------|----------|
| RollingUpdate | None | Higher (old + new Pods) | Most applications |
| Recreate | Yes | Lower (only new Pods) | Cannot run old and new together |

## Common Issues

**Update stuck or slow:**
```bash
# Check rollout status
kubectl rollout status deployment/<name>

# Check for errors
kubectl describe deployment <name>
```

**Want to change rollout speed:**
- Adjust `maxSurge` and `maxUnavailable` in the strategy

**Rollback not working:**
- Check revision history: `kubectl rollout history deployment/<name>`
- Ensure revisions exist

## Challenge Exercises

1. Create a Deployment with 10 replicas, then update the image while watching Pods. Count how many Pods are running at the peak.
2. Create a Deployment, make 5 different updates, then rollback to revision 2.
3. Configure a Deployment with `maxUnavailable: 0` and `maxSurge: 1`. Update it and observe the behavior.

## Next Steps

Proceed to [Lab 04 - Services](../lab-04/README.md) to learn how to expose your Deployments and enable network access.
