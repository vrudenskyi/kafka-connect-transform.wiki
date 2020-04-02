## Kafka Connect Transformations

Kafka Connect Transformations Enhancements

*Custom transformations*

 | Transformation | Description
 |-|-
 | [AddHeader](AddHeader) | Add record header to message
 | [RegexRules](RegexRules) | Apply regular expressions to  message
 | [RegexRouter](RegexRouter) | Route message to a different topic based on regular expressions
 | [RegexFilter](RegexFilter) | Filter messages with regular expressions
 | [MapTranslate](MapTranslate) | Static 'Translate' one string with another using translation map 
 | TimestampConverter | Parse/convert 'time' strings
 | RemoveField | Remove field (for structured data)
 | ExtractField | Extract field (for structured data)
 | ToJson | Transforms any jackson supported format to JSON
 | ParseSyslog | Parse syslog message
 | KVPairParser | Configurable Key-Value pair
 | CEF2Map | CEF format parser
 
 | FieldToValue | Extracts 'field' from structured data and put it as message value