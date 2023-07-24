Forward one or more local ports to a pod.  
# Syntax  

> #### Start-PortForward  
> [-Pods] \<Mtf.Kubernetes.Models.V1K8sPod[]>  
> [-Addresses \<String[]>]  
> [-LocalPort \<Int32>]  
> [-RemotePorts <Int32[]>]  
> [-Timeout \<Int32>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description  
For each pod in `-Pods`, forward to the implicit port if using a cluster configuration, or, if necessary, prompt for the port info.  

The invoking console is used to forward the ports irrespective of how many pods are piped in.  

This means that if e.g. you want to forward ports to mysql, redis, and 'webapp', it could be accomplished via:  
  `Get-Pods | ? {$_.Name -match 'mysql|redis|webap'} | Start-PortForward`  

# Examples  
ℹ️ See [[A Note about the Examples]]  
ℹ️ See [[Port Forwarding Particulars|configuration#port-forwarding-particulars]]  

**1. Forward to every pod returned by Get-Pods**
> #### Get-Pods | Start-PortForward  
> * As long as the active cluster config's `kube-port-forwarding` value is configured properly, then all ports should be seamlessly forwarded. 
>   * If this is not the case, then you will be prompted for every pod's port configuration.
> * Using aliasing, the above can be shortened to  
    `ksgp | ksspf`  

**2. Port forward to the pod named 'mysql'**
> #### Get-Pods | Where-Object {$_.Name -eq 'mysql'} | Start-PortForward  
> * Using aliasing, the above can be shortened to  
    `ksgp | ? {$_.Name -eq 'mysql'} | ksspf`  

# Parameters  

**-Pods**  
* The pod(s) resulting from a call to [[Get–Pods]] to port forward to.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPod[]    |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |    


**-Addresses**  
* The address(es) to listen on. '0.0.0.0' signifies all addresses.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |String[]                            |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |localhost                           |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


**-LocalPort**  
* The local port to connect to.  
* Priority is given to this value, meaning if this is explicitly specified, then even if there's an active cluster config, the local port used will be this one.  
  * This can cause a problem if more than a single pod is being piped into this cmdlet.  
  * The remedy is don't use this parameter if there's more than a single pod being piped in.  
* If there are multiple matches within the `kube-port-forwarding` section of the cluster configuration file, then the first match will use the local port as defined, and then subsequent matches will increment that port by one for each match.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |localhost                           |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


**-RemotePorts**  
* The remote port(s) to forward to.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32[]                             |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


**-Timeout**  
* Time in seconds after which port forwarding will stop. Leave unset or 0 for no time limit..  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |0                                   |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


# Notes
K8sShell includes the following alias for **Start-PortForward**:
* ksspf    


# Related  
- [[Get–Pods]]  
