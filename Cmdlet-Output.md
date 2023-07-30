![image](https://github.com/anongitmous/k8sShell/assets/25258587/12ff5290-b434-486c-902a-91b1d3d9a69c)

All of the cmdlets exported by K8sShell which return objects and are not utility cmdlets (e.g. [[Show-ServiceSelectors|Show–ServiceSelectors]]) implement common functionality.

Referring to the above graphic (if necessary, open it in a new tab or window to see more detail), all cmdlets which are of the same color implement common functionality with all of the other cmdlets in the same color group.

The amount of common functionality available to the output objects for any given color group is dictated by its place in the above hierarchy: those outputs higher in the graphic have less common functionality than do the outputs that are lower in the graphic.  

In all of the following, the functionality of each is cumulative, i.e. the 
![image](https://github.com/anongitmous/k8sShell/assets/25258587/959533b6-723d-4e05-b830-2c2407aae4df) follows the 
![image](https://github.com/anongitmous/k8sShell/assets/25258587/077f02a8-2efe-416f-8353-9dbe843d7209) which means that it has the functionality of both.





|![image](https://github.com/anongitmous/k8sShell/assets/25258587/5de65984-bd08-409f-9d3c-933fbcc9e95a) |                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|GetK8s()                                                                                               | Get the underlying Kubernetes API object. See [-ShowStructure](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters-Detail#-showstructure)  |
|AsJson(bool noNulls = false)                                                                           | Display the object in JSON format. See [-AsJson](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters-Detail#-AsJson)                       |  



|![image](https://github.com/anongitmous/k8sShell/assets/25258587/0ca94f39-87e0-41ad-adb5-9ebb1cd529f6) | Type    | Description                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|public IDictionary<string, string> Annotations                                                         |Property | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)                                                                                         |
|public IList<string> AnnotationKeyMatches(string key)                                                  |Method   | Get all annotation values that match the `key`regex.                                                                                                                          |
|public bool AnnotationKeyExists(string key)                                                            |Method   | Return `true` if any of the annotation keys match the `key` regex.                                                                                                            |
|public bool AnnotationValueExists(string value)                                                        |Method   | Return `true` if any of the annotation values match the `value` regex.                                                                                                        |
|public IDictionary<string, string> AnnotationKeyValueMatches(string key, string value)                 |Method   | Get all annotation key/value pairs that match both the `key` and `value` regexes.                                                                                             |
|public bool AnnotationKeyValueExists(string key, string value)                                         |Method   | Return `true` if any of the annotation key/value pairs match both the `key` and `value` regexes.                                                                              |
|public TimeSpan? ElapsedSinceCreated()                                                                 |Method   | Get the elapsed time since the Kubernetes object was created.                                                                                                                 |
|public uint? ElapsedSecondsSinceCreated()                                                              |Method   | Get the elapsed seconds since the Kubernetes object was created.                                                                                                              |
|public uint? ElapsedMinutesSinceCreated()                                                              |Method   | Get the elapsed minutes since the Kubernetes object was created.                                                                                                              |
|public uint? ElapsedHoursSinceCreated()                                                                |Method   | Get the elapsed hours since the Kubernetes object was created.                                                                                                                |
|public uint? ElapsedDaysSinceCreated()                                                                 |Method   | Get the elapsed days since the Kubernetes object was created.                                                                                                                 |
|public DateTime? CreateTime()                                                                          |Method   | Get the Kubernetes object creation time.                                                                                                                                      |
|public DateTime? DeleteTime()                                                                          |Method   | Get the Kubernetes object deletion time.                                                                                                                                      |
|public bool CreatedAfter(DateTime dt)                                                                  |Method   | Return `true` if the Kubernetes object was created after `dt`.                                                                                                                |
|public bool CreatedBefore(DateTime dt)                                                                 |Method   | Return `true` if the Kubernetes object was created before `dt`.                                                                                                               |
|public bool CreatedWithin(string s)                                                                    |Method   | Return `true` if the Kubernetes object was created within the past `s` time units. [See '-Since'](https://github.com/anongitmous/k8sShell/wiki/Save%E2%80%93Logs#parameters)  |
|public bool DeletedWithin(string s)                                                                    |Method   | Return `true` if the Kubernetes object was deleted within the past `s` time unites. [See '-Since'](https://github.com/anongitmous/k8sShell/wiki/Save%E2%80%93Logs#parameters) |
|public string GetName()                                                                                |Method   | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/)                                                                                               |
|public string GetNamespace()                                                                           |Method   | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)                                                                                          |
|public IDictionary<string, string> Labels                                                              |Property | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)                                                                                              |
|public IList<string> LabelKeyMatches(string key)                                                       |Method   | Get all label values that match the `key`regex.                                                                                                                               |
|public bool LabelKeyExists(string key)                                                                 |Method   | Return `true` if any of the label keys match the `key` regex.                                                                                                                 |
|public bool LabelValueExists(string value)                                                             |Method   | Return `true` if any of the label values match the `value` regex.                                                                                                             |
|public IDictionary<string, string> LabelKeyValueMatches(string key, string value)                      |Method   | Get all label key/value pairs that match both the `key` and `value` regexes.                                                                                                  |
|public bool LabelKeyValueExists(string key, string value)                                              |Method   | Return `true` if any of the annotation key/value pairs match both the `key` and `value` regexes.                                                                              |


|![image](https://github.com/anongitmous/k8sShell/assets/25258587/5bd8a57b-1ac6-48a7-ac6a-433196f8d256) |                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|public S GetSpec()                                                                                     |                                                                                                                                                       |  



|![image](https://github.com/anongitmous/k8sShell/assets/25258587/c8a6ee76-c2a8-4d2e-88af-460c8df3315b) |                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|public IList<C> GetAllConditions()                                                                     |                                                                                                                                                       |
|public List<C> GetConditionsByAny(string text)                                                         |                                                                                                                                                       |
|public List<C> GetConditionsByMessage(string message)                                                  |                                                                                                                                                       |
|public List<C> GetConditionsByReason(string reason)                                                    |                                                                                                                                                       |
|public List<C> GetConditionsByType(string type)                                                        |                                                                                                                                                       |
|public C GetMostRecentConditionByAny(string text)                                                      |                                                                                                                                                       |
|public C GetMostRecentConditionByMessage(string message)                                               |                                                                                                                                                       |
|public C GetMostRecentConditionByReason(string reason)                                                 |                                                                                                                                                       |
|public C GetMostRecentConditionByType(string type)                                                     |                                                                                                                                                       |
|protected C GetMostRecentCondition()                                                                   |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |
|                                                                                                       |                                                                                                                                                       |






ℹ️ In general, for any cmdlet, to display an output object's properties and methods, pipe the cmdlet's output into [[Get-Member|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-member]], e.g. `Get-Pods | Get-Member`.  

  
