The library categorizes fields based on their Jira types and effectively manages custom fields. Among the available Jira types, some can also be customized. It's important to note that not all field types align with the documentation. 

# Custom Fields:
Custom fields can be defined using square brackets with a specific type. Fields that cannot be customized do not allow the square bracket syntax. 
The types that can also be customized fields are the following:

> **_NOTE:_** In disagreement with the documentation, the library divides the Date type into DateOnly and DateTime types.

* Text
* Date
  * DateOnly: is rendered as follows: "yyyy-MM-dd"
  * DateTime: is rendered as follows: "yyyy-MM-dd HH:mm"
* Number
* URL
* Picker
* Select
* Checkbox 
* Radio

## Usage by Name

The following examples illustrates its usage using the field name:

```cs
JqlBuilder.Query
  .Where(f => f.DateOnly["Start date"].Is(v => v.Empty))
  .ToString();
```
The previous code generate the following JQL query:

```jql
"Start date" is EMPTY
```

Another example involving the number type is as follows:

```cs
JqlBuilder.Query
  .Where(f => f.Number["contributors"] == 2)
  .ToString();
```
The previous code generate the following JQL query:

```jql
contributors = 2
```

## Usage by Id
Custom fields also accept an integer representing the field ID. The following example demonstrates this usage:

```cs
JqlBuilder.Query
  .Where(f => f.Number[12345] == 2)
  .ToString();
```
The previous code generate the following JQL query:

```jql
cf[12345] = 2
```
