# How to deploy nging in kubernetes


source [How to deploy nging in kubernetes](https://www.geeksforgeeks.org/devops/how-to-deploy-nginx-in-kubernetes/#how-to-deploy-nginx-in-kubernetes-a-stepbystep-guide)

source [deploying nginx on kubernetes](https://medium.com/@muppedaanvesh/deploying-nginx-on-kubernetes-a-quick-guide-04d533414967)

all manifest are in manifests

## Deploying Kubernetes Nging Deployment adn Service Yaml Files:

``
kubectl apply -f Deployment.yaml
kubectl apply -f Service.yaml
``

## Check deployment

``
minikube service nginx-service
``

## How to Deploy Nging Pod in Kubernetes

``minikube delete
minikube start
``

### create Nging Pod Yaml and deploy

``kubectl apply -f nginx-pod.yaml``

verify pod

``kubectl get pods``

accesing nginx *

``kubectl port-forward nginx-pod 8080:80``

[localhost:8080](http://127.0.0.1:8080/)

### Kubernetes run Nginx Example

``kubectl run nginx --image=nginx --port=80``

#### After once executing we can check the pods and deployments with the following commands

``kubectl get pods
kubectl get deployments```

nging create but no deploy

### Scaling the application using replicaset

running the yaml
``
kubectl apply -f nginx-replicaset.yaml
kubectl apply -f nginx-svc.yaml
``

checking the running pods and sevices

``
kubectl get all
``

removing

``kubectl delete replicaset nginx-replicaset``

### Deployment

``
kubectl apply -f nginx-deploy.yaml
kubectl apply -f nginx-svc.yaml
``

check it
``kubectl get all``

removing

``kubectl delete deployment nginx-deployment
kubectl delete service nginx-svc``

## Statefull

``kubectl apply -f nginx-sts.yaml
kubectl apply -f nginx-svc.yaml
``

check if running

```kubectl get all``

if you want to access apply the first setting

``minikube service nginx-svc --url``

[localhost:8080](http://127.0.0.1:8080/)

### cleanup

``kubectl delete sts nginx-sts
kubectl delete service nginx-svc``

## Daaemonset

``
kubectl apply -f nginx-daemonset.yaml
kubectl apply -f nginx-svc.yaml
``

check running pods
``kubectl get all -l app=nginx``

if you want to access apply the first setting

``minikube service nginx-svc --url``

### cleanup daemonset

``kubectl delete daemonset nginx-daemonset
kubectl delete service nginx-svc``
