Remove Kubernetes job resources.
# Syntax

> #### Remove-Job
> -Jobs <Mtf.Kubernetes.Models.V1K8sJob[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes job resource objects from the cluster.  

See the [[example output|Remove–Job#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all jobs from the currently-active namespace**
> #### Get-Jobs | Remove-Job  
> * The results from [[Get–Jobs]] are piped into Remove-Job  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all \<template> from all namespaces.  

**2. Delete all jobs from the 'foo' namespace**
> #### Get-Jobs -Namespace 'foo' | Remove-Job  
  
**3. Delete the job named 'my_job' in the 'foo' namespace**
> #### Get-Job -Namespace 'foo' | Where-Object {$_.Name -match 'my_job'} | Remove-Job
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-Job -Namespace 'foo' | Where-Object {$_.Name -match 'my_job'} | Remove-Job -DryRun All`  


# Parameters
**-Jobs**  
* Specifies the jobs to delete.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sJob[]    |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sJob[]  
  You can pipe a job object to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Job>>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/40dbc3dd-ff80-4139-82e5-199c9def84b4)  
  

# Notes
K8sShell includes the following alias for **Remove-Template**:
* ksrj  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–Jobs]]  
