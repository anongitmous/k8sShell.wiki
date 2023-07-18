Get node objects.  
# Syntax

> #### Get-Nodes  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-all]]]  
> [\<CommonParameters>]  

# Description
This retrieves [[node|https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/node-v1/]] objects from the cluster.  

See the [[example output|Get–Nodes#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get all nodes**
> #### Get-Nodes  
> * Using aliasing, the above can be shortened to  
    `ksgn`  

**2. Get all of the c5.large nodes from an AWS deployment**
> #### Get-Nodes -LabelSelector 'beta.kubernetes.io/instance-type==c5.large'  
> * Using aliasing, the above can be shortened to  
    `ksgn -ls 'beta.kubernetes.io/instance-type==c5.large'`  

**3. Get a specific node using the field selector and node name**  
> #### Get-Nodes -FieldSelector "metadata.name=ip-172-40-10-88.us-east-2b.compute.internal"  
> * Using aliasing, the above can be shortened to  
    `ksgn -fs "metadata.name=ip-172-40-10-88.us-east-2b.compute.internal"`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#non-namespaced-all]]  

# Outputs
Mtf.Kubernetes.Models.V1K8sNode  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/1a795cb8-6c9c-4350-83ed-193b506e7e2c)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name
* metadata.namespace
* spec.unschedulable

# Notes
K8sShell includes the following alias for **Get-Nodes**:
* ksgn    

# Related  
- [[Get–Events]]  
- [[Get–NodeMetrics]]  
- [[Get–Pods]]  