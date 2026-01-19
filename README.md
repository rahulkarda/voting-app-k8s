# Microservice Voting Application

A simple microservices-based voting application demonstrating Kubernetes concepts including Pods, Deployments, Services, ReplicaSets, and Scaling using Minikube.

## Architecture

This application consists of five interconnected microservices:

| Service      | Technology | Purpose |
| ------------ | ---------- | ------- |
| voting-app   | Python     | Frontend for users to vote |
| result-app   | Node.js    | Frontend to display voting results |
| redis        | Redis      | In-memory database for vote caching |
| db           | PostgreSQL | Persistent database for storing votes |
| worker       | .NET       | Background worker processing votes |

### Application Flow

```
User → Voting App → Redis → Worker → PostgreSQL → Result App → User
```

1. Users cast their vote (Cats vs Dogs) via the **Voting App**
2. Votes are temporarily stored in **Redis** (in-memory cache)
3. The **Worker** service pulls votes from Redis
4. Worker processes and stores votes in **PostgreSQL** database
5. **Result App** displays real-time voting results from PostgreSQL

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd voting-app
   ```

2. **Start Minikube cluster**
   ```bash
   minikube start
   ```

## Deployment Options

### Option 1: Deploy with Pods

Deploy individual pods and services:

```bash
# Voting App
kubectl create -f voting-app-pod.yaml
kubectl create -f voting-app-service.yaml

# Redis
kubectl create -f redis-pod.yaml
kubectl create -f redis-service.yaml

# PostgreSQL
kubectl create -f postgres-pod.yaml
kubectl create -f postgres-service.yaml

# Worker
kubectl create -f worker-app-pod.yaml

# Result App
kubectl create -f result-app-pod.yaml
kubectl create -f result-app-service.yaml
```

### Option 2: Deploy with Deployments (Recommended)

Deploy using Kubernetes Deployments for better scalability and management:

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

## Accessing the Application

### Get Service URLs

```bash
# Voting App URL
minikube service voting-service --url

# Result App URL
minikube service result-service --url
```

Open the URLs in your browser:
- **Voting App**: Vote for Cats or Dogs
- **Result App**: View real-time voting results

## Kubernetes Operations

### View Resources

```bash
# View all pods and services
kubectl get pods,svc

# View deployments
kubectl get deployments

# View pod details
kubectl describe pod <pod-name>
```

### Scaling Deployments

Scale the voting app to handle more traffic:

```bash
# Scale to 3 replicas
kubectl scale deployment voting-app-deploy --replicas=3

# Verify scaling
kubectl get deployments
```

### View Logs

```bash
# View logs for a specific pod
kubectl logs <pod-name>

# Follow logs in real-time
kubectl logs -f <pod-name>
```

### Cleanup

```bash
# Delete all pods
kubectl delete pods --all

# Delete all services
kubectl delete svc --all

# Delete all deployments
kubectl delete deployments --all

# Stop Minikube
minikube stop
```

## Configuration Details

### Services

- **voting-service**: NodePort service exposing port 30004
- **result-service**: NodePort service exposing port 30005
- **redis**: ClusterIP service on port 6379
- **db**: ClusterIP service on port 5432

### Important Notes

1. **PostgreSQL Version**: Uses `postgres:9.4` for compatibility with the worker application's authentication mechanism
2. **Label Matching**: Ensure pod labels match service selectors for proper routing
3. **Minikube Port Mapping**: The `minikube service` command creates a tunnel with dynamically assigned ports on localhost

## Troubleshooting

### Worker Pod CrashLoopBackOff

If the worker pod shows `CrashLoopBackOff`, ensure:
- PostgreSQL is using version `9.4` (authentication compatibility)
- PostgreSQL service and pod labels match correctly
- Both Redis and PostgreSQL services are running

### Service Not Reachable

If `minikube service` shows "service not available":
- Verify pod labels match service selectors
- Check pods are in `Running` state: `kubectl get pods`
- Ensure deployments have correct template labels

### Checking Pod Status

```bash
# View pod status
kubectl get pods

# View detailed pod information
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>
```

## Learning Objectives

This project demonstrates:
- Creating and managing Kubernetes Pods
- Deploying applications using Deployments
- Exposing services with NodePort and ClusterIP
- Scaling applications with ReplicaSets
- Inter-service communication in Kubernetes
- Using Minikube for local development
- Microservices architecture patterns

## Contributing

Feel free to fork this repository and submit pull requests for any improvements.

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

Based on the example voting application from [Kubernetes documentation](https://kubernetes.io/) and [KodeKloud](https://kodekloud.com/).
