Retrieve event objects.  
# Syntax

> #### Get-Events  
> [-Nodes <Mtf.Kubernetes.Models.V1K8sNode[]>]  
> [-Pods <Mtf.Kubernetes.Models.V1K8sPod[]>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Retrieve event objects from the cluster.  

It accepts node and pod objects as pipelined or command line input and the resulting object contains the input object incorporated into the event output object.  

For example, piping node objects into this cmdlet will mean that for each node, the corresponding events on that node will be returned.  

In such a case, the object returned will not only have the event object, but also the node object, and the default output will show the relationship between the two.  

The same applies to pod objects.  

While the most typical use case will involve piping objects (nodes and pods) from a single cluster into this cmdlet, because the invocation configuration that was active during retrieval of these objects is saved with the object, it is quite possible to collect objects from a variety of clusters and pipe them all as a single collection into this cmdlet.

See the [[example output|Get–Events#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get all of the events per the currently-defined session variables**
> #### Get-Events  
> * For the currently active cluster configuration, return all events in the default namespace for the cluster configuration.  
> * Using aliasing, the above can be shortened to  
    `ksge`  

**2. Get all pod events per the currently-defined session variables**
> #### Get-Events -FieldSelector 'regarding.kind=Pod'  
> * For the currently active cluster configuration, return all pod events in the default namespace for the cluster configuration.  
> * Using aliasing, the above can be shortened to  
    `ksge -fs 'regarding.kind=Pod'`  

**3. Get all of the cluster-specific events from the 'foo' namespace**
> #### Get-Nodes | Get-Events -Namespace 'foo'  
> * Using aliasing, the above can be shortened to  
    `ksgn | ksge -ns 'foo'`  

**4. Get all of the pod-specific events from the 'foo' namespace**  
> #### Get-Pods -Namespace 'foo' | Get-Events  
> * Using aliasing, the above can be shortened to  
    `ksgp -ns 'foo' | ksge`  


# Parameters  

**-Nodes**  
* The output from a call to [[Get–Nodes]].  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sNode[]   |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

**-Pods**  
* The output from a call to [[Get–Pods]].  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPod[]    |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  


# Outputs
Mtf.Kubernetes.Models.V1K8sEvent  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/0d4537e7-0288-4df7-b794-06d3e43b0936)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name
* metadata.namespace
* regarding.kind
* regarding.namespace
* regarding.name
* regarding.uid
* regarding.apiVersion
* regarding.resourceVersion
* regarding.fieldPath
* reason
* reportingController
* type

# Notes
K8sShell includes the following alias for **Get-Events**:
* ksge  


# Related  
- [[Get–Nodes]]  
- [[Get–Pods]]  