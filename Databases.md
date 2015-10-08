# Overview 
TimeShift will use AWS DynamoDB databases as simple key-value stores, where a key will map to a single element or to an array of single elements. 

The front-end will access DynamoDB through the TimeShift Node.JS middleware layer, by way of AWS Lambda and the AWS REST API Gateway. 

## REST API
The [REST API](http://rest.elkstein.org/) will be structured like so: `https://api.timeshift.info/[module-name]/[database-name]?[key1]=[key1-val]&[key2]=[key2-val]`. 

Separate modules accessing the same database should use separate REST API entry-points. For example, the Facebook Friends module and the Google+ module might both access the `Foo` database. In this case, the Facebook module would GET from `https://api.timeshift.info/FacebookFriends/Foo?Bar=12` while the Google+ module will GET from `https://api.timeshift.info/GooglePlus/Foo?Bar=12`. This ensures that changes to one module's API do not break the functionality of another module.