Set the cluster-agnostic output directory.  
# Syntax

> #### Set-Directory  
> [-Directory] \<String>  
> [\<CommonParameters>]  

# Description
Set the cluster-agnostic (i.e. global) output directory (displays as 'GlobalOutputDirectory' in the output if `-PassThru` is specified).  

This will override any value already extant in the current session.  

Each cluster configuration supports having independent output directories. e.g. cluster1 could have its output directory be `'C:\cluster1'` while cluster2 could have its output directory be `'D:\Temp\cluster2'`.  

If it is neither the case that a given cluster config defines an output directory nor that an explicit output directory is passed to a cmdlet that accepts an output directory argument, then the value specified by the `-Directory` argument to this cmdlet will be used.  

See the [[example output|Set–Directory#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Set the cluster-agnostic output directory to 'C:/logs'**
> #### Set-Directory 'C:/logs'  
> * To see the updated values, add the `-PassThru` switch parameter.  
> * Using aliasing, the above can be shortened to  
    `kssd 'C:/logs'`  


# Parameters  

**-Directory**  
* The output directory to use by default.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |\<String>                           |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


**-PassThru**  
* Switch parameter that controls whether the newly-loaded values are output to the console.  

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
![image](https://github.com/anongitmous/k8sShell/assets/25258587/03996e58-f55c-416f-b709-772a56e108e7)  


# Notes
K8sShell includes the following alias for **Set-Directory**:
* kssd  


# Related  
- [[Get–RuntimeConfig]]  
- [[Set–ClusterConfig]]  
- [[Set–KubectlPath]]  
- [[Set–KubectlShell]]  
- [[Save–Logs]]  