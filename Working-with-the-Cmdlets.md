
![Cmdlets Colored](https://github.com/anongitmous/k8sShell/assets/25258587/c613a17e-6d69-4251-af8a-dfef783ca37d)  

It will be helpful to open the above image in a new tab in order to follow along.

Most of the K8sShell cmdlets share common functionality, parameters, behaviors, etc.  

Referring to the above diagram, all of the boxes that are colored are cmdlets exported by the K8sShell module.  

Those boxes which are only outlined (in red), provide functionality to the cmdlets that are below them in the graphic. This is cumulative.  

Hence, looking at the graphic, we see at the top a box entitled 'CmdletBase'. Whatever functionality that provides exists all the way down to the very bottom and furthermost right box entitled 'GetCronJobsCmdlet'.  
* The [[Get–CronJobs]] cmdlet not only gets that functionality, but the functionality of every red-outlined box above it that can be traced back to the very top of the diagram, CmdletBase.  

Depending upon what the underlying Kubernetes Client API exposes, some cmdlets have more functionality, and some have less.  

The easiest way to discover what functionality is available to a cmdlet it so simply call [[Get-Help|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help]] and pass it the name of the K8sShell cmdlet of interest along with the -Detailed switch, like so:
`Get-Help Get-Pods -Detailed`  

The output of that will appear thusly:



