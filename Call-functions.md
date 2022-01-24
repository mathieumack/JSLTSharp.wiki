This page describes how to call functions during your transformation.

# Call a function
A function can be called by using the syntax : '[source]->[Function name]([parameters])
* [source] is optional and depends on the function implementation.
* [Function name] is mandatory and must contains the name of the function without spaces.
* [parameters] is optional. If you have many parameters, you must separate it with a coma char. Do not include spaces around coma.
Ex :
```json
{
    "complete": "$.sourceSelector->MyFunction($.selector1,parameter 2 hard coded)"
}
```
Ex :
```json
{
    "complete": "->MyFunction()"
}
```

Functions can be called on fields, or on values, depending on the function execution.

Ex :
```json
{
    "hello" : {
        "$.values->loop(entry)": {
            "field" : "$.entry"
        }
    }
}
```

# Register custom functions
The JsonTransform class can take a list of custom operations in the constructor :
```c#
/// <summary>
/// Create the transformation engine with custom functions
/// </summary>
/// <param name="conditionalOperations">List of custom function that returns a true/false result. Can be used for if/else if for ex.</param>
/// <param name="customOperations">List of custom functions that apply a transformation on a json content. Convert to integer, ...</param>
public JsonTransform(IEnumerable<IJsonTransformConditionalCustomOperation> conditionalOperations,
                        IEnumerable<IJsonTransformCustomOperation> customOperations);
```

# Embeded functions
The SDK contains some functions that can be used by default on your application.
These functions can be registered on your ServiceCollection by using the extension method 'RegisterJsonCustomTransformFunctions' on your startup.cs class.
Ex :
```c#
using JSLTSharp.JsonTransforms.Extensions;
...
    serviceCollection.RegisterJsonCustomTransformFunctions();
...
```

## Transform values operations
### ConcatString
This method concat some string that can be hard coded strings, or selectors from the json input :
Input :
```json
{
    "start": "sample",
    "end": "value result"
}
```
Transformation :
```json
{
    "complete": "->ConcatString($.start,-,$.end)"
}
```
Output :
```json
{
    "complete": "sample-value result"
}
```

### ToBoolean
This method transform a value to a boolean (true/false) :
Input :
```json
{
    "field": 1
}
```
Transformation :
```json
{
    "result": "$.field->ToBoolean()"
}
```
Output :
```json
{
    "result": true
}
```

### ToInteger
This method transform a value to an integer :
Input :
```json
{
    "field": 153.35
}
```
Transformation :
```json
{
    "result": "$.field->ToInteger()"
}
```
Output :
```json
{
    "result": 153
}
```

### ToUpper
This method transform a value to uppercase value :
Input :
```json
{
    "field": "hello"
}
```
Transformation :
```json
{
    "result": "$.field->ToUpper()"
}
```
Output :
```json
{
    "result": "HELLO"
}
```

### FormatDate
This method transform a date with a specific pattern as output.
This method called the [ToString](https://docs.microsoft.com/fr-fr/dotnet/api/system.datetime.tostring?view=net-6.0#System_DateTime_ToString_System_String_):
Input :
```json
{
    "field": "01/01/2022"
}
```
Transformation :
```json
{
    "result": "$.field->FormatDate(s)"
}
```
Output :
```json
{
    "result": "2022-01-01T00:00:00"
}
```

### Distinct
This method, applied on an array, keeps unique elements:
Input :
```json
{
    "fields": [ "1", "2", "3", "1", "3" ]
}
```
Transformation :
```json
{
    "result": "$.fields->Distinct()"
}
```
Output :
```json
{
    "result": [ "1", "2", "3" ]
}
```

## Conditional operations


# Create your own functions
You can create your own function to transform your data by implementing a class that implements the interface IJsonTransformCustomOperation.
For conditional operations, you must create a class that implements the interface IJsonTransformConditionalCustomOperation.

## Data