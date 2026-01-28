# Kubernetes Beginner Labs - SRC M1 - ESIG - 2026

Welcome to the Kubernetes (K8s) labs! This series of hands-on labs will guide you through fundamental Kubernetes concepts and operations.

## Prerequisites

Before starting these labs, ensure you have the following installed:

### Required Tools

1. **Docker Desktop** (includes Kubernetes)
   - Download from: https://www.docker.com/products/docker-desktop
   - Enable Kubernetes in Docker Desktop settings
   - Minimum requirements: 4GB RAM, 2 CPUs

2. **kubectl** (Kubernetes command-line tool)
   - **Windows**: 
     ```powershell
     choco install kubernetes-cli
     # OR download from: https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/
     ```
   - **macOS**:
     ```bash
     brew install kubectl
     ```
   - **Linux**:
     ```bash
     curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
     sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
     ```

### Alternative: Minikube

If you prefer using Minikube instead of Docker Desktop:

```bash
# Install Minikube
# Windows (using Chocolatey)
choco install minikube

# macOS
brew install minikube

# Linux
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start Minikube
minikube start --driver=docker
```

### Verify Installation

Run the following commands to verify your setup:

```bash
# Check kubectl version
kubectl version --client

# Check cluster connection
kubectl cluster-info

# Check nodes
kubectl get nodes
```

You should see your cluster information and at least one node in "Ready" status.

## Labs Overview

This course consists of 10 progressive labs:

1. **[Lab 01 - Introduction to Pods](lab-01/README.md)**: Learn about the basic building block of Kubernetes
2. **[Lab 02 - ReplicaSets](lab-02/README.md)**: Ensure high availability with ReplicaSets
3. **[Lab 03 - Deployments](lab-03/README.md)**: Master rolling updates and rollbacks
4. **[Lab 04 - Services](lab-04/README.md)**: Expose your applications with Services
5. **[Lab 05 - ConfigMaps and Secrets](lab-05/README.md)**: Manage configuration and sensitive data
6. **[Lab 06 - Persistent Volumes](lab-06/README.md)**: Work with persistent storage
7. **[Lab 07 - Namespaces](lab-07/README.md)**: Organize resources with Namespaces
8. **[Lab 08 - Labels and Selectors](lab-08/README.md)**: Organize and select resources efficiently
9. **[Lab 09 - Health Checks](lab-09/README.md)**: Implement liveness and readiness probes
10. **[Lab 10 - Troubleshooting Basics](lab-10/README.md)**: Debug common Kubernetes issues

## Getting Started

1. Complete the prerequisites installation above
2. Start with Lab 01 and progress sequentially
3. Each lab contains:
   - Learning objectives
   - Step-by-step instructions
   - Hands-on exercises
   - Verification steps
   - Clean-up instructions

## Useful Commands Reference

```bash
# Get resources
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get all

# Describe resources (detailed info)
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>

# Create resources from YAML
kubectl apply -f <filename.yaml>

# Delete resources
kubectl delete -f <filename.yaml>
kubectl delete pod <pod-name>

# View logs
kubectl logs <pod-name>

# Execute commands in a pod
kubectl exec -it <pod-name> -- /bin/sh

# Get help
kubectl --help
kubectl <command> --help
```

## Tips for Success

- Read each lab completely before starting
- Don't skip labs - they build on each other
- Experiment beyond the exercises
- Use `kubectl describe` and `kubectl logs` when troubleshooting
- Clean up resources after each lab to avoid conflicts

## Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes by Example](https://kubernetesbyexample.com/)

## Support

If you encounter issues:
1. Check that your cluster is running: `kubectl cluster-info`
2. Verify resource status: `kubectl get all`
3. Check logs: `kubectl logs <pod-name>`
4. Review error messages carefully

## 👨‍🏫 Credits

Course Author: Dr. Amine SOUMIAA  
Program: Master SRC (M1)
Institution: ESGI – École Supérieure de Génie Informatique  
Website: https://www.esgi.fr/  

© 2026 – All rights reserved for academic use.

---

**Happy Learning! 🚀**
