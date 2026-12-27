# Straight On

Straightens photos of buildings so you can sketch from a front-on view.

It is a single HTML file with no build step, libraries or server. Photos stay on your device.

**[Open the app](https://aethelyohn.github.io/straight-on/)**

## Run it yourself

Open `index.html` in a browser that supports WebGL 2 (any recent Chrome, Edge, Firefox or Safari).

## Use it

1. **Open a photo.** Choose, drop or paste one. It is straightened automatically.
2. **Fine-tune it** in the **Perspective** tab:
   - **Vertical**, **Horizontal** and **Tilt** each have a slider and their own Auto button.
   - **Height** fixes the proportions if the building looks too tall or too squat.
   - **Draw lines** lets you drag along edges that should be upright or level, then press **Straighten**. Two of each gives a full front-on view.
3. **See the details** in the **Black & white** tab. Pick one from each row:
   - **Conversion:** Natural, Red, Green, Blue, or Separate, which keeps different colours apart as greys.
   - **Emphasis:** Photo, Details (carving and joints), Tones (2 to 6 flat values) or Lines (edges only).
4. **Save JPEG** saves the whole picture as shown, without the grid. **Print** opens the print dialog with the same picture, fitted to one page.

| View | How |
| --- | --- |
| Zoom | Scroll, pinch, or press `+` and `-` |
| Fit to screen | Press `0`, or double-click when zoomed in |
| Move around | Drag (hold `Space` while drawing lines) |
| Compare | Hold the **Compare** button |
| Rotate | **Rotate 90°** turns the picture clockwise |

## Good to know

- Parts that stick out, such as cornices, still show their underside, because the photo was taken from below.
- Photos are reduced to 4096 px on the long side.
- Chrome and Firefox can't open HEIC photos. Use Safari, or convert to JPEG first.

## Version

The version is shown at the bottom of the app. To change it, edit `VERSION` in `index.html`.
