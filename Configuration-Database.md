The GPV relies on a configuration database to manage the functions and behaviors of the web mapping application. This page documents the process from creating the configuration database.  The configuration [database schema] (Database Schema) contains descriptions of the tables and columns.

This page described the steps required to install the configuration database. 

_Please note that the SQL scripts contain a version number within the name. For example, in the table creation script, GPV31_SQLServer_Create.sql, the "31" indicates that the script was written for the 3.1 release.  Not all versions of the GPV contain changes to the database schema.  The 31 scripts will build the proper configuration schema for GPV versions 3.1 through 4.0._

1. Unzip the latest [Database Configuration Scripts] (https://github.com/AppGeo/GPV/tree/master/SQLScripts) for your RDBMS (Oracle or SQL Server) to a location where you can access them from a SQL command line interface.  
2. Open a SQL command line (SQL Server Management Studio or Oracle's SQL*Plus)
3. Navigate to the Database/Schema where you plan to set up your GPV configuration tables.
4. Open and run the the first Run SQLServer_Create.sql to create the configuration tables
The user has the option to change the prefix of the tables that are going to install by changing the set @prefix= in the script before running. All of tables installed will start with this prefix. The default is set to the version of the GPV that you are configuring.
Run SQLServer_AddConstraints
Change the set @prefix= option if you changed it above.
Run SQLServer_LoadMailingLabels
Change the set @prefix= option if you changed it above.
Database setup complete.

https://github.com/AppGeo/GPV/tree/master/SQLScripts