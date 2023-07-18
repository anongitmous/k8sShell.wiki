Remove the Kubernetes ingress class resource(s).
# Syntax

> #### Remove-IngressClass
> -IngressClasses <Mtf.Kubernetes.Models.V1K8sIngressClass[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes ingress class resource objects from the cluster.  

See the [[example output|Remove–IngressClass#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all ingress class objects from the currently-active namespace**
> #### Get-IngressClass | Remove-IngressClass  
> * The results from [[Get–IngressClass]] are piped into Remove-IngressClass  
  
**2. Delete the ingress class named 'my_ingress_class'**
> #### Get-IngressClass | Where-Object {$_.Name -match 'my_ingress_class'} | Remove-IngressClass
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-IngressClass | Where-Object {$_.Name -match 'my_ingress_class'} | Remove-IngressClass -DryRun All`  


# Parameters
**-IngressClasses**  
* Specifies the ingress class object(s) to delete.  

|                             |                                          |
| --------------------------- | ---------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sIngressClass[] |
|Aliases:                     |                                          |
|Position:                    |0                                         |
|Default value:               |None                                      |
|Accept pipeline input:       |True                                      |
|Accept wildcard characters:  |False                                     |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sIngressClass  
  You can pipe ingress class object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1IngressClass>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/ac3704b2-5b3f-4629-aaca-804d6570e836)  

# Notes
K8sShell includes the following alias for **Remove-IngressClass**:
* ksric  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–IngressClass]]  
