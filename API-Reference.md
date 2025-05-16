> [!WARNING]
> This page is still incomplete and considered a stub.

The Regreso API is implemented using tRPC. All routers/procedures are accessible either through tRPC or the OpenAPI-compatible REST API (powered by trpc-to-openapi).

## OpenAPI/REST Specification

**API Endpoint:** https://regreso.netlify.app/api
**OpenAPI Document:** http://regreso.netlify.app/api/v1/openapi.json

#### Versioning:

The Regreso REST API may possess procedure versions to ensure compatibility with outdated versions of clients and extensions. Be careful about using old API versions as old procedure versions may be discontinued at any time if found to be difficult to maintain securely.

#### Keep in mind:

- All OpenAPI-compatible procedures/routers should be used with `Content-Type: application/json`.
- Any protected procedure must be accessed using an `Authorization` header set to the session token.
- Input schemas should be provided through POST/PATCH request bodies
- Unless specified otherwise, `update` procedures use `PATCH` requests, `create`, POST, `get{one or many}`, GET, and `delete`, DELETE 

## Routers

### User (`user`)

> [!IMPORTANT]
> This router is not implemented in db, server, or frontend. Follow progress in [#111](https://github.com/joshpinto6/regreso/pulls/111)

### Session (`session`)

- **Protected Query:** `session.hello`

  A procedure intended for debugging or demonstration of API uptime/function as well as user login status.
  
  **Output Object Schema:**
  ```typescript
  {
    greeting: String // A string response which says hello with your name!
  }
  ```

  **REST Specification:**

  ```yaml
  method: GET
  path: /v1/say-hello
  ```

- **Protected Query:** `session.get`

  A procedure for retrieving information about the current session. Must be authenticated.
  
  **Output Object Schema:**
  ```typescript
  {
    id: String, // The session id, or token
    expiresAt: Date, // When this session will become invalid
    user: User // The `User` object associated with the session
  }
  ```

  **REST Specification:**

  ```yaml
  method: GET
  path: /v1/session
  ```

- **Protected Mutation:** `session.create`

  A procedure intended for logging into Regreso. Currently, OAuth accounts cannot be logged in-to with the API. Instead, use a user's session token to authenticate requests directly instead.

  **Input Object Schema:**
  ```typescript
  {
    email: String, // A string email address
    password: String, // A string password
  }
  ```
  
  **Output Object Schema:**
  ```typescript
  { 
    success: Boolean, // Whether the creation was successful
    message?: String, // If success is false, the error message to be displayed
    token?: String, // If success is true, the id of the new session
    expiresAt?: Date, // If success is true, when the new session expires
    user?: User //  If success is true, the `User` associated with the new session
  }  
  ```

  **REST Specification:**

  ```yaml
  method: POST
  path: /v1/session
  ```

- **Protected Mutation:** `session.delete`

  A procedure intended for signing out of a Regreso session associated with the authorization header

  **Input Object Schema:**
  ```typescript
  {}
  ```
  
  **Output Object Schema:**
  ```typescript
  { 
    success: Boolean, // Whether the deletion was successful
  }  
  ```

  **REST Specification:**

  ```yaml
  method: DELETE
  path: /v1/session
  ```

### Destination (`destination`)

### List (`list`)

### Tag (`tag`)

### Workspace (`workspace`)

### Team  (`team`)

> [!IMPORTANT]
> This router is not implemented in db, server, or frontend.