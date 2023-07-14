Get the Kubernetes service resource(s) on the cluster.
# Syntax

> #### Get-Svcs
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Gets Service resource object(s). This cmdlet is analogous to `kubectl get svc`.  

See the [[example output|Get–Svcs#example]].  
# Examples
**1. Get all services from the currently-active namespace**
> #### Get-Svcs
**2. Get all services from the 'foo' namespace**
> #### Get-Svcs -Namespace 'foo'
**3. Get all service names and their selectors from all namespaces**
> #### Get-Svcs -Namespace '' | Select-Object Name, @{'Name' = 'Selectors'; Expression = {$_.GetSelectors()}}
> * This makes use of PowerShell object pipelining and calls `GetSelectors` for each service object output by `Get-Svcs`.  
> * A similar result could also be achieved by piping the output from `Get-Svcs` into [[Show–ServiceSelectors]]:  
> `Get-Svcs -Namespace '' | Show-ServiceSelectors`

**4. Get all service names and their selectors from all namespaces subject to the label and field selectors**
> #### Get-Svcs -Namespace '' -LabelSelector 'key=value' -FieldSelector 'metadata.name=pod_name'



# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  

# Outputs
Mtf.Kubernetes.Services.V1K8sService  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/731ff9c8-5c65-442a-8bcc-0bbc9ff471f3)

# Supported Field Selectors
📝 - As of 06/2023  
* metadata.namespace
* metadata.name

# Notes
K8sShell includes the following alias for **Get-Svcs**:
* ksgsvc  

This cmdlet was originally named 'Get-Services' but that name is too close to the pre-existing Windows 'Get-Service' cmdlet, and therefore, would have been prone to cause confusion.

# Related
- [[Remove–Svc]]
- [[Show–ServicePorts]]
- [[Show–ServiceSelectors]]