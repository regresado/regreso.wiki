> [!WARNING]
> This page is still incomplete and considered a stub.

## About API

The Regreso API is implemented using tRPC. All routers/procedures are accessible either through tRPC or the OpenAPI-compatible REST API (powered by trpc-to-openapi).

### OpenAPI/REST Specification

**API Endpoint:** https://regreso.netlify.app/api

### Notes:

- All OpenAPI-compatible procedures/routers should be used with `Content-Type: application/json`.
- Any protected procedure must be accessed using an `Authorization` header set to the session token.
- Input schemas should be provided through POST/PATCH request body

## Procedures

### User

> [!IMPORTANT]
> This router is not implemented in db, server, or frontend. Follow progress in [#111](https://github.com/joshpinto6/regreso/pulls/111)

### Session (`session`)

- **Protected Query:** `session.hello`

  A procedure intended for debugging or demonstration of API uptime/function as well as user login status.
  
  **Output Object Schema:**
  ```yaml
  greeting:
    - A string response which says hello to your display name!
  ```

  **REST Specification:**

  ```yaml
  method: GET
  path: /v1/say-hello
  ```

- **Protected Query:** `session.get`

  A procedure intended for debugging or demonstration of API uptime/function as well as user login status.
  
  **Output Object Schema:**
  ```yaml
  id:
    - A string response which says hello to your display name!
  expiresAt:
    - A datetime for when this session will become invalid
  user:
    - A `User` object
  ```

  **REST Specification:**

  ```yaml
  method: GET
  path: /v1/session
  ```


- **Protected Query:** `session.create`

  A procedure intended for debugging or demonstration of API uptime/function as well as user login status.

  **Input Object Schema:**
  ```json
  email: 
    - A string email address
  password:
    - A string password (subject to certain requirements)
  ```
  
  **Output Object Schema:**
  ```yaml
   success: 
    - Whether the mutation was successful.
  
  ```

  **REST Specification:**

  ```yaml
  method: POST
  path: /v1/session
  ```

### Destination (`destination`)

### List

### Tag

### Workspace

### Team

> [!IMPORTANT]
> This router is not implemented in db, server, or frontend.