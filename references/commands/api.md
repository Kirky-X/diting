# API Review

REST/GraphQL API design review. For a scoped, read-only review of HTTP input handling, access controls and failure paths, use [HTTP defensive design review](http.md).

## Checklist

### REST API
- URL structure follows REST conventions
- HTTP methods used correctly (GET/POST/PUT/DELETE)
- Status codes returned correctly
- Versioning strategy
- Pagination and filtering parameters
- Error response format consistency

### GraphQL
- Query/Mutation/Subscription separation
- N+1 query issues
- Authentication and authorization
- Rate limiting strategy

### General
- API documentation completeness
- Request/response examples
- Authentication mechanisms (OAuth, JWT, API Key)
