Load cluster configuration settings into the current PowerShell session.  
# Syntax

> #### Set-ClusterConfig  
> [-ClusterKey] \<String>  
> [-PersistedConfig \<String>]  
> [-PassThru]  
> [\<CommonParameters>]  

# Description
Load cluster configuration settings into the current PowerShell session, optionally loading a new persisted configuration file as well.  

When a new ClusterKey is specified, the console title is updated with the key value.  

In this way, it's easy to see which console is configured for a given cluster.  

See the [[example output|Set–ClusterConfig#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Load the cluster configuration for the 'qa1' cluster**
> #### Set-ClusterConfig qa1
> * To see the updated values, add the `-PassThru` switch parameter.
> * Using aliasing, the above can be shortened to  
    `ksscc qa1`  

**2. Load the persisted configuration file `config.json` and the cluster configuration for the 'production 4' cluster**
> #### Set-ClusterConfig prod4 -PersistedConfig config.json  
> * To see the updated values, add the `-PassThru` switch parameter.
> * Using aliasing, the above can be shortened to  
    `ksscc prod4 -PersistedConfig config.json`  


# Parameters  


**-ClusterKey**  
* The key used to locate the target cluster configuration.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |\<String>                           |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-PersistedConfig**  
* The file that contains per-cluster configurations and other runtime values.  
* The values will be loaded into memory and utilized by the K8sShell API to control runtime functionality such as the current [[kube config|configuration#how-the-kube-config-file-is-resolved]], [[kube context|configuration#how-the-kube-context-is-resolved]], default [[namespace|configuration#how-the-namespace-is-resolved]], [[port-forwarding|Configuration#port-forwarding-particulars]] mappings, [[cmdlet directives|Cmdlet Directives]], etc.
* See the example [[config.json|Configuration#example]].  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |\<String>                           |
|Aliases:                     |                                    |
|Position:                    |Named                               |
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
![image](https://github.com/anongitmous/k8sShell/assets/25258587/7f49cddc-db56-4303-8049-bc05da97fa55)  


# Notes
K8sShell includes the following alias for **Set-ClusterConfig**:
* ksscc    


# Related  
- [[Get–RuntimeConfig]]  
- [[Set–Directory]]  
- [[Set–KubectlPath]]  
- [[Set–KubectlShell]]  