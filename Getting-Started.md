The library follows a fluent API design, allowing you to chain methods to construct complex queries.

# Installing JqlBuilder

You should install [JqlBuilder with NuGet](https://www.nuget.org/packages/JqlBuilder):

    NuGet\Install-Package JQLBuilder

Or via the .NET Core command line interface:

    dotnet add package JQLBuilder

Either commands, from Package Manager Console or .NET Core CLI, will download and install JqlBuilder and all required dependencies.

# Fluent API Design

The library employs a chain of objects to execute operations consistently. This chain is composed of specific extension methods on particular types. 

Three distinct states exist within the chain: 
1. the initial state, where all other actions can be chained; 
2. the filter state; 
3. the order-by state.

In the initial state, you can add a filter step and an ordering state, or simply an ordering state, but you cannot sequence operations in any different order.

| Step | Object | Interface |
|-----------|-----------|-----------|
| Initial  | JqlQuery  | IJqlQuery  |
| Filtering  | JqlFilter  |   |
| Ordering  | JqlOrder  |   |
| Rendering | string | |

## Initial State

The initial state is established through the static entry point ```JQLBuilder.Query```, resulting in an ```IJqlQuery``` object. Following this, you can apply a filter using the ```Where``` extension methods or initiate an ordering step using the ```OrderBy``` extension method for ascending order or the ```OrderByDescending``` extension method for descending order.

The ```Where``` operation returns a ```JqlFilter``` object, while ```OrderBy``` and ```OrderByDescending``` return a ```JqlOrder``` object.

## Filtering State

Within the ```Where``` extension method, you can construct your JQL query using extension methods and operators. In scenarios involving complex queries where managing query priorities requires the use of brackets, you can employ the ```And``` and ```Or``` extension methods by chaining them after the ```Where```. The ```And``` and ```Or``` methods can be chained multiple times.

The ```Where```, ```And``` and ```Or``` extension methods can be succeeded by ```OrderBy``` or ```OrderByDescending``` methods.

In summary, the filter state is initiated by the ```Where``` extension method, continued by ```And``` or ```Or```, and concluded with either ```OrderBy``` or ```OrderByDescending```.

## Ordering State

The ordering state can be initialized using the ```OrderBy``` or ```OrderByDescending``` extension methods directly from the ```JqlBuilder.Query``` object or from one of the filter methods such as ```Where```, ```And```, and ```Or```. It can then be further refined or continued by applying the ```ThenBy``` or ```ThenByDescending``` extension methods.

## Rendering State
To render a JQL query, call the ToString method on any of the previous methods.

# Usage
The following sample demonstrates a complex usage of the library.

```cs
JqlBuilder.Query
  .Where(f => f.Project == "Project1" & f.Component == "Component1")
  .Or(f => f.Project == "Project2" & f.Component == "Component2")
  .Or(f => f.Project == "Project3" & f.Component == "Component3")
  .OrderBy(f => f.Project)
  .ThenByDescending(f => f.Component)
  .ToString();
```

The previous code generate the following JQL query:

```jql
project = "Project1" AND component = "Component1" OR (project = "Project2" AND component = "Component2") OR project = "Project3" AND component = "Component3" ORDER BY project, component desc
```

# Add to DI system
JqlBuilder can be easily integrated with the .NET dependency injection system. To do this, add the following code to your IoC:

```cs
var services = new ServiceCollection();
  
services.AddSingleton(_ => JqlBuilder.Query);
        
var provider = services.BuildServiceProvider();
var query = provider.GetRequiredService<IJqlQuery>();

query
  .Where(f => f.Project == "Project1" & f.Component == "Component1")
  .Or(f => f.Project == "Project2" & f.Component == "Component2")
  .Or(f => f.Project == "Project3" & f.Component == "Component3")
  .OrderBy(f => f.Project)
  .ThenByDescending(f => f.Component)
  .ToString();
```