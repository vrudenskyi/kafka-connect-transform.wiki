
**Configuration options**

Replace string using the configured regular expression and replacement string. If condition can be also checked before replacement. Under the hood, the regex is compiled to a <code>java.util.regex.Pattern</code>.
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|find|valid regular expression |string |required| 
|replacement| replacement string| string| required|
>[condition](IfCondition) can be defined for each rule 
