This page is dedicated to documenting the various concepts which exist in Regreso.

> This page is still incomplete and considered a stub.

## User

A user is managed using Lucia Auth principles and is stored in the regreso_user Postgres table. Additionally, users have mandatory properties such as username, display name, avatar url, and bio. Authentication properties include (optional unless specified otherwise):
- Email (required)
- Email verification status (required)
- GitHub ID
- TOTP Credentials
- Recovery Code (required)
- Passkey Credential
- Security key Credential

## Destination

Destinations must have one of the following types: `note`, `location` or `file` (coming soon). Destinations may have names and bodies (both optional), can be associated with lists, tags, and workspaces, and have auto-generated `created_at` and `updated_at` timestamps. At the moment, destinations must be associated with a userId, but planned collaboration features will involve this changing.

## List (Map)

Destinations can be added to lists using the `destination_list` association table.

## Workspace (Trunk)

> [!NOTE]
> Workspaces are implemented in the Regreso database, but not yet through the frontend or tRPC router.

## Tag

Lists and destinations can be associated with tags through the `destination_tag` and `list_tag` tables respectively.
