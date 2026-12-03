This section covers how to structure your resource pack in a way that Fusion can be used as an optional dependency.

## Overwrites folder
Fusion allows you to override certain files whenever Fusion is installed. This way a resourcepack can have optional files for Fusion which will only be loaded if Fusion is present.  
To this end, Fusion adds a new property to the `pack.mcmeta` file. The property key is `overrides_folder` and it should be located in the `fusion` section. An example of how the file would be structured is shown here:
```yaml
{
    "pack": {
        ...
    },
    "fusion": {
        ...
        "overrides_folder": "<your folder here>"
    }
}
```
The `overrides_folder` property defines a folder which contains files which should override your regular files when Fusion is loaded.  
The folder name may only contain lowercase letters, digits, and the characters `/`, `.`, `_` and `-`, and the folder cannot be inside `assets` or `data`.

### Example
Here is an example of a resourcepack with two glass textures. The glass texture in the regular `assets` folder will be used when Fusion is not installed and the one in `fusion-overrides/assets` will be used when Fusion is installed.

<table>
<tr><td>pack.mcmeta</td><td>Resourcepack layout</td></tr>
<tr><td>

```yaml
{
    "pack": {
        ...
    },
    "fusion": {
        ...
        "overrides_folder": "fusion-overrides"
    }
}
```
</td><td>

```bash
Your resourcepack/
├── assets/
│   └── minecraft/
│       └── textures/
│           └── block/
│               └── glass.png
├── fusion-overrides/
│   └── assets/
│       └── minecraft/
│           └── textures/
│               └── block/
│                   └── glass.png
└── pack.mcmeta
```
</td></tr>
</table>