# Model Predicates

Model predicates are conditions that can be used in various model contexts, such as item/block model modifiers and composite models.

There are 6 general model predicates, 10 block model predicates, and 10 item model predicates.

## General model predicates

Fusion provides the following 6 general model predicates:
- `block_and_item`: true only if the block predicate is true in a block context, true only if the item predicate is true in an item context
  - `block`: a block model predicate
  - `item`: an item model predicate
- `and`: true if all specified predicates are true
  - `predicates`: predicates that all need to be satisfied
- `or`: true if at least one of the specified predicates is true
  - `predicates`: predicates of which one needs to be satisfied
- `not`: true if the given predicate is **not** true
  - `predicate`: predicate of which the inverse will be taken
- `true`: always true
- `false`: always false

Block and item model predicates can also be used as general model predicates.  
For block model predicates in an item context, the block is obtained from the item if possible and evaluated as if in an empty world.  
For item model predicates in a block context, a stack is created from the block's item.

<details>
  <summary> Examples of general model predicates </summary>

#### `block_and_item`
Evaluates to true when the block is in a desert in **a block context** and to true when the number of items in the stack is at least 10 **in an item context**.
```json
{
  "type": "block_and_item",
  "block": {
    "type": "biome",
    "biome": "desert"
  },
  "item": {
    "type": "count",
    "min": 10
  }
}
```
#### `and`
Evaluates to true when the item contains the Night Vision potion effect **and** the number of items in the stack is at least 10.
```json
{
  "type": "and",
  "predicates": [
    {
      "type": "potion",
      "potion": "night_vision"
    },
    {
      "type": "count",
      "min": 10
    }
  ]
}
```
#### `or`
Evaluates to true when the item has full durability **or** the block is gravel.
```json
{
  "type": "or",
  "predicates": [
    {
      "type": "durability",
      "min_percentage": 1
    },
    {
      "type": "match_block",
      "block": "gravel"
    }
  ]
}
```
#### `not`
Evaluates to true when the block is **not** sand.
```json
{
  "type": "not",
  "predicate": {
    "type": "match_block",
    "block": "sand"
  }
}
```
</details>

## Block model predicates

There are 10 block model predicates:
- `altitude`: true if the block is between the specified y-values, at least one of `min_height` and `max_height` is required
  - `min_height`: y-value that the block needs to be at or above
  - `max_height`: y-value that the block needs to be at or below
- `biome`: true if the block is in one of the specified biomes
  - `biome`/`biomes`: a biome or array of biomes that should be matched
  - `ignore_missing`: boolean, when true any missing biomes will be ignored, useful for modded biomes which may not always be present
- `dimension`: true if the block is in one of the specified dimensions
  - `dimension`/`dimensions`: a single dimension (`dimension`) or an array of dimensions (`dimensions`) that should be matched
  - `ignore_missing`: boolean, when true any missing dimension will be ignored, useful for modded dimensions which may not always be present
- `match_block`: true if the block at one of the specified offsets matches one of the specified blocks
  - `offset`/`offsets`: array of 3 integers or array of arrays of 3 integers, >=-1 <=1, corresponding to the offsets that should be checked
  - `block`/`blocks`: a block or array of blocks that should be matched
  - `ignore_missing`: boolean, when true any missing blocks will be ignored, useful for modded blocks which may not always be present
  - `apply_model_rotation`: boolean, whether to apply model transform to this predicate, true by default
- `match_state`: true if the block at one of the specified offsets matches one of the specified blocks and the specified block properties
  - `offset`/`offsets`: array of 3 integers or array of arrays of 3 integers, >=-1 <=1, corresponding to the offsets that should be checked
  - `block`/`blocks`: a block or array of blocks that should be matched
  - `properties`: an object where each key is the name of the property and its corresponding value is a value or an array with allowed values for the property, at least one property is required
  - `ignore_missing`: boolean, when true any missing blocks will be ignored, useful for modded blocks which may not always be present
  - `apply_model_rotation`: boolean, whether to apply model transform to this predicate, true by default
- `and`: true if all specified predicates are true
  - `predicates`: predicates that all need to be satisfied
- `or`: true if at least one of the specified predicates is true
  - `predicates`: predicates of which one needs to be satisfied
- `not`: true if the given predicate is **not** true
  - `predicate`: predicate of which the inverse will be taken
- `true`: always true
- `false`: always false

<details>
  <summary> Examples of block model predicates </summary>

#### `altitude`
Evaluates to true when the block is between y-level 150 and 200.
```json
{
  "type": "altitude",
  "min_height": 150,
  "max_height": 200
}
```
#### `biome`
Evaluates to true when the block is in a jungle biome.
```json
{
  "type": "biome",
  "biome": "jungle"
}
```
Evaluates to true when the block is in a jungle or desert biome.
```json
{
  "type": "biome",
  "biomes": ["jungle", "desert"]
}
```
#### `dimension`
Evaluates to true when the block is in the end.
```json
{
  "type": "dimension",
  "dimension": "the_end"
}
```
Evaluates to true when the block is in the end or in the nether.
```json
{
  "type": "dimension",
  "dimensions": ["the_end", "the_nether"]
}
```
#### `match_block`
Evaluates to true when the block is an Oak Trapdoor.
```json
{
  "type": "match_block",
  "block": "oak_trapdoor"
}
```
Evaluates to true when the block above the model is an Oak Trapdoor.
```json
{
  "type": "match_block",
  "offset": [0,1,0],
  "block": "oak_trapdoor"
}
```
Evaluates to true when there is an Oak Trapdoor or an Acacia Trapdoor above or below the model.
```json
{
  "type": "match_block",
  "offset": [[0,-1,0], [0,1,0]],
  "blocks": ["oak_trapdoor", "acacia_trapdoor"]
}
```
#### `match_state`
Evaluates to true when the block is an Oak Trapdoor that is open.
```json
{
  "type": "match_state",
  "block": "oak_trapdoor",
  "properties": {
    "open": ["true"]
  }
}
```
Evaluates to true when the block above the model is an Oak Trapdoor that is open.
```json
{
  "type": "match_state",
  "offset": [0,1,0],
  "block": "oak_trapdoor",
  "properties": {
    "open": ["true"]
  }
}
```
Evaluates to true when there is an Oak Trapdoor or an Acacia Trapdoor that is open above or below the model.
```json
{
  "type": "match_state",
  "offset": [[0,-1,0], [0,1,0]],
  "blocks": ["oak_trapdoor", "acacia_trapdoor"],
  "properties": {
    "open": ["true"]
  }
}
```
#### `and`
Evaluates to true when the model is above y-level 120 **and** the block above the model is Snow.
```json
{
  "type": "and",
  "predicates": [
    {
      "type": "altitude",
      "min_height": 120
    },
    {
      "type": "match_block",
      "offset": [0,1,0],
      "block": "snow"
    }
  ]
}
```
#### `or`
Evaluates to true when the model is above y-level 120 **or** the block above the model is Snow.
```json
{
  "type": "or",
  "predicates": [
    {
      "type": "altitude",
      "min_height": 120
    },
    {
      "type": "match_block",
      "offset": [0,1,0],
      "block": "snow"
    }
  ]
}
```
#### `not`
Evaluates to true when the block below the model is **not** water.
```json
{
  "type": "not",
  "predicate": {
    "type": "match_block",
    "offset": [0,-1,0],
    "block": "water"
  }
}
```
</details>

## Item model predicates

There are 10 item model predicates:
- `count`: true if the number of items in the stack is between the specified minimum and maximum, both inclusive
  - `min`: minimum number of items, cannot be combined with `min_percentage`
  - `min_percentage`: minimum number of items as a percentage of the maximum stack size, value between 0 and 1
  - `max`: maximum number of items, cannot be combined with `max_percentage`
  - `max_percentage`: maximum number of items as a percentage of the maximum stack size, value between 0 and 1

  At least one of these properties is required and the minimum cannot be larger than the maximum. The minimum is 0 and the maximum is the maximum stack size by default.
- `durability`: true if the remaining durability of the item is between the specified minimum and maximum, both inclusive
  - `min`: minimum durability value, cannot be combined with `min_percentage`
  - `min_percentage`: minimum durability value as a percentage of the total durability of the item, value between 0 and 1
  - `max`: maximum durability value, cannot be combined with `max_percentage`
  - `max_percentage`: maximum durability as a percentage of the total durability of the item, value between 0 and 1

  At least one of these properties is required and the minimum cannot be larger than the maximum. The minimum is 0 and the maximum is the total durability by default.
- `enchantment`: true when the item's level of the specified enchantment is between the specified values
  - `enchantment`: enchantment to be matched
  - `min_level`: minimum level of the enchantment, value between 0 and 255, `1` by default (or `0` when `max_level` is `0`)
  - `max_level`: maximum level of the enchantment, value between 0 and 255, `255` by default
  - `ignore_missing`: boolean, when true a missing enchantment will be ignored, useful for modded enchantments which may not always be present
- `match_custom_name`: true if the item has a custom name which matches the specified text
  - `match_type`: how to match the name, one of `equals` (default), `starts_with`, `ends_with`, `contains`, `regex`
  - `text`: text to match, required
- `potion`: true if the item matches the specified potion type
  - `potion`: type of potion that should be matched
  - `ignore_missing`: boolean, when true a missing potion will be ignored, useful for modded potions which may not always be present
- `and`: true if all specified predicates are true
  - `predicates`: predicates that all need to be satisfied
- `or`: true if at least one of the specified predicates is true
  - `predicates`: predicates of which one needs to be satisfied
- `not`: true if the given predicate is **not** true
  - `predicate`: predicate of which the inverse will be taken
- `true`: always true
- `false`: always false

> [!TIP]  
> A list of vanilla potion types can be found [at the Minecraft wiki](https://minecraft.wiki/w/Potion#Item_data).

> [!TIP]  
> For testing regex, you can use [RegEx101](https://regex101.com/).

<details>
  <summary> Examples of item model predicates </summary>

#### `count`
Evaluates to true when the number of items in the stack is at least 10.
```json
{
  "type": "count",
  "min": 10
}
```
Evaluates to true when the number of items in the stack is at most 90% of the max stack size.
```json
{
  "type": "count",
  "max_percentage": 0.9
}
```
Evaluates to true when the number of items in the stack is at least 10% of the max stack size and at most 20.
```json
{
  "type": "count",
  "min_percentage": 0.1,
  "max": 20
}
```
#### `durability`
Evaluates to true when the remaining durability of the item is at least 100.
```json
{
  "type": "durability",
  "min": 100
}
```
Evaluates to true when the remaining durability of the item is at most 90% of the total durability.
```json
{
  "type": "durability",
  "max_percentage": 0.9
}
```
Evaluates to true when the remaining durability of the item is at least 20% of the total durability and at most 1000.
```json
{
  "type": "durability",
  "min_percentage": 0.2,
  "max": 1000
}
```
#### `enchantment`
Evaluates to true when the item is enchanted with Efficiency level 2 or higher.
```json
{
  "type": "enchantment",
  "enchantment": "efficiency",
  "min_level": 2
}
```
Evaluates to true when the item is enchanted with exactly Efficiency level 2.
```json
{
  "type": "enchantment",
  "enchantment": "efficiency",
  "min_level": 2,
  "max_level": 2
}
```
Evaluates to true when the item is enchanted with Unbreaking level 3 or lower.
```json
{
  "type": "enchantment",
  "enchantment": "unbreaking",
  "max_level": 3
}
```
#### `match_custom_name`
Evaluates to true when the item has a custom name and the name is "Boomerang".
```json
{
  "type": "match_custom_name",
  "text": "Boomerang"
}
```
Evaluates to true when the item has a custom name and the name starts with "Rare ".
```json
{
  "type": "match_custom_name",
  "match_type": "starts_with",
  "text": "Rare "
}
```
Evaluates to true when the item has a custom name and the name ends with "Lance".
```json
{
  "type": "match_custom_name",
  "match_type": "ends_with",
  "text": "Lance"
}
```
Evaluates to true when the item has a custom name and the name contains "Rare".
```json
{
  "type": "match_custom_name",
  "match_type": "contains",
  "text": "Rare"
}
```
Evaluates to true when the item has a custom name and the name contains a word followed by " Spear".
```json
{
  "type": "match_custom_name",
  "match_type": "regex",
  "text": "[a-zA-Z]+ Spear"
}
```
#### `potion`
Evaluates to true when the item contains the Night Vision potion effect.
```json
{
  "type": "potion",
  "potion": "night_vision"
}
```
Evaluates to true when the item contains the Night Vision or Slowness potion effects, using an `or` predicate.
```json
{
  "type": "or",
  "predicates": [
    {
      "type": "potion",
      "potion": "night_vision"
    },
    {
      "type": "potion",
      "potion": "slowness"
    }
  ]
}
```
#### `and`
Evaluates to true when the item contains the Night Vision potion effect **and** the number of items in the stack is at least 10.
```json
{
  "type": "and",
  "predicates": [
    {
      "type": "potion",
      "potion": "night_vision"
    },
    {
      "type": "count",
      "min": 10
    }
  ]
}
```
#### `or`
Evaluates to true when the item has full durability **or** the number of items in the stack is at least 2.
```json
{
  "type": "or",
  "predicates": [
    {
      "type": "durability",
      "min_percentage": 1
    },
    {
      "type": "count",
      "min": 2
    }
  ]
}
```
#### `not`
Evaluates to true when the item does **not** contain the Luck potion effect.
```json
{
  "type": "not",
  "predicate": {
    "type": "potion",
    "potion": "luck"
  }
}
```
</details>
