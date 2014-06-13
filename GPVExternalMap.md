The GPV can launch external web mapping applications zoomed and centered on the same location as the current GPV map.  This table defines the available external maps.
 
###Columns
* **DisplayName** - The name of this external map as shown on the GPV (not null).
* **URL** - The URL for launching the external map website (not null).  See **URL Substitutions** below for details on formating the URL.
* **SequenceNo** - A number specifying the display order of this external map on the pulldown list (not null).
* **Active** - Specifies whether this external map link is available for use, 1 for yes and 0 for no.  If null, defaults to 0 (no).

###URL Substitutions
The GPV will substitute particular character strings in the URL with data appropriate to the current map extent.  For example this configured URL for Google Maps:

 `http://maps.google.com?ll={lat},{lon}&z={lev}`

will be converted to a URL with substitutions like this for launching:

 `http://maps.google.com?ll=42.5346,-71.9334&z=16`

See more [External Map Examples](Externa-Map-Examples)

The following substitution strings are supported:

* {lev} - zoom level (Google-compatible)
* {lat} - map center latitude
* {lon} - map center longitude
* {minlat} - map extent minimum latitude in decimal degrees
* {minlon} - map extent minimum longitude in decimal degrees
* {maxlat} - map extent maximum latitude in decimal degrees
* {maxlon} - map extent maximum longitude in decimal degrees
* {x} - map center X in current map units
* {y} - map center Y in current map units
* {minx} - map extent minimum X in current map units
* {miny} - map extent minimum Y in current map units
* {maxx} - map extent maximum X in current map units
* {maxy} - map extent maximum Y in current map units
* {xm} - map center X in meters
* {ym} - map center Y in meters
* {minxm} - map extent minimum X in meters
* {minym} - map extent minimum Y in meters
* {maxxm} - map extent maximum X in meters
* {maxym} - map extent maximum Y in meters
* {xft} - map center X in feet
* {yft} - map center Y in feet
* {minxft} - map extent minimum X in feet
* {minyft} - map extent minimum Y in feet
* {maxxft} - map extent maximum X in feet
* {maxyft} - map extent maximum Y in feet
