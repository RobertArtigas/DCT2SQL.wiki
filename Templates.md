The templates generally have some common features. They will warn you if a table does not have a primary single-field-key. 
You might want to choose to fix and test the changes while you are still running on the ISAM,
before you start doing your conversion.

Some templates might become more critical as you implement GUIDs for scalability purposes. 
Your constraints and rules in your dictionary become more important as you get bigger and scale.
The cleaner your dictionary, the easier your application development.

## SQL Pre-Conversion

These templates are the check and audit verifications that you should attempt to run, before conversion.
If you have done a few conversions from ISAM to SQL, experience will have taught you to get your ISAM dictionary as clean as possible.
That is the "why" reason these before conversion AUDIT templates exist. 

There has been "some" cleaning up of every ISAM dictionary that has been converted to an SQL engine, by everyone that has provided feedback.
You can also choose to run these templates even if you are in an SQL backend engine already. 

[Verify FILE information](https://github.com/RobertArtigas/DCT2SQL/wiki/Verify-File-Information) <BR/>
[Verify GUID Implementation](https://github.com/RobertArtigas/DCT2SQL/wiki/Verify-GUID-Implementation) <BR/>
[Verify Table PREFIX Order](https://github.com/RobertArtigas/DCT2SQL/wiki/Verify-Table-Prefix-Order) <BR/>
[Verify Data Load Order](https://github.com/RobertArtigas/DCT2SQL/wiki/Verify-Data-Load-Order) <BR/>

[Check RESERVED Words](https://github.com/RobertArtigas/DCT2SQL/wiki/Check-RESERVED-Words) <BR/>
[Check DUPLICATE Table Keys](https://github.com/RobertArtigas/DCT2SQL/wiki/Check-DUPLICATE-Table-Keys) <BR/>
[Check XREF Field Names](https://github.com/RobertArtigas/DCT2SQL/wiki/Check-XREF-Field-Names) <BR/>
[Check XREF Key Names](https://github.com/RobertArtigas/DCT2SQL/wiki/Check-XREF-Key-Names) <BR/>
[Check LENGTHS of names](https://github.com/RobertArtigas/DCT2SQL/wiki/Check-LENGTH-Names) <BR/>


## SQL Conversion

The SQL DDL creation script templates comes in two versions. The version that create the individual scripts, and the version that creates the combined script. The individual scripts are the ones that you will use normally to build most databases. The combined scripts can be used for small tables that can be built in one complete step.

Usage depends on where you are on your SQL process and how you rather build your backend SQL database. The combined scripts exist for some of the backend vendors because they were requested by individual users. 

### Tab: License
* MIT License - License text, worldwide copyright, and disclaimer 
* Information - Template name and purpose
### Tab: Dictionary Name
* Instructions - Template instructions
### Tab: Selection
* Table Selection List - Complete or individual
  * Generate SQL for all files in the dictionary?
### Tab: Defines
* Define Constant Names -
  * Database - Database name without DCT suffix. Backend dependent.
  * Owner - DBO. Schema sometimes needed. Backend dependent.
  * Use "Owner:" prefix when generating tables? Backend dependent.
* Table Names | File Names - Selection.
  * Table names - The internal dictionary table identifier.
  * File names - The internal dictionary table name. Might contain schema.
* Enable GUID/UUID Generation - Disabled. Not supported for all backends.
  * Use backend support for GUID/UUID generation?
### Tab: Create
* Create Table? - Name from dictionary.
* Create Sequence? - Name from dictionary.
* Create Primary Key? - Name from dictionary.
* Create Index Unique? - Name from dictionary.
* Create Index Not Unique? - Name from dictionary.
* Create Relation? - Name from dictionary.
* Create Grant? - Skeleton from dictionary.
### Tab: Drop
* Drop Table? - Name from dictionary.
* Drop Sequence? - Name from dictionary.
* Drop Primary Key? - Name from dictionary.
* Drop Index Unique? - Name from dictionary.
* Drop Index Not Unique? - Name from dictionary.
* Drop Relation? - Name from dictionary.
* Drop Grant? - Skeleton from dictionary.
### Tab: Options
* Cosmetic Options -
  * Do DDL table create statement alignment for verification purposes?
    * Pad Length - Column 40
* Tables, Fields, Sequences, Indexes, Relations -
  * Add "_" to the end of reserved SQL words?
  * Add "quotes" around SQL names? "Quotes" dependent on backend engine.
  * Make SQL names lower case?
* Odd and Ends Options -
  * Do not change Clarion LONG to SQL backend DATE and TIME?
  * Make large STRINGs into CSTRINGs (CHAR -> VARCHAR)? (ON=VARCHAR. OFF=No VARCHAR.)
    * VARCHAR Length: Convert CHARs to VARCHARs at STRING size of 128
### Tab: Strings/Keys/Blobs
* International Strings -
  * Generate international strings?
* NOT NULL keys -
  * Generate NOT NULL keys?
* BLOB to CLOB -
  * Generate CLOB fields?
### Tab: Arrays
* Handle Array Processing - Arrays OVER group areas.
  * I DO NOT HAVE ARRAYS OVER GROUPS.

## SQL Conversion Engines
###

The links below will take you to the additional documentation associated with the individual SQL backend engines.

[Engine: Mimer](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-Mimer) <BR/>
[Engine: MSSQL](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-MSSQL) <BR/>
[Engine: MySQL](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-MySQL) <BR/>
[Engine: PostgreSQL](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-PostgreSQL) <BR/>
[Engine: SQLAnywhere](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-SQLAnywhere) <BR/>

## SQL Post-Conversion

There are no post-conversion templates. 

##

[Code](https://github.com/RobertArtigas/DCT2SQL) 
[Wiki](https://github.com/RobertArtigas/DCT2SQL/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###

We don't rise to the standards we have when others are watching. We fall to the standards we have when no one is watching. The only work that matters is the work that no one sees. It shows who you really are, rather than who you say you are.<BR/>
_Alex Hormozi_

##
###

It's when things go wrong that we learn the most. <BR/>
_Simon Sinek_ 
##