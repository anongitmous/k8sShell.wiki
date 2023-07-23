List the persistent volumes on a cluster.  
# Syntax

> #### Get-PersistentVolumes  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
List the persistent volumes on a cluster.  

See the [[example output|Get–PersistentVolumes#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. List all of the persistent volumes for the currently active cluster configuration**
> #### Get-PersistentVolumes  
> * Using aliasing, the above can be shortened to  
    `ksgpv`  

**2. List the persistent volume for the currently active cluster configuration that is named 'my_volume'**
> #### Get-PersistentVolumes -FieldSelector 'metadata.name=my_volume'  
> * Using aliasing, the above can be shortened to  
    `ksgpv -fs 'metadata.name=my_volume'`  

**3. List the persistent volume(s) for the currently active cluster configuration that are in any of 'us-east-2a', 'us-east-2b', or 'us-east-2c'**  
> #### Get-PersistentVolumes -LabelSelector 'topology.kubernetes.io/zone in (us-east-2a, us-east-2b, us-east-2c)'  
> * Using aliasing, the above can be shortened to  
    `ksgpv -ls 'topology.kubernetes.io/zone in (us-east-2a, us-east-2b, us-east-2c)'`  

**4. List the persistent volume for the currently active cluster configuration that have the access mode of Read Write Once**  
> #### Get-PersistentVolumes | Where-Object {$_.Access -eq 'RWO'}   
> * Using aliasing, the above can be shortened to  
    `ksgpv | ? {$_.Access -eq 'RWO'}`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  


# Outputs
Mtf.Kubernetes.Models.V1K8sPersistentVolume  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/1e0ccf20-6bc7-45f3-8339-c90c015859e1)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  


# Notes
K8sShell includes the following alias for **Get-PersistentVolumes**:
* ksgpv    


# Related  
- [[Remove–PersistentVolume]]  