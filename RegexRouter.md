Update the record’s topic using the configured regular expression rules.
similar to [https://docs.confluent.io/current/connect/transforms/regexrouter.html](https://docs.confluent.io/current/connect/transforms/regexrouter.html)

    com.mckesson.kafka.connect.transform.RegexRouter
#### Configuration Options
|Name|Description|Type|Default|Notes
|--|--|--|--|--|
|applyTo| list of parts of a kafka message where regexp transformation will be applied|list |required| list of 'keywords' defined in [Expressions](Expressions) 
|rules| list of [RegexFindReplace](RegexFindReplace) rules definitions| list |required| rules will be applied in the order they declared
|fallbackTopic|Topic name to use if no matching rules|string|null

#### Examples
##### route messages using 'remoteAddress' header value
```
transforms=router
transforms.router.type=com.mckesson.kafka.connect.transform.RegexRouter
transforms.router.applyTo=HEADER.remoteAddress
transforms.router.rules=t1,t2
transforms.router.rules.t1.if=.*\b(10\.0\.0\.1|10\.0\.0\.11)\b.*
transforms.router.rules.t1.replacement=topic_one
transforms.router.rules.t2.if=.*\b(10\.0\.0\.2|10\.0\.0\.22)\b.*
transforms.router.rules.t2.replacement=topic_two
transforms.router.fallbackTopic=topic_others
```