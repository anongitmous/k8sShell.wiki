Many Kubernetes objects expose status objects, and of those, certain ones have conditions which can be queried. For example, pod objects have an array of [[PodConditions|https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions]]. Of the objects currently surfaced by K8sShell, the objects returned by the following have conditions associated with their status:
* [[Get–Deployments]]
* [[Get–K8sJobs]]
* [[Get–Namespaces]]
* [[Get–Nodes]]
* [[Get–PersistentVolumeClaims]]
* [[Get–Pods]]
* [[Get–K8sServices]]

The functionality for enumerating and querying these conditions is consistent across the board, and is exposed by an interface which conforms to the following:  
![V1K8sConditionMetaSpecObject](https://github.com/anongitmous/k8sShell/assets/25258587/bb94edf9-ac3b-4eb8-9e6d-f7990470da13)  

Which in turn, is itself built upon the following conditions-based support objects:  
![Conditions](https://github.com/anongitmous/k8sShell/assets/25258587/74d85f8e-97a5-4c27-876c-71a311a8eb3b) 

What this means is that all objects (and any objects derived from them) returned from any of the above-enumerated cmdlets support all of the above methods. In addition, for the above-enumerated cmdlets, the default properties for each object returns the most recent condition.    

# Examples
 ℹ️   In all of the examples below, `GetAllConditions` is used. Any of `GetConditionsByAny`, `GetConditionsByMessage`, `GetConditionsByReason`, `GetConditionsByType`, `GetMostRecentCondition`, `GetMostRecentConditionByAny`, `GetMostRecentConditionByMessage`, `GetMostRecentConditionByReason`, `GetMostRecentConditionByType` may be substituted.  
 ℹ️   Analogously, [[Get–Deployments]], [[Get–K8sJobs]], [[Get–Namespaces]], [[Get–Nodes]], [[Get–PersistentVolumeClaims]], or [[Get–K8sServices]] can be substituted for [[Get–Pods]] in the below examples.  

## Display All Conditions for All Pods  

> `Get-Pods | % {$_.GetAllConditions()} | ft`  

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

## Display Conditions Along with Their Associated Resource  
* The above examples are useful for getting a general view and summary of the conditions extant within a cluster, but when there is a need to get the conditions associated with every resource of a given type in a cluster, all that is needed is to add a property to the output as in the following:  
> `Get-Pods | % {$_.GetAllConditions() | ? {$_ -ne $null} | Add-Member -NotePropertyName Resource -NotePropertyValue $_.Name -PassThru} | sort -Property Resource | ft`  

The following heavily truncated output gives an idea of what the output of the above might look like for [[Get–Pods]] (for all of the following example outputs, the uniquely identifying portions have been removed):
![image](https://github.com/anongitmous/k8sShell/assets/25258587/6672e02a-0a4d-4365-9cc5-5dcdf5122ec8)

For [[Get–K8sJobs]]  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/e274aba7-75fb-4fcb-9921-717fed89fdeb)  

For [[Get–Nodes]]  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/a3342317-667b-44c0-8367-84492814958d)

etc.



