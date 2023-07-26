Displays various K8sShell properties active in the current PowerShell session.  
# Syntax

> #### Get-RuntimeConfig  
> [\<CommonParameters>]  

# Description
Displays various K8sShell properties active in the current PowerShell session, including, but not limited to:  
* the kube config file
* the kube context
* the kube namespace
* the shell to use for exec'ing into pods/containers


See the [[example output|Get–RuntimeConfig]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Display the active K8sShell configuration**
> #### Get-RuntimeConfig  
> * Using aliasing, the above can be shortened to  
    `ksgrc`  


# Parameters  
[\<CommonParameters>]  


# Outputs
Mtf.Kubernetes.Config.RuntimeConfiguration  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/25446691-3b9b-46dd-9351-e30577dfb0e9)  


# Notes
K8sShell includes the following alias for **Get-RuntimeConfig**:
* ksgrc    

# Related  
- [[Set–ClusterConfig]]  
- [[Set–Directory]]  
- [[Set–KubectlPath]]  
- [[Set–KubectlShell]]  
