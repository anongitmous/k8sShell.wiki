# -FieldSelector
* Selector (field query) to filter on, supports: `=`, `==`, and `!=`.  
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
* Selector (label query) to filter on, supports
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

