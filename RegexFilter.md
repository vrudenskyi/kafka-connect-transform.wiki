Transformation allows keep or drop messages using regular expression rules

    com.mckesson.kafka.connect.transform.RegexFilter
#### Configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyTo| list of parts of a kafka message where regexp transformation will be applied|list |required| list of 'keywords' defined in [Expressions](Expressions) 
|conditions| list of [condition](IfCondition) can be defined for each rule  definitions| list | required |
filterType| **drop** - drop event if any condition matches, keep otherwise <br/>**keep** - keep event if any condition matches, drop otherwise|string|drop|

