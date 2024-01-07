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