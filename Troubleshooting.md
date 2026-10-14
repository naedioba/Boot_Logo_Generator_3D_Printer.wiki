# Troubleshooting & FAQ

| Problem | Solution |
| --- | --- |
| “Windows protected your PC” | **More info → Run anyway** (unsigned exe) |
| A font is missing from the list | Choose its .ttf / .otf file with **•••** |
| The text touches the edges | Lower **Max width** or set a smaller fixed size |
| “No images named like 1234_200x89.png” | The folder has no images named that way: check the folder, or set the Export tab by hand (see [Other printers](Other-printers)) |
| The preview does not update | A field holds an invalid value (incomplete color…) |
| Animation too short or too long | Keep the original frame count; use **Still frames at the end** |
| The Manual button opens nothing | Install a PDF reader, or open the manuals from the repo's `manuels/` folder |

## FAQ

**Can I use my own background?** Yes: **Background → Image** tab, then choose the file. It is cropped automatically.

**Screen colors differ from the preview?** Keep **Simulate 16-bit colors (RGB565)** ticked: the preview then shows the colors the screen can display.

**Does the tool modify my printer?** No. It only produces images; you put them back into the screen firmware yourself.

**How do I report a bug?** Open an [issue](https://github.com/naedioba/Boot_Logo_Generator_3D_Printer/issues) with the printer, the version and a screenshot.
