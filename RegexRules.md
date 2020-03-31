Transform kafka message using regexp.

    com.mckesson.kafka.connect.transform.RegexRules
#### Configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyTo| list of parts of a kafka message where regexp transformation will be applied|list |required| list of 'keywords' defined in [Expressions](Expressions) 
|rules| list of **RegexFindReplace** rules definitions| list |required| rules will be applied in the order they declared
|failOnError|Stop and throw exception if any rule failed|boolean|

**RegexFindReplace** <br/>rules configuration options
Replace string using the configured regular expression and replacement string. If condition can be also checked before replacement. Under the hood, the regex is compiled to a <code>java.util.regex.Pattern</code>.
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|find|valid regular expression |string |required| 
|replacement| replacement string| string| required|
>[condition](IfCondition) can be defined for each rule 


#### Advanced configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyToValue|custom string data regex rules will be applied to |string| string value from **applyTo** keyword.| if defined rules will be applied to the value. [Expressions](Expressions) supported.
|applyToField| string data for regexp will be extracted from a part of a structured message| string || 


#### Examples
##### data mask example
```
transforms=data_mask
transforms.data_mask.type=com.mckesson.kafka.connect.transform.RegexRules
transforms.data_mask.applyTo=VALUE

transforms.data_mask.rules=cc16,ssnus

transforms.data_mask.rules.cc16.find=\b\d{4}(\-?\s?)\d{4}(\-?\s?)\d{4}(\-?\s?)\d{4}\b
transforms.data_mask.rules.cc16.replacement=XXXX$1XXXX$2XXXX$3XXXX

transforms.data_mask.rules.ssnus.find=\b[0-9]{3}([\s-])[0-9]{2}([\s-])[0-9]{4}\b
transforms.data_mask.rules.ssnus.replacement=SSS$1SS$2SSSS
```

##### extract and add 
record contains header `source.url = https://acme.com/1/2/3`
need to extract host to header `source.host`

```
transforms=extract_host
transforms.extract_host.type=com.mckesson.kafka.connect.transform.RegexRules
transforms.extract_host.applyTo=HEADER.source.host
transforms.extract_host.applyToValue=${HEADER.source.url}
transforms.extract_host.rules=host
transforms.extract_host.rules.host.find=^https:\/\/(.*)\/.*
transforms.extract_host.rules.host.replacement=$1
```
