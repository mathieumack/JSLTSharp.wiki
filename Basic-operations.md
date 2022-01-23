This page describes sample operations of transformations on your json content.

It describes json operations. Not C# script to do it as it's already described at the [Home page](https://github.com/mathieumack/JSLTSharp/wiki) :grinning:

# Selector : JsonPath expression

All selection of data on your json input can be done by using a [jsonpath expression](https://github.com/json-path/JsonPath).

You can easily test your selector by using this [online tool](https://jsonpath.com/).

## Select a field
### Sample 1 : Object as parent
This sample describes how to retrieve a field value.

Input :

```json
{
    "field": {
        "subField": true
    }
}
```

Transformation :

```json
{
    "resultField": "$.field.subField"
}
```

output :

```json
{
    "resultField": true
}
```

### Sample 2 : Array as root object
This sample describes how to retrieve a field value from an array as input.
Input :

```json
[
    {
        "field": true
    },
    {
        "field": false
    }
]
```

Transformation :

```json
{
    "resultField": "$.[1].field"
}
```

output :

```json
{
    "resultField": false
}
```

## Select an object in an array
This sample describes how to get the second item on an array :

Input :

```json
{
    "fields": [ "string 1", "string 2"]
}
```

Transformation :

```json
{
    "resultField": "$.fields[1]"
}
```

output :

```json
{
    "resultField2": "string 2"
}
```