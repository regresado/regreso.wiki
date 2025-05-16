> [!WARNING]
> This page is still incomplete and considered a stub.

> [!TIP]
> This page is quite long and only getting longer. Save youself some time by using the 'Pages' table of content panel on the right.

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

- **Public Mutation:** `session.create`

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

- **Protected Mutation:** `destination.create`

  A procedure intended for creating a new destination. Must be authenticated.

  **Input Object Schema:**
  ```typescript
  {
    type: "location" | "note" | "file", // The type of destination to be created
    location: String | null, // The location URL for location-type destinations
    name: String, // The destination headline (max length: 100 chars)
    body: String | null, // The destination body content (max length: 1000 chars)
    tags: {
      id: String, // The tag id
      text: // The tag name/display text
    }[], // A list of tags
    workspaceId?: Number // The destination's workspace's ID
  }
  ```
  
  **Output Object Schema:**
  ```typescript
  { 
    success: Boolean, // Whether the creation was successful
  }  
  ```

  **REST Specification:**

  ```yaml
  method: POST
  path: /v1/destinations
  ```

- **Protected Query:** `destination.getMany`

  A procedure for retrieving multiple destinations based on a search query.
  
  **Input Object Schema:**
  ```typescript
  {
    type?: "location" | "note" | "file", // The type of destination to search
    tags?: String[], // A list of tags' shortcuts or names
    sortBy?: "createAt" | "updatedAt" | "name", // What field to sort results by
    order?: "ASC" | "DESC", // Whether to sort in ascending or descending order
    lists?: Number[], // A list of list IDs that contain results
    searchString?: String // A text search of destinations by name/body
    location?: String // A Regular Expression for searching URLs
    limit?: Number, // The number of results to return (max: 30)
    offset?: Number, // Pagination offset
    archived?: Boolean | Null, // Whether to return (True: Archived, False: Unarchived, Null: Both)
    workspaceId?: Number // The destination's workspace's ID
  }
  ```

  **Output Object Schema:**
  ```typescript
  {
    items: Destination[], // A list of destinations
    count: Number // The number of destinations returned
  }
  ```

  **REST Specification:**

  ```yaml
  method: GET
  path: /v1/destinations
  ```

- **Protected Query:** `destination.get`

  A procedure for retrieving information about a single destination.
  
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

### List (`list`)

### Tag (`tag`)

### Workspace (`workspace`)

### Team  (`team`)

> [!IMPORTANT]
> This router is not implemented in db, server, or frontend.