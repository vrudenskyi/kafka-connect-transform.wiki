## AddHeader
Add header(s) to a kafka message.

    com.mckesson.kafka.connect.transform.AddHeader
#### Configuration Options
|Name|Description|Type|Default|Importance|Valid Values|Notes
|--|--|--|--|--|--|--|
|name| name on the header to add|string | |required| |
|value| value to add| string | | required| |[Expressions](Expressions.rst) can be used
|condition|add header if condition| | | | |see [IfCondition](IfCondition.rst) for more details
|names|same as name to add same value to several headers at once| list| | | coma separated list |

#### Examples
` TBD `

