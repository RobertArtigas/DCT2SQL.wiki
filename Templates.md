The templates generally have some common features. They will warn you if a table does not have a primary single-field-key. 
You might want to choose to fix and test the changes while you are still running on the ISAM,
before you start doing your conversion.

Some templates might become more critical as you implement GUIDs for scalability purposes. 
Your constraints and rules in your dictionary become more important as you get bigger and scale.

## SQL Pre-Conversion

These templates are the check and audit verifications that you should attempt to run, before conversion.
If you have done a few conversions from ISAM to SQL, experience will have taught you to get your ISAM dictionary as clean as possible.
That is the "why" reason these before conversion AUDIT templates exist. 

There has been "some" cleaning up of every ISAM dictionary that has been converted to an SQL engine, by everyone that has provided feedback.

### Verify GUID Implementation

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_04.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_05.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_06.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_07.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_08.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_09.png)

### Verify Data Load Order

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_04.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_05.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_06.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DLO_07.png)

### Verify Table PREFIX Order

Please note that this template is the only one currently that will show you the ALIAS in your dictionary. The prefix has to be unique. This is where some discipline and internal standards for your dictionary makes a big difference.

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_PREFIX_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_PREFIX_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_PREFIX_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_PREFIX_04.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_PREFIX_12.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_PREFIX_14.png)


### Verify FILE information

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_FILE_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_FILE_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_FILE_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_FILE_04.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_FILE_05.png)



### Check RESERVED words

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_RESERVED_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_RESERVED_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_RESERVED_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_RESERVED_04.png)

### Check DUPLICATE table keys

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DUPKEYS_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DUPKEYS_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DUPKEYS_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_DUPKEYS_04.png)

### Check XREF field names

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_FIELDS_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_FIELDS_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_FIELDS_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_FIELDS_04.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_FIELDS_05.png)

### Check XREF key names

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_KEYS_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_KEYS_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_KEYS_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_KEYS_04.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_XREF_KEYS_05.png)


### Check LENGTHS of names

###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_LENGTHS_01.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_LENGTHS_02.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_LENGTHS_03.png)
###
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_LENGTHS_04.png)
![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_LENGTHS_05.png)

## SQL Conversion

[Engine: Mimer](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-Mimer) <BR/>
[Engine: MSSQL](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-MSSQL) <BR/>
[Engine: MySQL](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-MySQL) <BR/>
[Engine: PostgreSQL](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-PostgreSQL) <BR/>
[Engine: SQLAnywhere](https://github.com/RobertArtigas/DCT2SQL/wiki/Engine:-SQLAnywhere) <BR/>

## SQL Post-Conversion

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