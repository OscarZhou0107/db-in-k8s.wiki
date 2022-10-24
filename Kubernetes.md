# Kubernetes Components:

## Node & Pods:  
Node is a simple server.   
The pod is the smallest unit of Kubernetes    
- abstraction over a container -> pod creates the container's running environment or a layer on top of the container  
- mean to run one application container (main + helper is ok) inside of it  


virtual network -> each pod gets its own IP address for communication  
ephemeral -> pod/container can die easily if the application crash inside or maybe the server(Node) run out of resources, will get a new pod with a new IP address on recreation 

## Service and Ingress:
Service is a permanent IP address that can be attached to each pod.

In order for your application accessible through the browser, an external service has to be established, it opens communication from external sources. (Internal service / External service)

Ingress (better Node+port HTTP names) does the forwarding to the service.


## ConfigMap and Secret:
example: Node(my-app_pod, db_pod)

Database URL is usually in the built application. -> if changed, the updating process to container and pods is complicated especially for smaller changes. -> Kubernetes ConfigMap will help

ConfigMap -> external configuration of your application -> only needs to change the ConfigMap

However, putting a URL is fine, but a username and password in plain text format need to be avoided. -> Kubernetes Secret will help

Secret -> to store secret data (credentials) in base 64 encoded format
```
➜  ~ echo -n 'username' | base64
dXNlcm5hbWU=
```
<img width="297" alt="截屏2022-10-23 下午2 59 50" src="https://user-images.githubusercontent.com/64731429/197410580-eb17f7b2-bfef-41dd-bb84-0b737ab5b257.png">


## Volume:
Data storage (in database pod) -> if pod get restored, data is gone -> bad -> Kubernetes Volumes will help

Volumes -> attach physical storage on a hard dived to your pod -> the storage can be on the same local machine or remote storage (maybe outside Kubernetes cluster)

Kubernetes does not manage data persistence -> needs to back up, replicate, managing by the user

If one application pod died, the user browser has downtime that it cannot access the application -> Kubernetes replication on multiple servers helps -> the replicated application pod has the same service (permanent IP address) as the original one

Service -> load balancer, forward the request to the least busy application pod

The replicated application is not a new pod -> a blueprint for my application pod and specify how many replicas need to be run -> blueprint named deployments (for scale up and scale down the number of replicas per pod)

<img width="778" alt="截屏2022-10-23 上午12 18 07" src="https://user-images.githubusercontent.com/64731429/197373523-1dc4042e-e769-4af8-9716-a4f3c9bd9d63.png">

Database pod will be replicated but not through deployment. Since database pod replicas are accessing one chunk of memory need to record states (r/w) -> data inconsistency -> Kubernetes StatefulSet will help. (for applications like databases) -> make sure database r/w is synchronized with data consistency

StatefulSet is super difficult -> DB is often hosted outside of the Kubernetes cluster. (avoid stateful applications)

# Kubernetes Architecture:

## Node process:

Node 1(my-application pod, DB pod) -> each Node has multiple pods on it -> aka. worker nodes

Three processes:
1. Container Runtime (ex. docker)

2. Kubelet (for scheduling the pods & containers underneath)
-> has an interface with container runtime and the node itself  
-> take the configuration run and starts the pod with a container inside, assigning resources

3. Kube proxy (forwarding request from services to pods)
-> communication also works in performance with low overhead (send request from application to the same node, avoiding network overhead to other machines)

## Master processes:
How to schedule pods? How to monitor? How to re-schedule/re-start the pod? How to join a new Node? -> (to control cluster state & worker nodes)

Four processes:   
1. API server   
-> user wants to deploy a new application in a Kubernetes cluster  
-> cluster gateway for the initial request for any updates into the cluster or even queries from the cluster   
-> cluster gatekeeper for authentication  


2. scheduler   
-> schedule new pod, start application pod on one of the worker nodes  
-> look at the request, see how many resources your application has, find the worker node and see the most available resource node  
-> scheduler decides which Node new pod should be scheduled, tell the Kublet, Kubelet executes the request   

3. Controller manager  
-> nodes death detection, crushing of pods, trying to recover the cluster state   
-> then tell the scheduler to reschedule the pods  

4. etcd  
-> key-value store -> cluster brain  
-> a change in the cluster, it will get stored in the key-value store  
-> all information is stored here (except the actual application data, but everything else clusters state information)   

Kubernetes cluster is usually made up of multiple masters, each master node runs its master process, Api server with load balance and etcd distributes storage across all master nodes.


# Minikube and Kubectl

## Minikube 
-> 1 Node k8s cluster (Master processes & worker processes run on one machine)  
-> create a virtual box on your laptop, and Node runs inside the virtual box   

## kubectl
-> command line tool for k8s cluster  
-> interact with the master process API server   
-> work for not only minikube cluster, but also the cloud cluster / any k8s cluster  

Kubectl for configuring the minikube cluster  
minikubectl for start up/deleting the cluster

```
kubectl get nodes
kubectl get pod
kubectl get services
```

```
kubectl create deployment nginx-depl --image=nginx # -> blueprint for creating pods, most basic configuration for deployment (name + image)
kubectl get replicaset # -> managing replicas of a pod
```

Layers of abstraction:  
Deployment manages replicaset manages all replicas of the pod, pod is the abstraction of the container

```
kubectl edit deployment nginx-depl # -> edit deployment configuration file for image name, terminating the old image, creating a new one (automatically update)
```

Debug pod:
```
kubectl logs [pod_name]
kubectl describe pod [pod_name] / kubectl describe service [service_name]
kubectl exec -it [pod_name] -- bin/bash # -it for interactive terminal, container terminal
```

Delete deployment:
```
kubectl delete deployment [deployment_name]
```
Use config file for CRUD:
```
kubectl apply -f [filename] # take the configuration file as input and create/update pod
kubectl delete -f [filename] # delete the pod with configuration file
```

## Yaml configuration file in k8s
3 parts:
1. metadata - (name, labels ...)
2. specification 
3. status -> automatic generated, k8s update status automatically, get data from etcd (etcd holds the current state of any K8s component)
'''
kubectl get deployment nginx-deployment -o yaml > nginx-deployment-result.yaml
'''


Blueprint for pods:   
-> The template has its own metadata and spec section -> applies to Pod 

Labels & selectors:  
-> used for connecting components (key-value pair)  
-> Deployment matches all labels using selector <-> Pods' labels  
-> Services's selector app name <-> deployment labels  
-> Services' port for communication -> target port to the pod needs to match  
<img width="987" alt="截屏2022-10-23 下午2 24 29" src="https://user-images.githubusercontent.com/64731429/197409170-2e57e3a2-aaf2-4cc1-9ed1-c186275d4e48.png">

# Kubernetes Namespaces:  
-> virtual cluster inside a cluster  


Why need Namespaces:    
-> default namespace will be filed with different components, difficult to have an overview of what is inside, group resources based on namespaces      
-> to avoid conflict -> one team deploys one application, another team deploys another application that has different resources, but the same name and the first deployment will be overridden   
-> resource sharing (staging and development) -> reuse some components in both environments -> blue/green deployment (versions of application is different)   
-> limit resources and access to namespaces when working with multiple teams -> give access to only their own namespaces, no access to the other team's -> less interfering   


** Each namespace needs to have its own secret and configmap    
** service can be used as db_url: name.namespace (ie. mysql-service.database)  
** something like volume & node cannot make them isolated to namespaces  
```
kubectl api-resources --namespaced=false 
kubectl api-resources --namespaced=true 
```



```
kubectl get namespace 
default           Active   3h35m
kube-node-lease   Active   3h35m
kube-public       Active   3h35m
kube-system       Active   3h35m
```

Kube-system -> system processes, master and Kubectl processes  
Kube-public -> publicly accessible data, configmap (with cluster information)   
Kube-node-lease -> heartbeats of nodes, determine the availability of the node  
default -> resources you create are located here. 

```
kubectl create namespace [name]
# or through the configuration file
```

Create a component in a Namespace:
-> if no namespace is defined in configmap, it creates a default Namespace.

```
kubectl get configmap
kubectl get configmap -n default

kubectl apply -f [config.yaml] --namespace=[namespace_name]

## or add in metadata add namespace attribute: namespace: [namespace_name]
kubectl get configmap -n [namespace_name]
```

change the active namespace with kubens:   
-> `kubens` active namespace will be highlighted    
-> `kubens [namespace_name]` change active namespace    




# Kubernetes Ingress

External Service vs. Ingress -> external service is ok for test cases, but not for the final product, better to have a domain name and secured connection using https. 

External service example:  
<img width="420" alt="截屏2022-10-23 下午5 55 48" src="https://user-images.githubusercontent.com/64731429/197420076-6d917c13-7b90-475a-9661-ca4de291b66f.png">

Ingress example:  
<img width="510" alt="截屏2022-10-23 下午5 55 56" src="https://user-images.githubusercontent.com/64731429/197420079-1b4cb6e5-878a-4456-b696-3b33ced2eaf1.png">

it contains routing rules:  
-> for that [host] needs to map in order to forward request to an internal service [serviceName], internal service port  
-> paths is the url path and can be define here  

Host:  
-> hast to be valid domain address  
-> map domain name to Node's IP address, which is the entrypoint  


## Ingress Controller:  
-> another pods run on the node, evaluates and process ingress rule, manage the redirections, entry point of external request   
-> third-party implementations (ie. K8s Nginx Ingress Controller)  
-> needs to configure some kinds of entry point (proxy server) if not using given cloud load balancer  
```
minikube addons enable ingress # automatically starts the K8s Nginx implementation of Ingress controller
```
<img width="537" alt="截屏2022-10-23 下午6 17 56" src="https://user-images.githubusercontent.com/64731429/197420807-3fb96c53-19c1-42cf-b3d5-547c030aaf20.png">



## example - Kubernetes-dashboard
1. initialize kubernetes-dashboard
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.4.0/aio/deploy/recommended.yaml
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep eks-admin | awk '{print $1}')
```
2. apply config file & map the IP address with the domain name
<img width="543" alt="截屏2022-10-23 下午6 35 11" src="https://user-images.githubusercontent.com/64731429/197421519-9a635cca-8bef-4a6a-b31b-b3d5d7a0fc1c.png">
<img width="541" alt="截屏2022-10-23 下午6 35 20" src="https://user-images.githubusercontent.com/64731429/197421522-15886982-245c-4b4c-a339-fec15f8b887e.png">









