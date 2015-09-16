All settings are in the &lt;appSettings&gt; section of the Web.config file except where noted.

###Authentication
* **FormsAuthenticationMode** - Sets the mode when implementing [database](Database-Authentication) or [certificate](Certificate-Authentication) authentication.  Valid values are "database" and "certificate".  Should be left empty or commented out in other authentication modes.
* **CertificateUserField** - In [certificate authentication](Certificate-Authentication) mode, the specific user name field in the "Subject" of the client certificate.  If not specified, the entire "Subject" is used.

###Status
* **AppIsAvailable** - Valid values are "yes" and "no".  If set to "no", the GPV is effectively shut down.  Use this when you need to perform maintenance on the GPV that could break functionality and be disruptive to users.
* **AppStatusMessage** - The message to display when _AppIsAvailable_ is set to "no".  Normally this would be some indication of why the GPV is down and when it will be back up.

###Administration
* **Administrative Login** - _In the &lt;authentication&gt; section, [no authentication](No-Authentication) mode only_.  You can change the administrator user name and password in the &lt;user&gt; element.
* **AdminEmail** - The email address of the GPV administrator.  The Help page directs users to this address if they have questions regarding the configuration of the GPV.
* `New at 4.2` **AllowShowApps** - Valid values are "yes" and "no".  If set to "yes", the _showapps_ function will be available in the [GPV URL](URL Syntax).  Defaults to "no".

###Database
* **DBConnection** - _In the &lt;connectionStrings&gt; section_. The ADO.NET connection string which specifies the SQL Server machine, database and user for this instance of the GPV.
* **ConfigTablePrefix** - The table prefix used on the configuration tables for this instance of the GPV.  If not set, this defaults to "GPV".  Multiple instances of the GPV can be served from the same database by using multiple sets of configuration tables with different prefixes.

###Map
* **FullExtent** - A comma separated list of four numbers (left, bottom, right, top) defining the full extent for the GPV.  This extent is the first zoom level and is accessible via the _Full View_ button.
* `Changed at 4.2` **ZoomLevels** - The number of zoom levels to provide in the zooming controls on the map.  Level 1 shows the entire world and each level is a 2x zoom in from the previous one.
* **MapUnits** - The ground units for all of the spatial data in this GPV instance. Valid values are "feet" or "meters".   
* **MeasureUnits** - The units that will be displayed by the measurement tools. Valid values are "feet", "meters" or "both". 
* **ShowScaleBar** - Valid values are "yes" and "no".  If set to "yes", a one-inch scale bar, labeled in feet, will display at the lower-left corner of the map.

_Coordinate System_ - These settings control the latitude and longitude displayed by the _Coordinates_ tool.

* **Projection** - The projection of the map, either "LambertConformalConic" or "TransverseMercator".
* **Spheroid** - The spheroid that is the basis of the datum for the map's coordinate system, one of "GRS80" (for NAD 83), "Clarke1866" (for NAD 27), or "Sphere".
* **CentralMeridian** - The central meridian of the projection in decimal degrees.
* **OriginLatitude** - The origin latitude of the projection in decimal degrees.
* **StandardParallel1** - The first standard parallel of the projection in decimal degrees, Lambert Conformal Conic only.
* **StandardParallel2** - The second standard parallel of the projection in decimal degrees, Lambert Conformal Conic only.
* **ScaleFactor** - The scale factor of the projection, a real number greater than zero, Transverse Mercator only.
* **FalseEasting** - The false easting of the coordinate system in meters.
* **FalseNorthing** - The false northing of the coordinate system in meters.

###Selection Symbology
Color values are specified as [HTML colors](http://en.wikipedia.org/wiki/Web_color).  Opacity is specified as a real number from zero to one where zero is completely transparent and one is completely opaque.

* **ActiveColor** - The color used to highlight the single feature for which detailed data is displayed in the Data Tab panel.  This color also highlights the one selected row in the data grid.
* **ActiveOpacity** - The opacity of the active feature.
* **ActivePolygonMode** - The method for drawing active polygons.  Valid values are "fill" or "outline".
* **ActivePenWidth** - The width in pixels for active linear features.
* **ActiveDotSize** - The size of the circle, in pixels, for active point features.
* **TargetColor** - The color used to highlight target features.  This color is also the background of the _Pick Target Features_ tool.
* **TargetOpacity** - The opacity of target features.
* **TargetPolygonMode** - The method for drawing target polygons.  Valid values are "fill" or "outline".
* **TargetPenWidth** - The width in pixels for target linear features.
* **TargetDotSize** - The size of the circle, in pixels, for target point features.
* **SelectionColor** - The color used to highlight selection features.  This color is also the background of the _Pick Selection Features_ tool.
* **SelectionOpacity** - The opacity of selection features.
* **SelectionPolygonMode** - The method for drawing selection polygons.  Valid values are "fill" or "outline".
* **SelectionPenWidth** - The width in pixels for selection linear features.
* **SelectionDotSize** - The size of the circle, in pixels, for selection point features.
* **FilteredColor** - The color used to highlight target features that do not pass the criteria of the current query filter.
* **FilteredOpacity** - The opacity of filtered features.
* **FilteredPolygonMode** - The method for drawing filtered polygons.  Valid values are "fill" or "outline".
* **FilteredPenWidth** - The width in pixels for filtered linear features.
* **FilteredDotSize** - The size of the circle, in pixels, for filtered point features.
* **BufferColor** - The color used to fill the buffer generated around the selection features.
* **BufferOpacity** - The opacity of the filled buffer.
* **BufferOutlineColor** - The color of the buffer outline.
* **BufferOutlineOpacity** - The opacity of the buffer outline.
* **BufferOutlinePenWidth** - The thickness in pixels of the buffer outline.


###Legend
All legend symbol swatches for all of the layers in a map service dataframe are compiled into a single image which is then referenced by the GPV interface.  The swatch images are laid out on the compiled image in a grid with each layer as a column and each classification in a layer as a row.  The swatch tile settings below specify the maximum width and height of the legend swatches.  If your legend swatches appear truncated or show strange artifacts, set these values higher.  Setting these values too high will create a compiled image with excessive white space, wasting bandwidth.

* **SwatchTileWidth** - The maximum width of legend swatches in pixels.
* **SwatchTileHeight** - The maximum height of legend swatches in pixels.
* **LegendExpanded** - Valid value are "yes" and "no".  If set to "yes", all legends are fully expanded when they first displayed.  If set to "no", all legends are collapsed when first displayed showing only major groups and top-level layer names. 

###Functionality
* `New at 4.2` **DefaultApplication** - The [application](GPVApplication) to start if none is specified in the [GPV URL](URL Syntax).
* **ExportFormat** - The format of spreadsheets generated from the Selection tab.  Valid values are "csv" for comma-separated value text files and "xls" for Excel 2003 files.
* **PreserveOnActionChange** - Either "target" or "selection".  Defaults to "selection" if not present in the Web.config.  Use "target" if you want the currently selected target features to be preserved when the action is changes (how it worked prior to version 4.0).  Use "selection" if you want the target features to become selection features (and vice-versa) when you change the action.


###Customization
* **CustomStyleSheet** - A URL pointing to a custom stylesheet containing styles for the header and footer on the viewer page.  Can be left blank if no custom styling is required. See [Stylesheet Customization](Stylesheet-Customization).


###Timeouts
* **MarkupTimeout** - The time, in days, that markup group will remain in the markups list since it was last viewed or edited.  Markup groups that are not accessed for this many days are no longer accessible in the GPV but remain in the database.
* **ServerImageCacheTimeout** - The time, in seconds, for the GPV to cache images acquired from ArcGIS Server and ArcIMS.  Cached images are used on map refreshes when the map tab and extent has not changed.  Increasing this value improves the performance of the GPV on the browser at the expense of requiring more memory on the server.  Reasonable values are between 30 and 180 seconds.  Setting this to zero will force the GPV to get its image from the map server every time the map refreshes.
* **BrowserImageCacheTimeout** - The time, in seconds, for the GPV to cache images destined for display on the browser.  The GPV copies images from the map server cache, potentially highlights selected features on these images, and places these in the browser cache for the client-side code to access.  Reasonable values are between 10 and 60 seconds.  Setting this to less than 10 seconds could potentially cause the map not to update properly.  Do not set this value to zero.

* `Removed at 4.2` **AdminOnlyShowApps** - The _showapps_ function in the GPV URL can now be enabled or disabled with **AllowShowApps**.  The GPV administrator can always see the list of available applications with Admin/Applications.aspx.
* `Removed at 4.2` **DatumShiftX**, **DatumShiftY** - Datum shifting is not longer supported.
* `Removed at 4.2` **IdentifyPopup**, **IdentifyWindowWidth**, **IdentifyWindowHeight**, **DataTabLinkWindowName** - Identify is now integrated with the main user interface.
