It is possible to filter fields using specific operators. In this section, detailed explanations are provided for all operators. However, it is important to note that not all operators can be used for every field. For further details on which operators are supported for a specific field, please refer to the [documentation](https://support.atlassian.com/jira-work-management/docs/jql-fields/).

| Descriptions | Operator | C# Type |
|-----------|-----------|-----------|
| Equals  | == | binary operator |
| Not Equals  | != | binary operator |
| Greater Than  | > | binary operator |
| Greater Than Equals  | >= | binary operator |
| Less Than  | < | binary operator |
| Less Than Equals  | <= | binary operator |
| Not | ! | unary operator |
| In  | .In(...)  | extension method |
| Not In  | .NotIn(...) | extension method |
| Contains  | .Contains(...)  | extension method |
| Does Not Contains | .NotContains(...) | extension method |
| Is  | .Is(...)  | extension method |
| Is Not  | .IsNot(...) | extension method |
| Was  | .Was(...) | extension method |
| Was In  | .WasIn(...) | extension method |
| Was Not   | .WasNot(...) | extension method |
| Was Not In  | .WasNotIn(...) | extension method |
| Changed  | .Changed(...) | extension method |