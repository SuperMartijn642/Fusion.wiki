# Data Providers
Data providers allow generating resources usually present in resource packs and data packs through code. Fusion provides four data providers; `FusionModelProvider` which allows generation of model files, `FusionTextureMetadataProvider` which allows generation of texture metadata, and `FusionBlockModelModifierProvider` and `FusionItemModelModifierProvider` which allow generation of block and item model modifiers. The examples below use `Identifier`, which is the name for Minecraft 1.21.11 and newer. Older versions of Minecraft use `ResourceLocation` instead. See the [Data Provider Usage](#Data-Provider-Usage) section for how to register and run data providers on Forge and Fabric.

## Fusion Model Provider
The `FusionModelProvider` allows generating model JSON files for any Fusion `ModelType`. In order to use `FusionModelProvider`, one must extend the class and override `FusionModelProvider#generate`:
```java
class MyModsModelProvider extends FusionModelProvider {
   ...
   @Override
   protected void generate() {
      // Your model configuration
   }
}
```
Inside the `FusionModelProvider#generate` method, `FusionModelProvider#addModel` can be used to add models which should be generated. `FusionModelProvider#addModel` takes an `Identifier` and a `ModelInstance`.
The `Identifier` argument defines where the model file should be placed, for example, `Identifier.fromNamespaceAndPath("mymod", "block/oak_tiles")` corresponds to `assets/mymod/models/block/oak_tiles.json`.  
The `ModelInstance` argument is a combination of model type and model data, and an instance can be created through `ModelInstance#of`.

Fusion provides builders for the model data for its default model types. For the `CUBOID` model type, that is the `CuboidModelDataBuilder` class, for the `BASE` model type, that is `BaseModelData.builder()`, for the `CONNECTING` model type, that is `ConnectingModelData.builder()`, and for the `COMPOSITE` model type, that is `CompositeModelData.builder()`.  
Here is an example for a `CONNECTING` model with the code on the left and the output on the right:
<table><tr><td>

```java
class MyModsModelProvider extends FusionModelProvider {
   ...
   @Override
   protected void generate() {
      var modelData = ConnectingModelData.builder()
            .parent(Identifier.fromNamespaceAndPath("minecraft", "block/cube_all"))
            .material("all", Identifier.fromNamespaceAndPath("mymod", "block/oak_tiles"))
            .defaultConnections(DefaultConnectionPredicates.isSameBlock())
            .build();
      var modelInstance = ModelInstance.of(DefaultModelTypes.CONNECTING, modelData);
      this.addModel(Identifier.fromNamespaceAndPath("mymod", "block/oak_tiles"), modelInstance);
   }
}
```
</td><td>

`assets/mymod/models/block/oak_tiles.json:`
```json
{
  "loader": "fusion:model",
  "type": "fusion:connecting",
  "parent": "minecraft:block/cube_all",
  "textures": {
    "all": "mymod:block/oak_tiles"
  },
  "connections": {
    "type": "fusion:is_same_block"
  }
}
```
</td></tr></table>

## Fusion Texture Metadata Provider
The `FusionTextureMetadataProvider` allows generating texture metadata JSON files for any Fusion `TextureType`. In order to use `FusionTextureMetadataProvider`, one must extend the class and override `FusionTextureMetadataProvider#generate`:
```java
class MyModsTextureMetadataProvider extends FusionTextureMetadataProvider {
   ...
   @Override
   protected void generate() {
      // Your texture configuration
   }
}
```
Inside the `FusionTextureMetadataProvider#generate` method, `FusionTextureMetadataProvider#addTextureMetadata` can be used to add texture metadata to be generated. `FusionTextureMetadataProvider#addTextureMetadata` takes an `Identifier`, a `TextureType`, and texture data.
The `Identifier` argument defines where the texture metadata file should be placed, for example, `Identifier.fromNamespaceAndPath("mymod", "block/flowing_magma")` corresponds to `assets/mymod/textures/block/flowing_magma.png.mcmeta`.  
The `TextureType` and texture data arguments define the contents of the metadata file.

Fusion provides builders for the texture data for its default texture types. For the `BASE` texture type, that is `BaseTextureData.builder()`, for the `CONNECTING` texture type, that is `ConnectingTextureData.builder()`, for the `RANDOM` texture type, that is `RandomTextureData.builder()`, for the `CONTINUOUS` texture type, that is `ContinuousTextureData.builder()`, and for the `SCROLLING` texture type, that is `ScrollingTextureData.builder()`.  
Here is an example for `SCROLLING` texture metadata with the code on the left and the output on the right:
<table><tr><td>

```java
class MyModsTextureMetadataProvider extends FusionTextureMetadataProvider {
   ...
   @Override
   protected void generate() {
      var textureData = ScrollingTextureData.builder()
            .startPosition(ScrollingTextureData.Position.TOP_LEFT)
            .endPosition(ScrollingTextureData.Position.TOP_RIGHT)
            .frameSize(8, 8)
            .loopType(ScrollingTextureData.LoopType.REVERSE)
            .build();
      this.addTextureMetadata(
         Identifier.fromNamespaceAndPath("mymod", "block/flowing_magma"),
         DefaultTextureTypes.SCROLLING,
         textureData
      );
   }
}
```
</td><td>

`assets/mymod/textures/block/flowing_magma.png.mcmeta:`
```json
{
   "fusion": {
      "type": "scrolling",
      "from": "top_left",
      "to": "top_right",
      "frame_width": 8,
      "frame_height": 8,
      "loop_type": "reverse"
   }
}
```
</td></tr></table>

## Fusion Block and Item Model Modifier Providers
The `FusionBlockModelModifierProvider` and `FusionItemModelModifierProvider` allow generating [block model modifiers](Block-Model-Modifiers) and [item model modifiers](Item-Model-Modifiers). Both are used by extending the class and overriding `generate`, in the same way as the providers above.  
Inside `generate`, `modifier` takes an `Identifier` which defines where the modifier file should be placed, and returns a builder. For example, `Identifier.fromNamespaceAndPath("mymod", "three_sticks")` corresponds to `assets/mymod/fusion/model_modifiers/items/three_sticks.json` for an item model modifier, and to `assets/mymod/fusion/model_modifiers/blocks/three_sticks.json` for a block model modifier.  
The builder has methods for the properties of a modifier: `target`, `ignoreMissingTargets`, `priority`, `defaultModelOverride`, `appendModel`, and `appendModelSeries`. The block model modifier builder also has `paneCullingFix`. A model entry is created through `ModelEntry.of`, and `ModelEntry#conditions` can be used to add predicates from `DefaultItemModelPredicates` or `DefaultBlockStateModelPredicates`.  
Here is an example for an item model modifier with the code on the left and the output on the right:
<table><tr><td>

```java
class MyModsItemModelModifierProvider extends FusionItemModelModifierProvider {
   ...
   @Override
   protected void generate() {
      this.modifier(Identifier.fromNamespaceAndPath("mymod", "three_sticks"))
            .target(Items.STICK)
            .defaultModelOverride(
               ModelEntry.of(Identifier.fromNamespaceAndPath("mymod", "item/three_sticks"))
                     .conditions(DefaultItemModelPredicates.count(3, 64))
            );
   }
}
```
</td><td>

`assets/mymod/fusion/model_modifiers/items/three_sticks.json:`
```json
{
  "default_model_overrides": {
    "conditions": {
      "type": "fusion:count",
      "max": 64,
      "min": 3
    },
    "model": "mymod:item/three_sticks"
  },
  "targets": [
    "minecraft:stick"
  ]
}
```
</td></tr></table>

Here is an example for a block model modifier:
<table><tr><td>

```java
class MyModsBlockModelModifierProvider extends FusionBlockModelModifierProvider {
   ...
   @Override
   protected void generate() {
      this.modifier(Identifier.fromNamespaceAndPath("mymod", "diamond_ore_overlay"))
            .target(Blocks.DIAMOND_ORE)
            .appendModel(ModelEntry.of(Identifier.fromNamespaceAndPath("mymod", "block/diamond_ore_overlay")));
   }
}
```
</td><td>

`assets/mymod/fusion/model_modifiers/blocks/diamond_ore_overlay.json:`
```json
{
  "append_models": [
    "mymod:block/diamond_ore_overlay"
  ],
  "targets": [
    "minecraft:diamond_ore"
  ]
}
```
</td></tr></table>

## Data Provider Usage
Data providers must be registered in your mod's code and then run using a special run configuration. For Forge, you can find how to use data providers in the [Forge Documentation](https://docs.minecraftforge.net/en/latest/datagen/). For NeoForge, you can find how to use data providers in the [NeoForged documentation](https://docs.neoforged.net/docs/resources/#data-generation). For Fabric, you can find how to use data providers on the [Fabric Wiki](https://fabricmc.net/wiki/tutorial:datagen_setup).