Throughout the documentation of the cmdlets, it is assumed that the cluster configuration functionality as covered [[here|configuration#overview]] has been enabled.  

Therefore, a cmdlet such as [[Get–Pods]] will, in its most basic form, be presented as follows:  
`Get-Pods`.  

If there were not a cluster configuration active with valid values, then those values would need to be specified explicitly as so:  
`Get-Pods -KubeConfig <config path> -Context <context to use if no default> -Namespace <namespace to use>`.  
