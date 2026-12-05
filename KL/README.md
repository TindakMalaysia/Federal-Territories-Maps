# Federal-Territories-Maps/KL
Shapefiles, GeoJSON and Source Meta-datas for WP Kuala Lumpur

## Which file to use

| Folder | What it is |
| --- | --- |
| `KL_DM_2015/` | GE13 polling districts (daerah mengundi), GeoJSON |
| `KL_PAR_2015/` | GE13 parliament seats, GeoJSON |
| `KL_PBT_2015/` | Local authority boundary, GeoJSON |
| `2016/MAP/MIGRATED/result/` | Polling districts under the 2016 redelineation proposal, shapefile |

## Polling districts with names (GE13)

For the Kuala Lumpur polling districts used at GE13, the simplest file is `KL_DM_2015/Kuala_Lumpur_DM_2015.geojson`. It is a single file with the names built in, so nothing can go missing.

In R:

    library(sf)
    kl <- st_read("KL_DM_2015/Kuala_Lumpur_DM_2015.geojson")

| Field | Meaning |
| --- | --- |
| `Nama` | Polling district name |
| `Parliament` | Parliament seat name |
| `Kod` | Full code (parliament/DUN/polling district), for example `114/00/06` |
| `KodPar`, `KodDM` | Parliament and polling district codes |
| `GE13_Voter` | Voters at GE13 |
| `2015_Q3_Vo` | Voters in the 2015 Q3 roll |

## Loading the shapefile

A shapefile is a set of files that must stay in the same folder: `.shp` (shapes), `.shx` (index), `.dbf` (names and data) and `.prj` (projection). Read the `.shp` file and the names come with it. Loading the `.shx` on its own gives shapes with no names.

In R:

    library(sf)
    kl <- st_read("2016/MAP/MIGRATED/result/09-WPKL-New-DM.shp")

## Main fields in `09-WPKL-New-DM`

| Field | Meaning |
| --- | --- |
| `NAMA_DM` | Polling district name (before the proposal) |
| `DM_BARU` | Polling district name (2016 proposal) |
| `PAR_BARU` | Parliament seat name (2016 proposal) |
| `KODPAR`, `KODDM` | Parliament and polling district codes |
| `PENGUNDI`, `PENGUNDI_B` | Voter counts, before and under the proposal |
