> [!WARNING]
> This page is still incomplete and considered a stub.

This page is dedicated to documenting the various concepts which are used by Regreso. All concepts are stored in Postgres.

# Entities

## User

A user is managed using [Lucia Auth](https://lucia-auth.com/) principles and is stored in the [Postgres](https://www.postgresql.org/) `regreso_user` table. Additionally, users have mandatory properties such as `username`, `display_name`, `avatar_url` (in ([UploadThing](https://uploadthing.com/)), and `bio`. The following authentication properties are optional _unless specified otherwise_.
- `id`: User ID (sequential integer, `user_id` in foreign keys)
- `email`: Email (required)
- `email_verified`: Email verification status (required)
- `github_id`: GitHub OAuth ID
- `google_id`: Google OAuth ID
- `recovery_code`: Recovery Code (required)
- table `regreso_totp_credential`: TOTP Credential
- table `regreso_passkey_credential` Passkey Credential
- table `regreso_security_key_credential`: Security key Credential

## Session

### Password Reset Session



## Destination

Destinations must have one of the following types: `note`, `location` or `file` (coming soon). Destinations may have names and bodies (both optional), can be associated with [lists](#list-map), [tags](#tag), and [workspaces](#workspace-trunk), and have auto-generated `created_at` and `updated_at` timestamps. At the moment, destinations must be associated with a [user](#user), but planned collaboration features may involve this changing.

> [!NOTE]
> Destinations are also called "pins" in many Regreso URLs, due to its simplicity/shortness. Additionally, many variables/iterators use the abbreviation "dest".

## List (Map)

[Destinations](#destination) can be added to lists using the `destination_list` association table. Lists have auto-generated `created_at` and `updated_at` timestamps and may be associated with a [user](#user), [workspace](#workspace-trunk), and tags. The following are properties of lists:
- `id`: An integer list ID generated sequentially (`list_id` in foreign keys)
- `name`: Name of the list
- `description`: A description of the list
- `emoji`: An emoji to represent the list

> [!NOTE]
> Lists are thematically called "maps" everywhere in the Regreso frontend/URLs. Additionally, many variables/iterators use the abbreviation "lst".

## Workspace (Trunk)

> [!IMPORTANT]
> Workspaces are implemented in the [Postgres](https://www.postgresql.org/) database, but not yet through the frontend or [tRPC](app-structure#trpc) router. Follow the progress in [#111](https://github.com/joshpinto6/regreso/pull/111).

Workspaces may be associated with a user and have the following properties:
- `id`: An integer primary key generated sequentially (`workspace_id` in foreign keys)
- `name`: Name of the list
- `description`: A description of the list
- `emoji`: An emoji to represent the list

> [!NOTE]
> Workspaces are thematically called "trunks" everywhere in Regreso's frontend but "boxes" in URLs. Additionally, many variables/iterators use the abbreviation "wkspc".

## Tag

[Lists](#list-map) and [destinations](#destination) can be associated with tags through the `destination_tag` and `list_tag` tables respectively. Tags must be associated with a [user](#user) and are unique on shortcut and name.

> [!NOTE]
> Lists' tags are applied to their destinations when searching. Tags can also be searched for themselves or applied via their shortcut or name.

Tags have the following properties which are optional unless specified otherwise:

- `id`: An integer primary key generated sequentially (`tag_id` in foreign keys)
- `name`: Name of the tag (required)
- `shortcut`: A shortened tag name which can be used to find/apply it

> [!NOTE]
> Many variables/iterators use the abbreviation "tg" for tags.

## Feed (Destination)

> [!IMPORTANT]
> Destination feeds are implemented in the [Postgres](https://www.postgresql.org/) database, but not yet through the frontend or [tRPC](app-structure#trpc) router. Follow the progress in [#224](https://github.com/joshpinto6/regreso/pull/224).

# States

## Archival (Burial)

And subsequently, excavation (unarchival)

## Deletion (Burning, Destruction)

Permanently deleted