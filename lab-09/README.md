# Lab 09 - Health Checks

## Learning Objectives

By the end of this lab, you will:
- Understand the importance of health checks in Kubernetes
- Implement liveness probes
- Implement readiness probes
- Implement startup probes
- Configure different probe types (HTTP, TCP, exec)
- Understand probe timing and thresholds
- Observe self-healing with health checks

## What are Health Checks?

Health checks (probes) allow Kubernetes to monitor container health and take action when containers are unhealthy:

- **Liveness Probe**: Determines if a container is running. If it fails, Kubernetes restarts the container.
- **Readiness Probe**: Determines if a container is ready to accept traffic. If it fails, the Pod is removed from Service endpoints.
- **Startup Probe**: Checks if the application has started. Useful for slow-starting containers.

## Prerequisites

- Completed Lab 08 (Labels and Selectors)
- Kubernetes cluster running

## Exercises

### Exercise 1: Pod Without Health Checks

Create a baseline pod without health checks:

Create a file named `no-probes.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-probes-pod
spec:
  containers:
  - name: app
    image: nginx:latest
    ports:
    - containerPort: 80
```

Apply and observe:

```bash
# Create the pod
kubectl apply -f no-probes.yaml

# Check status
kubectl get pod no-probes-pod

# The pod will show Running even if nginx crashes internally
```

### Exercise 2: HTTP Liveness Probe

Create a file named `http-liveness.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: http-liveness-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5    # Wait before first probe
      periodSeconds: 10          # Probe every 10 seconds
      timeoutSeconds: 1          # Probe timeout
      successThreshold: 1        # Minimum consecutive successes
      failureThreshold: 3        # Restarts after 3 failures
```

Apply and test:

```bash
# Create the pod
kubectl apply -f http-liveness.yaml

# Watch the pod (it should stay healthy)
kubectl get pod http-liveness-pod -w

# Describe the pod to see probe events
kubectl describe pod http-liveness-pod | grep -A 10 Liveness

# Simulate a failure by breaking nginx
kubectl exec http-liveness-pod -- rm /usr/share/nginx/html/index.html

# Watch the pod get restarted
kubectl get pod http-liveness-pod -w
# After 3 failed probes, the container will be restarted
```

### Exercise 3: TCP Liveness Probe

Create a file named `tcp-liveness.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tcp-liveness-pod
spec:
  containers:
  - name: redis
    image: redis:latest
    ports:
    - containerPort: 6379
    livenessProbe:
      tcpSocket:
        port: 6379
      initialDelaySeconds: 5
      periodSeconds: 10
      failureThreshold: 3
```

Apply and test:

```bash
# Create the pod
kubectl apply -f tcp-liveness.yaml

# Check the pod
kubectl get pod tcp-liveness-pod

# Describe to see probe details
kubectl describe pod tcp-liveness-pod | grep -A 10 Liveness
```

### Exercise 4: Command (Exec) Liveness Probe

Create a file named `exec-liveness.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: exec-liveness-pod
spec:
  containers:
  - name: busybox
    image: busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
```

Apply and observe:

```bash
# Create the pod
kubectl apply -f exec-liveness.yaml

# Watch the pod
kubectl get pod exec-liveness-pod -w

# After 30 seconds, the file is deleted
# After 3 failed probes (~15 seconds), the container restarts
# Check restart count
kubectl get pod exec-liveness-pod
```

### Exercise 5: HTTP Readiness Probe

Create a file named `http-readiness.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: readiness-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: readiness-test
  template:
    metadata:
      labels:
        app: readiness-test
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: readiness-service
spec:
  selector:
    app: readiness-test
  ports:
  - port: 80
    targetPort: 80
```

Apply and test:

```bash
# Create resources
kubectl apply -f http-readiness.yaml

# Check pods (should all be Ready)
kubectl get pods -l app=readiness-test

# Check service endpoints
kubectl get endpoints readiness-service

# Break readiness on one pod
POD_NAME=$(kubectl get pods -l app=readiness-test -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD_NAME -- rm /usr/share/nginx/html/index.html

# Watch pod status change from Ready to Not Ready
kubectl get pods -l app=readiness-test -w

# Check endpoints - the unhealthy pod should be removed
kubectl get endpoints readiness-service
```

### Exercise 6: Combining Liveness and Readiness Probes

Create a file named `combined-probes.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: combined-probes-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
```

Apply and test:

```bash
# Create the pod
kubectl apply -f combined-probes.yaml

# Check both probes
kubectl describe pod combined-probes-pod | grep -A 5 "Liveness\|Readiness"

# Pod must pass readiness before receiving traffic
# Pod will be restarted if liveness fails
```

### Exercise 7: Startup Probe

For slow-starting applications:

Create a file named `startup-probe.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-probe-pod
spec:
  containers:
  - name: slow-app
    image: nginx:latest
    ports:
    - containerPort: 80
    startupProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 0
      periodSeconds: 10
      failureThreshold: 30        # 30 * 10 = 300 seconds (5 minutes) to start
    livenessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 5
```

Apply:

```bash
# Create the pod
kubectl apply -f startup-probe.yaml

# The startup probe disables liveness/readiness until it succeeds
kubectl describe pod startup-probe-pod | grep -A 5 "Startup"
```

### Exercise 8: Custom Health Check Endpoint

Simulate an application with a custom health endpoint:

Create a file named `custom-health.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: health-check-config
data:
  health-check.sh: |
    #!/bin/sh
    # Simulate health check logic
    if [ -f /tmp/healthy ]; then
      exit 0
    else
      exit 1
    fi
---
apiVersion: v1
kind: Pod
metadata:
  name: custom-health-pod
spec:
  containers:
  - name: app
    image: busybox
    command:
    - /bin/sh
    - -c
    - |
      touch /tmp/healthy
      sleep 30
      echo "Application is initializing..."
      sleep 30
      echo "Application is ready"
      sleep 600
    livenessProbe:
      exec:
        command:
        - test
        - -f
        - /tmp/healthy
      initialDelaySeconds: 10
      periodSeconds: 5
```

Apply:

```bash
kubectl apply -f custom-health.yaml
kubectl get pod custom-health-pod -w
```

### Exercise 9: Adjust Probe Timing

Create a file named `probe-timing.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-timing-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 0     # Start immediately
      periodSeconds: 2           # Check every 2 seconds (fast)
      timeoutSeconds: 1          # 1 second timeout
      successThreshold: 1        # One success = ready
      failureThreshold: 1        # One failure = not ready
```

Apply and test:

```bash
# Create the pod
kubectl apply -f probe-timing.yaml

# Watch how quickly it responds to changes
kubectl get pod probe-timing-pod -w
```

### Exercise 10: Real-World Example - Database with Health Checks

Create a file named `postgres-with-probes.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres-pod
spec:
  containers:
  - name: postgres
    image: postgres:14
    env:
    - name: POSTGRES_PASSWORD
      value: mysecretpassword
    ports:
    - containerPort: 5432
    startupProbe:
      exec:
        command:
        - pg_isready
        - -U
        - postgres
      initialDelaySeconds: 10
      periodSeconds: 5
      failureThreshold: 12       # 60 seconds to start
    livenessProbe:
      exec:
        command:
        - pg_isready
        - -U
        - postgres
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      exec:
        command:
        - pg_isready
        - -U
        - postgres
      periodSeconds: 5
      failureThreshold: 3
```

Apply and test:

```bash
# Create the pod
kubectl apply -f postgres-with-probes.yaml

# Watch it start up
kubectl get pod postgres-pod -w

# Check probe events
kubectl describe pod postgres-pod
```

### Exercise 11: Observe Self-Healing

Create a deployment with probes and watch self-healing:

Create a file named `self-healing.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: self-healing-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: self-healing
  template:
    metadata:
      labels:
        app: self-healing
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
          failureThreshold: 2
```

Apply and test:

```bash
# Create deployment
kubectl apply -f self-healing.yaml

# Break one pod
POD_NAME=$(kubectl get pods -l app=self-healing -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD_NAME -- rm /usr/share/nginx/html/index.html

# Watch it get restarted
kubectl get pods -l app=self-healing -w

# Check restart count
kubectl get pods -l app=self-healing
```

## Verification

Check all pods with probes:

```bash
# List all pods
kubectl get pods

# Check restart counts
kubectl get pods -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount
```

## Cleanup

```bash
# Delete all resources
kubectl delete -f no-probes.yaml
kubectl delete -f http-liveness.yaml
kubectl delete -f tcp-liveness.yaml
kubectl delete -f exec-liveness.yaml
kubectl delete -f http-readiness.yaml
kubectl delete -f combined-probes.yaml
kubectl delete -f startup-probe.yaml
kubectl delete -f custom-health.yaml
kubectl delete -f probe-timing.yaml
kubectl delete -f postgres-with-probes.yaml
kubectl delete -f self-healing.yaml

# Verify cleanup
kubectl get pods
```

## Key Takeaways

- **Liveness probes** restart unhealthy containers
- **Readiness probes** remove unhealthy pods from service endpoints
- **Startup probes** handle slow-starting applications
- Three probe types: HTTP GET, TCP Socket, Exec Command
- Configure timing carefully to avoid false positives
- Always use probes in production
- Combine liveness and readiness for robust health monitoring
- Startup probes prevent premature liveness/readiness failures

## Probe Types Comparison

| Type | Use Case | Example |
|------|----------|---------|
| HTTP GET | Web applications, REST APIs | `path: /health, port: 8080` |
| TCP Socket | Database, cache, non-HTTP services | `port: 6379` |
| Exec | Custom logic, file checks | `command: ['cat', '/tmp/healthy']` |

## Probe Configuration Best Practices

| Parameter | Purpose | Recommendation |
|-----------|---------|----------------|
| initialDelaySeconds | Wait before first probe | Set higher than app startup time |
| periodSeconds | Frequency of checks | 5-10 seconds for most apps |
| timeoutSeconds | Probe timeout | 1-2 seconds |
| successThreshold | Consecutive successes | Usually 1 |
| failureThreshold | Consecutive failures | 2-3 for liveness, 1-3 for readiness |

## When to Use Each Probe

**Liveness Probe:**
- Application can deadlock
- Application might hang
- Need to restart on unrecoverable errors

**Readiness Probe:**
- Application needs initialization time
- Application depends on external services
- Need to remove from load balancer temporarily

**Startup Probe:**
- Application has long startup time
- Need different thresholds for startup vs runtime

## Common Issues

**Pod restarting frequently:**
- Liveness probe timeout too aggressive
- Application genuinely unhealthy
- Check: `kubectl describe pod <pod-name>`

**Pod not receiving traffic:**
- Readiness probe failing
- Check endpoints: `kubectl get endpoints`
- Verify probe path/port

**Pod stuck in Not Ready:**
- Readiness probe never succeeds
- Check probe configuration and logs

## Challenge Exercises

1. Create a web application that has separate /health and /ready endpoints. Configure appropriate probes.
2. Create a database pod with startup probe (60s timeout), liveness probe, and readiness probe.
3. Deploy an application with aggressive probes. Break it intentionally and watch the restart behavior.

## Next Steps

Proceed to [Lab 10 - Troubleshooting Basics](../lab-10/README.md) to learn essential debugging techniques for Kubernetes.
