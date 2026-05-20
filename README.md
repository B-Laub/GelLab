# GelLab — Online Gel Image Analysis Tool

A browser-based gel image analysis tool inspired by Bio-Rad Image Lab. No installation, no server, no dependencies — open `index.html` and start analyzing.

![GelLab screenshot](test-gel.png)

## Features

- **Lane detection** — automatic or manual lane placement with adjustable width and frame
- **Band detection** — auto-detect bands by threshold, or add/adjust them manually
- **Lane profiles** — intensity profile plots per lane with rolling-ball background subtraction
- **MW / Size calibration** — built-in ladders for protein (Precision Plus, PageRuler, SeeBlue, Broad Range) and DNA (1 kb NEB, 100 bp NEB, 1 kb Plus, Lambda HindIII); custom ladder support
- **Standard curve** — log-linear regression from ladder bands with R² display
- **Normalization** — total lane protein, housekeeping band, or reference lane
- **Analysis table** — band volumes, Rf values, MW estimates, and normalized quantities per lane
- **Image adjustments** — brightness, contrast, and gamma sliders
- **Export** — CSV export of the full analysis table
- **Save / Load** — save and reload projects as JSON files
- **Undo / Redo** — full history stack

## Usage

1. Open `index.html` in any modern browser (Chrome, Firefox, Edge).
2. Drag & drop or click **Open** to load a gel image (PNG, JPG, TIFF).
3. Click **Lanes & Bands** → use **Automatic** or **Manual** lane detection.
4. Detect or place bands in each lane.
5. Assign a ladder type and run **Calibrate MW** to get molecular weight estimates.
6. Export results as CSV or save the project for later.

## Tech

Pure HTML + CSS + JavaScript — single file, zero dependencies, fully client-side.

## License

MIT
