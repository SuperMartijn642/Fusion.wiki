This section covers how to set up your resource pack.

## Folder structure
The folder structure for a Fusion resource pack is the same as for vanilla:
```bash
Your resourcepack/
├── assets/
│   └── ...
├── data/
│   └── ...
└── pack.mcmeta
```
Fusion adds some additional properties to the `pack.mcmeta` file.
In the `pack.mcmeta` file, you will want to add a new section under the `fusion` key.
The section should contain a `minimum_version` property indicating the Fusion version you are targeting.

```yaml
{
    "pack": {
        ...
    },
    "fusion": {
        "minimum_version": "<version here>"
    }
}
```

To find the Fusion version, you can check [Modrinth](https://modrinth.com/mod/fusion-connected-textures/versions).
As an example, if you want to target `1.3.0a-neoforge-mc1.21`, you would put `1.3.0` for the `minimum_version` property.  
The version must be written as `major.minor.patch`, optionally followed by a suffix such as the `a` in `1.3.0a`. When the property is left out, `1.0.0` is used.  
Fusion 1.3.17 and later also accept `min_version` as an alias for `minimum_version`. Older versions of Fusion ignore `min_version`, so use `minimum_version` if your pack should also show the warning screen for those versions.

> [!NOTE]  
> Fusion works the same for all modloaders, hence specifying a specific modloader is not necessary.

### Minimum version warning screen
In case the user has an older version of Fusion installed than the `minimum_version` for your resource pack, they will be shown the screen below where they can choose whether they still want to enable the resource pack or not.

![Minimum version warning screen](images/minimum%20version%20warning%20screen.png)

### Pack format
Fusion does not change the `pack` section, but vanilla Minecraft is strict about it. Since Minecraft 1.21.9, a resource pack can only declare support for pack formats above 64 through the `min_format` and `max_format` properties. A `supported_formats` range which ends above 64, such as `[0, 1000]`, causes the pack to be rejected on those versions.  
To make a pack load on both older and newer versions of Minecraft, list all four properties:
```yaml
{
    "pack": {
        "description": "<description here>",
        "pack_format": 15,
        "supported_formats": [15, 64],
        "min_format": 15,
        "max_format": 1000
    },
    "fusion": {
        ...
    }
}
```
Here, the start of `supported_formats` must be equal to `min_format`, the end of `supported_formats` must be either 64 or equal to `max_format`, and `pack_format` must be between `min_format` and `max_format`. Pack format 15 is Minecraft 1.20, which is the lowest value this combination allows. For versions before 1.20, the pack needs a regular `pack_format` which matches the version and cannot use `supported_formats`.
