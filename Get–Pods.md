Get pod objects.  
# Syntax

> #### Get-Pods
> [-Jobs <Mtf.Kubernetes.Models.V1K8sJob[]>]  
> [-Nodes <Mtf.Kubernetes.Models.V1K8sNode[]>]  
> [-Services <Mtf.Kubernetes.Models.V1K8sService[]>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
This retrieves pod objects from the cluster.  

It accepts Job, Node, and Service objects as pipelined or command line input and stitches together the objects.  

For example, piping Node objects into this cmdlet will mean that for each node, the corresponding pods on that node will be returned.  

In such a case, the object returned will not only have the pod object, but also the node object, and the default output will show the relationship between the two.  

The same applies to both jobs and services.
# Examples
ℹ️ All of the examples to follow are predicated upon the assumption that a cluster configuration is active (as outlined [[here|Configuration#overview]]). If persisted (JSON) cluster configurations are not being utilized, then for every example below, at the very least, the following command-line parameters will need to be explicitly supplied:
* [[-KubeConfig|Common-Parameters-Detail#-kubeconfig]]  
* [[-Context|Common-Parameters-Detail#-context]]  
  

**1. Get all of the pods per the currently-defined session variables**
> #### Get-Pods  
> * For the currently active cluster configuration, return all pods in the default namespace for the cluster configuration.
> * If the default namespace is `$null` or `''`, then all pods from all namespaces will be returned.  

**2. Get all pods that match the given node name and pod status**
> #### Get-Pods -FieldSelector 'spec.nodeName=ip-172-28-34-132.us-west-3.compute.internal,status.phase=Running'  
> * If the default namespace is `$null` or `''`, then all pods from all namespaces will be returned.  

**3. Get the pod named 'foo'**  
> #### Get-Pods -FieldSelector 'metadata.name=foo'   
> * If the default namespace is `$null` or `''`, then all matching pods from all namespaces will be returned.  

**4. Get the pod with the label with name 'app' and value of 'contoso'**  
> #### Get-Pods -LabelSelector 'app=contoso'   
> * If the default namespace is `$null` or `''`, then all matching pods from all namespaces will be returned.    

**4. Save the logs for every pod with a key of 'app' and value of 'contoso'**  
> #### Get-Pods | Where-Object {$_.LabelKeyMatches('app') -match 'contoso'} | Save-Logs  
> * If the default namespace is `$null` or `''`, then all matching pods from all namespaces will be returned.  


# Parameters  
**-\<Parameter1 Name>**  
* Parameter1 description.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |?                                   |
|Aliases:                     |?                                   |
|Position:                    |?                                   |
|Default value:               |?                                   |
|Accept pipeline input:       |True/False                          |
|Accept wildcard characters:  |True/False                          |    


**-\<Parameter2 Name>**  
* Parameter2 description.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |?                                   |
|Aliases:                     |?                                   |
|Position:                    |?                                   |
|Default value:               |?                                   |
|Accept pipeline input:       |True/False                          |
|Accept wildcard characters:  |True/False                          |  


# Outputs
?  

# Supported Field Selectors
📝 - As of 06/2023  
* \<List here if any>  
* <\Otherwise delete this entire section>  

# Notes
K8sShell includes the following alias for **Get-Template**:
* \<alias?>    

\<Any additional notes...>

# Related  
- [[?–?]]  
- [[?–?]]  