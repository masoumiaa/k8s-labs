# Lab 01 - Introduction to Pods

## Learning Objectives

By the end of this lab, you will:
- Understand what a Pod is and why it's important
- Create Pods using kubectl commands
- Create Pods using YAML manifests
- Inspect and interact with running Pods
- View Pod logs
- Delete Pods

## What is a Pod?

A **Pod** is the smallest deployable unit in Kubernetes. It represents a single instance of a running process in your cluster. A Pod can contain one or more containers that share:
- Network namespace (same IP address)
- Storage volumes
- Configuration

## Prerequisites

- Kubernetes cluster running (verify with `kubectl cluster-info`)
- kubectl configured and working

## Exercises

### Exercise 1: Create a Pod Using kubectl run

The simplest way to create a Pod is using the `kubectl run` command:

```bash
# Create a Pod running nginx
kubectl run nginx-pod --image=nginx:latest

# Check if the Pod is running
kubectl get pods

# Get more details about the Pod
kubectl get pods -o wide
```

**Expected Output:**
You should see your Pod with STATUS "Running" after a few seconds.

### Exercise 2: Inspect the Pod

```bash
# Get detailed information about the Pod
kubectl describe pod nginx-pod

# Check the Pod's logs
kubectl logs nginx-pod

# Get Pod information in YAML format
kubectl get pod nginx-pod -o yaml
```

**What to observe:**
- Pod's IP address
- Node where it's running
- Container image
- Events showing the Pod creation process

### Exercise 3: Execute Commands in the Pod

```bash
# Execute a command in the running Pod
kubectl exec nginx-pod -- nginx -v

# Get an interactive shell inside the Pod
kubectl exec -it nginx-pod -- /bin/bash

# Once inside, try:
# - ls /
# - cat /etc/nginx/nginx.conf
# - exit (to leave the Pod)
```

### Exercise 4: Create a Pod Using YAML

Create a file named `simple-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-pod
  labels:
    app: hello
    environment: dev
spec:
  containers:
  - name: hello-container
    image: busybox:latest
    command: ['sh', '-c', 'echo "Hello from Kubernetes!" && sleep 3600']
```

Apply the YAML file:

```bash
# Create the Pod from YAML
kubectl apply -f simple-pod.yaml

# Verify it's running
kubectl get pods

# Check the logs
kubectl logs hello-pod
```

### Exercise 5: Create a Multi-Container Pod

Create a file named `multi-container-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
  - name: sidecar-container
    image: busybox:latest
    command: ['sh', '-c', 'while true; do echo "Sidecar running..."; sleep 10; done']
```

Apply and inspect:

```bash
# Create the Pod
kubectl apply -f multi-container-pod.yaml

# Check both containers are running
kubectl get pod multi-container-pod

# View logs from specific container
kubectl logs multi-container-pod -c nginx-container
kubectl logs multi-container-pod -c sidecar-container

# Execute command in specific container
kubectl exec multi-container-pod -c sidecar-container -- echo "Hello from sidecar"
```

### Exercise 6: Port Forwarding

Access the nginx Pod locally:

```bash
# Forward local port 8080 to Pod port 80
kubectl port-forward nginx-pod 8080:80

# Open browser to http://localhost:8080
# Or use curl: curl http://localhost:8080

# Press Ctrl+C to stop port forwarding
```

## Verification

Check that all your Pods are running:

```bash
kubectl get pods
```

You should see:
- nginx-pod (Running)
- hello-pod (Running)
- multi-container-pod (Running with 2/2 containers)

## Cleanup

Delete all Pods created in this lab:

```bash
kubectl delete pod nginx-pod
kubectl delete pod hello-pod
kubectl delete pod multi-container-pod

# Or delete using YAML files
kubectl delete -f simple-pod.yaml
kubectl delete -f multi-container-pod.yaml

# Verify all Pods are deleted
kubectl get pods
```

## Key Takeaways

- Pods are the smallest deployable units in Kubernetes
- Pods can contain one or more containers
- Containers in a Pod share the same network namespace
- You can create Pods imperatively with `kubectl run` or declaratively with YAML
- Use `kubectl logs` to view container output
- Use `kubectl exec` to run commands inside Pods

## Common Issues

**Pod stuck in "Pending" state:**
- Check if your cluster has available resources: `kubectl describe pod <pod-name>`
- Look at the Events section for errors

**Pod in "ImagePullBackOff" state:**
- Verify the image name is correct
- Check if the image exists in the registry

**Cannot access Pod:**
- Ensure the Pod is in "Running" state
- Check Pod logs for errors: `kubectl logs <pod-name>`

## Next Steps

Proceed to [Lab 02 - ReplicaSets](../lab-02/README.md) to learn how to ensure high availability of your applications.
