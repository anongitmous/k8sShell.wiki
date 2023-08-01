Retrieve [[endpoint|https://kubernetes.io/docs/concepts/services-networking/service/#endpoints]] objects.  
# Syntax  

> #### Get-Endpoints  
> [-Pods <Mtf.Kubernetes.Models.V1K8sPod[]>]  
> [-Services <Mtf.Kubernetes.Models.V1K8sService[]>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#namespaced-all]]]  
> [\<CommonParameters>]  

# Description
Retrieve the [[endpoint|https://kubernetes.io/docs/concepts/services-networking/service/#endpoints]] objects from the cluster for the current namespace.  

See the [[example output|Get–Endpoints#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Get all endpoints for the current cluster and namespace**
> #### Get-Endpoints  
> * Using aliasing, the above can be shortened to  
    `ksgep`  

**2. Display all endpoints which have a non-null/empty `ReadyIPs` property**
> #### Get-Endpoints | Where-Object {[string]::IsNullOrWhiteSpace($_.ReadyIPs) -ne $true}  
> * Add `-Watch Added` to watch for these  
> * Using aliasing, the above can be shortened to  
    `ksgep | ? {[string]::IsNullOrWhiteSpace($_.ReadyIPs) -ne $true}`  

**3. Display all endpoints which have a non-null/empty `NotReadyIPs` property**  
> #### Get-Endpoints | Where-Object {[string]::IsNullOrWhiteSpace($_.NotReadyIPs) -ne $true}  
> * Add `-Watch Added` to watch for these  
> * Using aliasing, the above can be shortened to  
    `ksgep | ? {[string]::IsNullOrWhiteSpace($_.NotReadyIPs) -ne $true}`  

**4. Display the endpoints for service objects**  
> #### Get-K8sServices | Get-Endpoints  
> * Using aliasing, the above can be shortened to  
    `ksgsvc | ksgep`  

**4. Display the endpoints for pod objects**  
> #### Get-Pods | Get-Endpoints  
> * Using aliasing, the above can be shortened to  
    `ksgp | ksgep`  


# Parameters  

**-Pods**  
* Pod objects returned from [[Get–Pods]].  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPod[]    |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |    


**-Services**  
* Sevice objects returned from [[Get–K8sServices]].  

|                             |                                     |
| --------------------------- | ----------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sService[] |
|Aliases:                     |                                     |
|Position:                    |Named                                |
|Default value:               |None                                 |
|Accept pipeline input:       |True                                 |
|Accept wildcard characters:  |False                                |  


# Outputs
Mtf.Kubernetes.Models.V1K8sEndpoint  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/e9e928e6-8717-4499-8408-8b4507db9b36)  


# Supported Field Selectors
📝 - As of 06/2023  
* metadata.name  
* metadata.namespace  

# Notes
K8sShell includes the following alias for **Get-Endpoints**:
* ksgep    

# Related  
- [[Remove–Endpoint]]  
- [[Show–EndpointDetail]]  
- [[Get–Ingress]]  
- [[Get–Pods]]  
- [[Get–K8sServices]]  