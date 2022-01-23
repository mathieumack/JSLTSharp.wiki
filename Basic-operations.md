This page describes sample operations of transformations on your json content.

It describes json operations. Not C# script to do it as it's already described at the [Home page](https://github.com/mathieumack/JSLTSharp/wiki) :grinning:

# Selector : JsonPath expression

All selection of data on your json input can be done by using a [jsonpath expression](https://github.com/json-path/JsonPath).

## Select a field

Input :

```json
{
    "field": true
}
```

Transformation :

```json
{
    "resultField": "$.field"
}
```

output :

```json
{
    "resultField": true
}
```

## Select an object in an array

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