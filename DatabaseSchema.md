### Configuration Tables
Edit these configuration tables to modify the GPV viewer behavior.  These tables can be edited directly using a database utility such as SQL Server Management Studio or you can use the [GPV Configurator], a Microsoft Access forms-based application.

**Core**
* GPVApplication - lists all of the applications provided by this instance of the GPV.
* GPVApplicationMapTab - links map tabs to applications.
* GPVConnection - provides connections to databases outside of the GPV configuration database.
* GPVDataTab - defines the data tabs associated with layers.
* GPVLayer - specifies the characteristics of map service layers in the GPV.
* GPVLayerFunction - defines the various database functions a layer can perform.
* GPVLayerProximity - links named search distances to layers.
* GPVMapTab - associates ArcGIS Server map services with map tabs.
* GPVMapTabLayer - links layers to map tabs.
* GPVProximity - defines named search distances.
* GPVQuery - defines the queries associated with layers.

**Zones and Levels**
* GPVLevel - lists the levels available in an application.
* GPVZone - lists the zones available in an application.
* GPVZoneLevel - specifies common properties for a set of zones and levels.
* GPVZoneLevelCombo - lists the valid combinations of zones and levels.

**Printable Map**
* GPVApplicationPrintTemplate - links printable maps to applications.
* GPVPrintTemplate - defines the page characteristics of printable maps.
* GPVPrintTemplateContent - defines the elements (text, boxes, maps) on printable maps.

**Markup**
* GPVApplicationMarkupCategory - links markup categories to applications.
* GPVMarkupCategory - lists all of the categories of map markup.

**Miscellaneous**
* GPVExternalMap - defines external web-based map viewers that can be launched from the GPV.
* GPVUser - assigns users to roles; also provides user accounts for Database Authentication.
