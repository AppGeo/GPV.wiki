The GPV relies on a configuration database to manage the functions and behaviors of the web mapping application. This page documents the process from creating the configuration database.  The configuration [database schema] (Database Schema) contains descriptions of the tables and columns.

This page described the steps required to install the configuration database.

1. Unzip the [Database Configuration Scripts] (https://github.com/AppGeo/GPV/tree/master/SQLScripts) v#.# for SQL Server in a location where you can access them from your SQL server
Open SQL Enterprise Manager
Navigate to the Database -> Tables where you plan to set up your GPV configuration tables.
Open the SQL Query Analyzer via Tools on the menu bar.
Run SQLServer_Create
The user has the option to change the prefix of the tables that are going to install by changing the set @prefix= in the script before running. All of tables installed will start with this prefix. The default is set to the version of the GPV that you are configuring.
Run SQLServer_AddConstraints
Change the set @prefix= option if you changed it above.
Run SQLServer_LoadMailingLabels
Change the set @prefix= option if you changed it above.
Database setup complete.

https://github.com/AppGeo/GPV/tree/master/SQLScripts