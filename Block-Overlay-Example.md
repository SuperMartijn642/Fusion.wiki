This section describes how to use Fusion's connecting textures and model type to create block overlays similar to the feature found in OptiFine and Continuity.

## Block overlay for sand on gravel
Block overlays allow you to show part of a blocks' texture on another block when placed next to each other. We'll use sand and gravel as an example to have part of the sand texture as on overlay to gravel.  
Here's what the end result will look like:  
<img alt='' width='500' src='https://imgur.com/nJB3BPM.png'>

### Creating the overlay texture
The texture used for the overlay will be essentially just a regular connecting texture. You can use any of the connected texture layouts, in this example we'll use the `full` layout. Since gravel is an opaque block and we need the overlay to have transparent parts, we have to use a render type overwrite for type `cutout`.  
Here's what the texture should look like:
<table>
<tr><td>

`assets/example/textures/sand_overlay.png.mcmeta`
</td><td>

`assets/example/textures/sand_overlay.png`
</td></tr>
<tr><td>

```json
{
   "fusion": {
      "type": "connecting",
      "layout": "full",
      "render_type": "cutout"
   }
}
```
</td><td>
<img width='500' src='https://imgur.com/BfSySSz.png' alt='A sand overlay texture'>
</td></tr>
</table>

### Creating the gravel model
We'll need to create a model for the gravel block which has an extra face for the sand overlay. We can do this by copying most of the vanilla gravel model. Lastly, we also need to specify the connections for the sand overlay texture.  
Here's what the model should look like:
<table>
<tr><td>

`assets/minecraft/models/block/gravel.json`
</td></tr>
<tr><td>

```json
{
   "loader": "fusion:model",
   "type": "connecting",
   "parent": "block/block",
   "textures": {
      "particle": "#all",
      "all": "block/gravel",
      "sand_overlay": "example:sand_overlay"
   },
   "connections": {
      "sand_overlay": [
         {
            "type": "match_block",
            "block": "minecraft:sand"
         }
      ]
   },
   "elements": [
      {
         "from": [ 0, 0, 0 ],
         "to": [ 16, 16, 16 ],
         "faces": {
            "down":  { "texture": "#all", "cullface": "down" },
            "up":   { "texture": "#all", "cullface": "up" },
            "north": { "texture": "#all", "cullface": "north" },
            "south": { "texture": "#all", "cullface": "south" },
            "west":  { "texture": "#all", "cullface": "west" },
            "east":  { "texture": "#all", "cullface": "east" }
         }
      },
      {
         "from": [ 0, 0, 0 ],
         "to": [ 16, 16, 16 ],
         "faces": {
            "up":   { "texture": "#sand_overlay", "cullface": "up" }
         }
      }
   ]
}
```
</td></tr>
</table>

## End result
If you have everything setup correctly, the end result should look like this:  
<img alt='Gravel with a sand block overlay' width='600' src='https://github.com/SuperMartijn642/Fusion/blob/1e8ef54fdcf4c601e5e78308a8e311a88a030956/images/examples/block%20overlays/result.gif?raw=true'>