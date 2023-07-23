Remove the Kubernetes \<template> resource(s).
# Syntax

> #### Remove-\<template>
> [-\<template>] <Mtf.Kubernetes.Models.\<template>[]>  
> [[[\<K8sShellRemoveParameters>|Remove Parameters]]]  
> [[[\<K8sShellCommonCore>|Common Parameters#non-namespaced-core-context]]]  
> [\<CommonParameters>]  

# Description
Removes \<template> resource objects from the cluster.  

See the [[example output|Remove–Template#example]].  

# Examples  
ℹ️ See [[A Note about the Examples]]  

**1. Delete all \<template> from the currently-active namespace**
> #### Get-\<template> | Remove-\<template>  
> * The results from [[Get–\<template>]] are piped into Remove-\<template>  
> * If there is no currently active namespace (i.e. namespace is `$null` or an empty string `''`), then this would delete all \<template> from all namespaces.  
> * Using aliasing, the above can be shortened to  
    `ks\<template> | ksr\<template>`  


**2. Delete all \<template> from the 'foo' namespace**
> #### Get-\<template> -Namespace 'foo' | Remove-\<template>  
> * Using aliasing, the above can be shortened to  
    `ks\<template> -ns 'foo' | ksr\<template>`  


**3. Delete the \<template> named 'my_\<template>' in the 'foo' namespace**
> #### Get-\<template> -Namespace 'foo' | Where-Object {$_.Name -match 'my_\<template>'} | Remove-\<template>
> * To do a trial run, utilize the `-DryRun All` option:  
>   `Get-\<template> -Namespace 'foo' | Where-Object {$_.Name -match 'my_\<template>'} | Remove-\<template> -DryRun All`  
> * Using aliasing, the previous can be shortened to  
    `ks\<template> | ? {$_.Name -match 'my_\<template>'} | ksr\<template> -DryRun All`  


# Parameters
**-\<template>**  
* Specifies the \<template>(s) to delete.  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Mtf.Kubernetes.Models.\<template>[] |
|Aliases:                     |                                    |
|Position:                    |0                                   |
|Default value:               |None                                |
|Accept pipeline input:       |True                                |
|Accept wildcard characters:  |False                               |  

See [[Remove Parameters]]  
See [[Common Parameters/Non-namespaced Core Context|Common Parameters#non-namespaced-core-context]]  

# Inputs
* Mtf.Kubernetes.Models.\<template>  
  You can pipe \<template> object(s) to this cmdlet.  

# Outputs
Mtf.Kubernetes.K8sWrapperCommon.K8sObjectDeleterResponse<k8s.Models.\<template>>

## Example  
(the [[DryRun|Remove-Parameters#-dryrun]] parameter was used here)  
\<template image>  

# Notes
K8sShell includes the following alias for **Remove-Template**:
* \<template alias>  

This cmdlet does not have a namespace parameter because the service objects processed by it are self-contained in that they carry with them the [[InvocationConfig|Configuration#pipeline-particulars]] active at their creation.

# Related
- [[Get–\<template>]]  
