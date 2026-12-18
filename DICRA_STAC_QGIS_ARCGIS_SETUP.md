# Using DiCRA data in QGIS and ArcGIS Pro

This guide explains how to connect QGIS and ArcGIS Pro to the DiCRA STAC API, search an area and load DiCRA rasters such as MNDWI, NDVI, NDMI, temperature and wind speed on the map. QGIS needs the STAC plugin. ArcGIS Pro has STAC support built in.

| Item | Value |
|---|---|
| STAC API URL | `https://dicra.nabard.org/api-stac/` |
| Catalog ID | `dicra-stac` |
| STAC version | 1.1.0 |
| QGIS plugin | STAC by Ian Horn (tested with 0.1.4) |
| ArcGIS Pro | 3.2 or later |
| Login | Not needed, the API is public |

The API supports `/collections`, `/search` (GET and POST), CQL2 filters, `fields`, `sort`, `query` and aggregation.

## QGIS

You need QGIS 3.x on Windows, macOS or Linux, and a network that can reach `dicra.nabard.org`. A basemap such as Google Satellite or OpenStreetMap is optional but helps you see where the data sits.

### Step 1. Install the STAC plugin

1. Open Plugins > Manage and Install Plugins.
2. On the All tab, search for `stac`.
3. Select STAC by Ian Horn and click Install Plugin.
4. Close the window.

If the plugin is already installed, you will see Uninstall Plugin and Reinstall Plugin instead.

![Installing the STAC plugin](images/1.INSTALLING_STAC_PLUGIN.png)

### Step 2. Open the plugin

Open Plugins > STAC > STAC, or click the STAC icon in the toolbar. The STAC panel opens on the right.

![Opening the STAC plugin](images/2.OPENING_STAC_PLUGIN.png)

### Step 3. Open the sources list

The panel starts with Microsoft Planetary Computer as its only source. Click Sources at the top right of the panel, next to Feedback and Help.

![The Sources button](images/3.CLICK_SOURCE_BUTTON.png)

### Step 4. Add the DiCRA STAC URL

In the Data sources window, fill in the Add a source section:

| Field | Value |
|---|---|
| STAC Index | Leave as it is |
| Name | `DICRA STAC` |
| API base URL | `https://dicra.nabard.org/api-stac/` |
| Login | No Authentication |

Click Add, check that DICRA STAC is listed under Active sources, then click OK. Do not click Replace all sources unless you want to remove Planetary Computer.

The DiCRA collections now appear in the collections list with DICRA STAC after their names.

If you see a connection error or the DICRA STAC collections do not appear under Collections in the right-hand panel, restart QGIS.

![Adding the DiCRA STAC URL](images/4.ADD_DICRA_STAC_URL.png)

### Step 5. Choose an area, a collection and dates

1. Under Area of interest, click Polygon and draw a polygon on the map. The panel then shows "AOI ready: Polygon AOI". You can also use a point, a line, the current extent or features from an existing layer.
2. Under Collections, tick one collection, for example Modified Normalized Difference Water Index.
3. Under Filters, set the From and To dates. Leave Max cloud cover unticked, since it does not apply to DiCRA index products.
4. Click Search area of interest.

The panel shows how many tiles were found. If there are more than 20, it lists the first 20.

![Choosing the area, collection and dates](images/5.SELECT_AREA_OF_INTEREST.png)

### Step 6. Pick a tile

DiCRA tiles are named `<state>_<index>_<YYYYMMDD>`, for example `telangana_mndwi_20261031`. The map shows the outline of each result, with the selected tile in yellow.

Tick the tile you want, right-click it and choose Add to map. To load one particular asset, choose Add asset (band) instead. The band combination and index options are for multi-band imagery and do not apply to single-band DiCRA products.

To work with several tiles, tick them and use the buttons below the list to add, download or export them.

![Picking a tile](images/6.SELECT_DATA.png)

### Step 7. View the layer

The raster is added to the Layers panel in a group called STAC. In this example, `telangana_mndwi_20261031` has values from about -0.57 to 0.74.

![The layer on the map](images/7.ADD_TO_MAP.png)

### Style the raster

A new single-band layer can look almost black. To fix this:

1. Double-click the layer and open Symbology.
2. Set the render type to Singleband pseudocolor.
3. For MNDWI, NDVI and NDMI, set Min to -1 and Max to 1. You can also use a cumulative count cut of 2 to 98%.
4. Pick a colour ramp, such as Blues for water or RdYlGn for vegetation, and click Apply.

### Other panel settings

| Setting | Use |
|---|---|
| Max tiles | Number of results listed, 20 by default |
| Sort | Order of the results |
| Clip to area of interest | Clips downloaded files to your polygon |
| Add downloaded files to the map | Loads files into QGIS once they are downloaded |
| Downloads at once | Number of files downloaded in parallel |
| Reload | Reads the collection list again |

## ArcGIS Pro

You need ArcGIS Pro 3.2 or later, a network that can reach `dicra.nabard.org`, and a project with a map open. No plugin is needed.

### Step 1. Create a STAC connection

On the Insert tab, in the Project group, click Connections > STAC Connection > New STAC Connection.

You can also do this from the Catalog pane. On the Project tab, right-click an empty area and choose New > New STAC Connection.

### Step 2. Enter the DiCRA details

| Field | Value |
|---|---|
| Connection Name | `DICRA STAC` |
| Connection | `https://dicra.nabard.org/api-stac/` |
| Authentication | Leave blank |

Click OK. The connection is saved in the project's home folder as `DICRA STAC.astac`.

### Step 3. Open Explore STAC

In the Catalog pane, expand STACs, right-click `DICRA STAC.astac` and choose Explore STAC. The pane opens on the Parameters tab.

### Step 4. Search

1. Select one or more collections.
2. Set the extent to the current map extent, the full extent or your own area.
3. Set the start and end dates. Leave the cloud cover filters empty.
4. Run the search.

### Step 5. Add a result to the map

Open the Results tab, select the tiles or assets you need and click Add to Current Map. The raster appears in the Contents pane.

### Style the raster in ArcGIS Pro

1. Right-click the layer in Contents and choose Symbology.
2. Keep the primary symbology as Stretch.
3. Set the stretch type to Minimum Maximum. For MNDWI, NDVI and NDMI, use -1 and 1.
4. Choose a colour scheme.

## Python

```python
from pystac_client import Client

catalog = Client.open("https://dicra.nabard.org/api-stac/")

for collection in catalog.get_collections():
    print(collection.id, collection.title)

search = catalog.search(
    collections=["mndwi"],
    bbox=[77.0, 15.5, 81.5, 19.9],  # west, south, east, north
    datetime="2025-12-16/2026-12-16",
    max_items=20,
)
for item in search.items():
    print(item.id, list(item.assets))
```

## Troubleshooting

| Problem | What to do |
|---|---|
| QGIS says "Host not found" when loading DICRA STAC | Check the URL for typos, then check your internet, VPN or proxy. Open `https://dicra.nabard.org/api-stac/collections` in a browser to test access. Then click Reload in the STAC panel. |
| Only Planetary Computer collections are listed | The DiCRA source was not added. Repeat step 4 for QGIS. |
| No tiles found | Use a wider date range, a larger area or another collection. Not every collection covers every state and month. |
| Only the first 20 tiles are listed | Raise Max tiles, or use a smaller area or date range. |
| Many overlapping outlines for a small area | DiCRA tiles cover whole states. An area that touches several states returns one tile per state for each date. |
| The raster looks black or flat | Change the stretch as described under [Style the raster](#style-the-raster). |
| The layer is slow to load | Layers are streamed. If you will use one often, download it and work from the local file. |
| New STAC Connection is missing in ArcGIS Pro | Update to ArcGIS Pro 3.2 or later. |
| ArcGIS Pro does not load collections or items | Check the connection URL and your VPN or proxy settings. |

## Links

- [DiCRA STAC API](https://dicra.nabard.org/api-stac/)
- [Collections](https://dicra.nabard.org/api-stac/collections)
- [API documentation](https://dicra.nabard.org/api-stac/api.html)
- [STAC specification](https://stacspec.org)
