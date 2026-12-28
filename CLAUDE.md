# Wireless Smart Home Panel

## Where the files come from

| Files | Source |
| ----- | ------ |
| `print/stl`, `print/png`, `print/zsb`, `print/rendering` | Fusion design `Guition_Gehäuse`, [AutoExporter](#exporting-the-print-files) |
| `print/assembly.gif` | Fusion design `Guition_Gehäuse`, storyboard `Montage` in the workspace *Animation*, [video](#assembly-animation) |
| `print/fusion_export.f3z` | Fusion design `Guition_Gehäuse`, [archive](#fusion-archive) |
| `docs/hero.jpg`, `docs/examples` | drawn from the layout of the ESPHome configuration |

## Assembly animation

`print/assembly.gif` is the storyboard `Montage` of the design `Guition_Gehäuse` (14 s), published as a video and converted to GIF.
It follows the assembly steps in `README.md`: if a step changes there, change the storyboard too.

1. Open `Guition_Gehäuse`, switch to the workspace *Animation* and activate the storyboard `Montage`.
2. Switch view recording **on** (*View*), otherwise the video ignores the camera moves. While it is on, do not zoom, pan or
   orbit: each move is recorded.
3. *Publish > Publish Video*: current storyboard, 800 x 600. Save as MP4 on the computer, outside this repository.
4. Convert it from the root of this repository, with the path of the video instead of `panel.mp4`:

   ```bash
   ffmpeg -y -i panel.mp4 -vf "fps=10,split[a][b];[a]palettegen=max_colors=64:stats_mode=full[p];[b][p]paletteuse=dither=none:diff_mode=rectangle" -loop 0 print/assembly.gif
   ```

5. Close the design without saving.

## Exporting the print files

The files are generated with the [AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this
repository. Never edit them by hand. **Whenever something changes in Fusion that shows in a part or a picture, export again.**

With `Guition_Gehäuse` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc "Guition_Gehäuse" export --out print \
    --width 800 --height 600 --visual shaded_edges \
    --render-width 842 --render-height 632
```

Expected result: `lower_part`, `middle_part`, `upper_part` (STL and picture), `print/zsb/full.png` and the renderings `iso`,
`battery`, `charging`.

### Settings in the Fusion design

- The three printed parts have a print bed face and the material `PETG`. A new material also resets the colour.
- Excluded from print: `_guition_lcd`, `_Battery`, `_Magnetic ring`, `_Charging coil`.
- The bought parts are simplified. From data of similar parts: visible screen area 71.86 x 70.18 mm, battery
  503035, ring 55 x 45 x 0.55 mm. Assumed: charging coil (40 mm). None of them is measured on the linked products. The outline of the display comes from the original model.
- The charge controller is missing on purpose, and so is the content of the 16 x 20 mm pocket and of the small shaft in
  `middle_part`, until it is clear which parts are used
  ([issue 2](https://github.com/Smengerl/lcd_handheld_panel/issues/2)).
- The chamfered feet of the four pegs on `lower_part` overlap the simplified display body: check them on the real device.
- `Bohrung2` is a plain 1.8 mm core hole for ST2.2, `Bohrung1` the 2.4 mm clearance hole in `upper_part`.
- Named views (`fusion_export.py --doc "Guition_Gehäuse" views`): `iso`, `battery` (without display and upper part),
  `charging` (lower part only). For `full.png` show everything and set the isometric home view: the picture uses
  the view that is active during the export.

### After the export

- Look at the pictures, then check `git diff --stat`. A pale slanted veil over a picture is a Fusion display error:
  close the design without saving, open it again and repeat.
- An STL can differ only in how finely curves are divided (up to 0.04 mm): that is not a change.
- Compare the screws and parts in `README.md` with `fusion_export.py --doc "Guition_Gehäuse" bom` (4 x ST2.2x6.5).
- If an STL changed, slice it again and update weight and print time in `README.md`.
- The design is kept read-only (limit of 10 editable documents). If you unlock it for a change, save and lock it again.

## Fusion archive

`print/fusion_export.f3z` is the complete design `Guition_Gehäuse` including the linked screws and storyboards. Save the design first, wait until the
upload is finished, then *File > Export*, type *f3z*, on the computer. Do not switch to another design until the file is there.
