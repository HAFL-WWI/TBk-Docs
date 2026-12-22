# TBk Plugin — Technical Documentation

Welcome to the **technical documentation** of the TBk plugin (QGIS) — installation, usage, tools, workflows and the datasets involved.

!!! info "Prototype"
    This is the prototype of the technical documentation, kept separate from the [content documentation](https://HAFL-WWI.github.io/TBk-Docs/tbk/) (stand map contents, legends, interpretation). Both documentations are built independently as separate sites/PDFs.

    The content here refers to **version 0.5.0** of the plugin ([release ↗](https://github.com/HAFL-WWI/TBk/releases/tag/v0.5.0), `main` branch in the [TBk plugin repository](https://github.com/HAFL-WWI/TBk)).

## New in version 0.5.0

- **One main workflow**: *Generate BK* now also replaces *Generate BK Regionwise*. Regions are an option, see [Processing by region](workflows.md#processing-by-region).
- **Parallel processing** of several regions and **resuming** of interrupted runs, see [Usage](anwendung.md#resuming-interrupted-runs).
- **Local densities** are calculated by default.
- **Mixture degree optional**: *Generate BK* also runs through without an MG raster, see [Workflows](workflows.md#without-mixture-degree-mg).
- **Embedded styles**: the stand map is shown in the TBk style even without the QGIS project.
- **New tools**: Dauerwald phase and hdom for existing stands, see [Tools](tools.md#e-postprocessing-attributes).
- **TBk version** shown in the toolbox, in the log and in the metadata of the stand map.

!!! warning "When upgrading from an earlier version"
    - Change your own scripts and models from `TBk:Generate BK Regionwise` to `TBk:Generate BK` (region field: parameter `fieldname_region`).
    - The attribute holding the region name is now called `div_id` (previously `ID_meta`).
    - If you don't need local densities, you now have to untick **"Calculate local densities"** yourself.

## Development state after 0.5.0

Already in the `dev/main` branch, but **not yet included in release 0.5.0**:

- **Preprocessing** (*TBk prepare VHM (and MG)*): `.vrt` as input, faster clipping of large VHMs, replacement of NoData, subfolder for the output, check of the coordinate system. See [Workflows](workflows.md#new-after-version-050).

## Structure of this documentation

- **[Installation](installation.md)** — requirements, installing the plugin in QGIS
- **[Usage](anwendung.md)** — basic operation of the plugin
- **[Workflows](workflows.md)** — typical workflows step by step
- **[Tools](tools.md)** — overview of the individual tools/algorithms
- **[Datasets](datensaetze.md)** — required/supported input data

## See also

- [Content documentation ↗](https://HAFL-WWI.github.io/TBk-Docs/tbk/) — what the TBk maps show in terms of content
- [TBk plugin repository ↗](https://github.com/HAFL-WWI/TBk)
