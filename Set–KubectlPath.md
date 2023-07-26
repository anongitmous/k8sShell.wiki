Set or change the value for the path to the kubectl executable.  
# Syntax

> #### Set-KubectlPath  
> [-KubectlPath] \<String>  
> [\<CommonParameters>]  

# Description
Set or change the value for the path to the kubectl executable.  

This will override any value already extant in the current session.  

The full exe name must be specified:  
e.g. 'C:\Kube\kubectl.exe'  
not 'C:\Kube\kubectl'  
not 'C:\Kube\'  


There are two cmdlets that make use of kubectl.exe:  
* [[Start–KubectlExec]]  
* [[Start–KubeProxy]]  


See the [[example output|Set–KubectlPath#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Set the path to the kubectl executable to be 'C:/New/Path/kubectl.exe'**
> #### Set-KubectlPath 'C:/New/Path/kubectl.exe'  
> * To see the updated value, add the `-PassThru` switch parameter.  
> * Using aliasing, the above can be shortened to  
    `ksskpth 'C:/New/Path/kubectl.exe'`  


# Parameters  

**-KubectlPath**  
* The name and (if necessary) full path to the kubectl executable.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |\<String>                           |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-PassThru**  
* Switch parameter that controls whether the updated runtime configuration is output to the console.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  

# Outputs
Mtf.Kubernetes.Config.RuntimeConfiguration  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/dcc56ff5-d488-4de3-a5f5-77f84ced433e)  


# Notes
K8sShell includes the following alias for **Set-KubectlPath**:
* ksskpth  


# Related  
- [[Get–RuntimeConfig]]  
- [[Set–ClusterConfig]]  
- [[Set–Directory]]  
- [[Set–KubectlShell]]  
- [[Start–KubectlExec]]  
- [[Start–KubeProxy]]  