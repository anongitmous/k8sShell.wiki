Remove the Kubernetes node resource(s).
# Syntax

> #### Remove-Node
> [-Nodes] <Mtf.Kubernetes.Models.V1K8sNode[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes node resource objects from the cluster.  

See the [[example output|Remove–Node#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all nodes from the currently active cluster**
> #### Get-Nodes | Remove-Node  
> * The results from [[Get–Nodes]] are piped into Remove-Node  
> * Using aliasing, the above can be shortened to  
    `ksgn | ksrn`  
  
**2. Delete the node named 'my_node' from the currently active cluster**
> #### Get-Nodes | Where-Object {$_.Name -match 'my_node'} | Remove-Node
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-Nodes | Where-Object {$_.Name -match 'my_node'} | Remove-Node -DryRun All`  
> * Using aliasing, the previous can be shortened to  
    `ksgn | ? {$_.Name -match 'my_node'} | ksrn -DryRun All`  


# Parameters
**-Nodes**  
* Specifies the node(s) to delete.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sNode[]   |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.V1K8sNode  
  You can pipe node object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.V1Node>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/4b140ae5-d3a8-4f59-9863-773782151c1b)  


# Notes
K8sShell includes the following alias for **Remove-Node**:
* ksrn  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–Nodes]]  
