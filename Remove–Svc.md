# IN PROGRESS

Remove the Kubernetes service resource from the cluster.
# Syntax

> #### Remove-Svc
> -Services <Mtf.Kubernetes.Models.V1K8sService[]>  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>  ]

# Description
Removes Service resource object. This cmdlet is analogous to `kubectl delete svc service_name`.
# Examples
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
Specifies the service names of the services to delete.
|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sService[]|
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  


<Mtf.Kubernetes.Models.V1K8sService>  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sService  
  You can pipe a Service object to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Service>

# Supported Field Selectors
📝 - As of 06/2023  
* metadata.namespace
* metadata.name

# Notes
K8sShell includes the following alias for **Get-Svcs**:
* ksgsvc  

This cmdlet was originally named 'Get-Services' but that name is too close to the pre-existing Windows 'Get-Service' cmdlet, and therefore, would have been prone to cause confusion.

# Related
- [[Get–Svcs]]  
