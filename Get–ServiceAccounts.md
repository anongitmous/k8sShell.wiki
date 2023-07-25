Retrieve the service account objects.  
# Syntax

> #### Get-ServiceAccounts  
> [[[\<K8sShellCommonParameters>|Common Parameters#?]]]  
> [\<CommonParameters>]  

# Description
Retrieve the service account objects.  

See the [[example output|Get–ServiceAccounts#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get all of the service accounts according to the currently active cluster configuration**
> #### Get-ServiceAccounts  
> * If the default namespace is `$null` or `''`, then all service accounts from all namespaces will be returned.
> * Using aliasing, the above can be shortened to  
    `ksgsa`  

**2. Display all of the service accounts with a secret count greater than 0 according to the currently active cluster configuration**
> #### Get-ServiceAccounts | Where-Object {$_.Secrets -gt 0}  
> * Using aliasing, the above can be shortened to  
    `ksgsa | ? {$_.Secrets -gt 0}`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sServiceAccount  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/1d0fd39e-dab0-4684-8ce6-b0e417ddb340)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  

# Notes
K8sShell includes the following alias for **Get-ServiceAccounts**:
* ksgsa    


# Related  
- [[Remove–ServiceAccount]]  