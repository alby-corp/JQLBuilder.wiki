The library categorizes fields based on their Jira types and effectively manages custom fields. Among the available Jira types, some can also be customized. It's important to note that not all field types align with the documentation. 

# Custom Fields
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

# Standard Fields

Standard fields within Jira are categorized by type, and the JqlQuery encapsulates all supported types. For types containing multiple fields, a dedicated property is available for each field. For instance, when dealing with two fields of the Version type, namely AffectedVersion and FixVersion, the usage is illustrated below:

```cs
var actual = JqlBuilder.Query
  .Where(f => f.Version.Fix > VersionName)
  .ToString();

var actual = JqlBuilder.Query
  .Where(f => f.Version.Affected > VersionName)
  .ToString();
```

In these examples, JqlBuilder is employed to formulate JQL queries for Jira, with a specific focus on filtering by the FixVersion and AffectedVersion fields of the Version type.

## Single Field Types

If a particular type encompasses only one field, direct access to that field is available from the type itself. An illustrative example is the Project field, where the usage is as follows:

```cs
var actual = JqlBuilder.Query
    .Where(f => f.Project == ProjectName)
    .ToString();
```

In this instance, JqlBuilder is utilized to construct a JQL query, filtering based on the Project field. The field is directly accessed from the type without the need for a specific property.

# Functions
Any type can have a functions to use with particular operators, to understand witch operator works with witch field refer to [documentation](https://support.atlassian.com/jira-work-management/docs/jql-functions/).

The library implements function by type, if a type support functions under type property are present a property named Function where inside it are presente all function supported by type.

Functions can be used by instance or static invocation call. Following are one example 

## Instance invocation

```cs
var actual = JqlBuilder.Query
  .Where(f => f.Project.NotIn(f.Project.Functions.WhereUserHasRole(Role)))
  .ToString();
```

## Static incocation

```cs
var actual = JqlBuilder.Query
  .Where(f => f.Project.NotIn(Functions.Project.WhereUserHasRole(Role)))
  .ToString();
```
