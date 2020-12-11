Using the Modrinth API (labrinth)
=================================

These are a few examples how you can use the API via `curl`. `curl` is a command line HTTP client which comes with most if not all linux distributions, but is available for Windows, MacOs, and most other operating systems as well. You can download curl from https://curl.se/download.html.

Getting information
-------------------

All API calls will need you to call a distinct URL (beginning with `https://api.modrinth.com/api/v1/`), optionally submit JSON data if you want to change information, and return JSON data (or an error) as a result.

The following examples pass the `-i` and `-s` flags to curl - `-i` makes curl display the HTTP headers, which can be useful if there's any unexpected status responses, and `-s` prevents curl from displaying a progress bar which would interfere with the output. You can omit them, they're not specifically required for the API.

# Getting tag lists

```
curl -i -s 'https://api.modrinth.com/api/v1/tag/category'
curl -i -s 'https://api.modrinth.com/api/v1/tag/loader'
curl -i -s 'https://api.modrinth.com/api/v1/tag/game_version'
curl -i -s 'https://api.modrinth.com/api/v1/tag/license'
```

### Getting a list of mods

```
curl -i -s 'https://api.modrinth.com/api/v1/mod'
```

### Getting information about a specifig mod

```
curl -i -s 'https://api.modrinth.com/api/v1/mod/Jw3Wx1KR'
```

where `Jw3Wx1KR` is the mod id which you can get from the mod list

### Getting information about a mod version 

```
curl -i -s 'https://api.modrinth.com/api/v1/version/O2KTnyJK'
```

where `hs0XD2s8` is the version id, obtainable from the mod info

### Getting user information

You can get information about a user if you know their name OR id.

```
curl -i -s 'https://api.modrinth.com/api/v1/user/m44EmA3V'
curl -i -s 'https://api.modrinth.com/api/v1/user/@Giselbaer'
```

If you have an authentication token, you can get information about yourself (read: the user who owns the token) by passing the token and omitting the part after `user/`:

```
curl -i -H "Authorization:$TOKEN" -s 'https://api.modrinth.com/api/v1/user'
```

See below to read more about authentication tokens.

### List all mods by a certain user:

```
curl -i -s 'https://api.modrinth.com/api/v1/user/m44EmA3V/mods'
```

## Changing things

There is some information that can, currently, only be changed by the API, there's no GUI for it. The stuff that I've been missing mostly were changing my username, editing a version description, and deleting versions that I uploaded incorrectly when I was playing with the automatic gradle uploader.

To change something, you need to authenticate to the API using a token, which you can create on github.

Go to `https://github.com/settings/tokens/new` to create a token. It seems like you don't have to enable any scope, just click the "Generate Token" button.

Add the token to your password manager; you won't be able to see it again.

From now on, the curl invocations need two or three more parameters:

`-H "Authorization:$TOKEN"` to send your token (replace `$TOKEN` with your real token, or set an environment variable if you're on Linux)

`-H "Content-type: application/json"` to tell the API you're sending json data

`--data-raw '{"some": "json"}'` to pass some json to the API

(The `--data-raw` format is for Linux/MacOs. On Windows, the single quotes probably won't work, and double quotes will conflict with what's inside the json. Sorry. I don't know enough about Windows to be able to fix this.)

We also need to tell curl to use the `PUT`, `POST` or `PATCH` HTTP methods, which is what the `-X` option is for.

### Editing your user info

```
curl -i -s -X PATCH -H "Content-type: application/json" -H "Authorization:$TOKEN" --data-raw '{"username":"Giselbaer"}' 'https://api.modrinth.com/api/v1/user/m44EmA3V'
```
You can edit most of the fields in your user info (see above) this way.

### Editing mod info

```
curl -i -s -X PATCH -H "Content-type: application/json" -H "Authorization:$TOKEN" --data-raw '{"description": "Get rid of ghost blocks by requesting resends from the server" }' https://api.modrinth.com/api/v1/mod/Jw3Wx1KR
```

### Editing version info

```
curl -i -s -X PATCH -H "Content-type: application/json" -H "Authorization:$TOKEN" --data-raw '{"featured": true }' https://api.modrinth.com/api/v1/version/O2KTnyJK
```

Not all fields can be set that way, for example, you can't change the download count.


### Deleting a version

```
curl -i -s -X DELETE -H "Authorization:$TOKEN" 'https://api.modrinth.com/api/v1/version/hs0XD2s8'
```

As you're deleting the version, you can omit the `Content-type` header and the json data in this case.  
