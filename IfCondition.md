
Common component used in multiply transformations.
Allows to define a condition to check before applying a transformation.  

#### Configuration Options

|Name|Description|Type|Default|Valid Values|Notes
|--|--|--|--|--|--|
if|Regexp pattern for if condition|string|<required>| string or valid regular expression depending on if_mode|	
if_mode| defines how to check condition| string | find |find, match, eq, contain| **find** - find the subsequence.<br />**match** - match the entire string against the pattern.  <br />**eq** - check string fo equality. <br />**contain** - finds  substring without regular expression |
#### Used in components
>TBD

#### Examples
>TBD

#### Tech details
see `com.mckesson.kafka.connect.transform.IfRegex`


