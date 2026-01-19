# Deployment Commands Reference

## Setup Minikube Cluster

```bash
minikube start
```

## Option 1: Deploy with Pods

### Deploy Voting App
```bash
kubectl create -f voting-app-pod.yaml
kubectl create -f voting-app-service.yaml
```

### Deploy Redis
```bash
kubectl create -f redis-pod.yaml
kubectl create -f redis-service.yaml
```

### Deploy PostgreSQL
```bash
kubectl create -f postgres-pod.yaml
kubectl create -f postgres-service.yaml
```

### Deploy Worker
```bash
kubectl create -f worker-app-pod.yaml
```

### Deploy Result App
```bash
kubectl create -f result-app-pod.yaml
kubectl create -f result-app-service.yaml
```

### Verify and Access Services
```bash
# Check status
kubectl get pods,svc

# Access voting app
minikube service voting-service --url

# Access result app
minikube service result-service --url
```

---

## Option 2: Deploy with Deployments (Recommended)

### Clean Up Previous Resources (if needed)
```bash
kubectl delete pods --all
kubectl delete svc --all
```

### Deploy All Services
```bash
# Voting App
kubectl create -f voting-app-deploy.yaml
kubectl create -f voting-app-service.yaml

# Redis
kubectl create -f redis-deploy.yaml
kubectl create -f redis-service.yaml

# PostgreSQL
kubectl create -f postgres-deploy.yaml
kubectl create -f postgres-service.yaml

# Worker
kubectl create -f worker-app-deploy.yaml

# Result App
kubectl create -f result-app-deploy.yaml
kubectl create -f result-app-service.yaml
```

### Access Applications
```bash
# Get voting service URL
minikube service voting-service --url

# Get result service URL
minikube service result-service --url
```

---

## Scaling Operations

### Scale Voting App
```bash
# Scale to 3 replicas
kubectl scale deployment voting-app-deploy --replicas=3

# Verify scaling
kubectl get deployments

# Watch pods being created
kubectl get pods -w
```

---

## Useful Commands

### Monitoring
```bash
# View all resources
kubectl get all

# View pods with labels
kubectl get pods --show-labels

# View detailed pod information
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs
```

### Debugging
```bash
# Check pod status
kubectl get pods

# View pod events
kubectl describe pod <pod-name>

# Execute commands in pod
kubectl exec -it <pod-name> -- /bin/sh
```

### Cleanup
```bash
# Delete specific resources
kubectl delete -f <filename>.yaml

# Delete all pods
kubectl delete pods --all

# Delete all services
kubectl delete svc --all

# Delete all deployments
kubectl delete deployments --all

# Stop Minikube
minikube stop

# Delete Minikube cluster
minikube delete
```

---

## Important Notes

1. **PostgreSQL Version**: Use `postgres:9.4` for compatibility with worker authentication
2. **Label Matching**: Ensure pod labels match service selectors
3. **Pod vs Deployment**: Deployments provide better scalability and self-healing capabilities
4. **Port Access**: Use `minikube service` command to get accessible URLs on localhost
