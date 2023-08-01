# Introduction 
Cmdlet directives are used to control, on a per-cluster basis, which cmdlets are forbidden from running as well as which cmdlets require an explicit override in order to run. The overarching goal of this functionality is to prevent catastrophic mistakes from occurring on, in particular, production clusters. For example, on such a cluster, you might want to forbid running some of the 'Remove-' cmdlets (e.g. [[Pod|Remove–Pod]], [[Deployment|Remove–Deployment]], [[Svc|Remove–K8sService]]), and require an explicit override in order to run e.g. the [[Remove–K8sJob]] cmdlet. But on a QA cluster, you might not want to forbid any cmdlets nor require an override for any as well.  

This functionality is only enabled if using the cluster configuration approach as detailed [[here|Configuration]]. There are two types:  
* Overridable
* Forbidden

For any given cluster config (elements of the cluster-configs name in the configuration file), there is the option to have a dictionary element named `cmdlet-directives`. For reference, it is recommended that you follow along with the sample configuration json as found [[here|Configuration#example]].

# Overridable
* Cmdlets that are listed here will require an explicit confirmation in order to run.
* This is irrespective of where the cmdlet appears within any given pipeline.
    * e.g. in the following scenario, if [[Get–Containers]] was listed as requiring an override, then the pipeline would be stopped if permission to proceed were not given
      `Get-Pods -Namespace 'prometheus' | ? {$_.Name -match 'release.+prometheus-server' -and $_.Restarts -gt 0} | Get-Containers | ? {$_.Container -match 'configmap-reload'} | Start-KubectlExec -Shell 'bin/sh'`  
* The message that is displayed is akin to the following
![image](https://github.com/anongitmous/k8sShell/assets/25258587/0e1739f7-ba55-4f51-9bbb-bdf0efba962c)


# Forbidden
* Cmdlets that are listed here will not be allowed to run.
* This is irrespective of where the cmdlet appears within any given pipeline.
    * e.g. in the following scenario, if [[Get–Containers]] was listed as being forbidden, then the pipeline would be stopped  
      `Get-Pods | Get-Containers | Where-Object {$_.State -like '*Running*'} | Show-Logs -Debug -Timestamps | Select-String 'INFO:root:GET'`  
* The message that is displayed is akin to the following
![image](https://github.com/anongitmous/k8sShell/assets/25258587/8bd44a87-41f6-4b45-b9f6-d82682fe9bb1)

# Example
Referring to the [[example config|Configuration#example]], if the production cluster configuration were active, then the following cmdlets would require an explicit override in order to run:  
[[Remove–K8sJob]]  

and the following cmdlets would be forbidden from running:  
[[Remove–Deployment]]  
[[Remove–Endpoint]]  
[[Remove–Node]]  
[[Remove–PersistentVolumeClaim]]  
[[Remove–PersistentVolume]]  
[[Remove–Pod]]  
[[Remove–Secret]]  
[[Remove–K8sService]]  

