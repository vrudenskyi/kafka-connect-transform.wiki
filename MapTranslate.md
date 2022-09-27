Transformation allows to 'translate' one string with another using translation map.

    com.vrudenskyi.kafka.connect.transform.MapTranslate


#### Configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyTo| defines parts of a kafka message where transformation will be applied|list |required| list of 'keywords' defined in [Expressions](Expressions) 
|maps| list of **Map** definitions| list | required |
fallbackKey| Use if no matched maps.|string||[Expressions](Expressions) supported.

**Map** definition options 
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|key| replacement string |string |name defined in \<maps\> list|  [Expressions](Expressions) supported.
|values| if \<applyTo\> value equals to any of string from the list it will be replaced with \<key\> value| list | required |

##### Advanced configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyToValue|custom string data conditions will be applied to |string| | if defined conditions will be applied to the value. [Expressions](Expressions) supported.
|applyToField| string data for regexp will be extracted from a part of a structured message| string || 

#### Examples
##### Translate IP address to sourcetype

add header ‘sourcetype’  based on value from header ‘remoteAddress’<br/>
`10.0.0.1, 10.0.0.11` => `sourcetype = sourcegroup1`<br/>
`10.0.0.2, 10.0.0.22` => `sourcetype = sourcegroup_two`<br/>
for all other IPs => `sourcetype = default_group`

```
transforms = translate
transforms.translate.type=com.vrudenskyi.kafka.connect.transform.MapTranslate
transforms.translate.applyTo=HEADER.sourcetype
transforms.translate.applyToValue=${HEADER.remoteAddress}
transforms.translate.fallbackKey=default_group
transforms.translate.maps=sourcegroup1,sourcegroup2

transforms.translate.maps.sourcegroup1.values=10.0.0.1,10.0.0.11

transforms.translate.maps.sourcegroup2.key=sourcegroup_two
transforms.translate.maps.sourcegroup2.values=10.0.0.2,10.0.0.22
```