Remove the Kubernetes service account resource(s).
# Syntax

> #### Remove-ServiceAccount
> [-ServiceAccounts] <Mtf.Kubernetes.Models.V1K8sServiceAccount[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes service account resource objects from the cluster.  

See the [[example output|Remove–ServiceAccount#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all service accounts from the currently active namespace**
> #### Get-ServiceAccounts | Remove-ServiceAccount  
> * The results from [[Get–ServiceAccounts]] are piped into Remove-ServiceAccount  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all service accounts from all namespaces.  
> * Using aliasing, the above can be shortened to  
    `ksgsa | ksrsa`  


**2. Delete all service accounts from the 'foo' namespace**
> #### Get-ServiceAccounts -Namespace 'foo' | Remove-ServiceAccount  
> * Using aliasing, the above can be shortened to  
    `ksgsa -ns 'foo' | ksrsa`  


**3. Delete the service account named 'my_service_account' in the 'foo' namespace**
> #### Get-ServiceAccounts -Namespace 'foo' | Where-Object {$_.Name -match 'my_service_account'} | Remove-ServiceAccount
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-ServiceAccounts -Namespace 'foo' | Where-Object {$_.Name -match 'my_service_account'} | Remove-ServiceAccount -DryRun All`  
> * Using aliasing, the previous can be shortened to  
    `ksgsa | ? {$_.Name -match 'my_service_account'} | ksrsa -DryRun All`  


# Parameters
**-ServiceAccounts**  
* Specifies the service account(s) to delete.  

|                             |                                            |
| --------------------------- | ------------------------------------------ |
|Type:                        |Mtf.Kubernetes.Models.V1K8sServiceAccount[] |
|Aliases:                     |                                            |
|Position:                    |0                                           |
|Default value:               |None                                        |
|Accept pipeline input:       |True                                        |
|Accept wildcard characters:  |False                                       |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sServiceAccount  
  You can pipe service account object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1ServiceAccount>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/85c3fc1a-606a-4daa-a560-c6e6b56d2da1)  


# Notes
K8sShell includes the following alias for **Remove-ServiceAccount**:
* ksrsa  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–ServiceAccounts]]  
