# Lab 02 - ReplicaSets

## Learning Objectives

By the end of this lab, you will:
- Understand the purpose of ReplicaSets
- Create and manage ReplicaSets
- Scale applications using ReplicaSets
- Observe self-healing capabilities
- Understand the relationship between Pods and ReplicaSets

## What is a ReplicaSet?

A **ReplicaSet** ensures that a specified number of Pod replicas are running at any given time. It provides:
- **High Availability**: Automatically replaces Pods that fail
- **Load Distribution**: Runs multiple copies of your application
- **Self-Healing**: Maintains the desired state automatically

## Prerequisites

- Completed Lab 01 (Introduction to Pods)
- Kubernetes cluster running

## Exercises

### Exercise 1: Create a Simple ReplicaSet

Create a file named `nginx-replicaset.yaml`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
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
        image: nginx:latest
        ports:
        - containerPort: 80
```

Apply and inspect:

```bash
# Create the ReplicaSet
kubectl apply -f nginx-replicaset.yaml

# View the ReplicaSet
kubectl get replicaset
# or use the short form
kubectl get rs

# View the Pods created by the ReplicaSet
kubectl get pods

# Get detailed information
kubectl describe rs nginx-replicaset
```

**What to observe:**
- The ReplicaSet shows DESIRED: 3, CURRENT: 3, READY: 3
- Three Pods with names starting with `nginx-replicaset-`
- All Pods have the label `app=nginx`

### Exercise 2: Understanding Labels and Selectors

The ReplicaSet uses labels to identify which Pods it manages:

```bash
# Show Pod labels
kubectl get pods --show-labels

# Filter Pods by label
kubectl get pods -l app=nginx

# Describe one of the Pods
kubectl describe pod <pod-name>
```

**Key observation:** The `Controlled By` field shows that the Pod is owned by the ReplicaSet.

### Exercise 3: Self-Healing in Action

Test the self-healing capability by deleting a Pod:

```bash
# List current Pods and note their names
kubectl get pods

# Delete one of the Pods
kubectl delete pod <one-of-the-pod-names>

# Immediately check Pods again
kubectl get pods

# Watch Pods in real-time (press Ctrl+C to stop)
kubectl get pods -w
```

**What happened?**
- The ReplicaSet immediately detected that only 2 Pods were running
- It automatically created a new Pod to maintain the desired count of 3
- This is self-healing in action!

### Exercise 4: Scaling the ReplicaSet

You can scale a ReplicaSet using two methods:

**Method 1: Using kubectl scale**

```bash
# Scale up to 5 replicas
kubectl scale rs nginx-replicaset --replicas=5

# Verify the scaling
kubectl get rs
kubectl get pods

# Scale down to 2 replicas
kubectl scale rs nginx-replicaset --replicas=2

# Watch what happens to the Pods
kubectl get pods
```

**Method 2: Edit the YAML file**

Edit `nginx-replicaset.yaml` and change `replicas: 3` to `replicas: 4`, then:

```bash
# Apply the updated configuration
kubectl apply -f nginx-replicaset.yaml

# Verify the change
kubectl get rs nginx-replicaset
kubectl get pods
```

### Exercise 5: Create a ReplicaSet with Resource Limits

Create a file named `webapp-replicaset.yaml`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: webapp-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
      tier: frontend
  template:
    metadata:
      labels:
        app: webapp
        tier: frontend
    spec:
      containers:
      - name: webapp
        image: httpd:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

Apply and inspect:

```bash
# Create the ReplicaSet
kubectl apply -f webapp-replicaset.yaml

# View all ReplicaSets
kubectl get rs

# View Pods with their resource usage
kubectl top pods
# Note: If this fails, metrics-server might not be installed
```

### Exercise 6: Manually Creating a Pod with Matching Labels

What happens if you manually create a Pod with labels matching the ReplicaSet selector?

Create a file named `manual-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: manual-nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
```

Apply and observe:

```bash
# Create the manual Pod
kubectl apply -f manual-pod.yaml

# Immediately check what happens
kubectl get pods

# Check the ReplicaSet
kubectl get rs nginx-replicaset
```

**What happened?**
- The ReplicaSet already had 4 Pods running (from Exercise 4)
- When you created a 5th Pod with the same label, the ReplicaSet detected it
- The ReplicaSet immediately terminated one Pod to maintain the desired count
- This demonstrates that ReplicaSets manage Pods based on labels, not names

### Exercise 7: Viewing ReplicaSet Events

```bash
# See events related to the ReplicaSet
kubectl describe rs nginx-replicaset

# See all events in the namespace
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Verification

Check all resources created:

```bash
# List all ReplicaSets
kubectl get rs

# List all Pods
kubectl get pods

# Verify the nginx-replicaset has 4 replicas
# Verify the webapp-replicaset has 3 replicas
```

## Cleanup

Delete all resources created in this lab:

```bash
# Delete ReplicaSets (this also deletes their Pods)
kubectl delete rs nginx-replicaset
kubectl delete rs webapp-replicaset

# Or use the YAML files
kubectl delete -f nginx-replicaset.yaml
kubectl delete -f webapp-replicaset.yaml

# Delete the manual Pod if it still exists
kubectl delete -f manual-pod.yaml

# Verify cleanup
kubectl get rs
kubectl get pods
```

## Key Takeaways

- ReplicaSets maintain a desired number of Pod replicas
- ReplicaSets use label selectors to identify Pods they manage
- Self-healing: ReplicaSets automatically replace failed Pods
- Scaling is easy with `kubectl scale` or by editing the YAML
- ReplicaSets manage Pods based on labels, not Pod names
- When you delete a ReplicaSet, all its Pods are also deleted

## Important Notes

⚠️ **In practice, you rarely create ReplicaSets directly.** Instead, you use Deployments (covered in Lab 03), which manage ReplicaSets for you and provide additional features like rolling updates and rollbacks.

## Common Issues

**ReplicaSet not creating Pods:**
- Check the selector matches the Pod template labels
- Verify with: `kubectl describe rs <replicaset-name>`

**Pods stuck in Pending:**
- Cluster might not have enough resources
- Check: `kubectl describe pod <pod-name>`

**Too many Pods:**
- Check if multiple ReplicaSets have overlapping selectors
- List all ReplicaSets: `kubectl get rs`

## Challenge Exercises

1. Create a ReplicaSet with 5 replicas, then manually delete 3 Pods at once. Observe how quickly they are recreated.
2. Create a ReplicaSet with `replicas: 3`, then manually create 5 Pods with matching labels. How many Pods end up running?
3. Change the image version in a running ReplicaSet. What happens to the Pods?

## Next Steps

Proceed to [Lab 03 - Deployments](../lab-03/README.md) to learn about a better way to manage ReplicaSets with rolling updates and rollbacks.
