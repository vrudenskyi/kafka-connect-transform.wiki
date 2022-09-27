
Expressions are being used in multiply transformations. 

There are several keywords reserved to refer to different parts of a kafka message: 
VALUE - refers to  body of a kafka message
KEY -   refers to  key data of a kafka message
TOPIC - refers to topic value of a kafka message
TIMESTAMP - refers to timestamp of a kafka message
PARTITION - refers to partition value of a kafka message
HEADER.\<NAME\> - refers to header  \<NAME\> of a kafka message

The keywords can be used in configuration strings  that support expressions.  To use keywords they must be framed in `${...}` e.g. <br/> `${VALUE}`<br/> `${KEY}`<br/> `${HEADER.MyHeader}`

**Note**: it is designed to deal with all the parts as a string.   

#### Used in components
>TBD

#### Examples
>TBD

#### Tech details
for implementation details see  
`com.vrudenskyi.kafka.connect.utils.ELUtils`


