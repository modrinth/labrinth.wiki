# Modrinth Modpack Format

The Modrinth modpack format is a simple format that lets you store modpacks. This was heavily inspired/copied from the [MODIP](https://github.com/modip-org) index project, with some changes to better suite Modrinth's API.

## Fields

### `formatVersion`
The version of the format, stored as a number. The current value at the time of writing is `1`.

---

### `versionId`
A unique identifier for this specific version of the modpack. This follows the same rules of allowed characters as `id`.

### `name`
Human-readable name of the modpack.

---

### `summary` (optional)
A short description of this modpack.

---

### `description` (optional)
A longer description of the modpack. TODO: Formatted using HTML/subset?

---

### `releaseDate` (optional)
The release date of this specific version of the modpack. It MUST be stored as an ISO-8601 conforming string. This MUST include UTC time at the end. A valid example is `2020-01-01T12:00:00Z`. This example date is the 1st of January, 2020, at 12:00:00 UTC. Spaces and time zone offsets (e.g. `+01:00`) CANNOT be used. The `Z` at the end of the string MUST be included and capitalized. The `T` separating the date and time MUST be included and capitalized.

Other values, such as `2020-W32` are NOT allowed. The only allowed format is demonstrated in the example.

---

### `files`
The files array contains a list of files for the modpack that needs to be downloaded. Each item in this array contains the following:

#### `path`
The destination path of this file, relative to the Minecraft Instance directory. For example, `mods/MyMod.jar` resolves to `.minecraft/mods/MyMod.jar`.

#### `hashes`
The hashes of the file specified. Modrinth always provides the SHA1 hash of a file, however an upgrade to SHA256 is in the works. This will be formatted as such:
```json
"hashes": {
    "sha1": "cc297357ff0031f805a744ca3a1378a112c2ddf4",
}
```
#### `env` (optional)
For files that only exist on a specific environment, this field allows that to be specified. It's an object which contains a `client` and `server` value. This uses the Modrinth client/server type specifications. For example:
```json
"env": {
    "client": "required",
    "server": "unsupported",
}
```
In the above example, this is a client-only file. It cannot be installed server side.

`server` refers to the *dedicated* server. Even though clients technically have a logical server, if something is marked server only, it should not be installed on the client.

#### `downloads`
An array containing URLs where this file may be downloaded.

---

### `dependencies`
This object contains a list of IDs and version numbers that launchers will use in order to know what to install.

Available dependency IDs are:
- `minecraft` - The Minecraft game
- `forge` - The Minecraft Forge mod loader
- `fabric-loader` - The Fabric loader

An example `dependencies` object:
```json
"dependencies": {
    "minecraft": "1.16.4",
    "fabric-loader": "0.10.8"
}
```

---

## Storage
When stored on disk, the modpack MUST be in ZIP format, using the `.zip` extension. The main metadata of the modpack MUST be stored at `index.json` in the root of the zip.

The zip may also contain a directory named `overrides`. Files in this directory will be copied to the root of the Minecraft Instance directory upon installation by the launcher. For example:
```
my_modpack.zip/
    index.json
    overrides/
        config/
            mymod.cfg
        options.txt
```
When installed, the contents of `overrides` will be copied to the Minecraft Instance directory and end up similar to this:
```
.minecraft/
    config/
        mymod.cfg
    options.txt
```