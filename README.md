# GPR Viewer (web)

A browser version of the GPR Analyze viewer: open GSSI `.DZT` / `.DZX` scans, adjust the display, pick rebar, export the picks.

## Files

The version in use is the staff portal's, in `gpr_viewer portal/`. There is no build step.

| File here | Name on the portal | What it is |
|---|---|---|
| `gpr_viewer portal/gpr_viewer.php` | `tools/gpr/gpr_viewer.php` | the page |
| `gpr_viewer portal/gpr_picks.js` | `tools/gpr/gpr-viewer.js` | the viewer: DZT/DZX reader, radargram, picking, map, 3D, projects |
| `gpr_viewer portal/gpr_picks.css` | `tools/gpr/gpr-viewer.css` | styles, all scoped under `.gprv` |
| `gpr_viewer portal/gpr_picks.php` | `api/gpr_picks.php` | saves and opens projects (MySQL) |
| `index.html` | – | a plain page that loads the same script with no portal, for trying things locally or on GitHub Pages |

Tests are in `../webtest/` (see its README).

## How it works

Scans are read in the browser from the user's own disk. Scan files are never uploaded, so there is no upload limit and no client scan data on the server.

On the portal, work is kept in **projects**: picks, dielectric, scan positions and the display settings are saved to the database under a project number and opened again from there. On the plain page there are no projects and everything below is kept in the browser only.

**How a scan is recognised.** Saved picks are matched to a file by its name, its size and a fingerprint of its contents (a hash of its first and last traces; the header is left out, so editing a header in other software does not break the match). Name and size alone are not enough: GSSI starts again at `File____001` in every project folder, and scans of the same length are the same size. The fingerprint is exact: it is taken from the recorded samples (the first traces, the last, and six places in between), so two stretches of wall that only look alike never match. Work saved before fingerprints were added (under name and size only) is not moved. The first file it is given to claims it: from then on the saved record carries that file's fingerprint at the end of its name (`File____001 |3aa8f0d8…`), so a different file of the same name and size cannot be taken for it. It is given to a file only when that file is the one open scan of that name and size; if two fit, it stays listed on its own and the page says so.

**One open scan per name.** A name that turns up twice nearly always means a scan from another project or folder was opened by mistake. When a different scan is opened under a name already in the list (or a folder holds two), the page shows both radargrams side by side, with their folders, sizes, dates and picks, and asks which to keep. The other is only taken off the list: no file is touched and its picks stay saved. When several names are affected at once, one tick applies the same choice to all of them. A saved scan whose file is not open can still share a name with an open one; there is nothing to compare, so both stay listed and the page says so.

**Open folder…** opens the scans directly in the chosen folder and ignores its subfolders (RADAN's `Proc` folder of processed copies, for example), as the desktop app does. It replaces the scan list instead of adding to it, so two jobs are never listed, or saved, together (`openFolder()` in the script):

- With no project open, the folder's scans take the place of the list.
- With a project open, its saved scans stay listed when the folder holds at least one of them (or the project has nothing saved yet). Scans left from an earlier folder with no picks or position are dropped, and the scan that was showing is shown again.
- With a project open and a folder that holds none of its saved scans, the folder is taken as another job and the page asks what to do. **OK** saves the open project in full, closes it only if every save reached the portal, and then opens the folder with no project, so nothing can be saved under the wrong number. If the portal cannot be reached, the project stays open and the folder is not opened. **Cancel** leaves everything as it is.

**Open scans…** and dropping files add to the list; that is the way to add scans from a second folder to the same project.

When a project is opened while scans are already listed, picks made on them with no project open are carried into the project. If the project already has saved picks or a position for one of those scans, the page asks which to keep instead of replacing the saved ones.

Without a project, picks and the per-scan dielectric are saved in the browser's `localStorage`, keyed by file name and file size. They survive a reload on the same browser and computer, but they do not follow the user to another device, and clearing site data removes them. The export buttons are the durable copy:

- **Export picks (CSV)** – every pick on every listed scan: distance, depth, two-way time, dielectric.
- **Export scan (JSON)** – the current scan's picks in the desktop app's `plugins/analyze/picks/<name>.json` layout.

## Analysis panel

The **Analysis** checkbox shows a panel under the scan, lined up with it trace for trace. It works on a depth band, drawn as two dashed lines on the scan that can be dragged.

- **Band energy** – strength of the reflections inside the band along the scan, in dB relative to the scan's median. Bars and other reflectors stand out as peaks; weak or attenuated stretches sit low.
- **Spectral centroid** – the centre frequency of the band's signal along the scan, in GHz. A drop means the high frequencies are being lost.
- **Spectrum** (side panel) – the frequency content of the band at the cursor or at the selected pick, with its centroid, peak and bandwidth.

"Average ±" sets how far along the scan each reading is averaged. The processing is the desktop app's (trace DC removal, running-median background removal, Hilbert envelope) and gives the same numbers. Scans over about 3 million samples are analysed on every second or third trace.

The calculation runs in the background (the page starts its own script a second time as a worker), so choosing a scan shows its picture at once and the panel fills in a moment later; moving on to another scan drops the unfinished one. Where a background worker cannot be started, as when `index.html` is opened straight from disk, it runs on the page as before and long scans pause the page for a second or two.

## Auto-detect

**Auto-detect** (on the scan toolbar, with the Analysis panel on) finds the bars in the orange depth band from the band-energy curve. A bar under the antenna shows on that curve as one smooth hump a few inches wide.

Pressing it shows a preview and adds nothing: a hollow marker for each bar, on the scan and on the curve, and a count such as "33 found · 1 flagged pick. Placement okay?". The preview follows the band edges, "Average ±" and the gate as they are moved. The **Add N picks** button says how many it will add, and adds them as ordinary picks in one step that a single Undo takes back; **Cancel** leaves the scan as it was. Picks already on the scan are kept, and no bar is added on top of one.

- **Found** – a smooth, single hump at or above the gate, about as wide as the others on the scan. Jagged or narrow peaks are left out.
- **Flagged** – a weaker hump where the usual spacing between the found bars says a bar should be, or a curve still high at the very start or end of the scan (a bar cut off there). These show as dashed orange markers and are settled in the preview: click one to approve it (it turns solid; click again to take that back), or tick **Approve all**. A flagged pick that has not been approved is left out when the picks are added, and the status line says how many were.
- **Right-click** any marker, found or flagged, to leave that one out. It stays out until the preview is cancelled or the picks are added.
- Both kinds of click work on the markers on the scan and on the ones on the curve. A marker that sits on a band line or on the gate line still takes a click; pressing and dragging there moves the line as usual.
- An approval or a left-out bar belongs to that reflection. It is kept while the gate, "Average ±", the depth setting or a band edge is adjusted, as long as the marker stays within about 8 samples of where it was. Move the band to another layer and the bars there are asked about afresh.
- **Gate** – the dashed line on the curve; drag it up or down. Humps below it are not "found".
- **Mark depth at** – *Top edge of the reflection* (where black turns to white above the bright band; the default) or *Brightest white*. On the two scans this was measured on, the two differ by a steady 0.35 in, so use the one the dielectric was calibrated with.
- **Gear** – the thresholds behind the rules above (how far a hump must stand out, how wide it must be, and so on), for trying the detector on other targets. **Reset to defaults** puts them and the gate back. The gear carries an orange dot while anything is off its default.

Things to know:

- It marks one bar per position: the strongest reflection in the band. Where cover changes a lot along a scan, make the band deep enough to hold every bar; a bar that runs out of the band is weak on the curve and gets marked at the wrong depth. The preview shows this as a marker that is off its bar. A second, deeper layer needs the band moved and a second run.
- Every pick it adds is an ordinary, final pick: nothing about how it was found is kept, in the browser, the picks CSV or the portal.
- The thresholds panel opens with a warning not to change them unless auto-detect is not working for the dataset; the defaults are set for typical reinforcing bar in concrete.
- The rules were set against hand picks on two scans (`webtest/detect.mjs`): every hand pick was found on both, with one extra on each.

## Map tab

The **Map** tab puts every scan's picks on one plan view of the surface. Each scan needs a start position (X, Y) and a direction (+X, −X, +Y or −Y); a pick then sits at its distance along that line. Picks are drawn as short bars across the scan line, darker for deeper cover. Clicking a pick opens it in its scan.

Positions can be typed into the table or imported from a CSV with these columns (the same file the desktop app's merge setup imports):

| Scan | Origin X | Origin Y | Direction |
|---|---|---|---|
| File____012 or just 12 | 0 | 24 | +X |

The importer accepts the usual variations of those headings. Without a Scan column, rows are paired with the open scans in list order. Values are read in the unit selected on the Scan tab, and +Y points up the screen. Positions are saved with the picks, and the picks CSV gains `map_x` / `map_y` columns for placed scans.

A scan's line is drawn to its real length as soon as it has a position, even if it has never been displayed: the length is read from the first 1024 bytes of the file.

Not carried over from the desktop merge: reference frames (rotated or offset groups of scans) and the cover heat map.

## 3D tab

The **3D** tab shows the same picks in three dimensions: each one at its map position and at its cover depth below the surface, drawn as a short bar across its scan line and coloured by cover like the map. It uses the Map tab's positions, so there is nothing more to set up.

- **Rotate, pan, zoom** – drag to rotate, Shift+drag or right-drag to pan, wheel to zoom. **Top** matches the Map tab, **Front** and **Side** look along Y and X, **Reset view** goes back to the starting angle, **Fit** refits without changing the angle.
- **Z Scale** – cover is small next to the length of a scan, so depth is stretched to make differences visible. *Auto* picks a round factor (never more than ×10); the factor is written beside the depth axis, and the depth numbers are always true depths.
- **Drop lines** – a line from each pick up to the surface, to show where it sits in plan.
- **Grid + axes** – the depth lines on the back walls and the X, Y and depth scales. Turn it off for a clean picture.
- **Radargram of current scan** – hangs the current scan's radargram under its scan line, so the picks can be seen against the data. Click another scan line to move it there.
- **Hover and click** – hovering a pick shows its scan, X, Y and cover; clicking it opens it on the Scan tab.
- **Save PNG** – saves the view as a picture.

It is drawn with the browser's ordinary 2D canvas (no WebGL and no extra library), so there is nothing more to install on the site and it works on locked-down PCs. The view is orthographic: lengths do not shrink with distance, which keeps the radargram exact.

Not in this version: joining picks into bars, radargrams for more than one scan at a time, and rotated groups of scans.

## Trying it

Open `index.html` in a browser, or serve this folder (with its `gpr_viewer portal` subfolder) from any static host; GitHub Pages works. That is the plain page: no projects, nothing saved to a server.

## Updating the portal

Upload the files from `gpr_viewer portal/` under their portal names (table above). The page versions the script and stylesheet by file time, so browsers pick up a new upload without any `?v=` change.

The page and the script should go up together. If the page is older than the script, the script still runs: a tab whose markup is missing is simply not there.

## Limits of this version

- GSSI DZT only. 32-bit files are checked against the desktop reader; 16-bit and 8-bit files are read but have not been tested on real data.
- Single-channel scans.
- Manual picking only; no automatic detection, migration or per-pick feature table.
- The spectral centroid is taken over 0.3 to 5 GHz, which suits the high-frequency antennas used on concrete. Lower-frequency antennas would need that range changed (`MOMENT_BAND_GHZ` in the script).
