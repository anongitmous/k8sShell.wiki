Displays complete port information for services.  
# Syntax

> #### Show-ServicePorts
> -SpecificParameter <Type if Any>  
> [\<CommonParameters>]  

# Description
By default, the `Mtf.Kubernetes.ModelsV1K8sService` object returned by the [[Get–Svcs]] cmdlet returns fields that list all ports and protocols concatenated in two fields respectively, but it does not give detail. Piping those objects into this cmdlet gives detailed port information.  

See the [[example output|Show–ServicePorts#example]].  

# Examples  
ℹ️ See [[A Note About the Examples]]  

**1. \<Description>**
> #### Get-Svcs | Show-ServicePorts    


# Parameters  
**-Services**  
* The output from a call to [[Get–Svcs]].  

|                             |                                        |
| --------------------------- | ----------------------------------     |
|Type:                        |Mtf.Kubernetes.Services.V1K8sService[]  |
|Aliases:                     |                                        |
|Position:                    |0                                       |
|Default value:               |None                                    |
|Accept pipeline input:       |True                                    |
|Accept wildcard characters:  |False                                   |    


# Outputs
Mtf.Kubernetes.Models.V1K8sServicePort  

## Example  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/a9859eb6-3069-4291-98e8-ec2783aebeb5)


# Notes
K8sShell includes the following alias for **Show-ServicePorts**:
* ksssp    


# Related  
- [[Get–Svcs]]  