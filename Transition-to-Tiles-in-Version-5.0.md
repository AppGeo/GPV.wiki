At version 5.0 the GPV now supports tiled image layers.  Tiles draw quickly and provide a continuous map experience for your users.  They can be displayed in combination with features from your dynamic map services.  The tile sets you display can be your own, generated from ArcGIS for Server, or they can come directly from external providers such as Esri, MapBox, MapQuest or OpenStreetMap.

Your dynamic map services and tiles must fulfill two basic requirements in order to deploy tiled image layers in the GPV.

### Requirement: Web Mercator Projection

Your dynamic map services and all tile sets must use the WGS 84 pseudo-Mercator coordinate system, known as Web Mercator, that is now commonly used for tile-based web mapping.  It's EPSG code is **3857**.  Other codes for this coordinate system -- 900913, 102113, 102100, 3785 -- are deprecated and should not be used.  It is defined as follows:

|Parameter|Value|
|---------|-----|
|Projection|Mercator|
|Spheroid Major Axis|6378137|
|Spheroid Minor Axis|6378137|
|Central Meridian|0|
|Origin Latitude|0|
|False Easting|0|
|False Northing|0|
|Unit|meters|

More information about this coordinate system can be found at [epsg.io](https://epsg.io/3857) and [Wikipedia](https://en.wikipedia.org/wiki/Web_Mercator).

### Requirement: Google Tiling Scheme

All tile sets used as tile layers in the GPV must conform to the standard tiling scheme originally defined by Google:

* Tile images are 256 x 256 pixels.
* Tiling level 0 is a single image of the entire world between 85°N and 85°S latitudes in Web Mercator.
* Each subsequent tiling level doubles the resolution and quadruples the number of images.
* Tile images are identified by level, row and column (zero-based, upper left origin).  Tile image URLs can vary in format but must contain these three parameters.

_more to come..._
