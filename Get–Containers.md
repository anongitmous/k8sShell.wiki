Get containers from a pod.  
# Syntax

> #### Get-Containers
> -Pods <Mtf.Kubernetes.Models.V1K8sPod[]>  
> [[[\<K8sShellFilterShow>|Common Parameters#filter-and-show]]]  
> [\<CommonParameters>]  

# Description
This cmdlet takes either by pipeline or via an explicit argument, one or more pod objects, and for each returns the container objects that the pod encapulates.
# Examples
**1. Get container objects for all pods**
> #### Get-Pods | Get-Containers  
> * Will display the container info for every pod returned by Get-Pods.  

**2. Dump container object structure**
> #### Get-Pods | Get-Containers -ShowStructure  
> * Dumps the structure of the container object.  
> * See details for and example output of [[ShowStructure|Common-Parameters-Detail#-showstructure]].  

**3. Get containers as JSON**  
> #### Get-Pods | Get-Containers -AsJson -NoNulls  
> * The collection of container objects will be output in JSON format with those name/value pairs with a null value being skipped.  
> * See as [[AsJson|Common-Parameters-Detail#-asjson]].    

**4. Only get containers that match a certain build sha**  
> #### Get-Pods | Get-Containers -Filter "$.item[*].env[?(@.name=='BUILD_SHA' && @.value=='12eeu897')]"  
> * The collection of container objects will be output in JSON format with those name/value pairs with a null value being skipped.  
> * See as [[AsJson|Common-Parameters-Detail#-asjson]].    

**5. Exec into every matching container**  
> #### Get-Pods | ? {\<optional pod filter>} | Get-Containers | ? {<optional container filter} | Start-KubectlExec -Shell 'bin/sh'  
> * This will open a new console window and exec into every container that is pipelined to the [[Start–KubectlExec]] cmdlet.  


# Parameters  
**-Pods**  
* Array of pods for which to show container info.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPod[]    |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |    

# Outputs
IList<Mtf.Kubernetes.Models.V1K8sContainer>  

## Sample Output
> Running the following:  
> `Get-Pods | Get-Containers | sort Restarts -Descending | ft`  
> Returns all matching containers sorted by restart count.  

![image](https://github.com/anongitmous/k8sShell/assets/25258587/1f3aa177-d8c5-44f0-a264-e4da3cdd38b5)


# Notes
K8sShell includes the following alias for **Get-Containers**:
* ksgc    

This cmdlet cannot be run by itself. It must have pod objects as input.

# Related  
- [[Get–Pods]]  