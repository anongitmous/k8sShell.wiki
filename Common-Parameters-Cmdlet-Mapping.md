
![Cmdlets Colored](https://github.com/anongitmous/k8sShell/assets/25258587/c613a17e-6d69-4251-af8a-dfef783ca37d)  

The above graphic serves as a rough road map as to the organization of the various cmdlets implemented in K8sShell. Open the image in a new window to see more detail.  

Solid-colored boxes are cmdlets exported by K8sShell.  

Boxes that are outlined in red are not cmdlets, but rather serve to provide common functionality to the cmdlets which follow them in the graphic.  

The below table maps the cmdlet color groups to the common parameters which are available when executing any cmdlet within a given group.  

ℹ️ 'N/A' in the below does not mean that there aren't any parameters in common for the cmdlet(s) in a group. What it means is that the cmdlet(s) don't make use of any of the global or cluster runtime configuration-based parameters as detailed [[here|common parameters detail]].  
ℹ️ Color schemes for which there is only a single cmdlet merely indicate that the cmdlet in question has no other cmdlets with which it shares functionality at the same level.  


|Cmdlet Group                                                                                           |Parameter Set                                                                                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/41cd90a2-e9cf-4d7c-8bea-e9b14de459d2) | [Namespaced All](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#namespaced-all)                                                                                                                              |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/1d3903f0-7111-4abc-99c1-71f0ca2cb7da) | [Non-Namespaced All](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#non-namespaced-all)                                                                                                                      |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/73934f90-d3d5-40be-a8d8-a3063b7ce737) | [Remove](https://github.com/anongitmous/k8sShell/wiki/Remove-Parameters)                                                                                                                                                     |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/c63b5304-1155-4422-96ac-36f4615835f2) | [Namespaced Core Context](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#namespaced-core-context)                                                                                                            |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/009c50e4-ce34-4697-9233-2a3b9eb8f724) | [Non-Namespaced Core Context](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#non-namespaced-core-context)                                                                                                    |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/b00144f6-fbcd-40a5-9bae-9b35264013bf) | [Filter and Show](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#filter-and-show)                                                                                                                            |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/e3f2a840-fe91-413a-abae-2f58d94c1baa) | [Namespaced Core Context](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#namespaced-core-context), [Filter and Show](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#filter-and-show)         |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/4bac4857-d90b-4879-89a8-a19bea0bf543) | [Non-Namespaced Core Context](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#non-namespaced-core-context), [Filter and Show](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#filter-and-show) |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/d80f2a24-6c18-48c6-8b49-7956283e448d) | [Non-Namespaced/Watch/Selectors](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#namespaced-non-watch-non-selectors)                                                                                          |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/c381ceff-5011-428d-886d-060b596bb082) | N/A                                                                                                                                                                                                                          |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/9b203ba5-0045-43d5-bebb-2f25d59deafa) | N/A                                                                                                                                                                                                                          |  


From the command line, the easiest way to see which common parameters (if any) are supported by a cmdlet, is to pass the cmdlet in question to the [[Get-Help|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help]] cmdlet.


E.g. Looking at the cmdlet color group ![image](https://github.com/anongitmous/k8sShell/assets/25258587/41cd90a2-e9cf-4d7c-8bea-e9b14de459d2) and comparing the output of `Get-Help Get-Pods -Detailed` with `Get-Help Get-K8sJobs -Detailed`, it is readily seen that they share the following parameters:
* -AsJson  
* -ClusterConfigKey  
* -Context  
* -FieldSelector  
* -Filter  
* -KubeConfig  
* -LabelSelector  
* -Namespace  
* -NoNulls  
* -ResultSize  
* -ShowStructure  
* -TimeOut  
* -Watch  

Per the table entry for the cmdlet color group ![image](https://github.com/anongitmous/k8sShell/assets/25258587/41cd90a2-e9cf-4d7c-8bea-e9b14de459d2) we find that the listed parameters comprise those found in [['Namespaced All'|Common-Parameters#namespaced-all]] as expected.  






