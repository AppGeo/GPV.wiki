### Configuration Tables
Edit these configuration tables to modify the GPV viewer behavior.  These tables can be edited directly using a database utility such as SQL Server Management Studio or you can use the [GPV Configurator](GPV-Configurator), a Microsoft Access forms-based application.

**Core**
* [GPVApplication](GPVApplication) - lists all of the applications provided by this instance of the GPV.
* [GPVApplicationMapTab](GPVApplicationMapTab) - links map tabs to applications.
* [GPVConnection](GPVConnection) - provides connections to databases outside of the GPV configuration database.
* [GPVDataTab](GPVDataTab) - defines the data tabs associated with layers.
* [GPVLayer](GPVLayer) - specifies the characteristics of map service layers in the GPV.
* [GPVLayerFunction](GPVLayerFunction) - defines the various database functions a layer can perform.
* [GPVLayerProximity](GPVLayerProximity) - links named search distances to layers.
* [GPVMapTab](GPVMapTab) - associates ArcGIS Server map services with map tabs.
* [GPVMapTabLayer](GPVMapTabLayer) - links layers to map tabs.
* [GPVProximity](GPVProximity) - defines named search distances.
* [GPVQuery](GPVQuery) - defines the queries associated with layers.

**Zones and Levels**
* [GPVLevel](GPVLevel) - lists the levels available in an application.
* [GPVZone](GPVZone) - lists the zones available in an application.
* [GPVZoneLevel](GPVZoneLevel) - specifies common properties for a set of zones and levels.
* [GPVZoneLevelCombo](GPVZoneLevelCombo) - lists the valid combinations of zones and levels.

**Printable Map**
* [GPVApplicationPrintTemplate](GPVApplicationPrintTemplate) - links printable maps to applications.
* [GPVPrintTemplate](GPVPrintTemplate) - defines the page characteristics of printable maps.
* [GPVPrintTemplateContent](GPVPrintTemplateContent) - defines the elements (text, boxes, maps) on printable maps.

**Markup**
* [GPVApplicationMarkupCategory](GPVApplicationMarkupCategory) - links markup categories to applications.
* [GPVMarkupCategory](GPVMarkupCategory) - lists all of the categories of map markup.

**Miscellaneous**
* [GPVExternalMap](GPVExternalMap) - defines external web-based map viewers that can be launched from the GPV.
* [GPVUser](GPVUser) - assigns users to roles; also provides user accounts for Database Authentication.

###Data Tables
These tables contain data which the GPV uses or edits.  They should not normally need to be edited by the GPV administrator.

**Markup**
* [GPVMarkup](GPVMarkup) - stores map markups created by users.
* [GPVMarkupGroup](GPVMarkupGroup) - stores markup groups created by users.
* [GPVMarkupSequence](GPVMarkupSequence) - stores the next ID for individual markups and groups.

**Miscellaneous**
* [GPVMailingLabel](GPVMailingLabel) - contains mailing label layouts.
* [GPVSavedState](GPVSavedState) - stores GPV application state for the email function.
* [GPVUsageTracking](GPVUsageTracking) - logs each initiation of a GPV application.

###Schema Diagram
All of the tables in the GPV are interrelated as shown in this diagram.

<a href="https://raw.githubusercontent.com/AppGeo/GPV/master/WikiImages/GPV31Schema.png" title="Click to open in a new tab" target="_blank"><img src="https://raw.githubusercontent.com/AppGeo/GPV/master/WikiImages/GPV31Schema.png"></a>