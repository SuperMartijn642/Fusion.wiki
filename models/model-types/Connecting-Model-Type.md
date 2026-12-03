# Connecting Model Type

The connecting model type specifies connection conditions for connecting textures similar to how vanilla specifies materials. 

The connecting model type adds two new properties; `connections` is a map that specifies connection predicates for each key, similar to how vanilla specifies textures. Element faces can then reference these keys with the `connections` property, with or without a `#` in front of the key. If a face does not specify a
`connections` key, it uses its `texture` key instead.

The value for each key is either a connection predicate, an array of connection predicates of which at least one needs to be true, or a string starting with `#` which references another key. The `connections` map cannot be empty.

If a key is not defined in the `connections` property, connections from the `default` key will be used.


> [!NOTE]  
> Connecting models are an extension of the format for the [`base` model type](Base-Model-Type).

Below is an example of a connecting model with four different textures. In the model, the ice and lapis textures will end up using the predicates under the `blue` key, the dirt texture will use the predicates under the `dirt` key, and the
stone texture will use the predicates under the `default` key.

```json
{
  "loader": "fusion:model",
  "type": "connecting",
  "textures": {
    "ice": "block/oak_tiles",
    "lapis": "block/oak_tiles",
    "dirt": "block/oak_tiles",
    "stone": "block/oak_tiles",
    "particle": "#ice"
  },
  "connections": {
    "blue": [
      {
        "type": "match_block",
        "block": "ice"
      },
      {
        "type": "match_block",
        "block": "lapis_block"
      }
    ],
    "lapis": "#blue",
    "dirt": {
      "type": "is_same_block"
    },
    "default": {
      "type": "is_same_block"
    }
  },
  "elements": [
    {
      "from": [0, 0, 0],
      "to": [16, 16, 16],
      "faces": {
        "up": {
          "texture": "#ice",
          "connections": "#blue"
        },
        "down": {
          "texture": "#lapis",
          "connections": "#lapis"
        },
        "north": {
          "texture": "#dirt"
        },
        "south": {
          "texture": "#stone"
        }
      }
    }
  ]
}
```

For simplicity, in case the model only has one connecting texture or all textures should use the same connection predicates, the connection predicates can be specified directly under the `connections` property without using any connection
keys. This can be a single connection predicate or an array of connection predicates, which is the same as the `default` key.
Here is such an example of an oak tiles block which connects to itself and acacia tiles:
<table><tr><td>

```json
{
  "loader": "fusion:model",
  "type": "connecting",
  "parent": "block/cube_all",
  "textures": {
    "all": "block/oak_tiles"
  },
  "connections": [
    {
      "type": "is_same_block"
    },
    {
      "type": "match_block",
      "block": "acacia_tiles"
    }
  ]
}
```

</td><td>
<img width='500' src='/SuperMartijn642/Fusion/blob/07c3e7ffe7cab83e6ade6abe68806593eb46e10b/images/examples/connected%20textures/connections%20rounded.gif' alt='Connected model example'>
</td></tr></table>