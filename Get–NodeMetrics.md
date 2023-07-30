Return information about node memory and CPU usage.  
# Syntax

> #### Get-NodeMetrics  
> [-Nodes <Mtf.Kubernetes.Models.V1K8sNode[]>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-non-watch-non-selectors]]]  
> [\<CommonParameters>]  

# Description
If called without any arguments, this cmdlet returns the memory and CPU usage values.  

If node objects are piped into it, this cmdlet returns the memory and CPU usage values along with the percentage use of each.  

See the [[example output|Get–NodeMetrics#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Return every node's name, CPU usage, and Memory Usage**
> #### Get-NodeMetrics  
> * Using aliasing, the above can be shortened to  
    `ksgnm`  

**2. Return every node's name, CPU usage and percentage, and memory usage and percentage**
> #### Get-Nodes | Get-NodeMetrics  
> * Using aliasing, the above can be shortened to  
    `ksgn | ksgnm`  


# Parameters  


**-Nodes**  
* The output of a call to [[Get–Nodes]].  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sNode[]   |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |    

# Outputs
Mtf.Kubernetes.Models.V1K8sNodeMetricsUse  
Mtf.Kubernetes.Models.V1K8sNodeMetricsPercentage  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/97d5f3c9-cb6b-4424-866c-128f8d323076)  


# Notes
K8sShell includes the following alias for **Get-NodeMetrics**:
* ksgnm    


# Related  
- [[Get–Nodes]]  