
The image below comes from the [Verify GUID Implementation](https://github.com/RobertArtigas/DCT2SQL/wiki/Verify-GUID-Implementation) template utility.
This shows the audit for the specific **Clarion** dictionary table.

![A](https://github.com/RobertArtigas/DCT2SQL/blob/master/ImagesWiki/DCT2SQL_UTIL_GUID_61.png)

The DDL scripts that are created from the specific **Clarion** dictionary table above, are shown for the specific **SQL backend** engines below.

## Engine: Mimer
<pre>
CREATE TABLE calendar (
  ts                                       FLOAT
 ,sts                                      FLOAT
 ,dts                                      FLOAT
 ,encryptionversion                        INTEGER
 ,guid                                     CHAR(16)             NOT NULL
 ,date_update                              DATE
 ,time_update                              TIME
 ,user_update                              CHAR(20)
 ,guid_le                                  CHAR(16)
 ,active_flag                              CHAR(1)              NOT NULL
 ,le                                       CHAR(3)
 ,p_order                                  SMALLINT             NOT NULL
 ,calendar_code                            CHAR(9)
 ,calendar_name                            CHAR(240)
)
;
GO
</pre>

## Engine: MSSQL
<pre>
  --
  -- TABLE NAME: calendar [c102]
  --  FILE NAME: define.calendar [ODBC]
  --
CREATE TABLE dbo.calendar (
  ts                                       FLOAT                DEFAULT 0
 ,sts                                      FLOAT                DEFAULT 0
 ,dts                                      FLOAT                DEFAULT 0
 ,encryptionversion                        INTEGER              DEFAULT 0
 ,guid                                     CHAR(16)             NOT NULL DEFAULT ''
 ,date_update                              DATE                 DEFAULT convert(date,sysdatetime())
 ,time_update                              TIME                 DEFAULT convert(time,sysdatetime())
 ,user_update                              CHAR(20)             DEFAULT current_user
 ,guid_le                                  CHAR(16)             DEFAULT ''
 ,active_flag                              CHAR(1)              NOT NULL DEFAULT 'A'
 ,le                                       CHAR(3)              DEFAULT 'ENG'
 ,p_order                                  SMALLINT             NOT NULL DEFAULT 100
 ,calendar_code                            CHAR(9)              DEFAULT 'GRE'
 ,calendar_name                            CHAR(240)            DEFAULT 'Gregorian Calendar'
)
GO
</pre>

## Engine: MySQL
<pre>
  --
  -- TABLE NAME: calendar [c102]
  --  FILE NAME: define.calendar [ODBC]
  --
CREATE TABLE calendar (
  ts                                       FLOAT                DEFAULT 0
 ,sts                                      FLOAT                DEFAULT 0
 ,dts                                      FLOAT                DEFAULT 0
 ,encryptionversion                        INTEGER              DEFAULT 0
 ,guid                                     BINARY(16)           NOT NULL DEFAULT ''
 ,date_update                              DATE                 DEFAULT ( current_date() )
 ,time_update                              TIME                 DEFAULT ( current_time() )
 ,user_update                              CHAR(20)             DEFAULT ( current_user() )
 ,guid_le                                  BINARY(16)           DEFAULT ''
 ,active_flag                              CHAR(1)              NOT NULL DEFAULT 'A'
 ,le                                       CHAR(3)              DEFAULT 'ENG'
 ,p_order                                  SMALLINT             NOT NULL DEFAULT 100
 ,calendar_code                            CHAR(9)              DEFAULT 'GRE'
 ,calendar_name                            CHAR(240)            DEFAULT 'Gregorian Calendar'
)
;
</pre>

## Engine: PostgreSQL
<pre>
  --
  -- TABLE NAME: calendar [c102]
  --  FILE NAME: define.calendar [ODBC]
  --
CREATE TABLE define.calendar (
  ts                                       DOUBLE PRECISION     DEFAULT 0
 ,sts                                      DOUBLE PRECISION     DEFAULT 0
 ,dts                                      DOUBLE PRECISION     DEFAULT 0
 ,encryptionversion                        INTEGER              DEFAULT 0
 ,guid                                     CHAR(16)             NOT NULL DEFAULT ''
 ,date_update                              DATE                 DEFAULT current_date
 ,time_update                              TIME                 DEFAULT current_time
 ,user_update                              CHAR(20)             DEFAULT current_user
 ,guid_le                                  CHAR(16)             DEFAULT ''
 ,active_flag                              CHAR(1)              NOT NULL DEFAULT 'A'
 ,le                                       CHAR(3)              DEFAULT 'ENG'
 ,p_order                                  SMALLINT             NOT NULL DEFAULT 100
 ,calendar_code                            CHAR(9)              DEFAULT 'GRE'
 ,calendar_name                            CHAR(240)            DEFAULT 'Gregorian Calendar'
)
;
</pre>


## Engine: SQLAnywhere
<pre>
  --
  -- TABLE NAME: calendar [c102]
  --  FILE NAME: define.calendar [ODBC]
  --
CREATE TABLE calendar (
  ts                                       FLOAT                DEFAULT 0
 ,sts                                      FLOAT                DEFAULT 0
 ,dts                                      FLOAT                DEFAULT 0
 ,encryptionversion                        INTEGER              DEFAULT 0
 ,guid                                     CHAR(16)             NOT NULL DEFAULT ''
 ,date_update                              DATE                 DEFAULT current date
 ,time_update                              TIME                 DEFAULT current time
 ,user_update                              CHAR(20)             DEFAULT current user
 ,guid_le                                  CHAR(16)             DEFAULT ''
 ,active_flag                              CHAR(1)              NOT NULL DEFAULT 'A'
 ,le                                       CHAR(3)              DEFAULT 'ENG'
 ,p_order                                  SMALLINT             NOT NULL DEFAULT 100
 ,calendar_code                            CHAR(9)              DEFAULT 'GRE'
 ,calendar_name                            CHAR(240)            DEFAULT 'Gregorian Calendar'
)
;
</pre>

##

[Code](https://github.com/RobertArtigas/DCT2SQL) 
[Wiki](https://github.com/RobertArtigas/DCT2SQL/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###

"Erosion always begins at the edges. <BR/>
It never announces itself as collapse; it sneaks in as compromise. <BR/>
That’s why vigilance is not paranoia—it’s stewardship." <BR/>
_- Unknown_
##
###

"Decompression matters. <BR/>
The quiet time, the unstructured hours, are not luxuries but fuel. <BR/> 
Protect them ruthlessly, because they are the system that sustains you." <BR/>
_- Robert Greene_

##
###

**Si vis pacem, para bellum.** (If you want peace, prepare for war.) <br/>
_Epitoma Rei Militaris - Publius Flavius Vegetius Renatus_


##