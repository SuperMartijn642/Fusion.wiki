# Continuous Texture Type

Continuous textures are textures that stretch over multiple blocks. This allows for patterns larger than single block.

Continuous textures have the following properties:

> [!NOTE]  
> Continuous textures also support all properties of the [`base` texture type](Base-Texture-Type).

|    key    |      values      | default | description                    |
|:---------:|:----------------:|:-------:|--------------------------------|
|  `rows`   | integer, >0 <=32 |   `1`   | Number of rows in the image    |
| `columns` | integer, >0 <=32 |   `1`   | Number of columns in the image |

The `rows` and `columns` options specify the number of grid in the image. It can be though of as the number of blocks the texture is stretches across before it repeats

Here is an example of a stone bricks texture that extends over multiple blocks.
<table><tr><td>

```json
{
  "fusion": {
    "type": "continuous",
    "rows": 2,
    "columns": 3
  }
}
```

</td><td>
<img width='200' src='images/large%20stone%20bricks.png' alt='Stone bricks texture over multiple blocks'>
</td></tr></table>

In Minecraft, the example would look like this:

<img width='500' src='images/large%20stone%20bricks%20ingame.png' alt='Stone bricks example in game'>

## Animation

Continuous textures can also be animated. The setup is the same as for a vanilla animated texture.

> [!TIP]  
> A description of the vanilla animation metadata is available [at the Minecraft Wiki](https://minecraft.wiki/w/Resource_pack#Texture_animation:~:text=Texture%20animation%20properties%20format).

Here is an example of an animated continuous texture:
<table><tr><td>

```json
{
  "fusion": {
    "type": "continuous",
    "rows": 2,
    "columns": 2
  },
  "animation": {
    "frametime": 10,
    "interpolate": true
  }
}
```

</td><td>
<img width='100' src='images/animated%20continuous%20texture.png' alt='Animated continuous texture example'>
</td></tr></table>
