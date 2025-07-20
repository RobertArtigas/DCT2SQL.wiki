<!-- # Choices and Decisions -->

The **biggest** choice you have to make is which _SQL backend engine_ you are going to implement for your solution. Most SQL engine have a way to go from a single local installation to some form of the cloud, so that should be just a simple part of the decision. 

Once your selection of the SQL engine happens, all your database scripting language in the database will be for that engine, and that is **not** very portable across different engine. Effectively, you are now locked-in to that engine. At that point, you have made a commitment to learn everything possible about your selected engine.

If you are a large Clarion shop, chances are good that the business parameters and goals are defined, and the backend engine to be selected becomes obvious or has been decided already.

If you are a small to medium Clarion shop or a single person developer and support shop, there is a bit more thought to be applied to the decision. For the most part, backend SQL selection depends on your goals, application, environment, customer base, company size, cost of the conversion in time and dollars, and who does the support.

The most important part of the **conversion criteria** is your _customer base_. They just want to use your solution to run their business with the minimum amount of training and effort. You provide manuals and support. You provide periodic releases to update the software if their yearly subscription is up-to-date. Table conversions are taken care off automatically by the software. They have read the part of the manual that shows how to do backups and do not skip the prompt to do a backup to a different location, backing up every day. If they are small businesses, they have no IT staff.

If you go and replace your ISAM solution for an SQL solution, you have just added a level of complexity to the backup and support issues. 

So make sure you have easy ways for your customer base to deal with these issues. As much as you can, have automated everything with a backup to another location. Have some programs or utilities that can do diagnostics on the hardware, devices, and network. Make sure you have the up-to-date configurations of your customers. There will be a need to think about these things up front, before you start rolling out conversion installs.
    
**Recall that while you have might experience in an IT background, your customers might not.**

You might want to ask yourself, if while doing this conversion from ISAM to SQL, you might want to start planning to also add a web or mobile device interface. You do not have to do it all at once. The SQL will at least allow you the possibility to go that direction.

Consider your short term, medium term, and long term; goals and choices.

**Please give yourself a possible path for growth.**

## SQL engine backend

Your first decision will be what SQL engine backend you will choose. Your options are **PostgreSQL**, **MySQL**, **MSSQL**, **SQLAnywhere**, and **Mimer**.These templates have been around since _**1998-1999**_ when they were started doing conversions at that time for a few individuals.  You need something else, you can choose to take the templates and build the option for your preferred engine. 

**They are free, they are MIT license, they have documentation, and they are not officially supported.** I will answer questions on the forums, and will continue enhancing the documentation as time allows. I will accept new engine backend submissions, corrections, and enhancements to the template to evaluate, IF and WHEN they make it to the official DCT2SQL installer, at my discretion, choice, and timing. 

These are production level tools that I created from myself, support for myself, and use periodically. They took a while to build. 

**FREE as to cost, copyrighted, MIT license, create your own as a derivative work, do your own support.**

Internally there is a variable called %BaseName that contains the SQL engine backend constant. When the DCT2SQL templates were refactored, parameters were passed more often. Some of the older engines were not converted, since they were not as popular.

| #DECLARE(%BaseName) | #! Define the BACKEND here | |
|:-----|:-----:|-----:|
| #SET(%BaseName, 'PSQL') &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| #! PSQL: | ??? &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Phone: 1-999-999-9999|
| | &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [LinkedIn](https://www.linkedin.com/in/artigas/)  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | |
| | [GitHub](https://github.com/RobertArtigas) | |

|:-----|:-----:|-----:|
| #DECLARE(%BaseName) | #! Define the BACKEND here |
| #SET(%BaseName, 'PSQL') | #! PSQL: ??? <BR/> 
| #SET(%BaseName, 'INTERBASE') &emsp;&emsp;&emsp;&emsp; #! INTERBASE: ??? <BR/>
| #SET(%BaseName, 'PERVASIVE') &emsp;&emsp;&emsp;&emsp; #! PERVASIVE: ??? <BR/>
| #SET(%BaseName, 'FIREBIRD') &emsp;&emsp;&emsp;&emsp;  #! FIREBIRD: ??? <BR/>
| #SET(%BaseName, 'SYBASE') &emsp;&emsp;&emsp;&emsp; #! SYBASE: ??? <BR/>
| #SET(%BaseName, 'DB2') &emsp;&emsp;&emsp;&emsp; #! DB2: ??? <BR/>
| #SET(%BaseName, 'ORACLE') &emsp;&emsp;&emsp;&emsp; #! ORACLE: ??? <BR/>
| #SET(%BaseName, 'MYSQL') &emsp;&emsp;&emsp;&emsp; #! MYSQL:         RAYS.2018.09.03: Tested. <BR/> 
| #SET(%BaseName, 'SQLANYWHERE') &emsp;&emsp;&emsp;&emsp; #! SQLANYWHERE:   RAYS.2018.06.12: Tested. <BR/>
| #SET(%BaseName, 'POSTGRESQL') &emsp;&emsp;&emsp;&emsp; #! POSTGRESQL:    RAYS.2018.06.10: Tested. <BR/>
| #SET(%BaseName, 'MSSQL') &emsp;&emsp;&emsp;&emsp; #! MSSQL:         RAYS.2018.06.03: Tested. <BR/>
| #SET(%BaseName, 'MIMER') &emsp;&emsp;&emsp;&emsp; #! MIMER:         RAYS.2018.04.07: Tested. <BR/>
| #SET(%BaseName, 'METABASE') &emsp;&emsp;&emsp;&emsp; #! METABASE:      Generic-Skeleton. NO backend. <BR/>
|:-----|:-----:|-----:|
| | | 


## RASQL(1,2,3,4) Options

There are options available to customize the operation of the SQL conversation at the table, field, key, and relation level. 

Looking at the sample reports of the before conversion templates will show some examples of the usage. Most of the options are at the field level. Where some of the dictionary field types get converted to SQL engine types.

### File: RASQL(1,2,3,4)

DECLARE(%NFileOpt1)&emsp;&emsp;&emsp;&emsp;#! File option 1&emsp;&emsp;&emsp;[NO]                   #! Ignore this table <BR/>
DECLARE(%NFileOpt2)&emsp;&emsp;&emsp;&emsp;#! File option 2&emsp;&emsp;&emsp;<BR/>
DECLARE(%NFileOpt3)&emsp;&emsp;&emsp;&emsp;#! File option 3&emsp;&emsp;&emsp;<BR/>
DECLARE(%NFileOpt4)&emsp;&emsp;&emsp;&emsp;#! File option 4&emsp;&emsp;&emsp;[EXTERNAL name]        #! External table name <BR/>    

### Field: RASQL(1,2,3,4)

DECLARE(%NFieldOpt1)&emsp;&emsp;&emsp;&emsp;#! Field option 1&emsp;&emsp;&emsp;[NO]                  #! Ignore this field <BR/>
DECLARE(%NFieldOpt2)&emsp;&emsp;&emsp;&emsp;#! Field option 2&emsp;&emsp;&emsp;[FieldType]           #! SQL field type override <BR/>
DECLARE(%NFieldOpt3)&emsp;&emsp;&emsp;&emsp;#! Field option 3&emsp;&emsp;&emsp;[Default]             #! SQL field default override <BR/>
DECLARE(%NFieldOpt4)&emsp;&emsp;&emsp;&emsp;#! Field option 4&emsp;&emsp;&emsp;[EXTERNAL name]       #! External field name <BR/>

### Keys: RASQL(1,2,3,4)

DECLARE(%NKeyOpt1)&emsp;&emsp;&emsp;&emsp;#! Key option 1&emsp;&emsp;&emsp;[NO]                    #! Ignore this key <BR/>
DECLARE(%NKeyOpt2)&emsp;&emsp;&emsp;&emsp;#! Key option 2 <BR/>
DECLARE(%NKeyOpt3)&emsp;&emsp;&emsp;&emsp;#! Key option 3 <BR/>
DECLARE(%NKeyOpt4)&emsp;&emsp;&emsp;&emsp;#! Key option 4&emsp;&emsp;&emsp;[EXTERNAL name]         #! External key name <BR/>

### Relations: RASQL(1,2,3,4)

DECLARE(%NRelationOpt1)&emsp;&emsp;&emsp;&emsp;#! Relation option 1&emsp;&emsp;&emsp;[NO]               #! Ignore this relation <BR/>
DECLARE(%NRelationOpt2)&emsp;&emsp;&emsp;&emsp;#! Relation option 2 <BR/>
DECLARE(%NRelationOpt3)&emsp;&emsp;&emsp;&emsp;#! Relation option 3 <BR/>
DECLARE(%NRelationOpt4)&emsp;&emsp;&emsp;&emsp;#! Relation option 4&emsp;&emsp;&emsp;[EXTERNAL name]    #! External relation name <BR/>

## Primary Single-Field-Key

There is one for every table and there will be validations checks for it. So you are going to need a **primary single-field-key** for every table you will need to convert.

Furthermore, that primary key will need to be a single-field-key. 

That single field is either a **GUID type** field or an **Auto-Increment type** field. This makes sure that you have a **UNIQUE record** for each record in your table. That is a design constraint for the DCT2SQL templates. There is no way to get around it since all template code is based on that constraint.

If you have a multiple-field-key for your primary record, change it to your second key, create a primary single-field-key for your dictionary and you can continue. This should eliminate a number of possible browse and process errors that will cause time to disappear into a black hole of frustration.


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
_In the End - Tommee Profit_


##