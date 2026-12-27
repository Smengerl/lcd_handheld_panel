# Wireless Smart Home Panel

## Exporting the print files

`print/stl`, `print/png` and `print/zsb` are generated from the Fusion design `Guition_Gehäuse` with the
[AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this repository. Never edit them by hand.
**Whenever something changes in Fusion that shows in a part or a picture, export again.**

With `Guition_Gehäuse` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc "Guition_Gehäuse" export --out print \
    --width 800 --height 600 --visual shaded_edges --no-render
```

Expected result: `lower_part`, `middle_part`, `upper_part` (STL and picture) and `print/zsb/full.png`.

### Settings in the Fusion design

- The three parts have a print bed face.
- **Still open** (not saved in the design yet): exclude `_guition_lcd` from print, otherwise it is exported as a fourth
  part (`fusion_export.py --doc "Guition_Gehäuse" exclude _guition_lcd --save`), and show the four screws so that
  `full.png` contains them. Remove this item once done.

### After the export

- Look at the pictures, then check `git diff --stat`.
- Compare the screws and parts in `README.md` with `fusion_export.py --doc "Guition_Gehäuse" bom`.
- If an STL changed, slice it again and update weight and print time in `README.md`.
