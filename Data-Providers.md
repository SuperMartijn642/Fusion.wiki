# Data Providers
Data providers allow generating resources usually present in resource packs and data packs through code. Fusion provides two data providers; `FusionModelProvider` which allows generation of model files, and `FusionTextureMetadataProvider` which allows generation of texture metadata. See the [Data Provider Usage](#Data-Provider-Usage) section for how to registrator and run data providers on Forge and Fabric.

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
Inside the `FusionModelProvider#generate` method, `FusionModelProvider#addModel` can be used to add models which should be generated. `FusionModelProvider#addModel` takes a `ResourceLocation` and a `ModelInstance`.
The `ResourceLocation` argument defines where the model file should be placed, for example, `new ResourceLocation("mymod", "block/oak_tiles")` corresponds to `assets/mymod/models/block/oak_tiles.json`.  
The `ModelInstance` argument is a combination of model type and model data, and an instance can be created through `ModelInstance#of`.

Fusion provides builders for the model data for its default model types. For the `VANILLA` model type, that is the `VanillaModelDataBuilder` class, and for the `CONNECTING` model type, that is the `ConnectingModelDataBuilder` class.  
Here is an example for a `CONNECTING` model with the code on the left and the output on the right:
<table><tr><td>

```java
class MyModsModelProvider extends FusionModelProvider {
   ...
   @Override
   protected void generate() {
      var modelData = ConnectingModelDataBuilder.builder()
            .parent(new ResourceLocation("minecraft", "block/cube_all"))
            .texture("all", new ResourceLocation("mymod", "block/oak_tiles"))
            .connection(DefaultConnectionPredicates.isSameBlock())
            .build();
      var modelInstance = ModelInstance.of(DefaultModelTypes.CONNECTING, modelData);
      this.addModel(new ResourceLocation("mymod", "block/oak_tiles"), modelInstance);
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
  "connections": [
    {
      "type": "fusion:is_same_block"
    }
  ]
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
Inside the `FusionTextureMetadataProvider#generate` method, `FusionTextureMetadataProvider#addTextureMetadata` can be used to add texture metadata to be generated. `FusionTextureMetadataProvider#addTextureMetadata` takes a `ResourceLocation`, a `TextureType`, and texture data.
The `ResourceLocation` argument defines where the texture metadata file should be placed, for example, `new ResourceLocation("mymod", "block/flowing_magma")` corresponds to `assets/mymod/textures/block/flowing_magma.png.mcmeta`.  
The `TextureType` and texture data arguments define the contents of the metadata file.

Fusion provides builders for the texture data for its default texture types. For the `SCROLLING` texture type, that is the `ScrollingTextureData.Builder` class, and for the `CONNECTING` texture type, that is the `ConnectingTextureLayout` class.  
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
         new ResourceLocation("mymod","block/flowing_magma"),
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

## Data Provider Usage
Data providers must be registered in your mod's code and then run using a special run configuration. For Forge, you can find how to use data providers in the [Forge Documention](https://docs.minecraftforge.net/en/1.19.x/datagen/#data-providers). For Fabric, you can find how to use data providers on the [Fabric Wiki](https://fabricmc.net/wiki/tutorial:datagen_setup).