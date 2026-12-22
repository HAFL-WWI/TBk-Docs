# Workflows

## Basic sequence

A complete TBk run consists of two phases:

```mermaid
flowchart LR
    A["b Preprocessing<br/>TBk prepare VHM (and MG)"] --> B["a Main Workflows<br/>Generate BK"]
    B --> C["f Additional Modules<br/>(optional, as needed)"]
```

1. **Preprocessing** (group b) — bring raw data (VHM, optionally mixture degree) into the form required by TBk, once.
2. **Generate BK** (group a) — the actual main workflow, generates the stand map.
3. **Additional Modules** (group f, optional) — additional analyses based on the finished stand map.

## Phase 1 — Preprocessing

Tool: **TBk prepare VHM (and MG)** ([details](tools.md#b-preprocessing))

Input data (see also [Datasets](datensaetze.md)):

- Vegetation height model (VHM), resolution ≤ 1.5 m
- Mixture degree raster (MG, optional): coniferous proportion in %
- Perimeter (mask) for clipping

!!! warning "Caution: scaling of the mixture degree (MG)"
    The preprocessing tool expects the mixture degree by default with values **0–10,000** (the LFI mixture degree default), where 10,000 corresponds to a coniferous proportion of 100.00%. This is controlled by the advanced parameter **"Rescale Forest mixture degree values"** (default: `100`).

    - If the input raster already contains values **0–100**: set the factor from `100` to `1` (no rescaling).
    - If the input raster instead shows the **deciduous (Laubholz)** proportion (100 = 100% deciduous / 0% coniferous) rather than the coniferous proportion: invert the raster beforehand using `100 − raster value` before using it as input.

Generates the four input rasters for the main workflow: `VHM_10m.tif`, `VHM_150cm.tif`, `MG_10m.tif`, `MG_10m_binary.tif` (the two MG files only if a mixture degree raster was provided).

If the tool is run multiple times, it tries to automatically delete already-existing output files (overwriting isn't possible) — this doesn't work reliably if a file is still open elsewhere. When in doubt, delete manually beforehand or choose a different output location/name.

### New after version 0.5.0

!!! info "Not yet in release 0.5.0"
    The following points are implemented in the `dev/main` branch and will come with the next release.

- **Same coordinate system required**: VHM, mixture degree and mask must have the same coordinate system, otherwise the tool stops with a message.
- **Virtual rasters**: VHM and mixture degree can also be provided as `.vrt`, e.g. for tiled data.
- **Mask**: "Selected features only", filtered and temporary layers also work as mask.
- **Open files**: if an existing output file is still open in QGIS or another program, a clear message is shown.
- **Cancel** stops the tool after the current step. The files in the output folder are then incomplete.

New advanced parameters:

- **Clip VHM by extent of mask** (default: on) — first clips the VHM to the extent of the mask. This saves a lot of time if the VHM is much larger than the mask. If both are about the same size, switching it off can be faster.
- **Subfolder for the outputs** (default: empty) — saves the outputs in a subfolder of the output folder, e.g. `base_data_preprocessed`.
- **Replacement of VHM NoData with 0** (default: off) — replaces NoData in the VHM with 0; if the VHM is masked, only within the mask.
- **Value for replacement of forest mixture degree NoData** (default: empty) — coniferous proportion in % (0–100) used in place of NoData in the mixture degree.

!!! warning "NoData in the mixture degree"
    Without a replacement value, rescaling (factor other than `1`, so also with the default `100`) turns NoData pixels into 0, i.e. 100% deciduous. With factor `1` they stay NoData.

For your own scripts: the rescale factor is now called `mg_rescale_factor` (in 0.5.0 mistakenly `100`).

## Phase 2 — Generate BK

Tool: **Generate BK** ([details](tools.md#a-main-workflows)) chains the following steps automatically:

1. **Delineate Stand** (c) — pixel-wise classification → polygonized, raw stand boundaries
2. **Simplify and Clean** (c) — eliminate small stands, simplify geometry
3. **Clip to Perimeter and Eliminate Gaps** (d) — clip to the project perimeter, close gaps
4. **Merge Similar Neighbours** (d) — merge adjacent stands with similar dominant height (hdom)
5. **Calculate Crown Coverage** (e) — crown coverage (DG) per stand from the 150cm VHM
6. **Add Coniferous Proportion** (e) — coniferous proportion (NH, %) from the mixture-degree raster
7. **Hdom diff** (g, internal) — difference raster between hdom and VHM (`bk_process/diff_hdom_vhm.tif`)
8. **Append Stand Attributes** (e) — spatial join: vegetation zone, forest site; then field cleanup → `TBk_Bestandeskarte.gpkg`
9. **Create TBk Project** (g, internal) — generates `TBk_Project.qgz` for visualization
10. **Local Density** (f) — zones of different local density → `local_densities/`

Inputs: the rasters from Phase 1 (MG optional) plus the project perimeter. An output folder must be specified (see [Usage](anwendung.md#output-location)).

Important options in the dialog:

- **Region field in the perimeter layer** (optional) — processing by region, see [below](#processing-by-region)
- **Calculate local densities** (default: on) — additionally runs the local density analysis (can take considerably longer depending on perimeter size, disable if not needed)

Among the advanced parameters:

- **Create subfolder with timestamp** (default: on) — creates a `{YYYYMMDD-HHMM}` subfolder
- **Calculate hdom/VHM difference raster** (default: on) — step 7
- **Additional smoothing of stand boundaries** (default: off) — smooths the stand boundaries in addition to the simplification

Interrupted runs can be [resumed](anwendung.md#resuming-interrupted-runs).

### Without mixture degree (MG)

The two MG rasters are optional. Without them, the coniferous proportion (NH) stays empty (NULL) and is shown as `-` in the labels. The Dauerwald phase (`PH_STRUCTURE`) is still calculated, but uses the thresholds for **deciduous** stands. In forests with many conifers it should then be interpreted with caution. TBk writes a warning to the log in this case.

### Processing by region

If an attribute field of the perimeter is selected under **Region field in the perimeter layer**, *Generate BK* processes each region (each unique value of the field) individually and then merges the results into one overall stand map. If the field is left empty, the whole perimeter is processed at once. This used to be a separate tool (*Generate BK Regionwise*).

**Use cases**:

- **Aligning stand boundaries to regions**, e.g. logging/access units or ownership boundaries: stands are delineated independently in each region, so no stand boundary crosses a region boundary.
- **Large areas**: less memory is needed, and regions can be computed in parallel.

**Requirement**: the perimeter must already be split into these regions, with an attribute field that assigns each feature to its region. Features with the same value are combined. TBk does not split the perimeter along region boundaries itself.

**In the result**, the `ID` of each stand starts with the region name, which is also stored in the attribute `div_id`.

Advanced parameters for regions:

- **Number of regions processed in parallel** (default: 1) — computes several regions at the same time in background processes. If one region fails, the others continue, and the failed ones are listed at the end.
- **Treat small regions as a single stand** (default: off) — regions below the area threshold (default: 1000 m²) are taken over as one single stand without stand delineation. This is faster; hdom is then an estimate.

!!! warning "Memory use with parallel processing"
    Each process needs the memory for its region, several GB for large regions. Start with few processes (e.g. 2) and watch the memory usage.

## Phase 3 — Additional Modules (optional)

As needed, based on the finished stand map from Phase 2:

- **Local density** — delineate zones of different stand density within the polygons (by default already part of *Generate BK*; run it separately to use other thresholds)
- **Development stage (ddom/SD)** and **volume estimate (V)** — estimate derived attributes
- **OS Change** — compute the change between two TBk map states
- **WIS.2 export/import** — interface to WIS.2 Web/Desktop

Details on all tools: see [Tools → f Additional Modules](tools.md#f-additional-modules).
