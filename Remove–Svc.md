Remove the Kubernetes service resource from the cluster.
# Syntax

> #### Remove-Svc
> -Services <Mtf.Kubernetes.Models.V1K8sService[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]

# Description
Removes Service resource object.  

See the [[example output|Remove–Svc#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all services from the currently-active namespace**
> #### Get-Svcs | Remove-Svc  
> * The results from [[Get–Svcs]] are piped into Remove-Svc  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all services from all namespaces.  

**2. Delete all services from the 'foo' namespace**
> #### Get-Svcs -Namespace 'foo' | Remove-Svc  
  
**3. Delete the svc named 'my_service' in the 'foo' namespace**
> #### Get-Svcs -Namespace 'foo' | Where-Object {$_.Name -match 'my_service'} | Remove-Svc
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-Svcs -Namespace 'foo' | Where-Object {$_.Name -match 'my_service'} | Remove-Svc -DryRun All`  


# Parameters
**-Services**  
* Specifies the services to delete.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sService[]|
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sService[]  
  You can pipe service objects to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Service>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/169c8652-d769-492f-a289-ced337ab836a)  


# Notes
K8sShell includes the following alias for **Remove-Svcs**:
* kssvc  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–Svcs]]  
