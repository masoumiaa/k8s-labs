# Lab 10 - Troubleshooting Basics

## Learning Objectives

By the end of this lab, you will:
- Debug common Pod issues
- Inspect logs effectively
- Use kubectl debugging commands
- Troubleshoot networking issues
- Debug configuration problems
- Understand common error states
- Use troubleshooting workflows

## Prerequisites

- Completed Lab 09 (Health Checks)
- Kubernetes cluster running
- Basic understanding of all previous labs

## Common Pod States

- **Pending**: Pod accepted but not scheduled
- **ContainerCreating**: Pod scheduled, containers being created
- **Running**: Pod bound to node and running
- **Succeeded**: All containers terminated successfully
- **Failed**: All containers terminated, at least one failed
- **CrashLoopBackOff**: Container repeatedly crashing
- **ImagePullBackOff**: Cannot pull container image
- **Unknown**: Pod state cannot be determined

## Exercises

### Exercise 1: Debugging a Pending Pod

Create a file named `pending-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pending-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    resources:
      requests:
        memory: "100Gi"  # Impossible to fulfill
        cpu: "100"
```

Apply and debug:

```bash
# Create the pod
kubectl apply -f pending-pod.yaml

# Check status (will be Pending)
kubectl get pod pending-pod

# Debug: Describe the pod
kubectl describe pod pending-pod

# Look at the Events section
# You'll see: "Insufficient memory" or "Insufficient cpu"

# Fix: Edit the pod
kubectl delete pod pending-pod
# Edit the YAML file to use reasonable resources (e.g., 128Mi, 100m)
```

### Exercise 2: ImagePullBackOff Error

Create a file named `imagepull-error.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: imagepull-pod
spec:
  containers:
  - name: app
    image: nonexistent-image:latest
```

Apply and debug:

```bash
# Create the pod
kubectl apply -f imagepull-error.yaml

# Check status
kubectl get pod imagepull-pod

# Debug
kubectl describe pod imagepull-pod

# Look for:
# - "Failed to pull image"
# - "ErrImagePull" or "ImagePullBackOff"

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp | grep imagepull-pod

# Fix: Use correct image
kubectl delete pod imagepull-pod
# Edit YAML to use valid image like nginx:latest
```

### Exercise 3: CrashLoopBackOff

Create a file named `crashloop-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'exit 1']  # Immediately exits with error
```

Apply and debug:

```bash
# Create the pod
kubectl apply -f crashloop-pod.yaml

# Wait and check status
kubectl get pod crashloop-pod -w

# Status will cycle: Running -> Error -> CrashLoopBackOff

# Debug
kubectl describe pod crashloop-pod

# Check logs (even for crashed containers)
kubectl logs crashloop-pod

# Check previous container logs
kubectl logs crashloop-pod --previous

# Fix: Correct the command
kubectl delete pod crashloop-pod
# Edit YAML: command: ['sh', '-c', 'sleep 3600']
```

### Exercise 4: Inspecting Logs

Create a deployment with multiple pods:

```bash
# Create deployment
kubectl create deployment log-app --image=nginx:latest --replicas=3

# View logs from one pod
kubectl logs deployment/log-app

# View logs from specific pod
POD_NAME=$(kubectl get pods -l app=log-app -o jsonpath='{.items[0].metadata.name}')
kubectl logs $POD_NAME

# Follow logs (like tail -f)
kubectl logs $POD_NAME -f

# View last 20 lines
kubectl logs $POD_NAME --tail=20

# View logs since 1 hour ago
kubectl logs $POD_NAME --since=1h

# View logs from all pods with label
kubectl logs -l app=log-app --all-containers=true

# Delete deployment
kubectl delete deployment log-app
```

### Exercise 5: Multi-Container Pod Logs

Create a file named `multi-container-log.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: container1
    image: busybox
    command: ['sh', '-c', 'while true; do echo "Container 1: $(date)"; sleep 5; done']
  - name: container2
    image: busybox
    command: ['sh', '-c', 'while true; do echo "Container 2: $(date)"; sleep 5; done']
```

Apply and debug:

```bash
# Create the pod
kubectl apply -f multi-container-log.yaml

# View logs from specific container
kubectl logs multi-container-pod -c container1
kubectl logs multi-container-pod -c container2

# View logs from all containers
kubectl logs multi-container-pod --all-containers=true

# Follow logs from specific container
kubectl logs multi-container-pod -c container1 -f
```

### Exercise 6: Exec into Pod for Debugging

```bash
# Create a test pod
kubectl run debug-pod --image=nginx:latest

# Execute a single command
kubectl exec debug-pod -- ls /etc/nginx

# Get interactive shell
kubectl exec -it debug-pod -- /bin/bash

# Inside the shell:
# - ps aux              # View processes
# - netstat -tulpn      # View network connections
# - cat /etc/nginx/nginx.conf
# - curl localhost
# - exit

# For pods without shell, use busybox
kubectl run busybox --image=busybox --rm -it --restart=Never -- sh

# Delete debug pod
kubectl delete pod debug-pod
```

### Exercise 7: Networking Issues

Create a file named `network-debug.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

Apply and debug:

```bash
# Create resources
kubectl apply -f network-debug.yaml

# Check service
kubectl get svc web-service

# Check endpoints (should show pod IPs)
kubectl get endpoints web-service

# If no endpoints:
# 1. Check if pods are running
kubectl get pods -l app=web

# 2. Check if selector matches
kubectl get pods -l app=web --show-labels

# 3. Check if pods are ready
kubectl describe pods -l app=web | grep Ready

# Test connectivity from another pod
kubectl run test --image=busybox --rm -it --restart=Never -- wget -qO- http://web-service

# If connection fails:
# - Check service selector
# - Check pod labels
# - Check pod readiness
# - Check network policies (if any)

# Clean up
kubectl delete -f network-debug.yaml
```

### Exercise 8: Configuration Issues

Create a file named `config-error.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-error-pod
spec:
  containers:
  - name: app
    image: nginx:latest
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: nonexistent-secret  # This secret doesn't exist
          key: password
```

Apply and debug:

```bash
# Create the pod (will fail)
kubectl apply -f config-error.yaml

# Check status
kubectl get pod config-error-pod

# Debug
kubectl describe pod config-error-pod

# Look for error:
# "Secret 'nonexistent-secret' not found"

# Fix: Create the secret first
kubectl create secret generic nonexistent-secret --from-literal=password=secret123

# Delete and recreate pod
kubectl delete pod config-error-pod
kubectl apply -f config-error.yaml

# Verify it works
kubectl get pod config-error-pod

# Clean up
kubectl delete pod config-error-pod
kubectl delete secret nonexistent-secret
```

### Exercise 9: Resource Constraints

Create a file named `resource-limits.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-pod
spec:
  containers:
  - name: stress
    image: polinux/stress
    command: ['stress']
    args: ['--vm', '1', '--vm-bytes', '150M']
    resources:
      requests:
        memory: "100Mi"
      limits:
        memory: "100Mi"  # Will be OOMKilled
```

Apply and debug:

```bash
# Create the pod
kubectl apply -f resource-limits.yaml

# Watch it get OOMKilled
kubectl get pod resource-pod -w

# Check events
kubectl describe pod resource-pod | grep -A 5 "State:"

# Look for: "OOMKilled"

# Fix: Increase memory limit
kubectl delete pod resource-pod
# Edit YAML: limits.memory: "200Mi"
```

### Exercise 10: Using kubectl debug (Ephemeral Containers)

Modern debugging technique:

```bash
# Create a minimal pod
kubectl run minimal-pod --image=nginx:alpine

# Debug with ephemeral container (requires Kubernetes 1.23+)
kubectl debug minimal-pod -it --image=busybox --target=minimal-pod

# Or create a copy with debugging tools
kubectl debug minimal-pod -it --image=busybox --share-processes --copy-to=debug-copy

# Clean up
kubectl delete pod minimal-pod
kubectl delete pod debug-copy 2>/dev/null || true
```

### Exercise 11: Troubleshooting Workflow

Create a comprehensive troubleshooting example:

```bash
# 1. Check pod status
kubectl get pods

# 2. Describe the problematic pod
kubectl describe pod <pod-name>

# 3. Check logs
kubectl logs <pod-name>

# 4. Check previous logs if crashed
kubectl logs <pod-name> --previous

# 5. Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# 6. Check related resources
kubectl get all
kubectl get configmap
kubectl get secret

# 7. Exec into pod if running
kubectl exec -it <pod-name> -- /bin/sh

# 8. Check network connectivity
kubectl run test --image=busybox --rm -it --restart=Never -- ping <pod-ip>

# 9. Check resource usage
kubectl top pods  # Requires metrics-server

# 10. Check node status
kubectl get nodes
kubectl describe node <node-name>
```

### Exercise 12: Common Debugging Commands Reference

Create a quick reference:

```bash
# === Pod Information ===
kubectl get pods -o wide                          # Basic info with node and IP
kubectl describe pod <pod-name>                   # Detailed information
kubectl get pod <pod-name> -o yaml               # Full manifest

# === Logs ===
kubectl logs <pod-name>                          # Current logs
kubectl logs <pod-name> -f                       # Follow logs
kubectl logs <pod-name> --previous               # Previous container logs
kubectl logs <pod-name> -c <container-name>     # Multi-container pod
kubectl logs -l app=myapp --all-containers      # All pods with label

# === Execution ===
kubectl exec <pod-name> -- <command>            # Execute command
kubectl exec -it <pod-name> -- /bin/sh          # Interactive shell

# === Events ===
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get events --field-selector involvedObject.name=<pod-name>

# === Resource Usage ===
kubectl top pods                                 # CPU/Memory usage
kubectl top nodes                                # Node usage

# === Debugging ===
kubectl describe pod <pod-name>                  # Most important command
kubectl get pod <pod-name> -o yaml              # Full configuration
kubectl get endpoints <service-name>            # Check service endpoints
kubectl run test --image=busybox --rm -it --restart=Never -- <command>
```

### Exercise 13: Practice Scenarios

Create intentional errors to practice:

```bash
# Scenario 1: Wrong port
kubectl create deployment wrong-port --image=nginx:latest
kubectl expose deployment wrong-port --port=8080 --target-port=9999
# Test: kubectl run test --image=busybox --rm -it --restart=Never -- wget -qO- http://wrong-port:8080
# Debug: Check port configuration

# Scenario 2: Wrong selector
kubectl create deployment wrong-label --image=nginx:latest
kubectl create service clusterip wrong-svc --tcp=80:80
# The service has no pods because selector doesn't match
# Debug: kubectl get endpoints wrong-svc

# Clean up
kubectl delete deployment wrong-port wrong-label
kubectl delete service wrong-port wrong-svc
```

## Troubleshooting Checklist

Use this checklist when debugging:

**Pod Won't Start:**
- [ ] Check pod status: `kubectl get pod <name>`
- [ ] Describe pod: `kubectl describe pod <name>`
- [ ] Check Events section for errors
- [ ] Verify image name is correct
- [ ] Check resource requests are reasonable
- [ ] Verify ConfigMaps/Secrets exist
- [ ] Check node has available resources

**Pod Crashes/Restarts:**
- [ ] Check logs: `kubectl logs <name>`
- [ ] Check previous logs: `kubectl logs <name> --previous`
- [ ] Verify liveness probe configuration
- [ ] Check resource limits
- [ ] Look for OOMKilled in events

**Cannot Connect to Service:**
- [ ] Check service exists: `kubectl get svc`
- [ ] Check endpoints: `kubectl get endpoints <svc-name>`
- [ ] Verify selector matches pod labels
- [ ] Check pods are ready
- [ ] Test from within cluster
- [ ] Check network policies

## Common Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| ImagePullBackOff | Cannot pull image | Check image name and registry access |
| CrashLoopBackOff | Container keeps crashing | Check logs and application code |
| Pending | Pod not scheduled | Check resource availability and node selectors |
| OOMKilled | Out of memory | Increase memory limits |
| CreateContainerConfigError | ConfigMap/Secret missing | Create required resources |
| ErrImageNeverPull | Image pull policy issue | Set correct imagePullPolicy |

## Useful Commands

```bash
# Quick pod overview
kubectl get pods -o wide

# Watch resources in real-time
kubectl get pods -w

# Output in JSON for parsing
kubectl get pod <name> -o json | jq '.status'

# Get pod YAML
kubectl get pod <name> -o yaml

# Dry run to validate YAML
kubectl apply -f file.yaml --dry-run=client

# Explain resource fields
kubectl explain pod.spec.containers

# Get API resources
kubectl api-resources

# Get cluster info
kubectl cluster-info
kubectl get nodes
```

## Cleanup

```bash
# Delete all test resources
kubectl delete -f pending-pod.yaml 2>/dev/null || true
kubectl delete -f imagepull-error.yaml 2>/dev/null || true
kubectl delete -f crashloop-pod.yaml 2>/dev/null || true
kubectl delete -f multi-container-log.yaml 2>/dev/null || true
kubectl delete -f network-debug.yaml 2>/dev/null || true
kubectl delete -f config-error.yaml 2>/dev/null || true
kubectl delete -f resource-limits.yaml 2>/dev/null || true

# Verify cleanup
kubectl get all
```

## Key Takeaways

- Always start with `kubectl describe pod` - it shows events and status
- Check logs with `kubectl logs` - even for crashed containers
- Use `--previous` flag to see logs from crashed containers
- `kubectl get events` shows cluster-wide events
- Test network connectivity from within the cluster
- Verify selectors match labels for Services and ReplicaSets
- Check resource requests and limits
- Use `kubectl exec` to investigate running containers
- Learn to read Events section in describe output

## Best Practices

1. **Use describe first**: `kubectl describe` shows most issues
2. **Check logs early**: Application logs reveal most problems
3. **Verify configuration**: Ensure ConfigMaps, Secrets exist
4. **Test incrementally**: Start simple, add complexity gradually
5. **Use labels effectively**: Makes debugging easier
6. **Monitor resource usage**: Prevent OOM kills
7. **Keep probes reasonable**: Avoid false positives
8. **Document solutions**: Build team knowledge base

## Additional Resources

- `kubectl cheat sheet`: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- `kubectl explain`: Built-in documentation
- `kubectl --help`: Detailed command help

## Congratulations!

You've completed all 10 Kubernetes beginner labs! You now have:
- ✅ Understanding of Pods, ReplicaSets, and Deployments
- ✅ Knowledge of Services and networking
- ✅ Experience with ConfigMaps and Secrets
- ✅ Skills in persistent storage management
- ✅ Ability to organize resources with Namespaces and Labels
- ✅ Experience implementing Health Checks
- ✅ Troubleshooting skills

## Next Steps

**Intermediate Topics to Explore:**
- **Helm**: Package manager for Kubernetes
- **Ingress**: Advanced HTTP/HTTPS routing
- **StatefulSets**: Stateful applications
- **DaemonSets**: One pod per node
- **Jobs and CronJobs**: Batch processing
- **RBAC**: Role-based access control
- **Network Policies**: Pod network security
- **Custom Resource Definitions (CRDs)**: Extend Kubernetes
- **Operators**: Automated application management
- **Service Mesh**: Istio, Linkerd

**Practice Projects:**
1. Deploy a complete microservices application
2. Set up a CI/CD pipeline to Kubernetes
3. Implement monitoring with Prometheus and Grafana
4. Create a multi-tenant cluster with namespaces and RBAC
5. Build a custom Kubernetes operator

Keep practicing and exploring! Good luck with your Kubernetes journey! 🚀
