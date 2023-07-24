Retrieve namespace objects from the cluster.  
# Syntax

> #### Get-Namespaces  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Retrieve namespace objects from the cluster.  

See the [[example output|Get–Namespaces#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. List all of the namespaces for the active cluster config**
> #### Get-Namespaces  
> * Using aliasing, the above can be shortened to  
    `ksgns`  

**2. Get all of the namespaces for the active cluster config that have an 'Active' phase**
> #### Get-Namespaces -FieldSelector 'status.phase=Active'  
> * Using aliasing, the above can be shortened to  
    `ksgns -fs 'status.phase=Active'`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#non-namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sNamespace  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/0ee5b9c5-f578-4cf1-8e34-0239f2cc48c1)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* status.phase  


# Notes
K8sShell includes the following alias for **Get-Namespaces**:
* ksgns    


# Related  
- [[Remove–Namespace]]  