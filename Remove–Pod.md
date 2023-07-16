Remove the Kubernetes pod resource(s).
# Syntax

> #### Remove-Pod
> -Pods <Mtf.Kubernetes.Models.V1K8sPod[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes pod resource objects from the cluster.  

See the [[example output|Remove–Pod#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all pods from the currently-active namespace**
> #### Get-Pods | Remove-Pod  
> * The results from [[Get–Pods]] are piped into Remove-Pod  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all pods from all namespaces.  

**2. Delete all pods from the 'foo' namespace**
> #### Get-Pods -Namespace 'foo' | Remove-Pod  
  
**3. Delete the pod named 'my_pod' in the 'foo' namespace**
> #### Get-Pods -Namespace 'foo' | Where-Object {$_.Name -match 'my_pod'} | Remove-Pod
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-Pods -Namespace 'foo' | Where-Object {$_.Name -match 'my_pod'} | Remove-Pod -DryRun All`  


# Parameters
**-Pods**  
* Specifies the pod(s) to delete.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPod[]    |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sPod[]  
  You can pipe pod object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Pod>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/2dbe8b5f-0017-4634-9b7b-b41c2f51051e)    

# Notes
K8sShell includes the following alias for **Remove-Pod**:
* ksrp  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–Pods]]  
