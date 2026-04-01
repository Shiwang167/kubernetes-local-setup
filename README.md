\# Kubernetes Local Cluster Setup



A local Kubernetes deployment with MongoDB

and Mongo Express using Docker Desktop.



\## Files

\- mongo-deployment.yaml → MongoDB pod and ClusterIP service

\- mongoexpress-deployment.yaml → Mongo Express pod and NodePort service

\- nginx-deployment.yaml → Nginx deployment with 2 replicas



\## Prerequisites

\- Docker Desktop with Kubernetes enabled

\- kubectl installed



\## How to Run



\### Create secret file manually (not included for security)

Create mongo-secret.yaml with your credentials:

```yaml

apiVersion: v1

kind: Secret

metadata:

&#x20; name: mongo-secret

&#x20; namespace: default

type: Opaque

stringData:

&#x20; mongo-username: yourpassword

&#x20; mongo-password: yourpassword

```



\### Apply in this order

kubectl apply -f mongo-secret.yaml

kubectl apply -f mongo-configmap.yaml

kubectl apply -f mongo-deployment.yaml

kubectl apply -f mongoexpress-deployment.yaml

