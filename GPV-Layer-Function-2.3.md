The GPVLayerFunction table specifies various database functions supported by the layers defined in [GPV Layer](GPV-Layer).  Each function points to a stored procedure which generates an appropriate result set. 

##Columns
* **LayerID** - The ID of the GPV layer this function is connected to (not null). Links to [GPV Layer](GPV-Layer).
* **Function** - The type of function, one of "maptip", "identify", "mailinglabel", or "export" (not null).
* **ConnectionID** - The database connection for the stored procedure. If null, defaults to the configuration database. Links to [GPV Connection](GPV-Connection).
* **StoredProc** - The name of the stored procedure to execute for this function (not null).  See the following for details on authoring the stored procedure by function:
    * [Map Tip Stored Procedure](Map-Tip-Stored-Procedure)
    * [Identify Stored Procedure](Identify-Stored-Procedure)
    * [Mailing Label Stored Procedure](Mailing-Label-Stored-Procedure)
    * [Export Stored Procedure](Export-Stored-Procedure)