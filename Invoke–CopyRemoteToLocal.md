Copy files and directories from remote pods (containers) to a local destination.  
# Syntax

> #### Invoke-CopyRemoteToLocal  
> [-Containers] <Mtf.Kubernetes.Models.V1K8sContainer[]>  
> -Source \<String>  
> -Destination \<String>  
> [-CreateChildDirectory]  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

> #### Invoke-CopyRemoteToLocal  
> [-Pods] <Mtf.Kubernetes.Models.V1K8sPod[]>  
> [-ContainerName \<String>]  
> -Source \<String>  
> -Destination \<String>  
> [-CreateChildDirectory]  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
For every result of [[Get–Pods]] or [[Get–Containers]] piped into this cmdlet, the remote file or directory indicated by `Source` will be copied to the local directory indicated by `Destination`.  

See the [[example output|Get–Template#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Copy the '/home' directory from every pod**
> #### Get-Pods | Invoke-CopyRemoteToLocal -Source '/home' -Destination 'C:/Temp' -CreateChildDirectory  
> * If the `ContainerName` argument is not supplied, then the source pods in this example must have a single container. If not, then the copy operation will fail for that pod.
> * Supplying the `CreateChildDirectory` switch parameter creates child directories of `Destination` based upon pod names.  
> * Using aliasing, the above can be shortened to  
    `ksgp | kscrl -s '/home' -d 'C:/Temp' -ccd`  

**2. Copy the '/home' directory from every container in every pod**
> #### Get-Pods | Get-Containers | Invoke-CopyRemoteToLocal -Source '/home' -Destination 'C:/Temp' -CreateChildDirectory  
> * Supplying the `CreateChildDirectory` switch parameter creates child directories of `Destination` based upon pod and container names.  
> * Using aliasing, the above can be shortened to  
    `ksgp | ksgc | kscrl -s '/home' -d 'C:/Temp' -ccd`  

**3. \<Description>**  
> #### Get-Template \<any other parameters for this example>  
> * Note 1
> * Note 2  
> * Using aliasing, the above can be shortened to  
    `? | ?`  


# Parameters  
See [[Common Parameters/Namespaced All|Common Parameters#namespaced-all]]  <--use only if no parameters  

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
?  

## Example
\<screenshot or other>  

# Supported Field Selectors
📝 - As of 06/2023  
* \<List here if any>  
* <\Otherwise delete this entire section>  

# Notes
K8sShell includes the following alias for **Get-Template**:
* kscrl    

# Related  
- [[Get–Containers]]  
- [[Get–Pods]]  