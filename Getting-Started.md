# Requirements
* Latest PowerShell (7.3.3 as of this writing)  

# Installing  
* `Install-Module -Name Mtf.K8sShell`  


# Configuring  
* For detailed instructions and information, see [[configuration]].  
* To get the most basic functionality working, simply save the [[config.json|getting started#example]] at the bottom of this page and then fill in the following fields with your environment's particulars:  
  * Global (i.e. these values are outside of the `cluster-configs` name/value portion of the JSON)   
    * kubectl-path  
    * kubectl-shell  
    * output-directory  
  * Cluster  
    * kube-config-file  
    * kube-context  
    * kube-namespace  
    * kubectl-shell  
      * If `$null` or `''`, the global value will be used.  
    * output-directory  
      * If `$null` or `''`, the global value will be used.  

* Import the K8sShell module  
  `Import-Module Mtf.K8sShell`  
* Load the persisted configuration (using full path to the configuration file and changing the name if necessary) and set the current cluster  
  `Set-ClusterConfig cluster -PersistedConfig .\config.json`  
* Try running a cmdlet, e.g. `Get-Pods`  
* If you experience any issues with running the K8sShell cmdlets, consult the [[debugging & troubleshooting|debugging]] page.


# Example

<details>
    <summary>Config.json</summary>

````
{
    "kubectl-path": "<path_to>/kubectl.exe",
    "kubectl-shell": "<shell_to_use>",
    "output-directory":  "<output_directory_for_saving_logs>",
    "cluster-configs": {
      "production": {
        "cmdlet-directives": {
          "override-required": [
            "Remove-K8sJob"
          ],
          "forbidden": [
            "Remove-Deployment",
            "Remove-Endpoint",
            "Remove-Node",
            "Remove-PersistentVolumeClaim",
            "Remove-PersistentVolume",
            "Remove-Pod",
            "Remove-Secret",
            "Remove-K8sService"
          ]
        },
        "kube-config-file": "<path_to_kubecfg>",
        "kube-context": "<kube_cfg_ctx>",
        "kube-namespace": "<default_namespace_to_use>",
        "kube-port-forwarding": {
          "mysql": {
            "label-key": "app",
            "local-port": 20306,
            "remote-ports": [ 3306 ]
          },
          "redis": {
            "label-key": "app",
            "local-port": 23379,
            "remote-ports": [ 6379 ]
          },
          "webapp": {
            "label-key": "app",
            "local-port": 8080,
            "remote-ports": [ 8080 ]
          }
        },
        "kube-proxy-port": null,
        "kubectl-shell": "<override_for_global_shell_or_empty>",
        "output-directory": "<override_for_global_directory_or_empty"
      }
    }
  }
````
</details>