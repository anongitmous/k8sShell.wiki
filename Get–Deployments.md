Get cluster deployment objects.  
# Syntax

> #### Get-Deployments  
> [[[\<K8sShellCommonParameters>|Common Parameters#?]]]  
> [\<CommonParameters>]  

# Description
Get cluster deployment objects.  

See the [[example output|Get–Deployments#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get the deployments from the current cluster and namespace**
> #### Get-Deployments  
> * Using aliasing, the above can be shortened to  
    `ksgd`  

# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  

# Outputs
Mtf.Kubernetes.Models.V1K8sDeployment  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/d4aa9cf5-469e-4b01-ba1d-48597690e0d0)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.namespace  
* metadata.name  

# Notes
K8sShell includes the following alias for **Get-Deployments**:
* ksgd    


# Related  
- [[Remove–Deployment]]  
