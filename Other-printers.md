# Other printers

The tool suits any printer whose boot animation is **a series of images**. The default settings match the Ender-3 V3 SE, but everything can be changed.

## How to

1. Back up your printer's original screen firmware.
2. Extract the boot animation images with the tool suited to that screen.
3. Note **the number of images, their size and their naming**.
4. If the files are named like `1234_200x89.png`, use **Analyze a folder**: everything is picked up automatically.
5. Otherwise, set them by hand in the **Export** tab: size, first image number and **file name pattern**; then the **number of frames** in the **Animation** tab.
6. Generate the images, put them back and flash the screen.

## File name pattern examples

| Original naming | Pattern to enter |
| --- | --- |
| `2386_200x89.png` | `{id}_{w}x{h}.png` |
| `boot_01.png`, `boot_02.png`… | `boot_{n:02d}.png` |
| `frame0.png`, `frame1.png`… | `frame{i}.png` |

> ⚠ The golden rule still applies: **same number of images, same size, same names** as the original.

Succeeded on another printer? Share the pattern and settings in an [issue](https://github.com/naedioba/Boot_Logo_Generator_3D_Printer/issues) to extend this page.
