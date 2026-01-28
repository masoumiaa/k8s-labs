# Lab 04 - Services

## Learning Objectives

By the end of this lab, you will:
- Understand what Services are and why they're needed
- Create different types of Services (ClusterIP, NodePort, LoadBalancer)
- Expose Deployments using Services
- Access applications through Services
- Understand Service discovery and DNS

## What is a Service?

A **Service** is an abstraction that defines a logical set of Pods and a policy to access them. Services provide:
- **Stable IP Address**: Pods are ephemeral, Services are stable
- **Load Balancing**: Distributes traffic across multiple Pods
- **Service Discovery**: DNS-based discovery within the cluster
- **Decoupling**: Consumers don't need to know about individual Pods

## Service Types

1. **ClusterIP** (default): Exposes Service on an internal cluster IP
2. **NodePort**: Exposes Service on each Node's IP at a static port
3. **LoadBalancer**: Exposes Service externally using a cloud provider's load balancer
4. **ExternalName**: Maps Service to a DNS name

## Prerequisites

- Completed Lab 03 (Deployments)
- Kubernetes cluster running

## Exercises

### Exercise 1: Create a Deployment to Expose

First, create a simple web application Deployment:

Create a file named `web-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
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
```

Apply it:

```bash
# Create the Deployment
kubectl apply -f web-deployment.yaml

# Verify Pods are running
kubectl get pods -l app=web -o wide

# Note the Pod IPs - they're internal and ephemeral
```

### Exercise 2: ClusterIP Service (Internal Access)

Create a file named `web-service-clusterip.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP  # Default type, can be omitted
  selector:
    app: web  # Must match Pod labels
  ports:
  - protocol: TCP
    port: 80        # Service port
    targetPort: 80  # Container port
```

Apply and test:

```bash
# Create the Service
kubectl apply -f web-service-clusterip.yaml

# View the Service
kubectl get service web-service
# or short form
kubectl get svc web-service

# Describe the Service
kubectl describe svc web-service

# Note the Endpoints - these are the Pod IPs
kubectl get endpoints web-service
```

**Testing the Service (from within the cluster):**

```bash
# Create a temporary Pod to test
kubectl run test-pod --image=busybox --rm -it --restart=Never -- sh

# Once inside the Pod, test the service
wget -qO- http://web-service
wget -qO- http://web-service.default.svc.cluster.local

# Exit the test Pod
exit
```

### Exercise 3: NodePort Service (External Access)

Create a file named `web-service-nodeport.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30080  # Optional: specify port (30000-32767)
```

Apply and test:

```bash
# Create the Service
kubectl apply -f web-service-nodeport.yaml

# View the Service
kubectl get svc web-nodeport

# Get the Node IP
kubectl get nodes -o wide

# Access the application
# Using Node IP: http://<NODE-IP>:30080
# On Docker Desktop/Minikube: http://localhost:30080
```

**Using kubectl port-forward as alternative:**

```bash
# Forward local port to service
kubectl port-forward service/web-nodeport 8080:80

# Access at http://localhost:8080
```

### Exercise 4: Service with Multiple Ports

Create a file named `multi-port-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: multi-port-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: multi-port
  template:
    metadata:
      labels:
        app: multi-port
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
          name: http
        - containerPort: 443
          name: https
```

Create a file named `multi-port-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-port-service
spec:
  selector:
    app: multi-port
  ports:
  - name: http
    protocol: TCP
    port: 80
    targetPort: 80
  - name: https
    protocol: TCP
    port: 443
    targetPort: 443
```

Apply and inspect:

```bash
# Create resources
kubectl apply -f multi-port-deployment.yaml
kubectl apply -f multi-port-service.yaml

# View the Service
kubectl describe svc multi-port-service
```

### Exercise 5: Expose Deployment Using kubectl expose

Create and expose in one command:

```bash
# Create a Deployment
kubectl create deployment hello-app --image=gcr.io/google-samples/hello-app:1.0 --replicas=3

# Expose it as a Service
kubectl expose deployment hello-app --type=NodePort --port=8080

# View the Service
kubectl get svc hello-app

# Test the Service
kubectl port-forward service/hello-app 8080:8080
# Access at http://localhost:8080
```

### Exercise 6: Service Discovery with DNS

Kubernetes provides automatic DNS for Services:

```bash
# Create a test Pod
kubectl run dns-test --image=busybox --rm -it --restart=Never -- sh

# Inside the Pod, test DNS resolution
nslookup web-service
nslookup web-service.default
nslookup web-service.default.svc.cluster.local

# Test connectivity
wget -qO- http://web-service

exit
```

**DNS naming convention:**
```
<service-name>.<namespace>.svc.cluster.local
```

### Exercise 7: Headless Service (No Load Balancing)

Useful when you want to connect to specific Pods:

Create a file named `headless-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None  # This makes it headless
  selector:
    app: web
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

Apply and test:

```bash
# Create the Service
kubectl apply -f headless-service.yaml

# View the Service (no CLUSTER-IP)
kubectl get svc web-headless

# Test DNS - returns all Pod IPs
kubectl run dns-test --image=busybox --rm -it --restart=Never -- nslookup web-headless
```

### Exercise 8: Service Without Selector (External Service)

Point to an external service:

Create a file named `external-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-api
spec:
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
---
apiVersion: v1
kind: Endpoints
metadata:
  name: external-api
subsets:
- addresses:
  - ip: 93.184.216.34  # example.com IP
  ports:
  - port: 80
```

Apply:

```bash
kubectl apply -f external-service.yaml
kubectl get svc external-api
kubectl get endpoints external-api
```

### Exercise 9: Session Affinity

Route requests from the same client to the same Pod:

Create a file named `sticky-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sticky-service
spec:
  selector:
    app: web
  sessionAffinity: ClientIP  # Enables sticky sessions
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600  # 1 hour
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

Apply and test:

```bash
kubectl apply -f sticky-service.yaml
kubectl describe svc sticky-service
```

## Verification

Check all Services:

```bash
# List all Services
kubectl get svc

# Check endpoints for each Service
kubectl get endpoints
```

## Cleanup

Delete all resources:

```bash
# Delete Services
kubectl delete svc web-service
kubectl delete svc web-nodeport
kubectl delete svc multi-port-service
kubectl delete svc hello-app
kubectl delete svc web-headless
kubectl delete svc external-api
kubectl delete svc sticky-service

# Delete Deployments
kubectl delete deployment web-app
kubectl delete deployment multi-port-app
kubectl delete deployment hello-app

# Or use files
kubectl delete -f web-deployment.yaml
kubectl delete -f web-service-clusterip.yaml
kubectl delete -f web-service-nodeport.yaml
kubectl delete -f multi-port-deployment.yaml
kubectl delete -f multi-port-service.yaml
kubectl delete -f headless-service.yaml
kubectl delete -f external-service.yaml
kubectl delete -f sticky-service.yaml

# Verify
kubectl get svc
kubectl get deployments
```

## Key Takeaways

- Services provide stable network endpoints for Pods
- ClusterIP is for internal access, NodePort for external access on specific port
- Services use label selectors to find Pods
- Kubernetes provides automatic DNS for service discovery
- Services load balance traffic across multiple Pods
- Headless Services return Pod IPs directly without load balancing
- Session affinity enables sticky sessions when needed

## Service Types Summary

| Type | Access | Use Case |
|------|--------|----------|
| ClusterIP | Internal only | Inter-service communication |
| NodePort | External via Node IP:Port | Development/testing |
| LoadBalancer | External via cloud LB | Production (cloud environments) |
| ExternalName | Maps to external DNS | External service integration |

## Common Issues

**Service not accessible:**
```bash
# Check Service exists
kubectl get svc

# Check endpoints are populated
kubectl get endpoints <service-name>

# If no endpoints, check Pod labels match Service selector
kubectl get pods --show-labels
```

**Cannot reach NodePort:**
- Ensure firewall allows the port (30000-32767 range)
- On Docker Desktop/Minikube, use localhost
- On cloud, use Node's external IP

**Pods not receiving traffic:**
- Check Service selector matches Pod labels
- Verify container port matches Service targetPort

## Challenge Exercises

1. Create a Deployment with 5 replicas and expose it with a ClusterIP Service. From a test Pod, call the Service 10 times and verify load balancing.
2. Create two Deployments (frontend and backend) and two Services. Make the frontend Pod communicate with the backend Pod using DNS.
3. Create a Service with session affinity and verify that requests from the same client go to the same Pod.

## Next Steps

Proceed to [Lab 05 - ConfigMaps and Secrets](../lab-05/README.md) to learn how to manage configuration and sensitive data.
