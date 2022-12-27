## Kubernetes Part
The problem is that we cannot use ReplicaSets, as it treats all pods with the same IP and Ports, so the workload will be sent to all pods together (or selectively if using LoadBalancer), and we cannot distinguish which is proxy0, proxy1, and so on. Also, the LoadBalancer can only create replicas based on CPU or Memory Usage (metrics available in the metrics-server), so we cannot create replicas based on the latency. One possible alternative is to deploy each proxy to a different service, and manually create new replicated services somehow (by admin? And admin needs to monitor the latency as well). Another possible solution is to use StatefulSets, but still in research and not sure if it works. Below are some steps if using StatefulSets:
1. Use **StatefulSets** to deploy each pod \
https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/ 
2. Mount each pod to **persistent storage**, this should benefit later-on synchronization (**not sure**) \
https://kubernetes.io/docs/concepts/storage/persistent-volumes/ 
3. Different from ReplicaSets, in StatefulSets, each pod can have "unique network identifiers", but need to apply **Headless Service** first \
https://kubernetes.io/docs/concepts/services-networking/service/#headless-services \
https://redhat-scholars.github.io/kubernetes-tutorial/kubernetes-tutorial/statefulset.html#_stable_network_identities 
4. Can use **ConfigMaps** to pass in env variables without recompiling the image \
https://kubernetes.io/docs/concepts/configuration/configmap/

> Some readings that I think are helpful: \
http://service.qbjavawa.top/time/analysisKubernete.html \
https://time.geekbang.org/column/article/14252

## Rust Part
Need to assume each server can only communicate with each other with TCP messages. Since each server is in an **isolated** pod, they cannot share files or communicate without using the network. 
1. If we are using the "pgdump" way, we need to make sure the new replica can get the dump file in some way.
2. With that said, however, we may try to use persistent volume, which mounts pods storage to the local disk, but not sure if this will work.
3. How can the admin know that the new replica is started and waiting for connection?
4. Do they allow such high latency in waiting for data synchronization? -> possibly see **xtrabackup** below
## Both Parts
Need a way to copy data from existing pods, the "admin" method has huge latency, also not sure if it works if each server is isolated in a pod. On possible alternatives: 
> https://docs.percona.com/percona-xtrabackup/2.4/ \
> My understanding is that the existing nodes slow down the transactions for the replicas to catch up, but if we choose this method:
1. Kubernetes part needs to make sure this works in a separate service and can manage the proxy pods
2. Rust part needs to make sure it works without k8s first (but need to keep in mind that each server is isolated)

## Dec 27th Meeting
1. **ReplicaSet** 
- All replicas share the same IP and port
- Although each pod under the service has an individual IP, it is not fixed and cannot be located from the outside.
- Traffic must go through the service, and the service uses a load balancing policy to decide traffic forwarding.
![](https://miro.medium.com/max/1400/1*amxEBSza0aIqpOiOAyJSkg.png)
2. **StatefulSet + Headless Service**
- Headless: The service will not have an IP, so the traffic will not go to the service, and no load-balancing.
- Each pod under the service is assigned a fixed domain name, can use DNS lookup to locate the corresponding IP.
- The service can detect cpu/memory usage and auto-scale the replicas
3. **Volumes/Persistent Volumes** 
- Mount directories to local disk/cloud -> Share files between pods, keep data after crash recovery
![](https://miro.medium.com/max/1400/1*QrSDTMp-x8AZJYdQNdWacw.jpeg)
4. **Percona XtraBackup**
- A hot-sync tool for MySql DB. Two processes: one copies the transaction log for a snapshot, the other buffers new queries after the snapshot. The program exits after the sync is finished.
- Can be deployed in another pod (has documentation on this: https://docs.percona.com/percona-xtrabackup/2.4/installation/docker.html)
- Can share transaction logs using Persistent Volumes
