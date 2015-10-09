# Overview 
TimeShift will use AWS DynamoDB databases as simple key-value stores, where a key will map to a single element or to an array of single elements. 

The front-end will access DynamoDB through the TimeShift Node.JS middleware layer, by way of AWS Lambda and the AWS REST API Gateway. 

Each module can have one or more databases associated with it, and can access core databases. A module must not access or modify databases belonging to other modules. 

## REST API
The [REST API](http://rest.elkstein.org/) will be structured like so: `https://api.timeshift.info/[module-name]/[database-name]?[key1]=[key1-val]&[key2]=[key2-val]`. Most, if not all, databases should have exactly one key, so the `&[key2]=[key2-val]` part of the URL can be omitted.

Separate modules accessing the same database should use separate REST API entry-points. For example, the Facebook Friends module and the Google+ module might both access the `Foo` database. In this case, the Facebook module would GET from `https://api.timeshift.info/FacebookFriends/Foo?Bar=12` while the Google+ module will GET from `https://api.timeshift.info/GooglePlus/Foo?Bar=12`. This ensures that changes to one module's API do not break the functionality of another module.

# Databases
Databases that can key to individual users should use the RIN as the only key, whenever possible. Databases that can key to individual classes should use a "hash" of the RPI registrar's semester hash (e.g. zs201509) and the class CRN, separated by a period (e.g. `zs201509.87209` represents CRN 87209 in the Fall 2015 semester).  
## Core Databases
The core databases are accessible by all modules. The schema for a core database cannot be modified without breaking multiple modules. 

### RIN-Keyed Databases
#### User Session Keys

| Key | Value |
| ---- | ---- |
| RIN | SessionKey1, SessionKey2, SessionKey3, ... |

#### User Login Modules 

| Key | Value |
| ---- | ---- |
| RIN | InternalLogin, FacebookLogin, GoogleLogin, CASLogin, ... |

#### User Registered Classes


| Key | Value |
| ---- | ---- |
| RIN | ClassHash, ClassHash, ... |

#### User Friend RINs

| Key | Value |
| ---- | ---- |
| RIN | RIN, RIN, ... |

### Class-Hash-Keyed Databases
#### Registered Users

| Key | Value |
| ---- | ---- |
| ClassHash | RIN, RIN, ... |

#### Class Hours

| Key | Value |
| ---- | ---- |
| ClassHash | Hours1, Hours2, ... |

#### Class Professor

| Key | Value |
| ---- | ---- |
| ClassHash | ProfessorName1, ProfessorName2, ... |