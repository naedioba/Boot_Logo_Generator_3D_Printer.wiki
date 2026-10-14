# Settings

Sizes are in pixels of the final image.

## Text tab

| Setting | Default | Effect |
| --- | --- | --- |
| Text | CREALITY | Main text |
| Font | Arial Black (Windows) | Installed fonts, or a .ttf / .otf file via **•••** |
| Size | 0 (auto) | 0 = the text fills the maximum width |
| Letter spacing | 0 | Negative = tighter letters |
| Vertical offset | 0 | Moves the whole text block up (negative) or down (positive) |
| Max width (auto) | 88 % | Width taken by the text with automatic size |
| Final text color | #F6F6FF | Color on the last frame |
| Outline color | #9AA6D0 | Stroke color (outline style) |
| Fill start color | #5A658B | Color at the start of the fade |

## Line 2 tab

<img src="https://raw.githubusercontent.com/naedioba/Boot_Logo_Generator_3D_Printer/main/docs/deux_lignes.png" width="400" alt="2 lines">

| Setting | Default | Effect |
| --- | --- | --- |
| Add a second line | Unticked | Shows a second text below the first |
| Text | ENDER-3 V3 SE | Second line text |
| Font | Same as line 1 | Or any other font |
| Size | 0 (auto) | 0 = 45 % of line 1 |
| Letter spacing | 1 | As for line 1 |
| Gap between lines | 4 | Vertical space between the lines |
| Final color of line 2 | #8FD3E8 | Separate color for line 2 |

With automatic size, both lines are sized and centered together.

## Animation tab

| Setting | Default | Effect |
| --- | --- | --- |
| Style | Outline drawn then filled | See [Animation styles](Animation-styles) |
| Number of frames | 39 | Must match the original |
| Still frames at the end | 0 | Keeps the final logo on screen longer |
| Stroke variant (seed) | 7 | Changes the outline drawing order |

## Background tab

![Backgrounds](https://raw.githubusercontent.com/naedioba/Boot_Logo_Generator_3D_Printer/main/docs/fonds.png)

*Left to right: dot field, solid color, gradient, image (original background).*

| Type | Settings used |
| --- | --- |
| Wavy dot field | Color 1 = background, color 2 = dots |
| Solid color | Color 1 |
| Vertical gradient | Color 1 at the top, color 2 at the bottom |
| Image | File chosen via **•••**, cropped to the image size |

## Export tab

| Setting | Default | Effect |
| --- | --- | --- |
| Size (W × H) | 200 × 89 | Size of the generated images |
| First image number | 2386 | Then +1 for each image |
| File name pattern | `{id}_{w}x{h}.png` | `{id}` number, `{w}` width, `{h}` height, `{i}` index (0…), `{n}` rank (1…) |
| Simulate 16-bit colors (RGB565) | Ticked | Shows the colors the screen can actually display |
