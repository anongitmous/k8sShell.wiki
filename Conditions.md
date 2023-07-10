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
## Display All Conditions for All Deployments/Jobs/Nodes/PersistedVolumeClaims/Pods/Services  
 ℹ️   In all that follows, [[Get–Deployments]], [[Get–Jobs]], [[Get–Nodes]], [[Get–PersistentVolumeClaims]], or [[Get–Svcs]] can be substituted for [[Get–Pods]]  
> `Get-Pods | % {$_.GetAllConditions() | ft`  

Will display output similar to the following (truncated)
![image](https://github.com/anongitmous/k8sShell/assets/25258587/a2d167d5-a99c-4445-8429-6f4f9d520c2d)  

To get the counts of the various combinations of `Type`, `Status`, `Msg`, and `Reason` fields sorted by descending `Count`, execute:
> `Get-Pods | % {$_.GetAllConditions()} | group Type, Status, Msg, Reason | sort Count -Descending | ft Name, Count`  

which will display output similar to the following:
![image](https://github.com/anongitmous/k8sShell/assets/25258587/fc5a1683-317c-4773-88ce-2b6bc4d3327a)

A slightly shorter pipeline with a more compact form, but essentially the same information (only `Msg` is missing), can be achieved via:
> `Get-Pods | % {$_.GetAllConditions()} | group | sort Count -Descending | ft Name, Count`  

![image](https://github.com/anongitmous/k8sShell/assets/25258587/28c6d757-7ee1-4d5d-9624-9278f3c35c0b)
* This compact format has the fields `Type:Status:Reason` in string form
* `?` indicates that the underlying API returned either a null or empty value for a given field

![image](https://github.com/anongitmous/k8sShell/assets/25258587/d3585adc-72be-433e-9db6-eae3dd9ba17a)  


`Get-Pods | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`

The portion of the above pipeline that is concerned with conditions, could be reused with any of the above-enumerated cmdlets:  
* `Get-Deployments | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-Jobs | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-Nodes| % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-PersistentVolumeClaims | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  
* `Get-Svcs | % {$_.GetAllConditions() | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | Sort-Object -Property Resource | ft`  