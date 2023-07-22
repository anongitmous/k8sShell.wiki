Add and remove CIDRs to/from ingress whitelists.  
# Syntax  

> #### Edit-IngressWhitelist  
> [-Ingress] <Mtf.Kubernetes.Models.V1K8sBetaIngress[]>  
> [-CidrsAdd <String[]>]  
> [-CidrsRemove <String[]>]  
> [-WhatIf]  
> [[[\<K8sShellCoreParameters>|Common Parameters#namespaced-core-context]]]  
> [[[\<K8sShellShowParameters>|Common Parameters#filter-and-show]]]  
> [\<CommonParameters>]  

# Description
For each ingress received from the output of [[Get–Ingress]], add or remove the CIDRs specified via the `-CidrsAdd` and `-CidrsRemove` arguments.  

This cmdlet does not validate whether it has been given valid CIDRs. What it does do is the following:  
* Check whether the IP portion of the supplied CIDR exists already.  
  * If it does, determine whether the mask portion matches.  
    * If it does, do nothing but put the ingress object that was given back into the pipeline (emitting a debug msg)  
    * If it doesn't, remove the existing CIDR and patch the new one
  * If it doesn't, patch the new CIDR  

The resultant ingress is written back to the pipeline.  


See the [[example output|Get–Ingress#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Return all ingress objects for the currently configured namespace**
> #### Get-Ingress  
> * Using aliasing, the above can be shortened to  
    `ksgi`  

**2. Get all ingress rules from the 'foo' namespace**
> #### Get-Ingress -Namespace 'foo'  
> * Using aliasing, the above can be shortened to  
    `ksgi -ns 'foo'`  

**3. Show the ingress rules for the currently configured namespace**  
> #### Get-Ingress | Show-IngressRule  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssir`  

**4. Show the ingress tls for the currently configured namespace**  
> #### Get-Ingress | Show-IngressTls  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssit`  

**5. Show the ingress whitelist for the currently configured namespace**  
> #### Get-Ingress | Show-IngressWhitelist  
> * Using aliasing, the above can be shortened to  
    `ksgi | kssiw`  

**6. Show the ingress for each of the input endpoint objects retrieved from the currently configured namespace**  
> #### Get-Endpoints | Get-Ingress  
> * Using aliasing, the above can be shortened to  
    `ksgep | ksgi`  


# Parameters  

**-Ingress**  
* Ingress objects returned from [[Get–Ingress]].  

|                             |                                          |
| --------------------------- | ---------------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.V1K8sBetaIngress[]  |
|Aliases:                     |                                          |
|Position:                    |0                                         |
|Default value:               |None                                      |
|Accept pipeline input:       |True                                      |
|Accept wildcard characters:  |False                                     |  


**-CidrsAdd**  
* The CIDRs to add to the whitelist.  

|                             |                                          |
| --------------------------- | ---------------------------------------- |
|Type:                        |\<String>[]                               |
|Aliases:                     |                                          |
|Position:                    |Named                                     |
|Default value:               |None                                      |
|Accept pipeline input:       |False                                     |
|Accept wildcard characters:  |False                                     |  


**-CidrsRemove**  
* The CIDRs to remove from the whitelist.  

|                             |                                          |
| --------------------------- | ---------------------------------------- |
|Type:                        |\<String>[]                               |
|Aliases:                     |                                          |
|Position:                    |Named                                     |
|Default value:               |None                                      |
|Accept pipeline input:       |False                                     |
|Accept wildcard characters:  |False                                     |  


**-WhatIf**  
* If set, will not change the whitelist setting for the ingress, but will return an object indicating what it would look like.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |SwitchParameter                     |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |False                               |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


# Outputs
Mtf.Kubernetes.Models.V1K8sBetaIngress  

## Example
![image](https://github.com/anongitmous/k8sShell/assets/25258587/1c431c9e-4a1a-4479-b80e-3345617d53a2)  


# Notes
K8sShell includes the following alias for **Edit-IngressWhitelist**:
* kseiwl  

# Related  
- [[Get–Ingress]]  
- [[Show–IngressWhitelist]]  