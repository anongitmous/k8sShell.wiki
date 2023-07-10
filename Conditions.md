Many objects in Kubernetes have status objects associated with them, and of those, certain ones have conditions which can be queried. For example, pod objects have an array of [[PodConditions|https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions]]. Of the objects currently surfaced by K8sShell, the objects returned by the following have conditions associated with their status:
* [[Get–Deployments]]
* [[Get–Jobs]]
* [[Get–Nodes]]
* [[Get–PersistentVolumeClaims]]
* [[Get–Pods]]
* [[Get–Svcs]]

The functionality for enumerating and querying these conditions is consistent across the board. Each type exposes slightly different information.
![Conditions](https://github.com/anongitmous/k8sShell/assets/25258587/74d85f8e-97a5-4c27-876c-71a311a8eb3b)  


![V1K8sConditionMetaSpecObject](https://github.com/anongitmous/k8sShell/assets/25258587/bb94edf9-ac3b-4eb8-9e6d-f7990470da13)
