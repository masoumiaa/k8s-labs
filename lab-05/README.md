# Lab 05 - ConfigMaps and Secrets

## Learning Objectives

By the end of this lab, you will:
- Understand the difference between ConfigMaps and Secrets
- Create ConfigMaps using different methods
- Create Secrets using different methods
- Use ConfigMaps and Secrets in Pods
- Mount configuration as environment variables
- Mount configuration as files/volumes

## What are ConfigMaps and Secrets?

**ConfigMap**: Stores non-confidential configuration data in key-value pairs
- Application settings
- Configuration files
- Command-line arguments

**Secret**: Stores sensitive data in base64-encoded format
- Passwords
- API keys
- TLS certificates
- OAuth tokens

## Prerequisites

- Completed Lab 04 (Services)
- Kubernetes cluster running

## Exercises

### Exercise 1: Create ConfigMap from Literals

Create ConfigMaps using kubectl:

```bash
# Create a ConfigMap with literal values
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_DEBUG=false \
  --from-literal=MAX_CONNECTIONS=100

# View the ConfigMap
kubectl get configmap app-config

# See the data
kubectl describe configmap app-config

# View as YAML
kubectl get configmap app-config -o yaml
```

### Exercise 2: Create ConfigMap from File

Create a file named `app.properties`:

```properties
database.host=mysql.default.svc.cluster.local
database.port=3306
database.name=myapp
cache.enabled=true
cache.ttl=3600
```

Create ConfigMap from file:

```bash
# Create ConfigMap from file
kubectl create configmap app-properties --from-file=app.properties

# View the ConfigMap
kubectl describe configmap app-properties
```

### Exercise 3: Create ConfigMap from YAML

Create a file named `configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: game-config
data:
  game.properties: |
    enemies=aliens
    lives=3
    enemies.cheat=true
    enemies.cheat.level=noGoodRotten
  ui.properties: |
    color.good=purple
    color.bad=yellow
    allow.textmode=true
```

Apply it:

```bash
# Create the ConfigMap
kubectl apply -f configmap.yaml

# View the ConfigMap
kubectl get configmap game-config -o yaml
```

### Exercise 4: Using ConfigMap as Environment Variables

Create a file named `pod-env-configmap.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-configmap-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'echo "Environment: $APP_ENV"; echo "Debug: $APP_DEBUG"; echo "Max Connections: $MAX_CONNECTIONS"; sleep 3600']
    env:
    - name: APP_ENV
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_ENV
    - name: APP_DEBUG
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_DEBUG
    - name: MAX_CONNECTIONS
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: MAX_CONNECTIONS
```

Apply and test:

```bash
# Create the Pod
kubectl apply -f pod-env-configmap.yaml

# Check the logs
kubectl logs env-configmap-pod
```

### Exercise 5: Using All ConfigMap Keys as Environment Variables

Create a file named `pod-envfrom-configmap.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: envfrom-configmap-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'env | grep -E "APP_|MAX_"; sleep 3600']
    envFrom:
    - configMapRef:
        name: app-config
```

Apply and test:

```bash
# Create the Pod
kubectl apply -f pod-envfrom-configmap.yaml

# Check the logs
kubectl logs envfrom-configmap-pod
```

### Exercise 6: Mount ConfigMap as Volume

Create a file named `pod-volume-configmap.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-configmap-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'cat /config/app.properties; sleep 3600']
    volumeMounts:
    - name: config-volume
      mountPath: /config
  volumes:
  - name: config-volume
    configMap:
      name: app-properties
```

Apply and test:

```bash
# Create the Pod
kubectl apply -f pod-volume-configmap.yaml

# Check the logs
kubectl logs volume-configmap-pod

# Exec into the Pod and explore
kubectl exec -it volume-configmap-pod -- sh
ls /config
cat /config/app.properties
exit
```

### Exercise 7: Create Secrets

Create Secrets using different methods:

**Method 1: From literals**

```bash
# Create a Secret
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=SuperSecret123

# View the Secret (data is base64 encoded)
kubectl get secret db-secret -o yaml

# Decode the secret
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 --decode
# On Windows PowerShell: 
# [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl get secret db-secret -o jsonpath='{.data.password}')))
```

**Method 2: From file**

Create a file named `credentials.txt`:

```
apikey=abc123xyz789
token=myverysecrettoken
```

```bash
# Create Secret from file
kubectl create secret generic api-secret --from-file=credentials.txt

# View the Secret
kubectl describe secret api-secret
```

### Exercise 8: Create Secret from YAML

Create a file named `secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  # Values must be base64 encoded
  # Use: echo -n 'mypassword' | base64
  # On Windows PowerShell: [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('mypassword'))
  db-password: bXlwYXNzd29yZA==
  api-key: YWJjMTIzeHl6Nzg5
stringData:
  # stringData allows unencoded values (Kubernetes will encode them)
  email: admin@example.com
  smtp-host: smtp.example.com
```

Apply it:

```bash
kubectl apply -f secret.yaml
kubectl get secret app-secret -o yaml
```

### Exercise 9: Using Secrets as Environment Variables

Create a file named `pod-env-secret.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-secret-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'echo "Username: $DB_USERNAME"; echo "Password: $DB_PASSWORD"; sleep 3600']
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

Apply and test:

```bash
# Create the Pod
kubectl apply -f pod-env-secret.yaml

# Check the logs
kubectl logs env-secret-pod
```

### Exercise 10: Mount Secret as Volume

Create a file named `pod-volume-secret.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-secret-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ['sh', '-c', 'echo "Username: $(cat /secrets/username)"; echo "Password: $(cat /secrets/password)"; sleep 3600']
    volumeMounts:
    - name: secret-volume
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
```

Apply and test:

```bash
# Create the Pod
kubectl apply -f pod-volume-secret.yaml

# Check the logs
kubectl logs volume-secret-pod

# Exec into the Pod
kubectl exec -it volume-secret-pod -- sh
ls -la /secrets
cat /secrets/username
cat /secrets/password
exit
```

### Exercise 11: Using ConfigMap and Secret Together

Create a file named `app-deployment.yaml`:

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
      - name: app
        image: nginx:latest
        env:
        # From ConfigMap
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
        # From Secret
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        volumeMounts:
        # Mount ConfigMap
        - name: config
          mountPath: /etc/config
        # Mount Secret
        - name: secrets
          mountPath: /etc/secrets
          readOnly: true
      volumes:
      - name: config
        configMap:
          name: app-properties
      - name: secrets
        secret:
          secretName: db-secret
```

Apply and test:

```bash
# Create the Deployment
kubectl apply -f app-deployment.yaml

# Verify
kubectl get pods

# Check one Pod
POD_NAME=$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD_NAME -- env | grep -E "APP_ENV|DB_PASSWORD"
kubectl exec $POD_NAME -- ls /etc/config
kubectl exec $POD_NAME -- ls /etc/secrets
```

### Exercise 12: Update ConfigMap and Observe Changes

```bash
# Update the ConfigMap
kubectl create configmap app-config \
  --from-literal=APP_ENV=staging \
  --from-literal=APP_DEBUG=true \
  --from-literal=MAX_CONNECTIONS=200 \
  --dry-run=client -o yaml | kubectl apply -f -

# Wait a moment (up to 1 minute for mounted volumes to update)
# Check environment variables in new Pod
kubectl delete pod env-configmap-pod
kubectl apply -f pod-env-configmap.yaml
kubectl logs env-configmap-pod
```

**Note:** Environment variables from ConfigMap/Secret don't update automatically. You need to restart Pods. However, mounted volumes do update (with a delay).

## Verification

Check all ConfigMaps and Secrets:

```bash
# List ConfigMaps
kubectl get configmaps

# List Secrets
kubectl get secrets

# List all Pods
kubectl get pods
```

## Cleanup

```bash
# Delete Pods
kubectl delete pod env-configmap-pod
kubectl delete pod envfrom-configmap-pod
kubectl delete pod volume-configmap-pod
kubectl delete pod env-secret-pod
kubectl delete pod volume-secret-pod

# Delete Deployment
kubectl delete deployment web-app

# Delete ConfigMaps
kubectl delete configmap app-config
kubectl delete configmap app-properties
kubectl delete configmap game-config

# Delete Secrets
kubectl delete secret db-secret
kubectl delete secret api-secret
kubectl delete secret app-secret

# Verify
kubectl get configmaps
kubectl get secrets
kubectl get pods
```

## Key Takeaways

- ConfigMaps store non-sensitive configuration data
- Secrets store sensitive data (base64 encoded, but NOT encrypted by default)
- Both can be used as environment variables or mounted as volumes
- Mounted ConfigMaps/Secrets update automatically (with delay)
- Environment variables from ConfigMaps/Secrets don't update automatically
- Use `stringData` in Secrets for plain text (Kubernetes encodes it)
- Never commit Secrets to version control
- In production, use encryption at rest for Secrets

## ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---------|-----------|--------|
| Purpose | Configuration | Sensitive data |
| Encoding | Plain text | Base64 encoded |
| Size limit | 1MB | 1MB |
| Mounted as | Files/Env vars | Files/Env vars |
| Auto-updates | Yes (volumes) | Yes (volumes) |

## Security Best Practices

1. **Enable encryption at rest** for Secrets in production
2. **Use RBAC** to restrict access to Secrets
3. **Use external secret management** (Vault, AWS Secrets Manager) for production
4. **Never log** Secret values
5. **Rotate Secrets** regularly
6. **Use separate Secrets** per application/environment

## Common Issues

**ConfigMap not found:**
- Check name spelling
- Verify ConfigMap exists: `kubectl get configmap`

**Secret data not visible:**
- Decode base64: `echo <value> | base64 --decode`

**Pods not getting updated config:**
- Environment variables require Pod restart
- Volume mounts update automatically (up to 1 minute delay)

## Challenge Exercises

1. Create a ConfigMap with multiple configuration files and mount them all in a Pod
2. Create a Secret using a TLS certificate and mount it in an nginx Pod
3. Create a Deployment that uses different ConfigMaps for different environments (dev/staging/prod)

## Next Steps

Proceed to [Lab 06 - Persistent Volumes](../lab-06/README.md) to learn about persistent storage in Kubernetes.
