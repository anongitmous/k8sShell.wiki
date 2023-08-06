Return ingress objects.  
# Syntax

> #### Get-Ingress  
> [-Endpoints <Mtf.Kubernetes.Models.V1K8sEndpoint[]>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Retrieve the [[ingress|https://kubernetes.io/docs/concepts/services-networking/ingress/]] objects from the cluster for the current namespace.  

See the [[example output|Get–Ingress#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Return all ingress objects for the currently configured namespace**
> #### Get-Ingress  
> * Using aliasing, the above can be shortened to  
    `ksgi`  

**2. Get all ingress rules from the 'foo' namespace**
> #### Get-Ingress -Namespace 'foo'  
> * Using aliasing, the above can be shortened to  
    `ksgi -ns 'foo'`  

**3. Show the ingress rules for the currently configured namespace**  
> #### Get-Ingress | Show-IngressRule  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssir`  

**4. Show the ingress tls for the currently configured namespace**  
> #### Get-Ingress | Show-IngressTls  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssit`  

**5. Show the ingress whitelist for the currently configured namespace**  
> #### Get-Ingress | Show-IngressWhitelist  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssiw`  

**6. Show the ingress for each of the input endpoint objects retrieved from the currently configured namespace**  
> #### Get-Endpoints | Get-Ingress  
> * Using aliasing, the above can be shortened to  
    `ksgep | ksgi`  


# Parameters  

**-Endpoints**  
* Endpoint objects returned from [[Get–Endpoints]].  

|                             |                                       |
| --------------------------- | ------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sEndpoint[]  |
|Aliases:                     |                                       |
|Position:                    |0                                      |
|Default value:               |None                                   |
|Accept pipeline input:       |True                                   |
|Accept wildcard characters:  |False                                  |    


# Outputs
Mtf.Kubernetes.Models.V1K8sBetaIngress  
Mtf.Kubernetes.Models.V1K8sBetaIngressWatch  
Mtf.Kubernetes.Models.V1K8sBetaIngressWithEndpoint  
Mtf.Kubernetes.Models.V1K8sBetaIngressWithEndpointWatch  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/1c431c9e-4a1a-4479-b80e-3345617d53a2)  

# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  

# Notes
K8sShell includes the following alias for **Get-Ingress**:
* ksgi    

# Related  
- [[Remove–Ingress]]  
- [[Show–IngressRule]]  
- [[Show–IngressTls]]  
- [[Show–IngressWhitelist]]  