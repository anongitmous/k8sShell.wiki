
![Cmdlets Colored](https://github.com/anongitmous/k8sShell/assets/25258587/c613a17e-6d69-4251-af8a-dfef783ca37d)  

The above graphic should serve as a rough road map as to the organization of the various cmdlets implemented in K8sShell. Open the image in a new window to see more detail.  

Boxes that are outlined in red are not cmdlets, but rather serve to provide common functionality to the cmdlets which follow them in the graphic. As one moves down through the graphic, the effect of these is cumulative in that boxes below add capabilities and functionality that does not exist in those above.  

Cmdlets that are of the same color have certain core parameters in common. E.g. Comparing the output of `Get-Help Get-Pods -Detailed` with `Get-Help Get-Jobs -Detailed`, it is readily seen that they shared the following parameters:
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