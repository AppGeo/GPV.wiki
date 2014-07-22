`New at 4.1`

Each [search](GPVSearch) form in the GPV must have one or more search criteria associated with it.  Each of these appear as a descriptive text label followed by an input field (text box or dropdown list).  Any number of search criteria can be specified for a search.  The GPV will provide a scroll if there are more than can fit in the panel.

* **SearchCriteriaID** - The unique identifier for this input field (not null).
* **SearchID** - The ID of the GPV search this input field is connected to (not null).  Links to [[GPVLayer]].
* **DisplayName** - The label to appear next to this input field (not null).
* **ColumnName** - The column to query in the SQL SELECT statement for this input (not null).  Can be any valid column expression, including a computation or function.
* **SearchCriteriaType** - The type of input field to provide (not null).  One of:
  * _autocomplete_ - Provides a text box which shows valid values in a list as the user types.
  * _between_ - Provides two text boxes for searching a range of numeric values.
  * _lookup_ - Provides a dropdown list of valid values.
  * _numeric_ - Provides a text box for entering a numeric value.
  * _text_ - Provides a text box for entering any text value.
* **ConnectionID** - The database connection for the stored procedure when **SearchCriteriaType** is _autocomplete_ or _lookup_. If null, defaults to the configuration database. Links to [[GPVConnection]].
* **StoredProc** - The name of the [autocomplete](Search-Autocomplete-Stored-Procedure) or [lookup](Search-Lookup-Stored-Procedure) stored procedure which handles the valid values for this input field.
* **SequenceNo** - A number specifying the display order of this input field (not null). 
* **Active** - Specifies whether this input field should be available for use, 1 for yes and 0 for no.  If null, defaults to 0 (no).