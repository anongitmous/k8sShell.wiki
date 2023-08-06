![image](https://github.com/anongitmous/k8sShell/assets/25258587/12ff5290-b434-486c-902a-91b1d3d9a69c)

All of the cmdlets exported by K8sShell which return objects and are not utility cmdlets (e.g. [[Show-ServiceSelectors|Show–ServiceSelectors]]) implement common functionality.

Referring to the above graphic (if necessary, open it in a new tab or window to see more detail), all cmdlets which are of the same color implement common functionality with all of the other cmdlets in the same color group.

The level of common functionality available to the output objects for any given color group is dictated by its place in the above hierarchy: those outputs higher in the graphic have less common functionality than do the outputs that are lower in the graphic.  

* In the following tables, those fields that have a type of Property are available on every object and those that have a type of Method are optionally queryable.  
* While all of the output object color groups expose identical common functionality, that does not mean that each cmdlet's output does not have its own methods and properties which are not in common with other cmdlet outputs in the same color group.
* Cmdlet outputs that do not belong to any color group do not necessarily share no common methods or properties with other cmdlet outputs, only that the common fields are not identical.
* The graphic above and tables below are to serve as general guidelines to discovering which cmdlets share common functionality. Hence:  
  ℹ️ in general, to discover a cmdlet's output object properties and methods, pipe the cmdlet's output into [[Get-Member|https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-member]], e.g. `Get-Pods | Get-Member`.  


# ![image](https://github.com/anongitmous/k8sShell/assets/25258587/60bd8d9c-bc55-4e51-a0ee-9470d6ed572d) Group  
|Field                        |Type   |Description                                                                                                                                            |
| --------------------------- | ------| ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|GetK8s()                     |Method | Get the underlying Kubernetes API object. See [-ShowStructure](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters-Detail#-showstructure)  |
|AsJson(bool noNulls = false) |Method | Display the object in JSON format. See [-AsJson](https://github.com/anongitmous/k8sShell/wiki/Common-Parameters-Detail#-AsJson)                       |


# ![image](https://github.com/anongitmous/k8sShell/assets/25258587/8946e701-c5d9-4dc6-a591-bc0a78f87d18) Group  

|Field                                                                                           | Type    | Description                                                                                                                                                                   |
| -----------------------------------------------------------------------------------------------| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|IDictionary<string, string> Annotations                                                         |Property | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)                                                                                         |
|IList<string> AnnotationKeyMatches(string key)                                                  |Method   | Get all annotation values that match the `key`regex.                                                                                                                          |
|bool AnnotationKeyExists(string key)                                                            |Method   | Return `true` if any of the annotation keys match the `key` regex.                                                                                                            |
|bool AnnotationValueExists(string value)                                                        |Method   | Return `true` if any of the annotation values match the `value` regex.                                                                                                        |
|IDictionary<string, string> AnnotationKeyValueMatches(string key, string value)                 |Method   | Get all annotation key/value pairs that match both the `key` and `value` regexes.                                                                                             |
|bool AnnotationKeyValueExists(string key, string value)                                         |Method   | Return `true` if any of the annotation key/value pairs match both the `key` and `value` regexes.                                                                              |
|TimeSpan? ElapsedSinceCreated()                                                                 |Method   | Get the elapsed time since the Kubernetes object was created.                                                                                                                 |
|uint? ElapsedSecondsSinceCreated()                                                              |Method   | Get the elapsed seconds since the Kubernetes object was created.                                                                                                              |
|uint? ElapsedMinutesSinceCreated()                                                              |Method   | Get the elapsed minutes since the Kubernetes object was created.                                                                                                              |
|uint? ElapsedHoursSinceCreated()                                                                |Method   | Get the elapsed hours since the Kubernetes object was created.                                                                                                                |
|uint? ElapsedDaysSinceCreated()                                                                 |Method   | Get the elapsed days since the Kubernetes object was created.                                                                                                                 |
|DateTime? CreateTime()                                                                          |Method   | Get the Kubernetes object creation time.                                                                                                                                      |
|DateTime? DeleteTime()                                                                          |Method   | Get the Kubernetes object deletion time.                                                                                                                                      |
|bool CreatedAfter(DateTime dt)                                                                  |Method   | Return `true` if the Kubernetes object was created after `dt`.                                                                                                                |
|bool CreatedBefore(DateTime dt)                                                                 |Method   | Return `true` if the Kubernetes object was created before `dt`.                                                                                                               |
|bool CreatedWithin(string s)                                                                    |Method   | Return `true` if the Kubernetes object was created within the past `s` time units. [See '-Since'](https://github.com/anongitmous/k8sShell/wiki/Save%E2%80%93Logs#parameters)  |
|bool DeletedWithin(string s)                                                                    |Method   | Return `true` if the Kubernetes object was deleted within the past `s` time unites. [See '-Since'](https://github.com/anongitmous/k8sShell/wiki/Save%E2%80%93Logs#parameters) |
|k8s.Models.V1ObjectMeta GetMetadata()                                                           |Method   | [See](https://kubernetes.io/docs/reference/kubernetes-api/common-definitions/object-meta/)                                                                                    |
|string GetName()                                                                                |Method   | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/)                                                                                               |
|string GetNamespace()                                                                           |Method   | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)                                                                                          |
|IList<k8s.Models.V1OwnerReference> GetOwnerReferences()                                         |Method   | [See 'ownerReferences'](https://kubernetes.io/docs/reference/kubernetes-api/common-definitions/object-meta/)                                                                  |
|IDictionary<string, string> Labels                                                              |Property | [See](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)                                                                                              |
|IList<string> LabelKeyMatches(string key)                                                       |Method   | Get all label values that match the `key`regex.                                                                                                                               |
|bool LabelKeyExists(string key)                                                                 |Method   | Return `true` if any of the label keys match the `key` regex.                                                                                                                 |
|bool LabelValueExists(string value)                                                             |Method   | Return `true` if any of the label values match the `value` regex.                                                                                                             |
|IDictionary<string, string> LabelKeyValueMatches(string key, string value)                      |Method   | Get all label key/value pairs that match both the `key` and `value` regexes.                                                                                                  |
|bool LabelKeyValueExists(string key, string value)                                              |Method   | Return `true` if any of the annotation key/value pairs match both the `key` and `value` regexes.                                                                              |
|bool OwnerReferenceKindHasMatch(string value)                                                   |Method   | Return `true` if any of the owner reference's `V1OwnerReference.Kind` property matches the regex of `value`.                                                                  |
|IList<k8s.Models.V1OwnerReference> OwnerReferenceKindMatches(string value)                      |Method   | Return all of the owner references where the regex of `value` matches `V1OwnerReference.Kind`.                                                                                |
|bool OwnerReferenceNameHasMatch(string value)                                                   |Method   | Return `true` if any of the owner reference's `V1OwnerReference.Name` property matches the regex of `value`.                                                                  |
|IList<k8s.Models.V1OwnerReference> OwnerReferenceNameMatches(string value)                      |Method   | Return all of the owner references where the regex of `value` matches `V1OwnerReference.Name`.                                                                                |
|bool OwnerReferenceUidHasMatch(string value)                                                    |Method   | Return `true` if any of the owner reference's `V1OwnerReference.Uid` property matches the regex of `value`.                                                                   |
|IList<k8s.Models.V1OwnerReference> OwnerReferenceUidMatches(string value)                       |Method   | Return all of the owner references where the regex of `value` matches `V1OwnerReference.Uid`.                                                                                 |



# ![image](https://github.com/anongitmous/k8sShell/assets/25258587/f65fa649-b5f1-4c1d-8215-5f82fe89d49d) Group  
|Field       |Type     |Description                                                                                                                                                                                                                                                                                                                                                    |
| -----------| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|S GetSpec() |Method   | `S` is a Kubernetes object's 'spec,' e.g. [PodSpec](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#PodSpec), [NodeSpec](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/node-v1/#NodeSpec), [ServiceSpec](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/service-v1/#ServiceSpec)|  

# ![image](https://github.com/anongitmous/k8sShell/assets/25258587/c1e9a3da-b48f-42f0-9914-3106e45f18b1) Group  
|Field                                             |Type     |Description  [See](https://github.com/anongitmous/k8sShell/wiki/Conditions)   |
| -------------------------------------------------| ------- | ---------------------------------------------------------------------------- |
|List<C> GetAllConditions()                        |Method   | Get all of the conditions for the object.                                    |
|List<C> GetConditionsByAny(string text)           |Method   | Get all of the conditions that match the regex `text`.                       |
|List<C> GetConditionsByMessage(string message)    |Method   | Get all of the conditions where the message matches the regex `message`.     |
|List<C> GetConditionsByReason(string reason)      |Method   | Get all of the conditions where the reason matches the regex `reason`.       |
|List<C> GetConditionsByType(string type)          |Method   | Get all of the conditions where the type matches the regex `type`.           |
|C GetMostRecentConditionByAny(string text)        |Method   | Get the most recent condition that matches the regex `text`.                 |
|C GetMostRecentConditionByMessage(string message) |Method   | Get the most recent condition where the message matches the regex `message`. |
|C GetMostRecentConditionByReason(string reason)   |Method   | Get the most recent condition where the reason matches the regex `reason`.   |
|C GetMostRecentConditionByType(string type)       |Method   | Get the most recent condition where the type matches the regex `type`.       |
|C GetMostRecentCondition()                        |Method   | Get the most recent condition.                                               |

