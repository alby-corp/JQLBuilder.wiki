Below are examples demonstrating the usage of the JqlBuilder library based on the provided test class.

### Example 1: Basic Query Construction

```csharp
JqlBuilder.Query
    .Where(f => f.Project == "CLOVER")
    .And(f => f.Project == 12345)
    .And(f => f.Project.In("CLOVER", 12345))
    .And(f => f.Project.In(func => func.LeadByUser("hulk@avengers.world")) | (f.Project == "CLOVER"))
    .And(f => f.Project.NotIn(func => func.WhereUserHasRole("hulk@avengers.world")))
    .ToString();
```

**Generated JQL:**

```jql 
    project = "CLOVER" AND project = 12345 AND project in ("CLOVER", 12345) AND (project in projectsLeadByUser("hulk@avengers.world") OR project = "CLOVER") AND project not in projectsWhereUserHasRole("hulk@avengers.world")
```

### Example 2: OR Condition with Ordering

```csharp
JqlBuilder.Query
    .Where(f => f.Project == "CLOVER")
    .Or(f => f.Project == "HEARTH")
    .OrderBy(f => f.Project)
    .ThenByDescending(f => f.Assignee)
    .ToString();
```

**Generated JQL:**

```jql
    project = "CLOVER" OR project = "HEARTH" order by project asc, assignee desc
```

### Example 3: Ordering Without Filtering

```csharp
JqlBuilder.Query
    .OrderBy(f => f.Project)
    .ThenByDescending(f => f.Assignee)
    .ThenBy(f => f.Assignee)
    .ToString();
```

**Generated JQL:**

```jql
    order by project asc, assignee desc, assignee asc
```

### Example 4: Complex Nested Conditions

```csharp
JqlBuilder.Query
    .Where(f => f.Project == "CLOVER")
    .And(f => (f.Project == 12345) | f.Project.In("CLOVER", 12345))
    .ToString();
```

**Generated JQL:**

```jql
    project = "CLOVER" AND (project = 12345 OR project in ("CLOVER", 12345))
```

### Example 5: Nested AND and OR Conditions

```csharp
JqlBuilder.Query
    .Where(f => f.Project == "CLOVER")
    .And(f => (f.Project == 12345) | ((f.Project == "HEARTH") & (f.Project == "SPADE")))
    .ToString();
```

**Generated JQL:**

```jql
    project = "CLOVER" AND (project = 12345 OR project = "HEARTH" AND project = "SPADE")
```

### Example 6: NOT Conditions

```csharp
JqlBuilder.Query
    .Where(f => !(f.Project == "CLOVER"))
    .And(f => (f.Project == 12345) | ((f.Project == "HEARTH") & (f.Project == "SPADE")))
    .ToString();
```

**Generated JQL:**

```jql
    NOT(project = "CLOVER") AND (project = 12345 OR project = "HEARTH" AND project = "SPADE")
```

### Example 7: Double NOT Conditions

```csharp
JqlBuilder.Query
    .Where(f => !!(f.Project == "CLOVER"))
    .And(f => (f.Project == 12345) | ((f.Project == "HEARTH") & (f.Project == "SPADE")))
    .ToString();
```

**Generated JQL:**

```jql
    NOT NOT(project = "CLOVER") AND (project = 12345 OR project = "HEARTH" AND project = "SPADE")
```

### Example 8: Double NOT Condition Only

```csharp
JqlBuilder.Query
    .Where(f => !!(f.Project == "CLOVER"))
    .ToString();
```

**Generated JQL:**

```jql 
    NOT NOT(project = "CLOVER")
```

### Example 9: NULL and NOT EMPTY Conditions

```csharp
JqlBuilder.Query
    .Where(f => f.Project.Is(v => v.Null))
    .And(f => (f.Project == 12345) | f.Project.IsNot(v => v.Empty))
    .ToString();
```

**Generated JQL:**

```jql
    project is NULL AND (project = 12345 OR project is not EMPTY)
```