# Commands
minikube start
kubectl create -f voting-app-pod.yaml
kubectl create -f voting-app-service.yaml
kubectl get pods,svc
minikube service voting-service --url
kubectl create -f redis-pod.yaml
kubectl create -f redis-service.yaml
kubectl create -f postgres-pod.yaml
kubectl create -f postgres-service.yaml
kubectl create -f worker-app-pod.yaml
kubectl create -f result-app-pod.yaml
kubectl create -f result-app-service.yaml
minikube service result-service --url
kubectl delete pods --all
kubectl delete svc --all
kubectl create -f voting-app-deploy.yaml
kubectl create -f voting-app-service.yaml
kubectl create -f redis-deploy.yaml
kubectl create -f redis-service.yaml 
kubectl create -f postgres-deploy.yaml 
kubectl create -f postgres-service.yaml
kubectl create -f worker-app-deploy.yaml
kubectl create -f result-app-deploy.yaml
kubectl create -f result-app-service.yaml
minikube service voting-service --url
minikube service result-service --url
kubectl scale deployment voting-app-deploy --replicas=3
kubectl get deployments
