## Common
### Naming
- boolean: Enforce `is/has/can` prefix
- dates: Enforce `~At` suffix
- Same concept uses identical terminology across the project (unify to either create or add)

### Pagination
**Use cursor-based** (industry standard)
- Parameters: `cursor`, `limit` (or `first`, `after`)
- Response: data + next cursor + has more flag

### Sorting
- Separate field name + direction (asc/desc)
- Support multiple sorting
- Specify default values

### Filtering
- Range: `{ min, max }` or `{ gte, lte }`
- Complex conditions use nested objects

### Errors
**RFC 7807 ProblemDetail**
- Required: `type`, `title`, `status`, `detail`, `instance`
- Optional: `errors` array

### Dates
- ISO 8601 UTC
- Use DateTime type

---

## REST API
### Pagination
- Parameters: `?cursor=xyz&limit=20`
- Response: `{ data: [...], nextCursor: "abc", hasNext: true }`

### Sorting
- `?sortBy=createdAt&sortOrder=desc`

### URL
**Nested Resources**
- Maximum 2 levels

**Actions**
- Allow verbs only when not representable as resources
- `/users/:id/activate`

### Response
**List**: `data` + pagination info
**Create**: 201 + resource (excluding sensitive info)
**Error**: ProblemDetail

### Batch
- `/batch` suffix
- Success/failure count + results

---

## GraphQL
### Pagination
**Relay Connection Specification**
```graphql
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}
```
- Parameters: `first`, `after`

### Sorting
- `orderBy: [{ field: "createdAt", order: DESC }]`

### Type Naming
- Input: `{Verb}{Type}Input`
- Connection: `{Type}Connection`
- Edge: `{Type}Edge`

### Input
- Separate create/update (create is required, update is optional)
- Avoid nesting - use IDs only

### Errors
**extensions** (default) - `code`, `field` in `errors[].extensions`
**Union** (type safety) - `User | ValidationError`

### N+1
- Enforce DataLoader

### Documentation
- `"""description"""` required
- Specify Input constraints

### Deprecation
- `@deprecated(reason: "...")`
- Do not delete types