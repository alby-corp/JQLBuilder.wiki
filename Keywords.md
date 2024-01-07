The library supports all JQL keywords; however, in this case, the distinctions lie in how the operators are implemented. 

# And and Or Keywords
Regarding the use of the **AND** and **OR** keywords, we have two possible implementations aimed at managing the priority of operations by adding or omitting round brackets. It is worth noting that round brackets are added only when necessary. 

These operators can be explained in two different manners:
* using the ```And``` or ```Or``` extension methods
* using the ```&``` or ```|``` operators

## ```&``` and ```|``` operators

These operators are intended to be used inside the ```Where``` extension method or, in more complex scenarios, also within the ```And``` and ```Or``` extension methods. Their usage appears as follows: 

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject" & field.Component == "MyComponent")
```

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject" | field.Project == "AnotherProject")
```

## ```And``` and ```Or``` extension methods

These operators are designed to establish priority by adding round brackets when necessary. They are chained in the ```Where``` extension method and their usage appears as follows:

```cs
JQLBuilder.Query
  .Where(field => field.Project == "MyProject" & field.Component == "MyComponent")
  .Or(field => field.Project == "AnotherProject" & field.Component == "AnotherComponent")
```

# Not Keyword

# Order By Keyword