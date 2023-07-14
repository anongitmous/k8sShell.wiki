Displays complete port information for services.  
# Syntax

> #### Show-ServicePorts
> -SpecificParameter <Type if Any>  
> [\<CommonParameters>]  

# Description
By default, the \<Mtf.Kubernetes.ModelsV1K8sService> object returned by the [[Get–Svcs]] cmdlet returns fields that list all ports and protocols concatenated, but it does not give detail. Piping those objects into this cmdlet gives detailed port information.  

# Examples  
ℹ️ See [[A Note About the Examples]]  

**1. \<Description>**
> #### Get-Svcs | Show-ServicePorts    
> * Note 1
> * Note 2  

**2. \<Description>**
> #### Get-Template \<any other parameters for this example>  
> * Note 1
> * Note 2  

**3. \<Description>**  
> #### Get-Template \<any other parameters for this example>  
> * Note 1
> * Note 2  


# Parameters  
**-\<Parameter1 Name>**  
* Parameter1 description.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |?                                   |
|Aliases:                     |?                                   |
|Position:                    |?                                   |
|Default value:               |?                                   |
|Accept pipeline input:       |True/False                          |
|Accept wildcard characters:  |True/False                          |    


**-\<Parameter2 Name>**  
* Parameter2 description.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |?                                   |
|Aliases:                     |?                                   |
|Position:                    |?                                   |
|Default value:               |?                                   |
|Accept pipeline input:       |True/False                          |
|Accept wildcard characters:  |True/False                          |  


# Outputs
Mtf.Kubernetes.Models.V1K8sServicePort  

## Sample  
![image](https://github.com/anongitmous/k8sShell/assets/25258587/a9859eb6-3069-4291-98e8-ec2783aebeb5)


# Notes
K8sShell includes the following alias for **Show-ServicePorts**:
* ksssp    


# Related  
- [[Get–Svcs]]  