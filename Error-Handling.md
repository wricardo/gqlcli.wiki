# Error Handling

gqlcli produces rich error messages with context:

```
🚨 GraphQL Validation/Execution Errors:

  ❌ 1. Cannot query field "unknown" on type "Query"
     📂 Path: unknown
     🏷️  Code: GRAPHQL_VALIDATION_FAILED
     📍 Position: Line 1, Column 3

📝 Query that caused the error:
   1 | { unknown }
```

## Schema Hints (Inline Mode)

When using [[Library-Inline-Mode]] with `WithSchemaHints()`, validation errors include the SDL definition of the relevant type:

```
Error: Cannot query field "titl" on type "Book".
Schema hint:
type Book {
  id: ID!
  title: String!
  author: Author!
}
```

This helps both humans and AI agents understand what went wrong and self-correct queries without a separate `describe` call.
