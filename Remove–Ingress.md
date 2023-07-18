Remove the Kubernetes ingress resource(s).
# Syntax

> #### Remove-Ingress
> -Ingresses <Mtf.Kubernetes.Models.V1K8sBetaIngress[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes ingress resource objects from the cluster.  

See the [[example output|Remove–Ingress#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all ingress objects from the currently-active namespace**
> #### Get-Ingress | Remove-Ingress  
> * The results from [[Get–Ingress]] are piped into Remove-Ingress  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all ingress objects from all namespaces.  

**2. Delete all ingress objects from the 'foo' namespace**
> #### Get-Ingress -Namespace 'foo' | Remove-Ingress  
  
**3. Delete the ingress object named 'my_ingress' in the 'foo' namespace**
> #### Get-Ingress -Namespace 'foo' | Where-Object {$_.Name -match 'my_ingress'} | Remove-Ingress
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-Ingress -Namespace 'foo' | Where-Object {$_.Name -match 'my_ingress'} | Remove-Ingress -DryRun All`  


# Parameters
**-Ingresses**  
* Specifies the ingress object(s) to delete.  

|                             |                                         |
| --------------------------- | --------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sBetaIngress[] |
|Aliases:                     |                                         |
|Position:                    |0                                        |
|Default value:               |None                                     |
|Accept pipeline input:       |True                                     |
|Accept wildcard characters:  |False                                    |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sBetaIngress  
  You can pipe ingress object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Ingress>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/af39c603-fb65-44c8-9dd8-f6c4a441efd6)

# Notes
K8sShell includes the following alias for **Remove-Ingress**:
* ksri  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–Ingress]]  
