Returns the service selectors.  
# Syntax

> #### Show-ServiceSelectors  
> -Services <Mtf.Kubernetes.Models.V1K8sService[]>  
> [\<CommonParameters>]  

# Description
For each service, returns a record that contains the selector keys and selector values.  

This is essentially a utility cmdlet: what it achieves can be achieved via a PowerShell script that makes use of the output of [[Get–K8sServices]].  

See the [[example output|Show–ServiceSelectors#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Display the service selectors for every service in the cluster per the active cluster configuration**
> #### Get-K8sServices | Show-ServiceSelectors  
> * Using aliasing, the above can be shortened to  
    `ksgsvc | kssss`  

# Parameters  
**-Services**  
* The output from a call to [[Get–K8sServices]].  

|                             |                                        |
| --------------------------- | ----------------------------------     |
|Type:                        |Mtf.Kubernetes.Services.V1K8sService[]  |
|Aliases:                     |                                        |
|Position:                    |0                                       |
|Default value:               |None                                    |
|Accept pipeline input:       |True                                    |
|Accept wildcard characters:  |False                                   |  


# Outputs
Mtf.Kubernetes.Models.V1K8sServiceSelector  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/0d4f12f8-6e2b-474f-980e-08bba59138cb)  


# Notes
K8sShell includes the following alias for **Get-Template**:
* kssss  


# Related  
- [[Get–K8sServices]]  