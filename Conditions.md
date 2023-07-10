Many Kubernetes objects expose status objects, and of those, certain ones have conditions which can be queried. For example, pod objects have an array of [[PodConditions|https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions]]. Of the objects currently surfaced by K8sShell, the objects returned by the following have conditions associated with their status:
* [[Get–Deployments]]
* [[Get–Jobs]]
* [[Get–Nodes]]
* [[Get–PersistentVolumeClaims]]
* [[Get–Pods]]
* [[Get–Svcs]]

The functionality for enumerating and querying these conditions is consistent across the board, and is exposed by an interface which conforms to the following:  
![V1K8sConditionMetaSpecObject](https://github.com/anongitmous/k8sShell/assets/25258587/bb94edf9-ac3b-4eb8-9e6d-f7990470da13)  

Which in turn, is itself built upon the following conditions-based support objects:  
![Conditions](https://github.com/anongitmous/k8sShell/assets/25258587/74d85f8e-97a5-4c27-876c-71a311a8eb3b) 

What this means is that all objects (and any objects derived from them) returned from any of the above-enumerated cmdlets support all of the above methods.  

# Examples
## Display All Conditions for All Pods in the Prometheus Namespace that Match 'server'
`Get-Pods -ns prometheus | ? {$_.Name -match 'server'} | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
displays the following:  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/d3585adc-72be-433e-9db6-eae3dd9ba17a)  

The portion of the above pipeline that is concerned with conditions, could be reused with any of the above-enumerated cmdlets:  
* `Get-Deployments | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-Jobs | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-Nodes| % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-PersistentVolumeClaims | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-Svcs | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  