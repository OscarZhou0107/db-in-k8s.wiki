## Kubernetes Part
1. Use **StatefulSets** to deploy each pod \
https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/ 
2. Mount each pod to **persistent storage**, this should benefit later-on synchronization (**not sure**) \
https://kubernetes.io/docs/concepts/storage/persistent-volumes/ 
3. Different from ReplicaSets, in StatefulSets, each pod can have "unique network identifiers", but need to apply **Headless Service** first \
https://kubernetes.io/docs/concepts/services-networking/service/#headless-services \
https://redhat-scholars.github.io/kubernetes-tutorial/kubernetes-tutorial/statefulset.html#_stable_network_identities 
## Rust Part
1. Need to assume each server can only communicate with each other with TCP messages. Since each server is in an **isolated** pod, they cannot share files or communicate without using the network. 
> - If we are using the "pgdump" way, we need to make sure the new replica can get the dump file in some way.
> - With that said, however, we may try to use persistent volume, which mounts pods storage to the local disk, but not sure if this will work.
> - How can the admin know that the new replica is started and waiting for connection?
> - Do they allow such high latency in waiting for data synchronization? -> possibly see **xtrabackup** below
## Both Parts
1. Need a way to copy data from existing pods, the "admin" method has huge latency, also not sure if it works if each server is isolated in a pod. On possible alternative: \
https://docs.percona.com/percona-xtrabackup/2.4/ \
My understanding is that the existing nodes slow down the transactions for the replicas to catch up, but if we choose this method:
> - Kubernetes part needs to make sure this works in a separate service and can manage the proxy pods
> - Rust part needs to make sure it works without k8s first (but need to keep in mind that each server is isolated)
