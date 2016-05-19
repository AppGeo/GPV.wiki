At version 5.0 the GPV now supports tiled image layers.  Tiles draw quickly and provide a continuous map experience for your users.  They can be displayed in combination with features from your dynamic map services.  The tile sets you display can be your own, generated from ArcGIS for Server, or they can come directly from external providers such as Esri, MapBox, MapQuest or OpenStreetMap.

Your dynamic map services and tiles must fulfill two requirements in order to deploy tiled image layers in the GPV.

### Requirement: Web Mercator Projection

Your dynamic map services and all tile sets must use the WGS 84 pseudo-Mercator coordinate system, known as Web Mercator, that is now commonly used for tile-based web mapping.  It's EPSG code is **3857**; the equivalent spatial reference ID in ArcGIS is **102100**.  Other codes for this coordinate system -- 900913, 102113, 3785 -- are deprecated and should not be used.  It is defined as follows:

|Parameter|Value|
|---|:---:|
|Projection|Mercator|
|Spheroid Major Axis|6378137|
|Spheroid Minor Axis|6378137|
|Central Meridian|0|
|Origin Latitude|0|
|Scale Factor|1|
|False Easting|0|
|False Northing|0|
|Unit|meters|

More information about this coordinate system can be found at [epsg.io](https://epsg.io/3857) and [Wikipedia](https://en.wikipedia.org/wiki/Web_Mercator).

### Requirement: Google Tiling Scheme

All tile sets used as tile layers in the GPV must conform to the standard tiling scheme originally defined by Google:

* Tile images are 256 x 256 pixels.
* Zoom level 0 is a single image of the entire world between 85°N and 85°S latitudes in Web Mercator.
* Each subsequent zoom level doubles the resolution and quadruples the number of tile images (2x in both X and Y).
* Tile images are identified by zoom level, row and column (zero-based, upper left origin).  Tile image URLs can vary in format but must contain these three parameters.

When generating tiles in ArcGIS for Server Manager, select _ArcGIS Online / Bing Maps / Google Maps_ as the Tiling Scheme.  In the Scales window you may have to add scales to get all of the zoom levels you require.  The scales in that window map to zoom levels as follows:

|Scale|Zoom Level|Features|
|---:|:---:|:---:|
|591657527.591555|0|world|
|295828763.795778|1||
|147914381.897889|2||
|73957190.948944|3|continent|
|36978595.474472|4||
|18489297.737236|5|country|
|9244648.868618|6||
|4622324.434309|7|state/province|
|2311162.217155|8||
|1155581.108577|9||
|577790.554289|10||
|288895.277144|11||
|144447.638572|12|city|
|72223.819286|13||
|36111.909643|14||
|18055.954822|15|neighborhood|
|9027.977411|16||
|4513.988705|17||
|2256.994353|18||
|1128.497176|19|building|
|564.248588|20||
|282.124294|21||
|141.062147|22||

###Switching the GPV Configuration to Web Mercator

###Adding Tile Layers

###Updating Markup

_more to come..._