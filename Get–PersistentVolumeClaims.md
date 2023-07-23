List the persistent volume claims on a cluster.  
# Syntax

> #### Get-PersistentVolumeClaims  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
List the persistent volume claims on a cluster.  

See the [[example output|Get–PersistentVolumeClaims#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. List all of the persistent volume claims for the currently active cluster configuration**
> #### Get-PersistentVolumeClaims  
> * Using aliasing, the above can be shortened to  
    `ksgpvc`  

**2. List the persistent volume claim for the currently active cluster configuration that is named 'my_volume_claim'**
> #### Get-PersistentVolumeClaims -FieldSelector 'metadata.name=my_volume_claim'  
> * Using aliasing, the above can be shortened to  
    `ksgpvc -fs 'metadata.name=my_volume_claim'`  

**3. List the persistent volume claim(s) for the currently active cluster configuration that are in the namesace 'foo'**
> #### Get-PersistentVolumeClaims -Namespace 'foo'  
> * Using aliasing, the above can be shortened to  
    `ksgpvc -ns 'foo'`  

**4. List the persistent volume claim(s) for the currently active cluster configuration that have a particular controller uid**  
> #### Get-PersistentVolumeClaims -LabelSelector 'controller-uid=e5e9175f-14f9-49b1-8f2e-375a564b10f1'  
> * Using aliasing, the above can be shortened to  
    `ksgpvc -ls 'controller-uid=e5e9175f-14f9-49b1-8f2e-375a564b10f1`  

**5. List the persistent volume claim(s) for the currently active cluster configuration that have the access mode of Read Write Once**  
> #### Get-PersistentVolumeClaims | Where-Object {$_.Access -eq 'RWO'}   
> * Using aliasing, the above can be shortened to  
    `ksgpvc | ? {$_.Access -eq 'RWO'}`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sPersistentVolumeClaim  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/4b882b13-469f-4043-ae51-e2b08296888f)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  


# Notes
K8sShell includes the following alias for **Get-PersistentVolumeClaims**:
* ksgpvc  


# Related  
- [[Remove–PersistentVolumeClaim]]  