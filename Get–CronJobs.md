Get cron job object(s) from the cluster.  
# Syntax

> #### Get-CronJobs  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Get all cron jobs from the cluster.  

See the [[example output|Get–CronJobs#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get all cron jobs according to the currently active cluster configuration**
> #### Get-CronJobs  
> * If the current namespace is `$null` or `''`, then this will return all cron jobs across all namespaces  
> * Using aliasing, the above can be shortened to  
    `ksgcj`  

**2. Get all cron jobs according to the currently active cluster configuration with a namespace override of 'foo'**
> #### Get-CronJobs -Namespace 'foo'  
> * Using aliasing, the above can be shortened to  
    `ksgcj -ns 'foo'`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sCronJob  
Mtf.Kubernetes.Models.V1K8sCronJobWatch  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  

# Notes
K8sShell includes the following alias for **Get-CronJobs**:
* ksgcj    


# Related  
- [[Remove–CronJob]]  
- [[Get–Pods]]  