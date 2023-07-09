# Introduction 
Cmdlet directives are used to control which cmdlets are forbidden from running as well as which cmdlets require an explicit override in order to run on a per-cluster basis. For example, on a production cluster, you might want to forbid running some of the 'Remove-' cmdlets (e.g. Pod, Deployment, Svc), and require an explicit override in order to run e.g. the Remove-Job cmdlet. But on a QA cluster, you might not want to forbid any nor require an override for any. This functionality is only enabled if using the cluster configuration approach as detailed [[here|Configuration]]. There are two types:  
* Overridable
* Forbidden

For any given cluster config (elements of the cluster-configs name in the configuration file), there is the option to have a dictionary element named 'cmdlet-directives'. For reference, follow along with the sample configuration json as found [[here|Configuration#example]].

# Overridable
* 

# Forbidden