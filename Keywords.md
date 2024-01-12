The library supports all JQL keywords; according to the [documentation](https://support.atlassian.com/jira-work-management/docs/jql-keywords/), however, the keywords EMPTY and NULL are supported only with the operators IS and IS NOT.

# AND and OR
Regarding the use of the **AND** and **OR** keywords, we have two possible implementations aimed at managing the priority of operations by adding or omitting round brackets. It is worth noting that round brackets are added only when necessary. 

These operators can be explained in two different manners:
* using the ```And``` or ```Or``` extension methods
* using the ```&``` or ```|``` operators

## ```&``` and ```|``` operators

These operators are intended to be used inside the ```Where``` extension method or, in more complex scenarios, also within the ```And``` and ```Or``` extension methods. Their usage appears as follows: 

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject" & field.Component == "MyComponent")
  .ToString();
```

The previous code generate the following JQL query:

```jql
project = "MyProject" AND component = "MyComponent"
```

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject" | field.Project == "AnotherProject")
  .ToString();
```

The previous code generate the following JQL query:

```jql
project = "MyProject" OR project = "AnotherProject"
```

## ```And``` and ```Or``` extension methods

These operators are designed to establish priority by adding round brackets when necessary. They are chained in the ```Where``` extension method and their usage appears as follows:

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject" & field.Component == "MyComponent")
  .Or(field => field.Project == "AnotherProject" & field.Component == "AnotherComponent")
  .ToString();
```

The previous code generate the following JQL query:

```jql
project = "MyProject" AND component = "MyComponent" OR (project = "AnotherProject" AND component = "AnotherComponent")
```

# NOT
The **Not** JQL keyword is obtained by the ```!``` operator and their usage appears as follows:

```cs
JqlBuilder.Query
    .Where(f => !(f.Project == "MyProject"))
    .ToString();
```
The previous code generate the following JQL query:

```jql
NOT(project = "MyProject")
```

# EMPTY and NULL

The library supports the ```EMPTY``` and ```NULL``` keywords only within the ```Is``` and ```IsNot``` extension methods. It does not support these keywords with the == and != operators. Their usage appears as follows:

```cs
JQLBuilder.Query
  .Where(field => field.Project.Is(k => k.Empty))
  .ToString();
```

The previous code generate the following JQL query:

```jql
project is EMPTY
```

# ORDER BY
The **Order By** keyword is achieved using the ```OrderBy``` extension method for ascending ordering or the ```OrderByDescending``` extension method for descending ordering. These methods can be used directly from ```JQLBuilder.Query``` or, consequently, from the ```Where```, ```And```, and ```Or``` extension methods. Their usage directly from ```JQLBuidler.Query``` appears as follows:

```cs
JQLBuilder.Query
  .OrderBy(field => field.Project)
  .ToString();
```

The previous code generate the following JQL query:

```jql
ORDER BY project
```

Or chained from the ```Where``` extension method.

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject")
  .OrderBy(field => field.Due)
  .ToString();
```

The previous code generate the following JQL query:

```jql
project = "MyProject" ORDER BY due
```

## Multiple Ordering
If you need multiple ordering, you have to chain the ```ThenBy``` or ```ThenByDescending``` extension methods to the ```OrderBy``` or ```OrderByDescending``` extension methods. Their usage appears as follows:

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject")
  .OrderBy(field => field.Due)
  .ThenBy(field => Field.Created)
  .ThenByDescending(field => Field.Priority)
  .ToString();
```

The previous code generate the following JQL query:

```jql
project = "MyProject" ORDER BY due, created, priority desc
```

