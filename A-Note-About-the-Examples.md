Throughout the documentation of the cmdlets, it is assumed that the cluster configuration functionality as covered [[here|configuration#overview]] has been enabled.  

Therefore, a cmdlet such as [[Get–Pods]] will, in its most basic form, be presented as follows:  
`Get-Pods`.  

If there were not a cluster configuration active with valid values, then those values would need to be specified explicitly as so:  
`Get-Pods -KubeConfig <config path> -Context <context to use if no default> -Namespace <namespace to use>`.  

Additionally, most of the examples are highly simplified in that all filtering of objects has been removed.  

For large clusters, running the examples 'as is' could result in many more operations taking place.  E.g.  
* `Get-Pods | Get-Containers | Save-Logs`  
  If the namespace were not configured (equivalently, set to `$null` or `''`) this would download every log from every container in every pod in the cluster.  Whereas,
* `Get-Pods -ns 'some_namespace' | ? {$_.Name -match 'my_pod_of_interest'} | Get-Containers | ? {$_.Container -match 'my_container_of_interest'} | Save-Logs`  
  would only download a small subset of possible container logs.  

