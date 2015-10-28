Supported Version of NodeJS: <http://docs.aws.amazon.com/lambda/latest/dg/current-supported-versions.html>

# Directory Structure
## lib
All classes will be placed in /lib of the repository. Each module will have its own folder in /lib. All shared classes that we will write for the modules will live in /lib/shared.

# Lambda Integration
## Entry Points
All lambda instances will execute the same request handler. The request handler will use the Lambda function-name to de-reference the module-specific function to call to execute module-specific code.

<http://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-context.html>

# Classes
## Inheritance Technique
Node.JS allows multiple approaches to inheritance. We will use util.inherits from the Node.JS util module and will use the java-esque pattern of having one file per "public" class. 
## Module factory
Inputs: name of calling lambda function

Returns: module object

Maps from lambda function name to appropriate module.

## Database Factory
Input: string with database name, reference to local map from strings to database
Returns: database object

- First looks at global map of databases. If no database found, then looks at local map

## Module Class
Parent class for specific implementations for each TimeShift module

### Methods
- init(Request, Reply, ErrorHandler)
- run()

## Request Class
Contains user token, event object, context object. 

## Reply
Internally stringify object

### Methods
- init(request_object)
- send(reply_object)

## ErrorHandler
- init(request_object)
- fail(message_string)

## DatabaseAccessor Classes
### Methods
- setUser(User)
- get(key)
- set(key, value)
- deleteEntry(key)

### Properties
- Authenticator

## User Class
### Properties
- RIN
- Token
- CRNs (optional)
- Friends (optional)

##Authenticator Class
Associated with a database. Given a user and the key they would like to look up, check if they are allowed to do so. This can be extended by a module if the base logic for authentication is not sufficient or appropriate. 
###Methods
- authenticate(user,key)

# Uploading a Module To Lambda
Step-by-step screenshots: <http://imgur.com/a/2aLAP>

To upload a module branch to Lambda, simply zip the contents of the directory up, and create a new Lambda instance from the AWS console. Name the new Lambda function after the module and set it to the lambda_dynamo IAM Role. 

This will get you a new Lambda function, but you will still need to create and publish the function as a Resource with Methods using API Gateway for the lambda instance to be accessible. The step-by-step for that can be found here: <http://imgur.com/a/nALvL>

NOTE: the step-by-step screenshots do not show an index.js, but an index.js file is required for Lambda to work.