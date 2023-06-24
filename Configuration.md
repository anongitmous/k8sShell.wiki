# Get-RuntimeConfig
Displays various k8sShell properties currently active in the PowerShell session, including, but not limited to:  
* the kube config file
* the kube context
* the kube namespace  

# Set-ClusterConfig  

ResolveKubeConfig  
1. The kube config file passed to the cmdlet on the command line via -KubeConfig
2. If the user has specified -ClusterConfigKey A matching cluster config in  

ResolveContext  
ResolveNamespace  

Each time a cmdlet is invoked, an attempt is made to resolve the kubecfg and kubectx. These values can be configured in a variety of ways, which are not mutually exclusive.
The most powerful way is via the persisted configuration path which involves a json file named whatever you choose that is passed to the `Set-ClusterConfig` cmdlet:  
Set-ClusterConfig config_file_key -PersistedConfig .\config.json  
In the above, the value of config_file_key will be used as an index into the cluster-configs element within config.json and will result in the values of various runtime settings as the kubernetes file to use, the context, default namespace, etc. being loaded into memory.
















Most cmdlets support supplying these directly as parameters: `-KubeConfig` (alias `KC`) and `-Context` (alias `CTX`) `-ClusterConfigKey` (alias `CCK`)






We have the InvocationConfig that is a result of what is passed to a cmdlet on the command line, and then we have for the scenario of cmdlets that accept pipeline input, the InvocationConfig
	for all cmdlets which accept pipelined objects, the kubecfg, kubectx, and where applicable, the namespace of the object take precedence over what is passed to the cmdlet taking the pipelined input
