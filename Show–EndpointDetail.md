Gives extra details about endpoints.  
# Syntax

> #### Show-EndpointDetail  
> -Endpoints <Mtf.Kubernetes.Models.V1K8sEndpoint[]>  
> [\<CommonParameters>]  

# Description
By default, the Mtf.Kubernetes.V1K8sEndpoint object returned by the [[Get–Endpoints]] cmdlet returns fields that list all protocols, ports, NotReady/ReadyIPs in concatenated fields so that there's a single record per endpoint, but it does not give all details. Piping those objects into this cmdlet gives detailed port, protocol, port, node, and host information with potentially multiple records per endpoint.

This is essentially a utility cmdlet: what it achieves can be achieved via a PowerShell script that makes use of the output of [[Get–Endpoints]].  

See the [[example output|Show–EndpointDetail#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Give endpoint details for every endpoint in the currently configured namespace**
> #### Get-Endpoints | Show–EndpointDetail  
> * Using aliasing, the above can be shortened to  
    `ksgep | kssed`  

# Parameters  

**-Endpoints**  
* The output from a call to [[Get–Endpoints]].  

|                             |                                      |
| --------------------------- | ------------------------------------ |
|Type:                        |Mtf.Kubernetes.Models.V1K8sEndpoint[] |
|Aliases:                     |                                      |
|Position:                    |0                                     |
|Default value:               |None                                  |
|Accept pipeline input:       |True                                  |
|Accept wildcard characters:  |False                                 |    


# Outputs
Mtf.Kubernetes.Models.V1K8sEndpointDetail  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/34f387b2-ad18-4a03-8c57-7bcdf89bdbbf)  


# Notes
K8sShell includes the following alias for **Show–EndpointDetail**:
* kssed    

# Related  
- [[Get–Endpoints]]  