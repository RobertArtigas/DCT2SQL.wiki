<!-- # Choices and Decisions -->

The **biggest** choice you have to make is which _SQL backend engine_ you are going to implement for your solution. Most SQL engine have a way to go from a single local installation to some form of the cloud, so that should be just a simple part of the decision. 

Once your selection of the SQL engine happens, **all your database scripting language in the database will be for that engine**, and that is **not** very portable across different engines. Effectively, you are now locked-in to that engine. At that point, you have made a commitment to learn everything possible about your selected SQL backend engine.

If you are a large Clarion shop, chances are good that the business parameters and goals are defined, and the backend engine to be selected becomes obvious or has been decided already.

If you are a small to medium Clarion shop or a single person developer and support shop, there is a bit more thought to be applied to the decision. For the most part, backend SQL selection depends on your goals, application, environment, customer base, company size, cost of the conversion in time and dollars, and who does the support.

The most important part of the **conversion criteria** is your _customer base_. They just want to use your solution to run their business with the minimum amount of training and effort. You provide manuals and support. You provide periodic releases to update the software if their yearly subscription is up-to-date. Table conversions are taken care off automatically by the software. They have read the part of the manual that shows how to do backups and do not skip the prompt to do a backup to a different location, backing up every day. If they are small businesses, they have no IT staff.

**If you go and replace your ISAM solution for an SQL solution, you have just added a level of complexity to the backup and support issues.**

So make sure you have easy ways for your customer base to deal with these issues. As much as you can, have automated everything with a backup to another location. Have some programs or utilities that can do diagnostics on the hardware, devices, and network. Make sure you have the up-to-date configurations of your customers. There will be a need to think about these things up front, before you start rolling out conversion installs.
    
**Recall that while you have might experience in an IT background, your customers might not.**

You might want to ask yourself, if while doing this conversion from ISAM to SQL, you might want to start planning to also add a web or mobile device interface. You do not have to do it all at once. The SQL will at least allow you the possibility to go that direction.

Consider your short term, medium term, and long term; goals and choices.

**Please give yourself a possible path for growth.**

## SQL engine backend

Your first decision will be what SQL engine backend you will choose. Your options when using the **DCT2SQL** templates are **PostgreSQL**, **MySQL**, **MSSQL**, **SQLAnywhere**, and **Mimer**. These templates have been around since _**1998-1999**_ when they were started for doing conversions at that time for a few individuals. They were refactored in **2018**. The dates are below. You need something else, you can choose to take the templates and build the option for your preferred engine. During **2025** quite a bit of documentation was added. 

_**They are free, they are MIT license, they have documentation, and they are not officially supported.**_ 

I will answer questions on the forums, and will continue enhancing the documentation and templates as time allows. I will accept new engine backend submissions, corrections, and enhancements to the templates to evaluate. **IF** and **WHEN** they make it to the official **DCT2SQL** installer, it will be at my discretion, choice, and timing. 

These are production level tools that I created for myself, support for myself, and use periodically. They took a while to build. 

_**FREE as to cost, copyrighted worldwide, MIT license, create your own as a derivative work, do your own support.**_

Internally there is a variable called %BaseName that contains the SQL engine backend constant. When the **DCT2SQL** templates were refactored in **2018**, parameters were passed more often. Some of the older engines were not converted, since they were not as popular.

| #DECLARE(%BaseName) | #! Define the BACKEND here | #! Implementation Date |
|:-----|:-----|:-----|
| #SET(%BaseName, 'PSQL') &emsp;&emsp;&emsp;&emsp; | #! PSQL: | ??? &emsp;&emsp;&emsp;&emsp; |
| #SET(%BaseName, 'INTERBASE') | #! INTERBASE: &emsp;&emsp;&emsp;&emsp; | ???  |
| #SET(%BaseName, 'PERVASIVE') | #! PERVASIVE: | ??? |
| #SET(%BaseName, 'FIREBIRD') &emsp;&emsp;&emsp;&emsp; | #! FIREBIRD:| ???
| #SET(%BaseName, 'SYBASE') &emsp;&emsp;&emsp;&emsp; | #! SYBASE: | ???
| #SET(%BaseName, 'DB2') &emsp;&emsp;&emsp;&emsp; | #! DB2: | ???
| #SET(%BaseName, 'ORACLE') &emsp;&emsp;&emsp;&emsp; | #! ORACLE: | ???
| #SET(%BaseName, 'SQLITE') &emsp;&emsp;&emsp;&emsp; | #! SQLITE: | ???
| #SET(%BaseName, 'MYSQL') &emsp;&emsp;&emsp;&emsp;| #! MYSQL:| RAYS.2018.09.03: Tested.
| #SET(%BaseName, 'SQLANYWHERE') &emsp;&emsp;&emsp;&emsp; | #! SQLANYWHERE: | RAYS.2018.06.12: Tested.
| #SET(%BaseName, 'POSTGRESQL') &emsp;&emsp;&emsp;&emsp; | #! POSTGRESQL: | RAYS.2018.06.10: Tested.
| #SET(%BaseName, 'MSSQL') &emsp;&emsp;&emsp;&emsp; | #! MSSQL: | RAYS.2018.06.03: Tested.
| #SET(%BaseName, 'MIMER') &emsp;&emsp;&emsp;&emsp; | #! MIMER: | RAYS.2018.04.07: Tested.
| #SET(%BaseName, 'METABASE') &emsp;&emsp;&emsp;&emsp; | #! METABASE: | Generic-Skeleton. NO backend. |

## RASQL(1,2,3,4) Options

There are options available to customize the operation of the SQL conversation at the table, field, key, and relation level. 

Looking at the sample reports of the before conversion templates will show some examples of the usage. Most of the options are at the field level. Where some of the dictionary field types get converted to SQL engine types.

### File: RASQL(1,2,3,4)

| Variable Name | File Level Option | Variable | Explanation |
|:-----|:-----|:-----|:-----|
| DECLARE(%NFileOpt1) | #! File option 1 &emsp;&emsp;&emsp; | [NO] | #! Ignore this table |
| DECLARE(%NFileOpt2) | #! File option 2 &emsp;&emsp;&emsp; | | |
| DECLARE(%NFileOpt3) | #! File option 3 &emsp;&emsp;&emsp; | | |
| DECLARE(%NFileOpt4) | #! File option 4 &emsp;&emsp;&emsp; | [EXTERNAL name] | #! External table name |  

### Field: RASQL(1,2,3,4)

| Variable Name | Field Level Option | Variable | Explanation |
|:-----|:-----|:-----|:-----|
| DECLARE(%NFieldOpt1) | #! Field option 1 &emsp;&emsp;&emsp; | [NO] | #! Ignore this field |
| DECLARE(%NFieldOpt2) | #! Field option 2 &emsp;&emsp;&emsp; | [FieldType] | #! SQL field type override |
| DECLARE(%NFieldOpt3) | #! Field option 3 &emsp;&emsp;&emsp; | [Default] | #! SQL field default override |
| DECLARE(%NFieldOpt4) | #! Field option 4 &emsp;&emsp;&emsp; | [EXTERNAL name] | #! External field name |

### Key: RASQL(1,2,3,4)

| Variable Name | Key Level Option | Variable | Explanation |
|:-----|:-----|:-----|:-----|
| DECLARE(%NKeyOpt1) | #! Key option 1 &emsp;&emsp;&emsp; | [NO] | #! Ignore this key |
| DECLARE(%NKeyOpt2) | #! Key option 2 &emsp;&emsp;&emsp; | |
| DECLARE(%NKeyOpt3) | #! Key option 3 &emsp;&emsp;&emsp; | |
| DECLARE(%NKeyOpt4) | #! Key option 4 &emsp;&emsp;&emsp; | [EXTERNAL name] | #! External key name |

### Relation: RASQL(1,2,3,4)

| Variable Name | Relation Level Option | Variable | Explanation |
|:-----|:-----|:-----|:-----|
| DECLARE(%NRelationOpt1) | #! Relation option 1 &emsp;&emsp; | [NO] | #! Ignore this relation |
| DECLARE(%NRelationOpt2) | #! Relation option 2 &emsp;&emsp; | |
| DECLARE(%NRelationOpt3) | #! Relation option 3 &emsp;&emsp; | |
| DECLARE(%NRelationOpt4) | #! Relation option 4 &emsp;&emsp; | [EXTERNAL name] | #! External relation name |

## Primary Single-Field-Key

There is one for every table and there will be validations checks for it. So you are going to need a **primary single-field-key** for every table you will need to convert.

**Furthermore, that primary key will need to be a single-field-key.** 

That single field is either a **GUID type** field or an **Auto-Increment type** field. This makes sure that you have a **UNIQUE record** for each record in your table. That is a design constraint for the _**DCT2SQL**_ templates. There is no way to get around this requirement, since all template code is based on that very specific constraint.

If you have a **multiple-field-key** for your primary record, change it to your second key, create a primary **single-field-key** for your dictionary and you can continue. This should eliminate a number of possible browse and process errors that will cause time to disappear into a black hole of frustration.

## Clarion side procedures

In your root DLL, we suggest creating a few systemwide procedures to default common fields that might exist in your tables.

| PROCEDURE | Explanation |
|:-----|:-----| 
| ryb_ComputerName &emsp;&emsp;&emsp;&emsp; | Local Computer Name &emsp;&emsp;&emsp;&emsp; |
| ryb_MakeGUID | Generate GUID/UUID string 16 bytes |
| ryb_ServerDate | Date 4 bytes  |
| ryb_ServerStamp | Date/Time 8 bytes  |
| ryb_ServerStampUTC | Date/Time 8 bytes UTC time zone  |
| ryb_ServerTime | Time 4 bytes  |
| ryb_TerminalName | Terminal identifier  |
| ryb_UserName | Login user name |

The ones above are the ones that are used on systems that I have created.
You might need a few more or less depending on your requirements.
Choose a common prefix for your procedures. 
These can be used in initialization field in the dictionary.

## SQL backend engine side procedures

[SQL backend engine scripts](https://github.com/RobertArtigas/DCT2SQL/wiki/SQL-backend-engine-scripts)

## SQL User Roles
You are going to have users that log in (email and Password) to use your database. These users will have roles and permisions. The permissions will be given with the use of the **grant** SQL command. Below you will find a few **grant** permissions from one of my database implementations.

It shows **grant**ing permission to excecute a PostgreSQL function to several users.

<pre>
ALTER FUNCTION define.ryb_sf_getelapsedtimeutc() OWNER TO postgres;
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO postgres;
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO res_dba WITH GRANT OPTION;
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO res_admin;
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO PUBLIC;
</pre>

Above, the user names are after the 'TO' word. The 'postgres' user is the name used to create the original database.
There is a dba (database administrator) that also can **grant** permissions. 
There is a addministrator with **no grant** permissions.

Depending on your company hierarchy, or responsabilities levels, or deparments, you might have additional areas of functionality or tables have persmissions or not. You might not want _accounting_ to have permission to access the _human resources_ areas.

Finally, you have the **PUBLIC** area for tables that are available to all guests that might not be logged on. 

What ever choices you make here, you should choose to read about the **grant** for your specific backend engine implementation. 

##

[Code](https://github.com/RobertArtigas/DCT2SQL) 
[Wiki](https://github.com/RobertArtigas/DCT2SQL/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###
I don't "believe" in anything. I know certain things — little things, not the Nine Billion Names of God — from experience. But I have no beliefs. **Belief gets in the way of learning.**<BR/>
_Robert A. Heinlein_

##

I tried so hard and got so far <br/>
But in the end, it doesn't even matter <br/>
I had to fall to lose it all <br/>
But in the end, it doesn't even matter <br/>
_[In the End](https://video.search.yahoo.com/search/video?fr=mcafee&p=YouTube+in+the+end+Tommee+Profit&type=E210US105G0#id=4&vid=8356e1bf29d8dd7d546c6109e977d20a&action=view) - Tommee Profit_

##

"Liability is a song every empire understands." <br/>
_Roberto Artigas y Soler_

##