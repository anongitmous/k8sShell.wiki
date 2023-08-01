Get job objects.  
# Syntax

> #### Get-K8sJobs
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Get job objects.  

See the [[example output|Get–K8sJobs#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get the jobs from the current cluster and namespace**
> #### Get-K8sJobs  
> * Using aliasing, the above can be shortened to  
    `ksgj`  

**2. Display every container log for newly-created jobs**
> #### Get-K8sJobs -Watch Added | ? {$_.StatusIs('Active')} | Get-Pods | Get-Containers | Show-Logs  
> * Start watching for newly added job events  
> * Filter on those events where the status is Active  
> * Get the pod object(s) associated with the job  
> * Get the pod's container(s)  
> * Display the logs for each container
> * Using aliasing, the above can be shortened to  
    `ksgj -w Added | ? {$_.StatusIs('Active')} | ksgp | ksgc | ksdl`  
> * To save the logs, simply substitute [[Save–Logs]] for [[Show–Logs]] in the above

# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sJob  
Mtf.Kubernetes.Models.V1K8sJobWatch  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/c6fb2ad3-f945-49c3-ae6f-bfe1524dbf24)  

# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  
* status.successful


# Notes
K8sShell includes the following alias for **Get-K8sJobs**:
* ksgj  

📝 Due to a conflict with Microsoft's built-in 'Get-Job' cmdlet, this cmdlet's name was changed to 'Get-K8sJobs'.  

# Related  
- [[Remove–K8sJob]]  
- [[Get–Pods]]  