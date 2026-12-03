# Composite Model Type

The composite model type allows combining multiple models into one. Each combined model can have conditions and can be translated, scaled, and rotated.

> [!Tip]  
> A description of the `emissive`, `ambient_occlusion`, `shade_direction_override`, and `gui_light` properties is available on the page for [the `base` model type](Base-Model-Type) and for the `display` and `textures`
> properties [on the Minecraft Wiki](https://minecraft.wiki/w/Model#:~:text=Navigation-,Block%20models,-%5Bedit%20%7C).

Composite models have the following properties:

|            key             |                     values                     | default | description                                                        |
|:--------------------------:|:----------------------------------------------:|:-------:|--------------------------------------------------------------------|
|          `models`          |             array of model entries             |  None   | Models that should be combined                                     |
|         `textures`         |              map of texture keys               |  None   | Specifies materials for texture keys, same as vanilla              |
|         `display`          |               map of transforms                |  None   | Specifies transforms for different transform types, same as vanilla |
|         `emissive`         |               `true` or `false`                | `false` | Whether the model is emissive                                      |
|    `ambient_occlusion`     |               `true` or `false`                | `true`  | Whether the model should be rendered with ambient occlusion        |
|          `shade`           |               `true` or `false`                | `true`  | Whether the model should be shaded, 26.2 and below only            |
| `shade_direction_override` | `up`, `down`, `north`, `east`, `south`, `west` |  None   | Direction to use for shade, 26.3 and above only                    |
|        `gui_light`         |                `front`, `side`                 | `side`  | Lighting to use when the model is rendered in a gui                |

#### Model entry:

|     key     |                      values                       | default | description                     |
|:-----------:|:-------------------------------------------------:|:-------:|---------------------------------|
|   `model`   |      model data or location<br/> of a model       |  None   | Model to use                    |
| `transform` |                array of transforms                |  None   | Transformations for the model   |
| `condition` |                 model predicate                   | `true`  | Condition for adding the model  |

#### Transform:

|      key      |             values             |  default  | description                     |
|:-------------:|:------------------------------:|:---------:|---------------------------------|
|    `type`     | `translate`, `scale`, `rotate` |   None    | Type of transformation          |
| `translation` |       array of 3 numbers       |   None    | Offset to apply                 |
|   `scaling`   |  number or array of 3 numbers  |   None    | Factors to scale by             |
|    `axis`     |         `x`, `y`, `z`          |   None    | Axis that is rotated around     |
|    `angle`    |             number             |   None    | Angle of rotation in degrees    |
|  `rotation`   |       array of 3 numbers       |   None    | Angles in degrees to rotate around the x, y, and z axis, instead of `axis` and `angle` |
|   `origin`    |       array of 3 numbers       | `[8,8,8]` | Point to rotate or scale around |

The `models` property specifies the models that are combined. The list can contain either individual model entries or an array of model entries. For an array of model entries, the first entry for which its condition is met is used. The `condition` property takes a single model predicate. Use an `and` predicate to combine multiple predicates.

In the example below:
- the model for cobblestone is always present
- the model for gravel is present if the dimension is the nether
- the model for sand is present if the biome is a desert
- the model for dirt is present if the block is above y=50 **and** the biome is **not** a desert

```json
{
  "loader": "fusion:model",
  "type": "composite",
  "models": [
    "block/cobblestone",
    {
      "model": "block/gravel",
      "condition": {
        "type": "dimension",
        "dimension": "the_nether"
      }
    },
    [
      {
        "model": "block/sand",
        "condition": {
          "type": "biome",
          "biome": "desert"
        }
      },
      {
        "model": "block/dirt",
        "condition": {
          "type": "altitude",
          "min_height": 50
        }
      }
    ]
  ]
}
```

## Model data

Model entries can point to another model file, but they can also directly specify model data.

Here is an example of a model entry with model data:

```json
{
  "model": {
    "parent": "block/cobblestone",
    "textures": {
      "particle": "item/iron_ingot"
    }
  },
  "condition": {
    "type": "false"
  }
}
```

The model data can also be for another Fusion model type:

```json
{
  "model": {
    "loader": "fusion:model",
    "type": "connecting",
    "parent": "block/cobblestone",
    "connections": {
      "default": {
        "type": "is_same_block"
      }
    }
  },
  "condition": {
    "type": "false"
  }
}
```

## Conditions

Model entries can use any model predicate as a condition. Check out [the model predicates page](Model-Predicates) for more information on the different model predicates.

Here is an example of a model for a fence post that has snow under it if there is a snow layer next to the model:

```json
{
  "loader": "fusion:model",
  "type": "composite",
  "models": [
    "block/fence_post",
    {
      "model": "block/snow_height2",
      "condition": {
        "type": "match_block",
        "block": "snow",
        "offsets": [[1,0,0], [0,0,1], [-1,0,0], [0,0,-1]]
      }
    }
  ]
}
```

## Transforms

Model entries can apply transforms to translate, scale, and rotate the model. Transforms are applied one after another in the order they are defined.

There are three types of transforms: `translate`, `scale`, and `rotate`.  
The `translate` type offsets the model by given values. Note that the offset is in 1/16th of a block.  
The `scale` type scales the model. Scaling can either be a single value for all axis or 3 individual values. The `origin` property specifies the point around which the model is scaled and is in 1/16th of a block.
The `rotate` type rotates the model around a given axis, or around all three axes when `rotation` is used. The angle by which the model is rotated is in degrees. The `origin` property specifies the point around which the model is rotated and is in 1/16th of a block.

Here is an example of a transform for each of the different types:

<table><tr><td align="center">
<b>type</b>
</td><td align="center">
<b>example</b>
</td></tr><tr><td>

`translate`

</td><td>

```json
{
  "type": "translate",
  "translation": [0, 1, 0]
}
```

</td></tr><tr><td>

`rotate`

</td><td>

```json
{
  "type": "rotate",
  "axis": "y",
  "angle": 14,
  "origin": [5, 0, 7]
}
```

</td></tr><tr><td>

`scale`

</td><td>

```json
{
  "type": "scale",
  "scaling": [1.1, 2, 1.1],
  "origin": [8, 0, 8]
}
```

</td></tr></table>

Here is an example of a model entry that is moved 2 blocks up and rotated by 5 degrees around the x-axis:

```json
{
  "model": "block/cobblestone",
  "transform": [
    {
      "type": "rotate",
      "axis": "x",
      "angle": 5
    },
    {
      "type": "translate",
      "translation": [0, 32, 0]
    }
  ]
}
```

