Welcome to the labrinth wiki!

## Environment Variables
Labrinth is mostly configured at runtime through environment variables.  Labrinth automatically loads in environment variables specified in a `.env` file (using [`dotenv`](https://github.com/dotenv-rs/dotenv)).

### Basic config
`CDN_URL`: The publicly accessible base URL for files uploaded to the CDN
`DATABASE_URL`: The URL for the Postgres database
`MEILISEARCH_ADDR`: The URL for the MeiliSearch instance used for search
`BIND_ADDR`: The bind address for the server.  Should support IPv4 and IPv6
`RUST_LOG`: A specifier for what information to log, from rust's [`env-logger`](https://github.com/env-logger-rs/env_logger);  a reasonable default is `info,sqlx::query=warn`.

### CDN Config
`STORGE_BACKEND`: `local`, `backblaze`, or `s3`, defaults to `local`
Controls what storage backend is used

The backblaze backend is configured using these variables:
`BACKBLAZE_KEY_ID`: The backblaze key id
`BACKBLAZE_KEY`: The backblaze key
`BACKBLAZE_BUCKET_ID`: The backblaze bucket id

The S3 backend is configured using these variables:
`S3_ACCESS_TOKEN`: The s3 access token
`S3_SECRET`: The s3 secret
`S3_URL`: The url to the host of the bucket
`S3_REGION`: The region the bucket is hosted in
`s3_BUCKET_NAME`: The name of the bucket

The local backend is configured using these variables. This uses the local filesystem to store files:
`MOCK_FILE_PATH`: The path used to store uploaded files; no default value, will panic if unspecified (Note: we may want to change this in the future)

### Indexing
`LOCAL_INDEX_INTERVAL`: The interval, in seconds, at which the local database is reindexed for searching.  Defaults to `3600` seconds (1 hour).

### Auth
Github Oauth support:
`GITHUB_CLIENT_ID`: The github client id
`GITHUB_CLIENT_SECRET`: The github client secret

TODO: docs about the Github integration

## Commandline Config

`--skip-first-index`: Skips indexing the local database and external sources (Curseforge) on startup;  This is useful to prevent doing unneccessary work when frequently restarting.

`--reconfigure-indices`: Resets the MeiliSearch settings for the search indices and exits

`--reset-indices`: Resets the MeiliSearch indices and exits; this clears all previously indexed mods.
