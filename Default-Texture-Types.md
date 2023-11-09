# Texture types
Fusion adds two new texture types: scrolling textures and connecting textures. Each will be explained in the respective section below, as well as how to use Fusion's texture types.

## How to use
Similar to vanilla's animated textures, Fusion uses the `.mcmeta` file to specify texture types and their configuration.
For example, if we have a texture file `flowing_magma.png`, simply create a `flowing_magma.png.mcmeta`. Inside the `.mcmeta` file, simple create a new section under the 'fusion' key. The texture type and additional data can then be specified in the section.
```yaml
{
   "fusion": {
      "type": "<texture type>",
      <configuration>
   }
}
```


## Scrolling textures
Scrolling textures are a type of animated texture similar to vanilla's animated textures. However, instead of specifying each frame individually, the frame 'scrolls' over the texture.  
The scrolling texture type uses the identifier `scrolling` and has the following options:
| key | values | default | description |
| :-: | :----: | :-----: | ----------- |
| `from` | `top_left`, `top_right`, `bottom_left`, `bottom_right` | `top_left` | Where the frame starts |
| `to` | `top_left`, `top_right`, `bottom_left`, `bottom_right` | `bottom_left` | Where the frame ends |
| `frame_width` | integer, >0 | `16` | Width of the frame |
| `frame_height` | integer, >0 | `16` | Height of the frame |
| `frame_time` | interger, >0 | `10` | Duration each frame is displayed for in ticks, 1 second = 20 ticks |
| `loop_type` | `reset`, `reverse` | `reset` | Loop type, 'reset' restarts from the start position, 'reverse' displays the frames in reverse order |
| `loop_pause` | integer, >=0 | `0` | Pause duration between loops in ticks, 1 second = 20 ticks |

Here is an example of the scrolling texture type used to create a conveyor belt:
<table><tr><td>

```json
{
   "fusion": {
      "type": "scrolling",
      "from": "top_left",
      "to": "bottom_left",
      "frame_time": 10,
      "frame_width": 16,
      "frame_height": 16,
      "loop_type": "reset",
      "loop_pause": 0
   }
}
```
</td><td>
<img width='300' src='https://imgur.com/CUJoRk7.png' alt='Connected model example'>
</td></tr></table>

## Connecting textures
Connecting texture are textures with a special layout which allows them to connect to other blocks when combined with the connecting model type. Fusion offers 5 connected texture layouts: simple, full, compact, horizontal, vertical. Templates for all the layout can be found in [this Imgur post](https://imgur.com/a/X86666B).

### Simple layout
The simple layout allows textures to connect to their four direct neighbors. This is ideal for more organic texture which don't have a clear border.
<table><tr><td>

```json
{
   "fusion": {
      "type": "connecting",
      "layout": "simple"
   }
}
```
</td><td>
<img width='500' src='https://imgur.com/avP2A0U.png' alt='Simple connected texture example'>
</td></tr></table>

### Full layout
The full layout allows textures to connect to all eight neighboring blocks, so also diagonally. It is the most extensive layout and thus also allows the most control over connections. Most of the other layouts can also be achieved using the full layout, however it is advisable to use a simpler layout if possible to avoid duplicate tiles.
<table><tr><td>

```json
{
   "fusion": {
      "type": "connecting",
      "layout": "full"
   }
}
```
</td><td>
<img width='500' src='https://imgur.com/MJtt91t.png' alt='Full connected texture example'>
</td></tr></table>

### Compact layout
The compact layout consists of only 5 tiles and is intended to give a seemingly complex connection pattern with little effort. It contains an end tile, a center tile, a vertical section, a horizontal section and a cross section.
<table><tr><td>

```json
{
   "fusion": {
      "type": "connecting",
      "layout": "compact"
   }
}
```
</td><td>
<img width='500' src='https://imgur.com/gJjaObx.png' alt='Compact connected texture example'>
</td></tr></table>

### Horizontal layout
The horizontal layout allows textures to connect just horizontally.
<table><tr><td>

```json
{
   "fusion": {
      "type": "connecting",
      "layout": "horizontal"
   }
}
```
</td><td>
<img width='500' src='https://imgur.com/3F7ab43.png' alt='Horizontal connected texture example'>
</td></tr></table>

### Vertical layout
The vertical layout allows textures to connect just vertically.
<table><tr><td>

```json
{
   "fusion": {
      "type": "connecting",
      "layout": "vertical"
   }
}
```
</td><td>
<img width='200' src='https://imgur.com/K5XwOZs.png' alt='Vertical connected texture example'>
</td></tr></table>

### Render type overwrites
In order to allow for block overlays, connecting textures can specify a render type to be used. The render type can allow the use of transparent textures on otherwise opaque blocks. The render type is specified through the `render_type` key and can have the following values:
| render type | description |
| :---------: | ----------- |
| `opaque` | Pixels in the texture will be rendered fully opaque |
| `cutout` | Every pixel in the texture will be either fully transparent or fully opaque |
| `translucent` | Pixels will be rendered with the transparency in the texture |

Here's an example for a connecting texture which uses the `translucent` render type:
```json
{
   "fusion": {
      "type": "connecting",
      "render_type": "translucent"
   }
}
```