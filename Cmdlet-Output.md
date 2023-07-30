![image](https://github.com/anongitmous/k8sShell/assets/25258587/12ff5290-b434-486c-902a-91b1d3d9a69c)

All of the cmdlets exported by K8sShell which return objects and are not utility cmdlets (e.g. [[Show-ServiceSelectors|Show–ServiceSelectors]]) implement common functionality.

Referring to the above graphic (if necessary, open it in a new tab or window to see more detail), all cmdlets which are of the same color implement common functionality with all of the other cmdlets in the same color group.

The amount of common functionality available to the output objects for any given color group is dictated by its place in the above hierarchy: those outputs higher in the graphic have less common functionality than do the outputs that are lower in the graphic.  

In all of the following, the functionality of each is cumulative, i.e. the 
![image](https://github.com/anongitmous/k8sShell/assets/25258587/959533b6-723d-4e05-b830-2c2407aae4df) follows the 
![image](https://github.com/anongitmous/k8sShell/assets/25258587/077f02a8-2efe-416f-8353-9dbe843d7209) which means that it has the functionality of both.


![image](https://github.com/anongitmous/k8sShell/assets/25258587/c0f4d085-8103-4727-82b6-09f3968ad9a2)


|                                                                                                       |                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|`GetK8s()`                                                                                             | Get the underlying Kubernetes API object. See [-ShowStructure](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters-Detail#-showstructure)  |
|`AsJson(bool noNulls = false)`                                                                         | Display the object in JSON format. See [-AsJson](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters-Detail#-AsJson)                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |


![image](https://github.com/anongitmous/k8sShell/assets/25258587/43322254-4df0-4cd2-809e-0074ec44a1aa)



ℹ️ In general, for any cmdlet, to display an output object's properties and methods, pipe the cmdlet's output into [[Get-Member|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-member]], e.g. `Get-Pods | Get-Member`.  

  
