Forward one or more local ports to a pod.  
# Syntax  

> #### Start-PortForward  
> [-Pods] \<Mtf.Kubernetes.Models.V1K8sPod[]>  
> [-Addresses \<String[]>]  
> [-LocalPort \<Int32>]  
> [-RemotePorts <Int32[]>]  
> [-Timeout \<Int32>]  
> [[[\<K8sShellCommonParameters>|Common Parameters#?]]]  
> [\<CommonParameters>]  

# Description  
For each pod in `-Pods`, forward to the implicit port if using a cluster configuration, or, if necessary, prompt for the port info.  


# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Forward to every pod returned by Get-Pods**
> #### Get-Pods | Start-PortForward  
> * As long as the active cluster config's `kube-port-forwarding` value is configured properly, then all ports should be seamlessly forwarded. 
> * Note 2  
> * Using aliasing, the above can be shortened to  
    `? | ?`  

**2. \<Description>**
> #### Get-Template \<any other parameters for this example>  
> * Note 1
> * Note 2  
> * Using aliasing, the above can be shortened to  
    `? | ?`  

**3. \<Description>**  
> #### Get-Template \<any other parameters for this example>  
> * Note 1
> * Note 2  
> * Using aliasing, the above can be shortened to  
    `? | ?`  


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
  * This can cause a problem if more than a single pod is being piped in to this cmdlet.  
  * The remedy is don't use this parameter if there's more than a single pod being piped in.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |localhost                           |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


# Notes
K8sShell includes the following alias for **Start-PortForward**:
* ksspf    

\<Any additional notes...>

# Related  
- [[Get–Pods]]  
