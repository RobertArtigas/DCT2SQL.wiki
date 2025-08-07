
This template is very useful if you have decided to create a complete GUID based dictionary for your applications.
 It gives you a complete view of how you defined each file. 

If you are converting from an ISAM implementation,
 your dictionary might not be as well-defined as the current images or reports. Work on your most important primary 
 use files first. Working on those first, will give you better results and eliminate possible errors on the items 
 that are used the most in production.

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_01.png)
###
The next three documentation screens provide details as to the report provided file section header and line.
It reports on finding the fields, keys, and options needed for files that can be used for a NetTalk application.

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_04.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_05.png)
###

The **RED** block contains the file information. The header title meanings are defined in the three documentation screens that are on the template.
There are naming conventions for fields that are required, options that might need to be added, for all NetTalk applications. This is specially true if you are doing synchronization of data across different locations.

The **PURPLE** block is the field information.

The **GREEN** block is the index information.

The **YELLOW** block is the relation information.  

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_06.png)

###

The **RED** block shows the children GUID that are set up when relations are established by a parent. 
 That is why the initial value is spaces. Please note that the field option is set up as a type GUID.
 The field name is an internal naming standard to keep things consistently named.

The **PURPLE** block is the field name used in the primary key. The initial field value is set at record creation
 with the standard procedure ryb_MakeGUID(). The first option is for NetTalk. The second option is for SQL identification purposes.

The **GREEN** block contains a "1:MANY" relationship between the primary key and a foreign key in another table.
 Looking at the keys above the block, show there is a consistent naming convention for the keys.
 Part of the naming convention is the four alphanumeric characters prefix for the file. 
 The prefix becomes five alphanumeric characters for aliases.

<!--
_pkey    Primary Key
_ukey    Unique Key
_key     Duplicate Key
_fkey    Foreign Key
-->

The **YELLOW** block contains the external name for the relationships. 
 The external names are substituted for the DCT2SQL generated names when the DDL gets generated.

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_07.png)

###

The **RED** block highlights the standard external names for the NetTalk indexes related to synchronization.
 They contain a "key0_", file 4 character alphanumeric prefix, and time stamp field name or primary key identifier.

The **PURPLE** block shows the initialization values for all field. Everything gets initialized.
This simplifies the creation of good records. This is a programming convention. 
Creation of records can happen from the SQL engine or from Clarion. This takes care of two sources of creation.

Additional creation of records can also occur from other external sources. You're responsible for convention.
Uninitialed records with bad values in fields will come back and haunt you at the most inconvenient time.
So it is better to initialize everything even if you have to go the **NULL** initialization route.

The **GREEN** block are the standard NetTalk fields that help with synchronization. Pay attention to the NetTalk options.

The **YELLOW** block is a couple of keys that have duplicate entries for which the SQL indexes are not necessary.
So the SQL side descending indexes are not generated.

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_08.png)

###

This is the generic SQL work record for usage in temporary queries.

The **RED** block are the minimal counts for this generic SQL file.

The **PURPLE** block is the primary key definition.

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_09.png)

###
**Using no checkboxes, just get you a table list.**

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_51.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_52.png)

##

[Code](https://github.com/RobertArtigas/DCT2SQL) 
[Wiki](https://github.com/RobertArtigas/DCT2SQL/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###

“Mozart was visited by a prospective student one day, who told the Master, 'I want you to teach me how to write a symphony.' Mozart said, 'I think it would be best if we start with something simpler first, like Minuets.'  Indignant, the student retorted, 'But you were writing symphonies when you were 8 years old!'  Mozart calmly replied, 'Yes...but I didn't have to ask how.' <br/>
_- Chenmark blog_
##