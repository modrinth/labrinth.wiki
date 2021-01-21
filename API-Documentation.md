
# Routes

Prefix: `https://api.modrinth.com/`

Types:  
`datetime`: A RFC 3339 formatted datetime  
`id`s: All id types are random base 62 numbers.  They are stored as strings in JSON.  
`?`: The field is optional

## Mods

### Search Mods
GET `/api/v1/mod`

#### Parameters:
| field | type | description | default |
| --- | --- | --- | --- |
| query         |  string | The query to search for | |
| filters       |  filters | A list of filters relating to the categories of a mod | |
| version       |  filters | A list of filters relating to the versions of a mod | |
| facets        |  facets | Another system of filtering, described below | |
| index         |  string | What the results are sorted by | `relevance` |
| offset        |  integer | The offset into the search; skips this number of results |  `0` |
| limit         |  integer | The number of mods returned by the search | `10` |

`index` controls the sort ordering of the search results;  the valid values are `relevance`, `downloads`, `updated`, and `newest`

`filters` and `version` are parts of the filter for MeiliSearch.  `filters` should be a set of conditions relating to the `categories` or other fields, and `version` should be a set of conditions relating to versions.  The syntax is specified in [MeiliSearch's documentation](https://docs.meilisearch.com/guides/advanced_guides/filtering.html).

Ex:  
filters = `categories="fabric" AND (categories="technology" OR categories="utility")`  
versions = `version="1.16.3" OR version="1.16.2" OR version="1.16.1"`

`facets` is a 2 deep json array used to specify which categories the search should use; This follows the format documented [here](https://docs.meilisearch.com/guides/advanced_guides/faceted_search.html#usage), except that single elements are represented with an array of one element.

The allowed categories for `facets` are:
- `"categories:{category-name}"`  
  Where category name is one of `worldgen`, `technology`, `food`, `magic`, `storage`, `library`, `adventure`, `utility`, `decoration`, `misc`, `equipment`, `cursed`, `fabric`, or `forge`
- `"versions:{version}"`  
  Where version is a valid Minecraft version, like `1.16.3` or `20w08a`
- `"license:{license}"`  
  Where license is a valid license id, like `mit` or `custom`
- `"client_side:{side}"`  
  Where side is a valid side type id, like `required` or `unsupported`
- `"server_side:{side}"`  
  Where side is a valid side type id, like `required` or `unsupported`
- `"host:{host}"`  
  Deprecated, and no longer used. Kept for backwards compat

#### Response:

| field | type | description |
| --- | --- | --- |
| hits | array of `ModResult`s | The list of results |
| offset | integer | The number of results that were skipped by the query |
| limit | integer | The number of mods returned by the query |
| total_hits | integer | The total number of mods that the query found |

`ModResult`: (this is different from the [`Mod`](#Mod) struct)

| field | type | description |
| --- | --- | --- |
| `mod_id` | string | The id of the mod; prefixed with `local-` |
| `project_type` | string | The project type of the mod |
| `author` | string | The username of the author of the mod |
| `title` | string | The name of the mod |
| `description` | string | A short description of the mod |
| `categories` | array of strings | A list of the categories the mod is in |
| `versions` | array of strings | A list of the minecraft versions supported by the mod |
| `downloads` | integer | The total number of downloads for the mod |
| `page_url` | string | A link to the mod's main page; |
| `icon_url` | string | The url of the mod's icon |
| `author_url` | string | The url of the mod's author |
| `date_created` | datetime | The date that the mod was originally created |
| `date_modified` | datetime | The date that the mod was last modified |
| `latest_version` | string | The latest version of minecraft that this mod supports |
| `license` | string | The id of the license this mod follows |
| `client_side` | string | The side type id that this mod is on the client |
| `server_side` | string | The side type id that this mod is on the server |
| `host` | string | The host that this mod is from, always `modrinth` |

### Get mod
GET `/api/v1/mod/{id}`

Returns information about the mod with the given id.

Response: [`Mod` struct](#Mod)

### Mod Delete
DELETE `/api/v1/mod/{id}`

Deletes the mod with the given id; TODO: permissions documentation

#### Response
HTTP 200 with empty body if successful  
HTTP 404 if mod does not exist (Note: DELETE should be idempotent; is this still fine?)

### Mod Create
POST `/api/v1/mod`

#### Request
A multipart request:

Must start with a field named `data` with these contents (in JSON)

| field | type | description |
| --- | --- | --- |
| `mod_name` | string | The title or name of the mod |
| `mod_slug` | string | The slug of the mod. Used for vanity URLS. |
| `mod_description` | string | A short description of the mod |
| `mod_body` | string | A long description of the mod, in markdown |
| `initial_versions` | array of `InitialVersionData` | A list of initial versions to upload with the created mod |
| `categories` | array of strings | A list of the categories that the mod is in |
| `issues_url` | string? | An optional link to where to submit bugs or issues with the mod |
| `source_url` | string? | An optional link to the source code for the mod |
| `wiki_url` | string? | An optional link to the mod's wiki page or other relevant information |
| `license_url` | string? | An optional link to the license for the mod |
| `discord_url` | string? | An optional link to the discord for the mod |
| `is_draft` | boolean? | Whether the mod should be saved as a draft instead of being sent to moderation for review |
| `client_side` | string? | The support range for the client mod - `required`, `optional`, `unsupported`, or `unknown` |
| `server_side` | string? | The support range for the server mod - `required`, `optional`, `unsupported`, or `unknown` |
| `license_id` | string? | The license id that the mod follows |
| `donation_urls` | array? of [`DonationLink`](#donation-link) | An optional list of all donation links the mod has |

`side_type`: The side type of a mod, can be `required`, `optional`, `unsupported`

`InitialVersionData`:

| field | type | description |
| --- | --- | --- |
| `file_parts` | array of strings | An array of the multipart field names of each file that goes with this version |
| `version_number` | string | A string that describes this version; should be something similar to semver, but isn't require to have a specific format |
| `version_title` | string | The human readable name of the version |
| `version_body` | string | A description of the version |
| `dependencies` | array of version ids | A list of dependencies of this version; this must be specified as an array of version ids of other mods' versions  |
| `game_versions` | array of game versions | A list of game versions that this version supports |
| `release_channel` | `VersionType` | What type of release that this version is; `release`, `beta`, or `alpha` |
| `loaders` | array of mod loaders | An array of the mod loaders that this mod supports |
| `featured` | boolean | Whether the version should be featured on the mod's homepage |

game versions: string, versions of minecraft  
mod loaders: string, name of a modloader (`forge`, `fabric`)  
`VersionType`: string, `release`, `beta`, or `alpha`  

Can optionally contain a field `icon` with an icon image; supported types are `.bmp`, `.gif`, `.jpeg`, `.png`, `.svg(z)`, `.webp`, and `.rgb`

Mod jars are then uploaded; any file with a `jar` file extension is checked against the `initial_versions` array and uploaded.

## Mod Versions

### Version List
GET `/api/v1/mod/{mod_id}/version`

Response: An array of version ids for the mod

### Version Get
GET `/api/v1/version/{version_id}`

Response: A [`Version` struct](#version) for the given version id

### Version Delete
DELETE `/api/v1/version/{version_id}`

Deletes the version with the given id

### Version Create
POST `/api/v1/version`

#### Request
A multipart request:

Must start with a field named `data` with these contents (in JSON)

| field | type | description |
| --- | --- | --- |
| `mod_id` | mod_id | The mod ID this version will belong to |
| `file_parts` | array of strings | An array of the multipart field names of each file that goes with this version |
| `version_number` | string | A string that describes this version; should be something similar to semver, but isn't require to have a specific format |
| `version_title` | string | The human readable name of the version |
| `version_body` | string | A description of the version |
| `dependencies` | array of version ids | A list of dependencies of this version; this must be specified as an array of version ids of other mods' versions  |
| `game_versions` | array of game versions | A list of game versions that this version supports |
| `release_channel` | `VersionType` | What type of release that this version is; `release`, `beta`, or `alpha` |
| `loaders` | array of mod loaders | An array of the mod loaders that this mod supports |
| `featured` | boolean | Whether the version should be featured on the mod's homepage |

game versions: string, versions of minecraft  
mod loaders: string, name of a modloader (`forge`, `fabric`)  
`VersionType`: string, `release`, `beta`, or `alpha`  

Mod jars are then uploaded; any file with a `jar` file extension is checked against the `file_parts` array to make sure the name matches and is uploaded.

### Add file to version
POST `/api/v1/version/{version_id}/file`

#### Request
A multipart request:

Must start with a field named `data` with no contents (`{}`?)

Mod jars are then uploaded; any file with a `jar` file extension is uploaded and added to the version.

## Tags

### Categories
#### List Categories
GET `/api/v1/tag/category`  
Lists the defined categories  
Response: an array of category names
#### Create Category
PUT `/api/v1/tag/category/{name}`  
Creates a new category with the given name  
Requires admin?
#### Delete Category
DELETE `/api/v1/tag/category/{name}`
Deletes the category with the given name
Requires admin?

### Loaders
#### List Loaders
GET `/api/v1/tag/loader`  
Lists the defined mod loaders  
Response: an array of mod loader names
#### Create Loader
PUT `/api/v1/tag/loader/{name}`  
Creates a new loader with the given name  
Requires admin?
#### Delete Loader
DELETE `/api/v1/tag/loader/{name}`  
Deletes the loader with the given name  
Requires admin?

### Game Versions
#### List Game Versions
GET `/api/v1/tag/game_version`  
Lists the defined game versions  
Response: an array of game versions
#### Create Game Version
PUT `/api/v1/tag/game_version/{version}`  
Creates a new game version  
Requires admin?
#### Delete Game Version
DELETE `/api/v1/tag/game_version/{version}`  
Deletes the given game version  
Requires admin?

## Auth
Oauth stuff for Github integration
### Auth Callback
GET `/api/v1/auth/callback`

Query parameters:

| field | type | description |
| --- | --- | --- |
| code | string | ??? |
| state | string | ??? |

### Init
GET `/api/v1/auth/init`

Query parameters:

| field | type | description |
| --- | --- | --- |
| url | string | ??? |

## Users
### Current User
GET `/api/v1/user`  
Gets the currently logged in user  
Response: [`User` struct](#user)
### User Get
GET `/api/v1/user/{id}`  
Gets the user with the given id  
Response: [`User` struct](#user)
### User Delete
DELETE `/api/v1/user/{id}`  
Deletes the user with the given ID

## Structure Definitions

### User

| field | type | description |
| --- | --- | --- |
| `id` | user id | The user's id |
| `github_id` | u64? | The user's github id; only visible to the user themself |
| `username` | string | The user's username |
| `name` | string | The user's display name |
| `email` | string? | The user's email; only visible to the user themself |
| `avatar_url` | string? | The user's avatar url; uses github's icons |
| `bio` | string | A description of the user |
| `created` | datetime | The time at which the user was created |
| `role` | string | The user's role `developer`, `moderator`, or `admin` |

### Mod

| field | type | description |
| --- | --- | --- |
| `id` | mod id | The ID of the mod, encoded as a base62 string |
| `slug` | string | The slug of a mod, used for vanity URLs |
| `team` | team id | The id of the team that has ownership of this mod |
| `title` | string | The title or name of the mod |
| `description` | string | A short description of the mod |
| `body` | string | A long form description of the mod. |
| `body_url` | string? | **DEPRECATED** The link to the long description of the mod |
| `published` | datetime | The date at which the mod was first published |
| `updated` | datetime | The date at which the mod was updated |
| `status` | string | The status of the mod - `approved`, `rejected`, `draft`, `unlisted`, `processing`, or `unknown` |
| `license` | [`License`](#license) | The license of the mod |
| `client_side` | string | The support range for the client mod - `required`, `optional`, `unsupported`, or `unknown` |
| `server_side` | string | The support range for the server mod - `required`, `optional`, `unsupported`, or `unknown` |
| `downloads` | integer | The total number of downloads the mod has |
| `categories` | array of strings | A list of the categories that the mod is in |
| `versions` | array of version ids | A list of ids for versions of the mod |
| `icon_url` | string? | The URL of the icon of the mod |
| `issues_url` | string? | An optional link to where to submit bugs or issues with the mod |
| `source_url` | string? | An optional link to the source code for the mod |
| `wiki_url` | string? | An optional link to the mod's wiki page or other relevant information |
| `discord_url` | string? | An optional link to the mod's discord |
| `donation_urls` | array of [donation links](#donation-link) | An optional list of all donation links the mod has |

### Version

| field | type | description |
| --- | --- | --- |
|`id` | version id | The ID of the version, encoded as a base62 string |
|`mod_id` | mod id | The ID of the mod this version is for |
|`author_id` | user id | The ID of the author who published this version |
|`featured` | user id | Whether the version is featured or not |
|`name` | string | The name of this version |
|`version_number` | string | The version number. Ideally will follow semantic versioning |
|`changelog` | string? | The changelog for this version of the mod. |
|`changelog_url` | string? | **DEPRECATED** A link to the changelog for this version of the mod |
|`date_published` | datetime | The date that this version was published |
|`downloads` | integer | The number of downloads this specific version has |
|`version_type` | string | The type of the release - `alpha`, `beta`, or `release` |
|`files` | array of [`VersionFile`s](#versionfile) | A list of files available for download for this version |
|`dependencies` | array of version ids | A list of specific versions of mods that this version depends on |
|`game_versions` | array of game versions | A list of versions of Minecraft that this version of the mod supports |
|`loaders` | array of mod loaders | The mod loaders that this version supports |

#### VersionFile

A single mod file, with a url for the file and the file's hash

| field | type | description |
| --- | --- | --- |
| `hashes` | string to string map | A map of hashes of the file.  The key is the hashing algorithm and the value is the string version of the hash. |
| `url` | string | A direct link to the file |
| `filename` | string | The name of the file |

#### License

The license of a mod, representing the short id, long form name, and URL.

| field | type | description |
| --- | --- | --- |
| `id` | string | The license id of a mod, retrieved from the licenses get route |
| `name` | string | The long for name of a license |
| `url` | string | The URL to this license |

#### Donation Link
The donation link of a mod, representing the platform id, platform name, and URL.

| field | type | description |
| --- | --- | --- |
| `id` | string | The platform id of a mod, retrieved from the donation platforms get route |
| `platform` | string | The long for name of a platform |
| `url` | string | The URL to this donation link |

