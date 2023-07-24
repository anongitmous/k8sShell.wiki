Remove the Kubernetes namespaces resource(s).
# Syntax

> #### Remove-Namespace
> [-Namespaces] <Mtf.Kubernetes.Models.V1K8sNamespace[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes namespace resource objects from the cluster.  

See the [[example output|Remove–Namespace#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all namespaces from the currently active cluster**
> #### Get-Namespaces | Remove-Namespace  
> * The results from [[Get–Namespaces]] are piped into Remove-Namespace  
> * Using aliasing, the above can be shortened to  
    `ksgns | ksrns`  


**2. Delete all namespaces from the currently active cluster that have a regex match with `test-`**
> #### Get-Namespaces | Where-Object {$_.Name -match 'test-'} | Remove-Namespace  
> * Using aliasing, the above can be shortened to  
    `ksgns | ? {$_.Name -match 'test-'} | ksrns`  
> * To do a trial run, utilize the `-DryRun All` option:  
    `Get-Namespaces | Where-Object {$_.Name -match 'test-'} | Remove-Namespace`  
> * Using aliasing, the previous can be shortened to  
    `ksgns | ? {$_.Name -match 'test-'} | ksrns -DryRun All`  


# Parameters
**-Namespaces**  
* Specifies the namespace(s) to delete.  

|                             |                                       |
| --------------------------- | ------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sNamespace[] |
|Aliases:                     |                                       |
|Position:                    |0                                      |
|Default value:               |None                                   |
|Accept pipeline input:       |True                                   |
|Accept wildcard characters:  |False                                  |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sNamespace  
  You can pipe namespace object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Namespace>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/e9612b60-bf41-4cac-92dc-ca36510ad749)  


# Notes
K8sShell includes the following alias for **Remove-Namespace**:
* ksrns  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–\<template>]]  
