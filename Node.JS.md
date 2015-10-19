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

## Database Classes

## Message Classes