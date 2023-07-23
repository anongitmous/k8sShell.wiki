Remove the Kubernetes persistent volume claim resource(s).
# Syntax

> #### Remove-PersistentVolumeClaim  
> [-PersistentVolumeClaims] <Mtf.Kubernetes.Models.V1K8sPersistentVolumeClaim[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes persistent volume claim resource objects from the cluster.  

See the [[example output|Remove–PersistentVolumeClaim#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all persistent volume claims from the currently-active cluster**
> #### Get-PersistentVolumeClaims | Remove-PersistentVolumeClaim  
> * The results from [[Get–PersistentVolumeClaims]] are piped into Remove-PersistentVolumeClaim    
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all persistent volume claims from all namespaces.  
> * Using aliasing, the above can be shortened to  
    `ksgpvc | ksrpvc`  


**2. Delete the persistent volume claim named 'my_pv_claim'**
> #### Get-PersistentVolumeClaims | Where-Object {$_.Name -match 'my_pv_claim'} | Remove-PersistentVolumeClaim
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-PersistentVolumeClaims | Where-Object {$_.Name -match 'my_pv_claim'} | Remove-PersistentVolumeClaim -DryRun All`  
> * Using aliasing, the previous can be shortened to  
    `ksgpvc | ? {$_.Name -match 'my_pv_claim'} | ksrpvc -DryRun All`  


**3. Delete all persistent volume claims that are not bound**
> #### Get-PersistentVolumeClaims | Where-Object {$_.Status -notmatch 'bound'} | Remove-PersistentVolumeClaim  
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-PersistentVolumeClaims | Where-Object {$_.Status -notmatch 'bound'} | Remove-PersistentVolumeClaim -DryRun All`  
> * Using aliasing, the previous can be shortened to  
    `ksgpvc | ? {$_.Status -notmatch 'bound'} | ksrpvc -DryRun All`  


# Parameters
**-PersistentVolumeClaims**  
* Specifies the persistent volume claim(s) to delete.  

|                             |                                                   |
| --------------------------- | ------------------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPersistentVolumeClaim[] |
|Aliases:                     |                                                   |
|Position:                    |0                                                  |
|Default value:               |None                                               |
|Accept pipeline input:       |True                                               |
|Accept wildcard characters:  |False                                              |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sPersistentVolumeClaim  
  You can pipe persistent volume claim object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1PersistentVolumeClaim>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/e09c1695-1835-4344-b033-d9eb3dd442be)  


# Notes
K8sShell includes the following alias for **Remove-PersistentVolumeClaim**:
* ksrpvc  


# Related
- [[Get–PersistentVolumeClaims]]  
