Welcome to the labrinth wiki!

## Environment Variables
Labrinth is mostly configured at runtime through environment variables.  Labrinth automatically loads in environment variables specified in a `.env` file (using [`dotenv`](https://github.com/dotenv-rs/dotenv)).

### Basic config
`CDN_URL`: The publicly accessible base URL for files uploaded to the CDN <br/>
`DATABASE_URL`: The URL for the Postgres database <br/>
`MEILISEARCH_ADDR`: The URL for the MeiliSearch instance used for search <br/>
`BIND_ADDR`: The bind address for the server.  Should support IPv4 and IPv6 <br/>
`RUST_LOG`: A specifier for what information to log, from rust's [`env-logger`](https://github.com/env-logger-rs/env_logger);  a reasonable default is `info,sqlx::query=warn`. <br/>
`RATE_LIMIT_IGNORE_IPS`: A list of IPs that should have a lower rate limit factor. Useful for allowing the front-end to have a lower rate limit to prevent accidental timeouts.  <br/>

### CDN Config
`STORGE_BACKEND`: `local`, `backblaze`, or `s3`, defaults to `local` <br/>
Controls what storage backend is used <br/>

The backblaze backend is configured using these variables: <br/>
`BACKBLAZE_KEY_ID`: The backblaze key id <br/>
`BACKBLAZE_KEY`: The backblaze key <br/>
`BACKBLAZE_BUCKET_ID`: The backblaze bucket id <br/>

The S3 backend is configured using these variables: <br/>
`S3_ACCESS_TOKEN`: The s3 access token <br/>
`S3_SECRET`: The s3 secret <br/>
`S3_URL`: The url to the host of the bucket <br/>
`S3_REGION`: The region the bucket is hosted in <br/>
`S3_BUCKET_NAME`: The name of the bucket <br/>
`S3_PROVIDER`: The host of S3. If set to `do`, the purge cache feature will be used. <br/>

The local backend is configured using these variables. This uses the local filesystem to store files: <br/>
`MOCK_FILE_PATH`: The path used to store uploaded files; no default value, will panic if unspecified (Note: we may want to change this in the future) <br/>

### Indexing
`LOCAL_INDEX_INTERVAL`: The interval, in seconds, at which the local database is reindexed for searching.  Defaults to `3600` seconds (1 hour). <br/>

### Auth
Github Oauth support: <br/>
`GITHUB_CLIENT_ID`: The github client id <br/>
`GITHUB_CLIENT_SECRET`: The github client secret <br/>

TODO: docs about the Github integration <br/>

## Commandline Config

`--skip-first-index`: Skips indexing the local database on startup; This is useful to prevent doing unneccessary work when frequently restarting. <br/>

`--reconfigure-indices`: Resets the MeiliSearch settings for the search indices and exits <br/>

`--reset-indices`: Resets the MeiliSearch indices and exits; this clears all previously indexed mods. <br/>
