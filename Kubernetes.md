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

However, putting URL is fine, but a username and password in plain text format need to be avoided. -> Kubernetes Secret will help

Secret -> to store secret data (credentials) in base 64 encoded format

## Volume:
Data storage (in database pod) -> if pod get restored, data is gone -> bad -> Kubernetes Volumes will help

Volumes -> attach physical storage on a hard dived to your pod -> the storage can be on the same local machine or remote storage (maybe outside Kubernetes cluster)

Kubernetes does not manage data persistence -> needs to backing up, replicate, managing by the user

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




