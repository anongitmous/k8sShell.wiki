Remove the Kubernetes secret resource(s).
# Syntax

> #### Remove-Secret
> -Secrets <Mtf.Kubernetes.Models.V1K8sSecret[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes secret resource objects from the cluster.  

See the [[example output|Remove–Secret#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all secrets from the currently-active namespace**
> #### Get-Secrets | Remove-Secret  
> * The results from [[Get–Secrets]] are piped into Remove-Secret  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all secrets from all namespaces.  
> * Using aliasing, the above can be shortened to  
    `ksgs | ksrs`  


**2. Delete all secrets from the 'foo' namespace**
> #### Get-Secrets -Namespace 'foo' | Remove-Secret  
> * Using aliasing, the above can be shortened to  
    `ksgs -ns 'foo' | ksrs`  


**3. Delete the secret named 'my_secret' in the 'foo' namespace**
> #### Get-Secrets -Namespace 'foo' | Where-Object {$_.Name -match 'my_secret'} | Remove-Secret
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-Secrets -Namespace 'foo' | Where-Object {$_.Name -match 'my_secret'} | Remove-Secret -DryRun All`  
> * Using aliasing, the previous can be shortened to  
    `ksgs | ? {$_.Name -match 'my_secret'} | ksrs -DryRun All`  


# Parameters
**-Secrets**  
* Specifies the secret(s) to delete.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sSecret[] |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sSecret  
  You can pipe secret object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Secret>  

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/f45499d8-c98c-4333-88f5-c7e69d46eafc)  


# Notes
K8sShell includes the following alias for **Remove-Secret**:
* ksrs 

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–Secrets]]  
