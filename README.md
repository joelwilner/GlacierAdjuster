# Toe & Moraine Mapper

A static web page (Leaflet) for these hand-mapping tasks:

1. **Adjust or confirm GLACIMONTIS toes** so that they sit where the geomorphology says the glacier ended.
2. **Label ICE-D:ALPINE moraine boulders** as LGM terminal, between, lateral, recessional or unsure.
3. **Mark ICE-D moraine termini** where a moraine was sampled along its laterals but not at its toe, and link each terminus to the boulders of that arc.

It covers the whole GLACIMONTIS catalog (16,618 toes on 10,088 outlines) and 9,388 ICE-D:ALPINE moraine samples. Base layers are Esri's World Hillshade (the "World Hillshade" layer in QGIS), a DEM stretched to the view, and satellite imagery. The DEM and the elevation readout are computed in the browser from AWS Terrain Tiles.

## Using it

- **Move a toe.** Click a toe, then drag the orange ring. A toe may go anywhere, on or off its outline.
- **Confirm a toe.** Select the toe, then click *Confirm* (or press `c`). This says the toe is right where it is now, so it turns green. Click *Unconfirm* to take it back. Moving or deleting a confirmed toe un-confirms it.
- **Delete or reset a toe.** Select the toe, then click *Delete* or *Reset*. Reset puts it back where GLACIMONTIS placed it.
- **Add a missed toe.** Click *Add toe*, then click on the map. The toe belongs to the nearest outline within 3 km.
- **Label a boulder.** Click the boulder and choose a label. Tick *all … at this site* to label the whole site at once.
- **Mark a moraine terminus.** Click *Add terminus*, then click where the moraine ended. The new terminus (a pink diamond) is selected. While it is selected, a click on a boulder links it to the terminus or unlinks it, and a dashed line joins them. The panel lists the linked sites: *+N* links the site's other boulders that have no terminus yet, and *−* unlinks the site. Drag the diamond to move it. Click *Done* or press Esc when you have finished. A boulder belongs to one terminus at most, so linking it to a second terminus moves it. To edit a terminus later, click its diamond, or open one of its boulders and click the terminus name.
- **Filter boulders by ICE-D age.** Drag the two handles of the *ICE-D age* slider, or type the youngest and oldest age (ka) in the boxes. The slider is logarithmic from 0.1 to 1,200 ka, and at its ends there is no limit. Untick *undated* to hide samples with no ICE-D age. *All* shows every boulder again. A sample with several ages, one per nuclide, is shown when any of its ages is in the range. A terminus is hidden when all of its boulders are hidden, unless it is selected. The filter only changes what is shown: labels, termini and the CSVs are not affected. It is remembered between sessions, and the label turns blue while it hides anything.
- **Undo** removes the last edit, label or terminus change.
- **Go to** takes a toe key (`3953022-1`), a terminus id (`T261203143012`), an ICE-D site or sample name, or `lat, lon`.
- **Saving.** Edits are kept in this browser between sessions. Click *Toe edits CSV* and *Boulder labels CSV* often. Each file holds everything so far, so send the newest pair. *Load CSV…* continues on another computer or browser.

Outlines appear from zoom 9 upward. Toes and termini can be added from zoom 9 upward.

## What the CSVs hold

Both files are logs: one row per action, in the order made (`updated`, UTC to the millisecond). The rows of one action share an `updated` value.

**Toe edits** (`toe_edits_<date>.csv`): `op` is `move`, `add`, `delete`, `restore`, `confirm` or `unconfirm`. A `confirm` row carries the confirmed position in `lat`/`lon`, which is the GLACIMONTIS position (`origLat`/`origLon`) unless the toe was moved first. It also carries `snapLat`/`snapLon`, the nearest point on the toe's outline, along with `offM` (negative inside the outline) and `elevM`, as `move` rows do.

**Boulder labels and termini** (`boulder_labels_<date>.csv`): every row with a sample carries that boulder's ICE-D age and its uncertainty in `ageKa` and `errKa`, the values the boulder's popup shows. They are blank when ICE-D has no age for the sample. A sample measured for several nuclides has several ages (430 samples, up to 9 ages). Its cells then hold `;`-separated lists in the same order, e.g. `2.37;2.48` and `0.06;0.14`. The page's data does not say which nuclide each age is for. Ages are LSDn, with internal uncertainty (`gpc.buildAlpineReference`). They are filled in from the page's ICE-D data at download, so rows made earlier, or loaded from an older CSV, have them too. A row with an empty `termId` is a boulder label, as before. `label` is `terminal` (the *LGM Terminal* button, which keeps the value it had when it was called *Terminal*), `between`, `lateral`, `recessional`, `unsure`, or empty when the label was cleared. A row with a `termId` belongs to a terminus. Each change to a terminus writes the whole terminus:

- one row per linked boulder, with the terminus in `termLat`/`termLon`/`termElevM` and the boulder in `sampleId` … `lon`. Its `label` is that boulder's label at that time, so the newest row of a sample still carries the sample's label.
- a single row with no sample when no boulder is linked
- a single row with empty `termLat`/`termLon` when the terminus is deleted

The current state of a terminus is the set of its rows with the latest `updated`.

## Publishing (GitHub Pages)

```bash
cd /Users/jwilne03/paleoclimate_ICE-D/toe-mapper-v2
git init -b main
git add .
git commit -m "Toe & Moraine Mapper"
```

1. Create an empty **public** repository on github.com. Pages on a private repository needs a paid plan.
2. Push this folder to it, using the commands GitHub shows for an existing repository.
3. In the repository, go to *Settings → Pages → Build and deployment*. Choose *Deploy from a branch*, then `main` and `/ (root)`.

The site appears at `https://<your-user>.github.io/<repo>/` after a minute. `.nojekyll` makes Pages serve the files as they are.

## Data and model hand-off (MATLAB, in `glacierpaleoclimate`)

| step | command |
|---|---|
| refresh `data/` (catalog or ICE-D cache changed) | `paleobo.webExport(fullfile(fileparts(gpc.projectRoot), 'toe-mapper-v2'))` then commit and push (with no argument it writes to `../toe-mapper`) |
| bring the student's CSVs into the model | `paleobo.webImport({'toe_edits_….csv', 'boulder_labels_….csv'})` |
| preview an import without changing anything | `paleobo.webImport(files, 'DryRun', true)` |

**What `webImport` does**

- **Toe edits** go into `sites/tongue_edits.csv` (via `paleobo.gmEdits`) as free toes at the student's exact coordinates. `gmTongues`, `gmPrepare` and `hpcPrepare` then use them.
- **Added toes** get the student's key `R-sN`, which becomes the next `R-mN`.
- **Re-importing is safe.** A newer cumulative CSV applies only its new rows. A ledger in `sites/web_import_ledger.csv` records what has been applied.
- **Boulder labels** accumulate in `sites/iced_boulder_labels.csv`. The latest label of each sample is returned.
- **Not imported yet: `confirm`/`unconfirm` rows and termini.** `webImport` skips `confirm` and `unconfirm` rows with an "Unknown op" warning, which repeats on every import because they are not written to the ledger. It reads the labels file without the `term…` columns. Terminus rows come through as ordinary label rows that repeat each boulder's current label, so the labels it returns are unchanged. Rows with no sample are dropped from them. Until `webImport` learns these rows, read confirmations and termini from the CSVs themselves.

The "original" toes are the GLACIMONTIS detector's own. Edits made in the MATLAB app are not shown on the page. A *Reset* imported from the page also clears earlier MATLAB edits of that toe.

Attribution: outlines from GLACIMONTIS, boulders from ICE-D:ALPINE (version2.ice-d.org/alpine), hillshade and imagery from Esri, and elevation from AWS Terrain Tiles (Mapzen).
