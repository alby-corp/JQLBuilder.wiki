It is possible to filter fields using specific operators. In this section, detailed explanations are provided for all operators. However, it is important to note that not all operators can be used for every field. For further details on which operators are supported for a specific field, please refer to the [documentation](https://support.atlassian.com/jira-work-management/docs/jql-fields/).

| Descriptions | Operator | C# Type |
|-----------|-----------|-----------|
| Equals  | == | Binary Operator |
| Not Equals  | != | Binary Operator |
| Greater Than  | > | Binary Operator |
| Greater Than Equals  | >= | Binary Operator |
| Less Than  | < | Binary Operator |
| Less Than Equals  | <= | Binary Operator |
| Not | ! | Unary Operator |
| In  | .In(...)  | Extension Method |
| Not In  | .NotIn(...) | Extension Method |
| Contains  | .Contains(...)  | Extension Method |
| Does Not Contains | .NotContains(...) | Extension Method |
| Is  | .Is(...)  | Extension Method |
| Is Not  | .IsNot(...) | Extension Method |
| Was  | .Was(...) | Extension Method |
| Was In  | .WasIn(...) | Extension Method |
| Was Not   | .WasNot(...) | Extension Method |
| Was Not In  | .WasNotIn(...) | Extension Method |
| Changed  | .Changed(...) | Extension Method |