1. Use **StatefulSets** to deploy each pod \
https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/ 
2. Mount each pod to **persistent storage**, this should benefit later-on synchronization (**not sure**) \
https://kubernetes.io/docs/concepts/storage/persistent-volumes/ 
3. Different from ReplicaSets, in StatefulSets, each pod can have "unique network identifiers", but need to apply **Headless Service** first \
https://kubernetes.io/docs/concepts/services-networking/service/#headless-services \
https://redhat-scholars.github.io/kubernetes-tutorial/kubernetes-tutorial/statefulset.html#_stable_network_identities 
4. Need a way to copy data from existing pods, the "admin" method has huge latency. On possible alternative: \
https://docs.percona.com/percona-xtrabackup/2.4/
