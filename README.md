# Shoko 証拠

**Spray-drone mission planning for agricultural field research.**

Shoko (証拠, Japanese for *evidence*) turns a trial design into GIS-ready flight plans for replicated small-plot trials, on-farm strip trials, and variable-swath bioassay missions. You start from a field boundary and end with files ready to load into the drone. It was developed at NC State University's College of Agriculture and Life Sciences.

▶ **Use it now:** <https://packprecision.nyc3.digitaloceanspaces.com/shoko.html>
📖 **User manual:** linked from the app's *About* section and from every AI prompt it generates. A copy is in this repo.

---

## Why Shoko?

**A drone can't fly to a flag. It needs coordinates.**

Plots marked with flags on the ground work for tractors and people, but they don't translate well to a spray drone. A GIS plan works for the drone, the scouts, and the combine. One set of digital plot boundaries can be used to apply, scout, sample, and harvest the trial all season, and the plot and treatment numbers stay with it from start to finish.

Shoko came out of a simple question from Dr. Miguel Castillo (NC State) about drawing GIS trial boundaries: *"Is there not a simple way to do this?"* Shoko is the answer. It runs in a web browser, and you don't need an account.

---

## What it does

| | |
|---|---|
| **Replicated Field Trials** | Builds a grid of plots from the treatment count, number of reps, plot size, and alley widths. Plots are auto-numbered (101, 102 … 201 …), and you can randomize them as RCBD or CRD, with an option to keep Rep 1 sequential for a GPS/nozzle check pass. Acreage per treatment is summarized live. |
| **Strip Trials** | Full-length side-by-side strips at production scale. They are built with the replicated tool (*N* treatments × 1 rep), and you set the strip order by hand, e.g. Check–Trt–Check. |
| **Variable Swath Missions** | Flies a radial fan of passes so swath width, and therefore GPA, changes continuously across one zone. A single flight gives you a rate/width gradient to use as a bioassay. Includes mirror (hourglass/lens) patterns, a minimum pass length, a GPA range readout, and a clickable swath-width profile. |
| **Imagery** | Connects to a **WebODM** server and uses a drone orthomosaic as the base map. If no orthomosaic is loaded, it falls back to Esri, Google, Bing, or OpenStreetMap imagery. |
| **Editing** | Drag, rotate, and resize single plots or groups of selected plots. Edit plot IDs and treatments in the table. Includes a measuring tool for distance, bearing, angle, and area, with copy/CSV export. |
| **FAA buffer zones** | Optional 500 ft / 100 ft buffer rings around your plots. They help with planning large-UAS (55 lb+) operations under a §44807 COA. |
| **Exports** | Plots and borders as KML, GeoJSON, or zipped Shapefile; the trial boundary as KML (to use as a soil/weather/imagery ROI or as a mapping-drone boundary); variable-swath waypoints as KML points in flight order; a printable PDF field sheet with a QR code; and the orthomosaic's ZXY tile URL. Includes upload instructions for DJI, XAG, and EA Vision. |
| **Sharing** | A short **Share Link** with a QR code that reopens the exact trial: every input, plot, and note. An **Offline Link** packs everything into the URL so it opens with no signal. There is no login and no file to email. |
| **AI Prompt Generator** | Writes a prompt pre-filled with your trial's details for Claude, ChatGPT, or another assistant. Tasks include spray-volume math, a review of the statistical design, USDA Web Soil Survey lookups, spray-window weather, and outreach to Extension agents, pilots, and manufacturers. |
| **Guided tour** | A 🧭 Tour walks first-time users through the panel step by step and can be replayed at any time. |

### Field-tested tips

- **Check the buffer before you fly.** Keep 100 ft from roads and keep uninvolved people 500 ft back. If a road is only 60 ft away, shifting the trial 40 ft can fix it before you get to the field.
- **Leave run-up space.** The drone should reach full speed *before* it enters a plot. In one trial it took about 8 seconds and 200 ft to reach 32 mph. Sample the steady part of the plot, not the areas where the drone speeds up or turns. Prime and clean out the sprayer away from the plots.
- **Keep the rate change within 10%.** At the same speed and flow, a wider swath means a lower rate. A 22–26 ft swath test around a 24 ft target swings about +9% to −8%, which is fine at one fixed rate. Going to 20–28 ft swings +20% / −14%, so use variable rate or split it across trial sites.
- **Use the same GPS correction for mapping and spraying.** For example, use NC CORS (NAD 83) on both drones. If the corrections are mixed (NAD 83 vs. WGS 84), the plots can be off by about 3–4 ft.
- **One swath fan is not replicated.** Use a Variable Swath test to find a promising width, then confirm it with a replicated trial.

### In use

The **Currituck County corn trial (2026)** was laid out in Shoko. It compared fungicide applied by two spray drones (EAVision J150 and DJI Agras T25) with an airplane application and an untreated check: 7 treatments, 3 reps, and 2 tank mixes. The same plot boundaries were used to spray, scout, and harvest the trial.

> **Scope:** Shoko designs plot geometry and flight paths. It does **not** set flight parameters such as speed, GPA, height, or swath width (except in Variable Swath). The pilot sets those on the drone controller.

---

## Repository contents

| File | Purpose |
|---|---|
| `shoko.html` | The app. It is a single self-contained HTML file. |
| `manual.html` / `shoko-manual.pdf` | The full user manual, as a web page and as a PDF. |
| `LICENSE` | GNU GPL v3. |

---

## Running it

Shoko is a static, client-side web page. It has **no build step and no backend**.

- **Hosted:** open the link above.
- **Locally:** download `shoko.html` and open it in a modern browser (Chrome, Edge, Firefox, Safari). Short Share Links only work from a hosted copy. Offline Links and every other feature work from a local file.
- **Self-hosting:** put `shoko.html` and `manual.html` together in one folder on any static host.

An internet connection is needed for basemap tiles, WebODM imagery, and the libraries below, which load from public CDNs:

[Leaflet](https://leafletjs.com/) 1.9.4 · Leaflet.draw 1.0.4 · [Turf.js](https://turfjs.org/) 6 · jsPDF 2.5.1 + AutoTable 3.8.2 · JSZip 3.10.1 · fflate 0.8.3 · shp-write 0.3.2 · LZ-String 1.5.0 · QRCode.js 1.0.0

**Privacy:** there are no analytics and no usage tracking. Trial data stays in your browser unless you share a link or export a file. Your WebODM credentials go only to the WebODM server you pick and are never saved.

---

## Contributing

Suggestions from researchers, Extension agents, pilots, and developers are welcome.

- **Bugs and feature ideas:** open an [Issue](../../issues). Tell us what you were trying to do, your browser, and, if you can, a share link that reproduces the problem. Remove anything sensitive from the link first.
- **Code changes:** fork the repo, make your change in `shoko.html`, and open a pull request. Please test the modes your change touches (Replicated, Strip, Variable Swath) and at least one export.
- **Docs:** fixes and clearer wording in the manual are just as valuable.

You can also use the AI Prompt Generator's *"Draft feedback for this tool's developer"* task inside the app.

---

## Citing Shoko

If Shoko supported your research, please cite it:

> Nagy, S. (2026). *Shoko (PackPrecision suite)* [Computer software]. North Carolina State University. https://packprecision.nyc3.digitaloceanspaces.com/shoko.html

---

## Disclaimer

Shoko is a planning aid. It is not a source of legal, regulatory, or pesticide-label guidance. Always follow the product label, and confirm airspace and safety requirements with your pilot-in-command before flying.

## License

Released under the [GNU General Public License v3.0](LICENSE). The NC State name and logo, third-party libraries, and third-party data are not covered by this license.

Developed by Seth Nagy · NC State University, College of Agriculture and Life Sciences · SF Patterson Digital Ag
