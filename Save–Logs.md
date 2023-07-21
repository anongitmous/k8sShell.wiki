Save pod and container logs.  
# Syntax

> #### Save-Logs  
> [-Containers] <Mtf.Kubernetes.Models.V1K8sContainer[]>  
> [-BytesLimit \<Int32>]  
> [-Directory \<String>]  
> [-Since \<String>]  
> [-SinceTime \<DateTime>]  
> [-TailLines \<Int32>]  
> [-DoNotCreateDirectories]  
> [-Follow]  
> [-NoPrefix]  
> [-Previous]  
> [-SkipTlsVerify]  
> [-Timestamps]  
> [\<CommonParameters>]  

> #### Save-Logs  
> [-Pods] <Mtf.Kubernetes.Models.V1K8sPod[]>  
> [-ContainerName \<String>]  
> [-BytesLimit \<Int32>]  
> [-Directory \<String>]  
> [-Since \<String>]  
> [-SinceTime \<DateTime>]  
> [-TailLines \<Int32>]  
> [-DoNotCreateDirectories]  
> [-Follow]  
> [-NoPrefix]  
> [-Previous]  
> [-SkipTlsVerify]  
> [-Timestamps]  
> [\<CommonParameters>]  


# Description
For every result of [[Get–Pods]] or [[Get–Containers]] piped into this cmdlet, save the logs. The logs that are output are named according to the following pattern (if only a pod is specified, then there would be no container name):  
`YYYY-MM-DDTHH-mm-ss--PODNAME_CONTAINERNAME.log`  
If there is only a pod, then the pattern is:  
`YYYY-MM-DDTHH-mm-ss--PODNAME.log`


# Examples  
ℹ️ See [[A Note about the Examples]]  


**1. Download the logs from every pod according to the currently active cluster configuration**
> #### Get-Pods | Save-Logs  
> * If the `ContainerName` argument is not supplied, then the source pods in this example must have a single container. If not, then the log saving operation will fail for that pod.  
> * Using aliasing, the above can be shortened to  
    `ksgp | kssl`  

**2. Download the logs from every container in every pod according to the currently active cluster configuration**  
> #### Get-Pods | Get-Containers | Save-Logs  
> * Using aliasing, the above can be shortened to  
    `ksgp | ksgc | kssl`  

**3. Download the most recent five minutes of logs from every pod according to the currently active cluster configuration**
> #### Get-Pods | Save-Logs -Since 5m
> * If the `ContainerName` argument is not supplied, then the source pods in this example must have a single container. If not, then the log saving operation will fail for that pod.  
> * Using aliasing, the above can be shortened to  
    `ksgp | kssl -Since 5m`  


# Parameters  

**-Containers**  
* The container(s) resulting from a call to [[Get–Containers]] from which to save logs.  

|                             |                                       |
| --------------------------- | ------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sContainer[] |
|Aliases:                     |                                       |
|Position:                    |0                                      |
|Default value:               |None                                   |
|Accept pipeline input:       |True                                   |
|Accept wildcard characters:  |False                                  |    


**-Pods**  
* The pod(s) resulting from a call to [[Get–Pods]] from which to save logs.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sPod[]    |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |    


**-ContainerName**  
* The name of the container from which to save logs.  
* Specify along with the `-Pods` parameter to specify which container from which to save logs when the pods have more than a single container.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |String                              |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-BytesLimit**  
* The maximum bytes of a log to return.  
* Defaults to no limit.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |No Limit                            |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-Directory**  
* The output directory to use.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |String                              |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-Since**  
* The relative time in seconds before the current time from which to show logs.  
* If this value precedes the time a pod was started, only logs since the pod start will be returned.  
* If this value is in the future, no logs will be returned.  
* Input format:  
  * Integer - e.g. 60. Will be interpreted as seconds.  
  * s - e.g. 60s would be 60 seconds  
  * m - e.g. 60m would be 60 minutes  
  * h - e.g. 1h would be 1 hour  
  * d - e.g. 1d would be 1 day  
* Only one of `Since` or `SinceTime` may be specified.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |String                              |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-SinceTime**  
* Only return logs after a specific date (RFC3339).
* Defaults to all logs.  
* Only one of `SinceTime` or `Since` may be used.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |DateTime                            |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-TailLines**  
* The number of lines from the end of the logs to show.  
* If not specified, logs are shown from the creation of the container or `Since` or `SinceTime`.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |No Limit                            |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-DoNotCreateDirectories**  
* By default, output directories are created.  
* Specify this to have the save operation fail if the output directory does not exist.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-Follow**  
* If specified, the logs will be saved to a file until stopped via Ctrl-C, the container exits, or the connection is dropped.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-NoPrefix**  
* By default, each log line displays the pod and/or container name.  
* Specify this to remove the source pod and/or container name from each log line.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-Previous**  
* Print the logs for the previous instance of the container in a pod if it exists.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-SkipTlsVerify**  
* Skip verifying the identity of the kubelet from which logs are requested.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


**-Timestamps**  
* Add timestamps to each line of log output.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |    


# Notes
K8sShell includes the following alias for **Save-Logs**:
* kssl  


# Related  
- [[Get–Containers]]  
- [[Get–Pods]]  