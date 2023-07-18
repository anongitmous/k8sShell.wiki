Returns ingress class objects.  
# Syntax

> #### Get-IngressClass  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Retrieve the [[ingress class|https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-class]] objects from the cluster.  

See the [[example output|Get–IngressClass#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Retrieve the ingress class objects from the cluster**
> #### Get-IngressClass  
> * Using aliasing, the above can be shortened to  
    `ksgic`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#non-namespaced-all]]  

# Outputs
Mtf.Kubernetes.Models.V1K8sIngressClass  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/2de2baac-c925-4cd4-ad8c-c3651b873ea2)  

# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name
* metadata.namespace  

# Notes
K8sShell includes the following alias for **Get-IngressClass**:
* ksgic    

# Related  
- [[Remove–IngressClass]]  