<h1 align="center">Dassault Geovia Surpac - Geology and Mine Planning Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Dassault Geovia Surpac - drillhole database, block modelling, pit design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dassault Geovia Surpac on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Start the Installer</h2>

<p align="center">
  <a href="https://elijahnguyen05.github.io/dassault-geovia-surpac/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dassault Geovia Surpac

Dassault Geovia Surpac is a desktop geology and mine planning application from Dassault Systèmes GEOVIA. It covers drillhole data management, geological modelling, resource estimation, and open pit and underground design for mining engineers and geologists.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | Six-core 3.5 GHz or higher |
| RAM | 8 GB | 32 GB |
| GPU | DirectX 11 compatible, 2 GB VRAM | Dedicated workstation GPU, 8 GB VRAM |
| Storage | 20 GB free space | 100 GB SSD |
| Database | Local Surpac database | Networked Oracle or SQL Server database service |

## Recipes

### Recipe 1: Import a drillhole collar, survey, and assay set

Load raw drilling files into a new Surpac drillhole database.

1. Open **Database > New > Drillhole Database** and name the database folder.
2. Define the table structure for collar, survey, and assay tables, matching field order to your CSV columns.
3. Use **Database > Import > Delimited Text** to load each table, mapping columns to fields.
4. Run **Database > Validate** to flag missing surveys, duplicate hole IDs, and overlapping intervals.

**Gotcha:** Assay intervals must not overlap from-to values, or validation silently drops rows during modelling.

### Recipe 2: Build a geological wireframe from drillhole interpretations

Create a solid or surface model of a mineralized zone from sectional interpretation.

1. Open **Graphics > Sections** and load the drillhole database to display hole traces on a section plane.
2. Digitize the zone boundary with **Create > Polygon > Digitise** on each section.
3. Use **Solids > Create > Wireframe from Sections** to stitch polygons into a closed triangulated solid.
4. Run **Solids > Validate** to check for self-intersections and open edges.

**Gotcha:** Polygons on adjacent sections need matching node counts and orientation, or the solid twists between sections.

### Recipe 3: Estimate grades into a block model

Populate a block model with grade values using an inverse distance or kriging run.

1. Create the model with **Block Model > New** and set origin, block size, and extents.
2. Load the composited drillhole file under **Block Model > Estimation > Drillhole Data**.
3. Set search ellipsoid, variogram parameters, and grade fields in the estimation dialog.
4. Run the estimation and review the report for blocks with no samples found.

**Gotcha:** Anisotropic search ellipsoids set at the wrong orientation will smear grades across geological boundaries.

### Recipe 4: Design a pit shell and pushback

Generate a pit design from a Lerchs-Grossmann shell or a manual slope template.
​
1. Open **Mine Design > Pit Design > New Pit** and load the optimization shell as a reference.
2. Define berm width, bench height, and batter angle in the design parameters.
3. Use **Mine Design > Pit Design > Create Ramps** to connect benches, setting gradient and width.
4. Run **Mine Design > Pit Design > Validate** to check ramp continuity and bench access.

**Gotcha:** A ramp gradient that exceeds your haul truck spec will pass geometry validation but fail in haulage planning.

### Recipe 5: Generate a reserve report from the block model

Produce tonnage and grade totals inside a pit design or mining shape.

1. Open **Block Model > Reporting > Report by Volume** and select the block model.
2. Load the pit design solid as the constraining volume.
3. Map density and grade fields, then set cut-off grade and report columns.
4. Export the report to CSV with **File > Export**.

**Gotcha:** Density must be stored per block, not assumed globally, or tonnage is wrong in weathered and fresh rock zones.

### Recipe 6: Export design strings to a survey or machine control format

Send pit and dump designs to field equipment or the survey team.

1. Open the design in **Graphics** and select the strings to export.
2. Use **File > Export > Surpac String File** or choose a DXF or LandXML format.
3. Set coordinate system, units, and elevation fields in the export dialog.
4. Verify by re-importing into a blank drawing and checking coordinates.

**Gotcha:** Mixed string types (design, survey, boundary) export together unless you filter by layer first.

## FAQ

### Can Surpac connect to a shared drillhole database on a server?
Yes. Surpac can point at a networked Oracle or SQL Server database service so multiple geologists work from one validated drillhole store.

### What file formats can Surpac import for drillhole data?
CSV, delimited text, Excel, and native Surpac database tables are common. Field order and interval consistency matter more than the format itself.

### Does Surpac handle underground design as well as open pit?
Yes. It includes stope and development design tools alongside open pit shells, pushbacks, and ramp generation.
​
### Can I run resource estimation and pit design in the same project?
Yes. Block models, wireframes, and designs share one project tree, so estimated grades flow directly into design and reporting.
​
## Notes

Dassault Geovia Surpac is a product of Dassault Systèmes GEOVIA. Product names, menus, and module availability vary by license and release. Windows is a trademark of Microsoft Corporation.

<!-- m:175c031616 -->

