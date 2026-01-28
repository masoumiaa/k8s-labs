# Lab 06 - Persistent Volumes

## Learning Objectives

By the end of this lab, you will:
- Understand the difference between ephemeral and persistent storage
- Learn about PersistentVolumes (PV) and PersistentVolumeClaims (PVC)
- Create and use PersistentVolumes
- Understand storage classes
- Mount persistent storage in Pods
- Understand volume access modes and reclaim policies

## What is Persistent Storage?

By default, container storage is **ephemeral** - data is lost when a Pod is deleted. **Persistent Volumes** provide storage that survives Pod restarts and deletions.

### Key Concepts

- **PersistentVolume (PV)**: Storage resource in the cluster (admin-provisioned)
- **PersistentVolumeClaim (PVC)**: Request for storage by a user
- **StorageClass**: Defines different storage types (automatic provisioning)
- **Volume**: A directory accessible to containers in a Pod

## Prerequisites

- Completed Lab 05 (ConfigMaps and Secrets)
- Kubernetes cluster running

## Exercises

### Exercise 1: Understanding Ephemeral Storage

Create a Pod with ephemeral storage:

Create a file named `ephemeral-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ephemeral-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'echo "Hello" > /data/message.txt; cat /data/message.txt; sleep 3600']
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    emptyDir: {}  # Ephemeral storage
```

Test ephemeral storage:

```bash
# Create the Pod
kubectl apply -f ephemeral-pod.yaml

# Check the file exists
kubectl exec ephemeral-pod -- cat /data/message.txt

# Delete and recreate the Pod
kubectl delete pod ephemeral-pod
kubectl apply -f ephemeral-pod.yaml

# Try to read the file - it's gone!
kubectl logs ephemeral-pod
# You'll see it creates a new file, not reading the old one
```

### Exercise 2: Create a PersistentVolume (Manual Provisioning)

Create a file named `persistent-volume.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: manual-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce  # Can be mounted read-write by a single node
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data  # Local path (for development only)
```

Create the PV:

```bash
# Create the PersistentVolume
kubectl apply -f persistent-volume.yaml

# View the PV
kubectl get pv

# Describe the PV
kubectl describe pv manual-pv
```

**Status should be "Available"** - ready to be claimed.

### Exercise 3: Create a PersistentVolumeClaim

Create a file named `persistent-volume-claim.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: manual-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual
```

Create the PVC:

```bash
# Create the PVC
kubectl apply -f persistent-volume-claim.yaml

# View the PVC
kubectl get pvc

# View the PV again
kubectl get pv
```

**Status should change to "Bound"** - the PVC is now bound to the PV.

### Exercise 4: Use PVC in a Pod

Create a file named `pod-with-pvc.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: persistent-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'echo "Persistent Data" > /data/message.txt; cat /data/message.txt; sleep 3600']
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: manual-pvc
```

Apply and test:

```bash
# Create the Pod
kubectl apply -f pod-with-pvc.yaml

# Check the logs
kubectl logs persistent-pod

# Exec into the Pod and create a file
kubectl exec -it persistent-pod -- sh
echo "New persistent data" > /data/test.txt
cat /data/test.txt
exit

# Delete the Pod
kubectl delete pod persistent-pod

# Recreate the Pod
kubectl apply -f pod-with-pvc.yaml

# Check if the file still exists
kubectl exec persistent-pod -- cat /data/test.txt
# The file persists!
```

### Exercise 5: Dynamic Provisioning with StorageClass

View available StorageClasses:

```bash
# List StorageClasses
kubectl get storageclass
# or short form
kubectl get sc
```

Create a PVC with dynamic provisioning (no need to create PV manually):

Create a file named `dynamic-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
  # storageClassName: <your-storage-class>  # Omit to use default
```

Apply:

```bash
# Create the PVC (PV will be created automatically)
kubectl apply -f dynamic-pvc.yaml

# Watch the PVC get bound
kubectl get pvc dynamic-pvc -w

# Check the automatically created PV
kubectl get pv
```

### Exercise 6: Multiple Pods Sharing Storage (ReadWriteMany)

**Note:** ReadWriteMany requires a storage backend that supports it (NFS, cloud providers). For local testing, we'll demonstrate ReadOnlyMany.

Create a file named `shared-pv.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: shared-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteMany  # Multiple nodes can mount read-write
  persistentVolumeReclaimPolicy: Retain
  storageClassName: shared
  hostPath:
    path: /mnt/shared
```

Create a file named `shared-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
  storageClassName: shared
```

Create a Deployment using the shared storage:

Create a file named `shared-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shared-storage-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: shared-app
  template:
    metadata:
      labels:
        app: shared-app
    spec:
      containers:
      - name: app
        image: busybox
        command: ['sh', '-c', 'while true; do echo "$(hostname) - $(date)" >> /shared/log.txt; sleep 5; done']
        volumeMounts:
        - name: shared-storage
          mountPath: /shared
      volumes:
      - name: shared-storage
        persistentVolumeClaim:
          claimName: shared-pvc
```

Apply and test:

```bash
# Create resources
kubectl apply -f shared-pv.yaml
kubectl apply -f shared-pvc.yaml
kubectl apply -f shared-deployment.yaml

# Wait a bit, then check the shared log
POD_NAME=$(kubectl get pods -l app=shared-app -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD_NAME -- cat /shared/log.txt
# You should see logs from multiple Pods
```

### Exercise 7: Access Modes

Create PVs with different access modes:

Create a file named `access-modes-example.yaml`:

```yaml
---
# ReadWriteOnce: Single node, read-write
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-rwo
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  hostPath:
    path: /mnt/rwo
---
# ReadOnlyMany: Multiple nodes, read-only
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-rom
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadOnlyMany
  storageClassName: manual
  hostPath:
    path: /mnt/rom
```

Apply and view:

```bash
kubectl apply -f access-modes-example.yaml
kubectl get pv
```

### Exercise 8: Reclaim Policies

Understand what happens to PV after PVC is deleted:

```bash
# Check current reclaim policy
kubectl get pv manual-pv -o yaml | grep persistentVolumeReclaimPolicy

# Delete the PVC
kubectl delete pvc manual-pvc

# Check PV status
kubectl get pv manual-pv
# Status: Released (with Retain policy)
```

**Reclaim Policies:**
- **Retain**: Manual reclamation (data preserved)
- **Delete**: Automatic deletion of volume and data
- **Recycle**: Basic scrub (deprecated)

### Exercise 9: Storage with StatefulSet

Create a file named `statefulset-storage.yaml`:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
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
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

Apply and observe:

```bash
# Create the StatefulSet
kubectl apply -f statefulset-storage.yaml

# View PVCs (one per Pod)
kubectl get pvc

# View Pods
kubectl get pods

# Each Pod has its own PVC
kubectl describe pod web-0 | grep ClaimName
```

### Exercise 10: Volume Expansion

Check if your StorageClass supports expansion:

```bash
# Check StorageClass capabilities
kubectl get sc -o yaml | grep allowVolumeExpansion
```

Expand a PVC (if supported):

```bash
# Edit the PVC
kubectl edit pvc dynamic-pvc

# Change storage size from 2Gi to 3Gi
# Save and exit

# Check the PVC
kubectl get pvc dynamic-pvc
```

## Verification

Check all storage resources:

```bash
# List PVs
kubectl get pv

# List PVCs
kubectl get pvc

# List StorageClasses
kubectl get sc
```

## Cleanup

```bash
# Delete Pods
kubectl delete pod persistent-pod

# Delete Deployments
kubectl delete deployment shared-storage-app

# Delete StatefulSet
kubectl delete statefulset web

# Delete PVCs (this may trigger PV deletion depending on reclaim policy)
kubectl delete pvc manual-pvc
kubectl delete pvc dynamic-pvc
kubectl delete pvc shared-pvc
kubectl delete pvc www-web-0 www-web-1 www-web-2

# Delete PVs
kubectl delete pv manual-pv
kubectl delete pv shared-pv
kubectl delete pv pv-rwo
kubectl delete pv pv-rom

# Verify cleanup
kubectl get pv
kubectl get pvc
kubectl get pods
```

## Key Takeaways

- PersistentVolumes provide storage that survives Pod lifecycle
- PVCs are requests for storage that bind to PVs
- StorageClasses enable dynamic provisioning
- Access modes control how volumes can be mounted
- Reclaim policies determine what happens to PV after PVC deletion
- StatefulSets use VolumeClaimTemplates for per-Pod storage
- hostPath volumes are only for development/testing

## Access Modes Summary

| Mode | Description | Use Case |
|------|-------------|----------|
| ReadWriteOnce (RWO) | Single node, read-write | Databases, single Pod apps |
| ReadOnlyMany (ROX) | Multiple nodes, read-only | Shared config, static content |
| ReadWriteMany (RWX) | Multiple nodes, read-write | Shared storage, multi-Pod apps |

## Storage Types Comparison

| Type | Persistence | Scope | Use Case |
|------|-------------|-------|----------|
| emptyDir | Pod lifetime | Pod | Temporary, scratch space |
| hostPath | Node lifetime | Node | Development only |
| PV/PVC | Cluster lifetime | Cluster | Production storage |

## Common Issues

**PVC stuck in Pending:**
- No available PV matches the claim requirements
- Check: `kubectl describe pvc <pvc-name>`

**Cannot write to volume:**
- Check access mode and permissions
- Verify Pod has write access

**PV not released after PVC deletion:**
- Check reclaim policy
- Manually clean: `kubectl delete pv <pv-name>`

## Challenge Exercises

1. Create a MySQL database Pod with persistent storage. Delete the Pod and verify data persists.
2. Create three Pods sharing a ReadWriteMany volume, have them all write to a shared file.
3. Create a StatefulSet with 5 replicas, each with its own 2Gi storage.

## Next Steps

Proceed to [Lab 07 - Namespaces](../lab-07/README.md) to learn how to organize resources in your cluster.
