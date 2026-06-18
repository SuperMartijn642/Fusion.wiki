# Random textures

Random textures consist of multiple tiles from which one is chosen at random. Random textures can also be combined with other texture types and can be animated.

> [!NOTE]  
> Random textures also support all properties of the [`base` texture type](Base-Texture-Type).

The random texture type uses the identifier `random` and has the following properties:

|         key          |                     values                     |      default      | description                                                         |
|:--------------------:|:----------------------------------------------:|:-----------------:|---------------------------------------------------------------------|
|        `rows`        |               integer, >0 <=100                |        `1`        | Number of rows of tiles in the image                                |
|      `columns`       |               integer, >0 <=100                |        `1`        | Number of columns of tiles in the image                             |
| `randomness_source`  | `position`, `position_facing`,<br/> `position_axis` | `position_facing` | Inputs used for the randomness when picking a tile                  |
|        `seed`        |                    integer                     |       none        | Seed used to generate random numbers when picking which tile to use |
|    `sub_texture`     |                Texture metadata                |       None        | Metadata used for each tile as if each tile were its own texture    |
| `per_tile_animation` |               `true` or `false`                |      `false`      | Whether each tile contains its animation frames                     |

The `rows` and `columns` options specify the size of the grid of tiles. Tiles that are empty (completely transparent) are not processed and ignored when picking a tile from the grid.  
The `seed` option can be used to force two textures to use the same or different randomness. If `seed` is not specified, it is left up to Fusion.

Here is an example of tuff bricks with some random variations.
<table><tr><td>

```json
{
  "fusion": {
    "type": "random",
    "rows": 2,
    "columns": 3,
    "randomness_source": "position",
    "seed": 5627
  }
}
```

</td><td>
<img width='200' src='https://imgur.com/OEjuyOJ.png' alt='Tuff bricks with random variations'>
</td></tr></table>

In Minecraft, the example would look like this:

<img width='500' src='https://imgur.com/iJ2IV5U.png' alt='Tuff bricks example in game'>

## Sub-textures

Random textures can be combined with other texture types. This is achieved through the `sub_texture` property.
When `sub_texture` metadata is specified, each tile is essentially treated as its own texture with that metadata.

Here is an example of a random texture combined with a scrolling texture:
<table><tr><td>

```json
{
  "fusion": {
    "type": "random",
    "rows": 2,
    "columns": 2,
    "sub_texture": {
      "type": "scrolling",
      "from": "top_left",
      "to": "bottom_left",
      "frame_height": 16,
      "frame_width": 16,
      "frame_time": 10
    }
  }
}
```

</td><td>
<img width='150' src='images/random%20scrolling%20texture.png' alt='Random scrolling texture example'>
</td></tr></table>

## Animation

Random textures can also be animated. The setup is the same as for a vanilla animated texture.

> [!TIP]  
> A description of the vanilla animation metadata is available [at the Minecraft Wiki](https://minecraft.wiki/w/Resource_pack#Texture_animation:~:text=Texture%20animation%20properties%20format).

Here is an example of an animated random texture:
<table><tr><td>

```json
{
  "fusion": {
    "type": "random",
    "rows": 2,
    "columns": 2
  },
  "animation": {
    "frametime": 10
  }
}
```

</td><td>
<img width='150' src='images/animated%20random%20texture.png' alt='Animated random texture example'>
</td></tr></table>

### Per tile animation

With large numbers of tiles, the different frames for a tile are spread far apart. To combat this, you can use the `per_tile_animation` property.
When `per_tile_animation` is true, the different frames are instead grouped per tile.

Here is how the previous example would look with the `per_tile_animation` property:
<table><tr><td>

```json
{
  "fusion": {
    "type": "random",
    "rows": 2,
    "columns": 2,
    "per_tile_animation": true
  },
  "animation": {
    "frametime": 10
  }
}
```

</td><td>
<img width='150' src='images/animated%20random%20texture%20per%20tile.png' alt='Per tile animated random texture example'>
</td></tr></table>