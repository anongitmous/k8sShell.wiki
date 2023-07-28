
![Cmdlets Colored](https://github.com/anongitmous/k8sShell/assets/25258587/c613a17e-6d69-4251-af8a-dfef783ca37d)  

The above graphic serves as a rough road map as to the organization of the various cmdlets implemented in K8sShell. Open the image in a new window to see more detail.  

Boxes that are outlined in red are not cmdlets, but rather serve to provide common functionality to the cmdlets which follow them in the graphic. As one moves down through the graphic, the effect of these is cumulative in that boxes below add capabilities and functionality that does not exist in those above.  

Cmdlets that are of the same color have certain core parameters in common. E.g. Comparing the output of `Get-Help Get-Pods -Detailed` with `Get-Help Get-Jobs -Detailed`, it is readily seen that they share the following parameters:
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

It is no coincidence that that set of parameters has been grouped together in the reference as [['Namespaced All'|Common-Parameters#namespaced-all]].  This is a pattern which will appear over and over again.  

Similarly, comparing the outputs of `Get-Help Remove-Ingress -Detailed` and `Get-Help Remove-Job -Detailed`, one is led to [[remove parameters|remove-parameters]] and [[non-namespaced core parameters|Common-Parameters#non-namespaced-core-context]].  

While different cmdlets can certainly have different parameters, those which are of the same color in the above graphic will share a common set of parameters which can be depended upon as one moves amongst cmdlets within a group.  

Color schemes for which there is only a single cmdlet merely indicate that the cmdlet in question has no other cmdlets with which it shares functionality at the same level.  

Those cmdlets which are ![image](https://github.com/anongitmous/k8sShell/assets/25258587/41cd90a2-e9cf-4d7c-8bea-e9b14de459d2) in the above graphic support, at a minimum [[these parameters|common-parameters#namespaced-all]]



'N/A' in the below does not mean that there isn't any parameters in common for the cmdlet(s) in a group. What it means is that the cmdlet(s) don't have any of the global or cluster runtime configuration-based parameters in common.  




|Cmdlet Group                                                                                           |Parameter Set                                                                                                              |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/41cd90a2-e9cf-4d7c-8bea-e9b14de459d2) | [Namespaced All](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#namespaced-all)                           |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/1d3903f0-7111-4abc-99c1-71f0ca2cb7da) | [Non-Namespaced All](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#non-namespaced-all)                   |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/73934f90-d3d5-40be-a8d8-a3063b7ce737) | [Remove](https://github.com/anongitmous/k8sShell/wiki/Remove-Parameters)                                                  |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/c63b5304-1155-4422-96ac-36f4615835f2) | [Namespaced Core Context](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#namespaced-core-context)         |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/009c50e4-ce34-4697-9233-2a3b9eb8f724) | [Non-Namespaced Core Context](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters#non-namespaced-core-context) |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|![image](https://github.com/anongitmous/k8sShell/assets/25258587/9b203ba5-0045-43d5-bebb-2f25d59deafa) | N/A                                                                                                                       |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |
|                                                                                                       | []()                                                                                                                      |