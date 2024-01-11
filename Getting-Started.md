The library follows a fluent API design, allowing you to chain methods to construct complex queries.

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

The initial state is established through the static entry point ```JQLBuilder.Query```, resulting in an ```IJqlQuery``` object. Following this, you can connect a filter step by employing the ```Where``` extension methods, or initiate an ordering step using the ```OrderBy``` extension method for ascending ordering or the ```OrderByDescending``` extension method for descending ordering.

The ```Where``` extension method can be chained with ```And``` or ```Or``` extension methods, which manage the JQL-rendered query priority by adding brackets when necessary. Additionally, the ```Where``` method can be followed by one of the **ordering** methods mentioned earlier.

The ```And``` and ```Or``` extension methods, similar to the ```Where``` method, can be sequentially linked with the ordering extension methods.

The ordering methods can also be sequentially linked with ```ThenBy``` for ascending ordering and ```ThenByDescending``` for descending ordering.

In summary, the filter state is initiated by the ```Where``` extension method, while the ordering state is initiated by the ```OrderBy``` or ```OrderByDescending``` extension methods.

> **_NOTE:_** the And and Or extension methods are employed to prioritize the JQL query by adding round brackets when necessary. However, it is not mandatory to use them for simple AND or OR operations. Instead, you can utilize the operators inside the function accepted by the Where, Or, and And extension methods.

## Static Usage
JqlBuilder can be easily used with static invocation. To do this, use the JqlBuilder static class to access the IJqlQuery object.

```cs
var query = JqlBuilder.Query
```

## Add to DI system
JqlBuilder can be easily integrated with the .NET dependency injection system. To do this, add the following code to your IoC:

```cs
        var services = new ServiceCollection();
  
        services.AddSingleton(_ => JqlBuilder.Query);
        
        var provider = services.BuildServiceProvider();
        var query = provider.GetRequiredService<IJqlQuery>();
```