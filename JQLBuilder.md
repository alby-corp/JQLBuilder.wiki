The JqlBuilder library provides a fluent interface for constructing Jira Query Language (JQL) queries in a flexible and expressive manner. 

## Getting Started
To start building JQL queries, use the ```JqlBuilder.Query``` entry point. The library follows a fluent API design, allowing you to chain methods to construct complex queries.

```csharp
JqlBuilder.Query
    .Where(f => f.Project == "example")
    .And(f => f.Assignee == "john.doe")
    .OrderBy(f => f.Project)
    .ThenByDescending(f => f.Priority)
    .ToString();