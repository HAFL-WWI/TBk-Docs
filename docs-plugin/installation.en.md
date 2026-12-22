# Installation

## Requirements

- **QGIS ≥ 3.16**, recommended: the current LTR version, at least **3.44.15** (crashes occurred on Windows with older 3.44 versions when processing by region)
- **GRASS** and the **GRASS Provider** must be installed and enabled in QGIS (Plugins → Manage and Install Plugins…). On **macOS**, the QGIS installation may come without GRASS, which then has to be installed separately. If GRASS is missing, *Generate BK* stops right at the start with a message.

!!! warning "Work locally, not on a network drive/cloud"
    Input and output data should be **local**, not on a network drive or cloud storage (OneDrive, etc.). With synced folders, (temporary) output files can sometimes fail to be written or read, leading to hard-to-diagnose errors.

## Two versions

| Version | Description |
| --- | --- |
| **TBk Plugin** (current) | Latest version (0.5.0), updated continuously. Includes all features, including the regionwise computation. [Download GitHub ↗](https://github.com/HAFL-WWI/TBk/releases/latest) (`tbk_qgis_v….zip` under "Assets") or [Download Nextcloud ↗](https://nextcloud.bfh.science/index.php/s/Fmmr55zssrLAnfH) |
| **TBk Core** (stable) | Proven version with all features up to October 2025, tested with QGIS 3.16–3.44. **No longer under active development** and does **not** include the regionwise computation. Can be installed **in parallel** with the current version. [Download ↗](https://nextcloud.bfh.science/index.php/s/RfsR8DRjsnCt2iC) |

## Installing as a ZIP file

The plugin is installed as a ZIP file:

1. In QGIS: **Plugins → Manage and Install Plugins…**
2. **Install from ZIP** tab
3. Select the downloaded `.zip` file and install

After installation, the TBk tools appear in the **Processing Toolbox** under the **TBk** provider (shown with its version, e.g. `TBk [v0.5.0]`), organized into groups a–f (see [Tools](tools.md)).

Since TBk Plugin and TBk Core can be installed in parallel, both providers may appear in the toolbox at the same time — distinguishable by the group/provider name.
