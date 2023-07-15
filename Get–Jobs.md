Get job objects.  
# Syntax

> #### Get-Jobs
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Get job objects.  

See the [[example output|Get–Jobs#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get the jobs from the current cluster and namespace**
> #### Get-Jobs  
> * Using aliasing, the above can be shortened to  
    `ksgj`  

**2. Display every container log for new jobs**
> #### Get-Jobs -Watch Added | ? {$_.StatusIs('Active')} | Get-Pods | Show-Logs  
> * Using aliasing, the above can be shortened to  
    `ksgj -w Added | ? {$_.StatusIs('Active')} | ksgp | ksdl`  

**3. \<Description>**  
> #### Get-Template \<any other parameters for this example>  
> * Note 1
> * Note 2  
> * Using aliasing, the above can be shortened to  
    `? | ?`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sJob  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/c6fb2ad3-f945-49c3-ae6f-bfe1524dbf24)  

# Supported Field Selectors
📝 - As of 06/2023  
* metadata.namespace
* metadata.name
* status.successful
  

# Notes
K8sShell includes the following alias for **Get-Jobs**:
* ksgj    

# Related  
- [[Get–Pods]]  