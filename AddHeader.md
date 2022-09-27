Transformation adds header(s) to a kafka message.

    com.vrudenskyi.kafka.connect.transform.AddHeader
#### Configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|name| name on the header to add|string |required| 
|value| value to add| string |required|[Expressions](Expressions) can be used
|condition|add header if condition| | | | see [IfCondition](IfCondition) for more details
|names|same as name to add same value to several headers at once| list| | coma separated list |

#### Examples
#### simple add header
create header `data.source` and value `mySource`
```
transforms=add_src_hdr
transforms.add_src_hdr.type=com.vrudenskyi.kafka.connect.transform.AddHeader
transforms.add_src_hdr.value=mySource
transforms.add_src_hdr.names=data.source
```

