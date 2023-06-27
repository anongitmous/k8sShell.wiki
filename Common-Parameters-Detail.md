# -FieldSelector
* Server-side selector (field query) to filter on, supports: `=`, `==`, and `!=`.  
* e.g. `-FieldSelector 'spec.nodeName=ip-152-20-34-132.us-east-1.compute.internal,status.phase=Running'`.  


|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |String                              |
|Aliases:                     |FS                                  |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  


# -LabelSelector
* Server-side selector (label query) to filter on, supports
    * equality based: `=`, `==`, and `!=`.
      e.g. `-LabelSelector 'key1=value1,key2=value2'`
    * set-based: `in`, `notin`, `exists`  
      e.g. `-LabelSelector 'label in (value1, value2, value3)'`  
      e.g. `-LabelSelector 'label notin (value1, value2)'`  
      e.g. `-LabelSelector 'label'`  (label exists)  
      e.g. `-LabelSelector '!label'`  (label does not exist)  

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |String                              |
|Aliases:                     |LS                                  |
|Position:                    |Named                               |
|Default value:               |None                                |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  

 
# -Timeout
* The number of seconds to wait before the server gives up on an operation.


|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |Unlimited                           |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  

# -Watch
* Monitor the server for changes to a resource.
* Valid values are one of:
    * Added
    * Modified
    * AddedModified
    * Deleted
    * All
* Examples
    * Watch for all pod events:  
      `Get-Pods -Watch All`
    * Watch for all node events:  
      `Get-Nodes -Watch All`
    * Watch for all service events:  
      `Get-Svcs -Watch All`  

|                             |                                                          |
| --------------------------- | -------------------------------------------------------- |
|Type:                        |Mtf.Kubernetes.Transformers.StringToWatchEvent.WatchEvent |
|Aliases:                     |                                                          |
|Position:                    |Named                                                     |
|Default value:               |None                                                      |
|Accept pipeline input:       |False                                                     |
|Accept wildcard characters:  |False                                                     |  

# -ResultSize
* The upper limit of how many objects to return
* The default is no limit. A value of 0 indicates the same.

|                             |                                    |
| --------------------------- | ---------------------------------- |
|Type:                        |Int32                               |
|Aliases:                     |                                    |
|Position:                    |Named                               |
|Default value:               |No limit                            |
|Accept pipeline input:       |False                               |
|Accept wildcard characters:  |False                               |  

# -Filter
* :warning: This is not equivalent to kubectl's JSONPath functionality. As far as I understand it, kubectl's JSONPath functionality has to do with formatting output, selecting portions of the text output returned. This parameter's purpose is for the filtering of objects: reducing the set of objects returned, but you still get the entire object back which can then be manipulated via PowerShell's very powerful object manipulation functionality.
* :warning: I originally created this functionality to filter objects. But it is quite apparent to me that PowerShell's pipeline filtering and managing of objects is much more powerful and more intuitive.
    * If you prefer JSONPath syntax to PowerShell's functionality, this is here for your use.
* :warning: Because `System.Text.Json` does not support JSONPath, this functionality is implemented using `Newtonsoft.Json` which is not a full implementation of JSONPath syntax. If the JSONPath cannot be parsed by Newtonsoft, an exception will be thrown. In this case, an error is logged, and the object is considered to have **not** matched.
* Client-side JSONPath filter to apply to the result set.
* To learn more about the structure of an object for the purposes of JSONPath filtering, make use of the `-AsJson` switch parameter.
* Can take an array of filters
* There are numerous reports of this behavior, an example here: https://stackoverflow.com/questions/51547673/json-path-expression-not-working-without-array
* Examples:
    * Show only those containers that have a build # equal ec123456  
      `Get-Pods | Get-Containers -Filter "$.item[*].env[?(@.name=='BUILD_NUM' && @.value=='ec123456')]"`  
        * Get-Pods | Get-Containers | Where-Object {$_.