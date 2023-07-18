Returns information about ingress TLS.  
# Syntax

> #### Show-IngressTls  
> -Ingresses <Mtf.Kubernetes.Models.V1K8sBetaIngressBase[]>  
> [\<CommonParameters>]  

# Description
By default, the Mtf.Kubernetes.V1K8sBetaIngress object returned by the [[Get–Ingress]] cmdlet returns fields that list whitelist, rule, and path count fields so that there's a single record per ingress, but it does not give all details. Piping those objects into this cmdlet gives detailed TLS information with potentially multiple records per ingress object.

This is essentially a utility cmdlet: what it achieves can be achieved via a PowerShell script that makes use of the output of [[Get–Ingress]].  

See the [[example output|Show–IngressTls#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Give ingress TLS details for every ingress object in the currently configured namespace**
> #### Get-Ingress | Show-IngressTls  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssit`  


# Parameters  

**-Ingresses**  
* The output from a call to [[Get–Ingress]].  

|                             |                                             |
| --------------------------- | ------------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sBetaIngressBase[] |
|Aliases:                     |                                             |
|Position:                    |0                                            |
|Default value:               |None                                         |
|Accept pipeline input:       |True                                         |
|Accept wildcard characters:  |False                                        |    


# Outputs
Mtf.Kubernetes.Models.V1K8sBetaIngressTls  

## Example  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/0cf85bd2-888a-4d40-a2c1-dde4da47ebed)  


# Notes
K8sShell includes the following alias for **Show-IngressTls**:
* kssit    

# Related  
- [[Get–Ingress]]  