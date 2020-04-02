Transformation allows keep or drop messages using regular expression rules

    com.mckesson.kafka.connect.transform.RegexFilter
#### Configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyTo| defines parts of a kafka message where transformation will be applied|list |required| list of 'keywords' defined in [Expressions](Expressions) 
|conditions| list of [condition](IfCondition) can be defined for each rule  definitions| list | required |
filterType| **drop** - drop event if any condition matches, keep otherwise <br/>**keep** - keep event if any condition matches, drop otherwise|string|drop|
##### Advanced configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyToValue|custom string data conditions will be applied to |string| string value from **applyTo** keyword.| if defined rules will be applied to the value. [Expressions](Expressions) supported.
|applyToField| string data for regexp will be extracted from a part of a structured message| string || 


