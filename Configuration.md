# Get-RuntimeConfig
Displays various k8sShell properties currently active in the PowerShell session, including, but not limited to:  
* the kube config file
* the kube context
* the kube namespace  

# Set-ClusterConfig  
## Parameters
### -ClusterKey \<String>
* The key used to locate the target cluster configuration.
### [-PersistedConfig \<String>]
* The path to the json file that contains per-cluster configurations and other runtime values.
* A sample is attached.
### [-PassThru]
* Will generate an output object that contains the updated runtime configuration.
## [\<CommonParameters>]
## Notes
K8sShell includes the following alias for **Set-ClusterConfig**:
* ksscc

# Overview
* Each time a cmdlet is invoked, an attempt is made to resolve the kube config file and the kube context. These values can be configured in a variety of ways, which are hierarchical.
* The most powerful way is via the persisted configuration path which involves a json file named whatever you choose that is passed to the `Set-ClusterConfig` cmdlet, e.g.:  
`Set-ClusterConfig config_file_key -PersistedConfig .\config.json`  
* In the previous, the value of `config_file_key` will be used as an index into the cluster-configs element within `config.json` and will result in the values of various runtime settings such as the kubernetes file to use, the context, default namespace, etc. being loaded into memory.
* Most cmdlets support supplying these directly as parameters: `-KubeConfig` (alias `KC`) and `-Context` (alias `CTX`) `-ClusterConfigKey` (alias `CCK`).

# How the Kube Config File is Resolved
1. If the user has specified a cluster key via `-ClusterConfigKey` into an already-loaded configuration file, then the value for the key `kube-config-file` from the corresponding cluster config entry will be used as the kube config file.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
2. The kube config file passed to the cmdlet on the command line via `-KubeConfig`.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
3. If there is a session variable defined with the name `KubeConfigFile`, then its value will be used as the kube config file.  
   a. When a cluster config from a loaded configuration file is active, this is the kube config file that will be used.  
   b. Hence, a cmdlet like [[Get–Pods]] can be run without specifying any other parameters as long as the cluster config either specifies a context, or the kube config file has a default context defined.
4. If there is an environment variable named `KUBECONFIG` defined, then its value will be used as the kube config file.
5. If a kube config file named `config` can be found in the `$HOMEDRIVE$HOMEPATH\.kube\` directory, then that will be used as the kube config file.  
   a. If this fails, then the command will fail.


# How the Kube Context is Resolved
1. If the user has specified a cluster key via `-ClusterConfigKey` into an already-loaded configuration file, then the value for the key `kube-context` from the corresponding cluster config entry will be used as the kube config context.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
2. The context string passed to the cmdlet on the command line via `-Context`.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
3. If there is a session variable defined with the name `KubeContext`, then its value will be used as the kube config context.  
   a. When a cluster config from a loaded configuration file is active, this is the kube config context that will be used.  
   b. Hence, a cmdlet like [[Get–Pods]] can be run without specifying any other parameters.
4. The default context defined in the kube config file.  
   a. If this fails, then the command will fail.


# How the Namespace is Resolved
1. If the user has specified a cluster key via `-ClusterConfigKey` into an already-loaded configuration file, then the value for the key `kube-namespace` from the corresponding cluster config entry will be used as the cluster namespace.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
2. The namespace string passed to the cmdlet on the command line via `-Namespace`.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
3. If there is a session variable defined with the name `KubeNamespace`, then its value will be used as the cluster namespace.  
   a. When a cluster config from a loaded configuration file is active, this is the cluster namespace that will be used.  
   b. Hence, a cmdlet like [[Get–Pods]] can be run without specifying any other parameters.  
   c. If this fails, then the cmdlet will be run against all namespaces.  

# How the Output Directory is Resolved
* Certain cmdlets generate text/log output, e.g. [[Save-Logs]].
* There is the capability to specify a cluster-agnostic output directory as well as having output directories per cluster.  
* The cluster-agnostic output directory is used in the event that there is no cluster-specific directory defined.  

1. If the user has specified a cluster key via `-ClusterConfigKey` into an already-loaded configuration file, then the value for the key `output-directory` from the corresponding cluster config entry will be used as the cluster output directory.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.
2. The namespace string passed to the cmdlet on the command line via `-Namespace`.  
  If a cluster config has been loaded via `Set-ClusterConfig`, then this would temporarily override that configuration for the duration of the cmdlet invocation.


# Pipeline Particulars
* Each time a cmdlet is invoked, an `InvocationConfig` is created which is particular to that cmdlet's invocation which is a result of what is passed to a cmdlet on the command line, such as a kube config file, kube context, or namespace.
* In the case of cmdlets which accept pipelined objects, the kube config file, kube context, and where applicable, the namespace of the object, take precedence over what is passed to the cmdlet taking the pipelined input.
    * Hence, if you pipe a node object into a pod object where the kube config files are different (e.g. `Get-Nodes -KubeConfig 'foo.cfg' | Get-Pods -KubeConfig 'bar.cfg'`), the kube config file specified for `Get-Nodes` would take priority in the invocation of `Get-Pods`.