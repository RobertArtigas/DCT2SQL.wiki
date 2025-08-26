There might be some additional backend engine SQL specific that you might need for initializing fields from the SQL side.
Something that returns a **UTC timestamp** and something that returns a **GUID/UUID** in 16 bytes.
I mostly work with PostgreSQL so I can show the ones that I use.
You can use them as examples to build your own for your backend using ChatGPT, Claude, or AI coder.
The internet might have additional examples available.

Over time, more scripts should make it to these Wiki pages. 
If you want to contribute something to the scripts of the supported DCT2SQL backends, your name will be listed as the contributor.
It will be appreciated, by the folks getting started on their particular SQL engine backend.

Please verify and test these scripts in your own SQL engine backend implementation.
Some of these scripts have been rewriten by ChatGPT into new scripts.

## Engine: Mimer
Created with ChatGPT by Roberto Renz from PostgreSQL example. NOT TESTED!

### ryb_sf_getelapsedtimeutc ()
 <BR/>
CREATE FUNCTION ryb_sf_getelapsedtimeutc () <BR/>
RETURNS BIGINT <BR/>
AS <BR/>
BEGIN <BR/>
    RETURN SECS_BETWEEN(TIMESTAMP '1970-01-01 00:00:00', CURRENT_TIMESTAMP(0) AT TIME ZONE UTC) * 1000; <BR/>
END; <BR/>
 <NR/>

<pre>'''
CREATE FUNCTION ryb_sf_getelapsedtimeutc () <BR/>
RETURNS BIGINT <BR/>
AS <BR/>
BEGIN <BR/>
    RETURN SECS_BETWEEN(TIMESTAMP '1970-01-01 00:00:00', CURRENT_TIMESTAMP(0) AT TIME ZONE UTC) * 1000; <BR/>
END; <BR/>
'''<pre/>



### define.ryb_sf_makeguid
 <BR/>
-- Drop existing function if it exists <BR/>
DROP FUNCTION IF EXISTS define.ryb_sf_makeguid; <BR/>
-- Optionally, create the schema if needed (depending on your permissions) <BR/>
-- CREATE SCHEMA define; <BR/>
CREATE FUNCTION define.ryb_sf_makeguid() <BR/>
    RETURNS VARCHAR(16) <BR/>
    -- You may specify DETERMINISTIC or NOT DETERMINISTIC as needed <BR/>
    MODIFIES SQL DATA <BR/>
BEGIN <BR/>
    DECLARE chars VARCHAR(36) := '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'; <BR/>
    DECLARE result VARCHAR(16) := ''; <BR/>
    DECLARE i INT := 1; <BR/>
    DECLARE pos INT; <BR/>
    REPEAT <BR/>
        -- Generate a random float between 0 and 1  <BR/>
        -- Multiply by length (36), use CEILING to get a position 1..36 <BR/>
        SET pos = CEILING(RAND() * 36); <BR/>
        SET result = result || SUBSTRING(chars FROM pos FOR 1); <BR/>
        SET i = i + 1; <BR/>
    UNTIL i > 16 END REPEAT; <BR/>
    RETURN result; <BR/>
END; <BR/>
 <BR/>

## Engine: MSSQL
Created with ChatGPT by Roberto Renz from PostgreSQL example. NOT TESTED!

### dbo.ryb_sf_getelapsedtimeutc()
 <BR/>
CREATE FUNCTION dbo.ryb_sf_getelapsedtimeutc() <BR/>
RETURNS BIGINT <BR/>
AS <BR/>
BEGIN <BR/>
    RETURN DATEDIFF_BIG(MILLISECOND, '1970-01-01 00:00:00', SYSUTCDATETIME()); <BR/>
END; <BR/>
GO <BR/>
 <BR/>

### define.ryb_sf_makeguid
 <BR/>
-- Drop if exists <BR/>
IF OBJECT_ID('define.ryb_sf_makeguid', 'FN') IS NOT NULL <BR/>
    DROP FUNCTION define.ryb_sf_makeguid; <BR/>
GO <BR/>
  <BR/>
-- Create the schema if needed <BR/>
IF NOT EXISTS (SELECT * FROM sys.schemas WHERE name = 'define') <BR/>
    EXEC('CREATE SCHEMA define'); <BR/>
GO <BR/>
  <BR/>
-- Create the function <BR/>
CREATE FUNCTION define.ryb_sf_makeguid() <BR/>
RETURNS NVARCHAR(50) <BR/>
AS <BR/>
BEGIN <BR/>
    DECLARE @chars NVARCHAR(36) = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'; <BR/>
    DECLARE @result NVARCHAR(50) = ''; <BR/>
    DECLARE @i INT = 1; <BR/>
    WHILE @i <= 16 <BR/>
    BEGIN <BR/>
        -- Random number 1–36 <BR/>
        DECLARE @pos INT = CAST(RAND(CHECKSUM(NEWID())) * 36 + 1 AS INT); <BR/>
        SET @result = @result + SUBSTRING(@chars, @pos, 1); <BR/>
        SET @i += 1; <BR/>
    END <BR/>
    RETURN @result; <BR/>
END; <BR/>
GO <BR/>
 <BR/>

## Engine: MYSQL
Created with ChatGPT by Roberto Renz from PostgreSQL example. NOT TESTED!

### ryb_sf_getelapsedtimeutc()
 <BR/>
DELIMITER // <BR/>
CREATE FUNCTION ryb_sf_getelapsedtimeutc() <BR/>
RETURNS BIGINT <BR/>
DETERMINISTIC <BR/>
BEGIN <BR/>
    RETURN UNIX_TIMESTAMP(UTC_TIMESTAMP(6)) * 1000; <BR/>
END// <BR/>
DELIMITER ; <BR/>
 <BR/>

### ryb_sf_makeguid
 <BR/>
-- Drop if exists <BR/>
DROP FUNCTION IF EXISTS ryb_sf_makeguid; <BR/>
 <BR/>
DELIMITER $$ <BR/>
 <BR/> 
CREATE FUNCTION ryb_sf_makeguid() <BR/>
RETURNS VARCHAR(16) <BR/>
DETERMINISTIC <BR/>
BEGIN <BR/>
    DECLARE chars VARCHAR(36) DEFAULT '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'; <BR/>
    DECLARE result VARCHAR(16) DEFAULT ''; <BR/>
    DECLARE i INT DEFAULT 1; <BR/>
    DECLARE pos INT; <BR/>
    WHILE i <= 16 DO <BR/>
        -- RAND() returns 0 ≤ x < 1, multiply by 36 → 0–35 <BR/>
        SET pos = FLOOR(RAND() * 36) + 1;  <BR/>
        SET result = CONCAT(result, SUBSTRING(chars, pos, 1)); <BR/>
        SET i = i + 1; <BR/>
    END WHILE; <BR/>
    RETURN result; <BR/>
END$$ <BR/>
  <BR/>
DELIMITER ; <BR/>
 <BR/>

## Engine: PostgreSQL
These script examples are from one of my PostgreSQL application databases.

### define.ryb_sf_getelapsedtimeutc()
 <BR/>
-- FUNCTION: define.ryb_sf_getelapsedtimeutc() <BR/>
-- DROP FUNCTION define.ryb_sf_getelapsedtimeutc(); <BR/>
CREATE OR REPLACE FUNCTION define.ryb_sf_getelapsedtimeutc() <BR/>
    RETURNS bigint <BR/>
    LANGUAGE 'plpgsql' <BR/>
    COST 100 <BR/>
    VOLATILE  <BR/>
AS $BODY$ <BR/>
begin
  RETURN (   SELECT (EXTRACT(EPOCH FROM (SELECT NOW() AT TIME ZONE 'UTC')) * 1000)   ); <BR/> 
end <BR/>
$BODY$; <BR/>
ALTER FUNCTION define.ryb_sf_getelapsedtimeutc() OWNER TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO res_admin; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO PUBLIC; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_getelapsedtimeutc() TO res_dba WITH GRANT OPTION; <BR/>
 <BR/>

### define.ryb_sf_makeguid()
 <BR/>
-- FUNCTION: define.ryb_sf_makeguid() <BR/>
-- DROP FUNCTION define.ryb_sf_makeguid(); <BR/>
CREATE OR REPLACE FUNCTION define.ryb_sf_makeguid() <BR/>
    RETURNS text <BR/>
    LANGUAGE 'plpgsql' <BR/>
    COST 100 <BR/>
    VOLATILE  <BR/>
AS $BODY$ <BR/>
declare <BR/>
  chars text[] := '{0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z}'; <BR/>
  result text := ''; <BR/>
  i integer := 0; <BR/>
begin <BR/>
  for i in 1..16 loop <BR/>
    result := result || chars[ceil(35 * random())]; <BR/>
  end loop; <BR/>
  return result; <BR/>
end; <BR/>
$BODY$; <BR/>
ALTER FUNCTION define.ryb_sf_makeguid() OWNER TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_makeguid() TO res_admin; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_makeguid() TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_makeguid() TO PUBLIC; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_makeguid() TO res_dba WITH GRANT OPTION; <BR/>
 <BR/>

### define.ryb_sf_random_string(integer)

 <BR/>
-- FUNCTION: define.ryb_sf_random_string(integer) <BR/>
-- DROP FUNCTION define.ryb_sf_random_string(integer); <BR/>
CREATE OR REPLACE FUNCTION define.ryb_sf_random_string(integer) <BR/>
    RETURNS text <BR/>
    LANGUAGE 'sql' <BR/>
    COST 100 <BR/>
    VOLATILE  <BR/>
AS $BODY$ <BR/>
SELECT array_to_string( ARRAY ( <BR/>
        SELECT substring( '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'  <BR/>
          FROM ( ceil(random()*62))::int FOR 1 ) <BR/>
        FROM generate_series(1, $1) <BR/>
    ), '' ) <BR/>
$BODY$; <BR/>
ALTER FUNCTION define.ryb_sf_random_string(integer) OWNER TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO res_admin; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO PUBLIC; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO res_dba WITH GRANT OPTION; <BR/>
 <BR/>

## Engine: SQLAnywhere
These have been tested out in an SQLAnywhere database and rewriten by ChatGPT.

### define.sql_sf_GetElapsedTimeUTC
 <BR/>
CREATE OR REPLACE FUNCTION "define"."sql_sf_GetElapsedTimeUTC"() <BR/>
RETURNS BIGINT  -- more natural than REAL for milliseconds <BR/>
NOT DETERMINISTIC <BR/>
BEGIN <BR/>
    DECLARE retval BIGINT; <BR/>
    -- DATEDIFF in SQL Anywhere returns an integer value directly <BR/>
    SET retval = DATEDIFF( <BR/>
        millisecond, <BR/>
        TIMESTAMP '1970-01-01 00:00:00',   -- Unix epoch <BR/>
        CURRENT UTC TIMESTAMP <BR/>
    ); <BR/>
    RETURN retval; <BR/>
END; <BR/>
 <BR/>

### define.sql_sf_MakeGUID
 <BR/>
CREATE OR REPLACE FUNCTION "define"."sql_sf_MakeGUID"() <BR/>
RETURNS CHAR(16) <BR/>
NOT DETERMINISTIC <BR/>
BEGIN <BR/>
    DECLARE retval  CHAR(16) DEFAULT ''; <BR/>
    DECLARE i       INTEGER  DEFAULT 1; <BR/>
    -- Candidate characters: A–Z then 0–9 <BR/>
    DECLARE chars   LONG VARCHAR DEFAULT 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789'; <BR/>
    DECLARE pick    INTEGER; <BR/>
    WHILE i <= 16 LOOP <BR/>
        -- RAND() ∈ [0,1); pick ∈ [1,36] <BR/>
        SET pick  = FLOOR( RAND() * 36 ) + 1; <BR/>
        SET retval = retval || SUBSTR( chars, pick, 1 ); <BR/>
        SET i = i + 1; <BR/>
    END LOOP; <BR/>
    RETURN retval; <BR/>
END; <BR/>
 <BR/>

## define.sql_sf_GetCurrentTimeInElapsedUTC
 <BR/>
CREATE OR REPLACE FUNCTION "define"."sql_sf_GetCurrentTimeInElapsedUTC"( IN "xDate" TIMESTAMP ) <BR/>
RETURNS BIGINT <BR/>
NOT DETERMINISTIC <BR/>
BEGIN <BR/>
    -- Convert the supplied local timestamp to UTC by applying the current local→UTC offset (in minutes), <BR/>
    -- then return milliseconds since the Unix epoch. <BR/>
    DECLARE epoch    TIMESTAMP DEFAULT TIMESTAMP '1970-01-01 00:00:00'; <BR/>
    DECLARE utc_ts   TIMESTAMP; <BR/>
    -- Offset = DATEDIFF(minute, local, UTC)  (typically negative in US time zones) <BR/>
    SET utc_ts = DATEADD( <BR/>
        minute, <BR/>
        DATEDIFF( minute, CURRENT TIMESTAMP, CURRENT UTC TIMESTAMP ), <BR/>
        "xDate" <BR/>
    ); <BR/>
    RETURN DATEDIFF( millisecond, epoch, utc_ts ); <BR/>
END; <BR/>
 <BR/>

##

[Code](https://github.com/RobertArtigas/DCT2SQL) 
[Wiki](https://github.com/RobertArtigas/DCT2SQL/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###
 
_Valhalla Calling - Miracle of Sound_ <br/>
 <br/>
[Verse 1] <br/>
Ships on vigor of the waves are skimming <br/>
Barren summits to the verdant plains <br/>
Each horizon is a new beginning <br/>
Rise and reign <br/>
 <br/>
Far from the Fjords and the ice cold currents <br/>
Ravens soar over new frontiers <br/>
Songs and sagas of a fate determined <br/>
Shields and spears <br/>
 <br/>
Vows of favour or the thrill of plunder <br/>
Pull together for the clan and kin <br/>
Clank of hammers and the crash of thunder <br/>
Pound within <br/>
 <br/>
[Chorus] <br/>
Oh-ho-oh <br/>
The echoes of eternity <br/>
Oh-ho-oh <br/>
Valhalla calling me <br/>
Oh-ho-oh <br/>
To pluck the strings of destiny <br/>
Oh-ho-oh <br/>
Valhalla calling me <br/>
Valhalla calling me <br/>
 <br/>
[Verse 2] <br/>
Sails a' swaying on the crimson rivers <br/>
Blood and glory in the fighting fields <br/>
Shields a' shatter into splintered timbers <br/>
Iron and steel <br/>
 <br/>
Fires are rising and the bells are ringing <br/>
Glory take us into Odin's halls <br/>
Golden glimmer and the sound of singing <br/>
Asgard's call <br/>
 <br/>
[Chorus] <br/>
Oh-ho-oh <br/>
The echoes of eternity <br/>
Oh-ho-oh <br/>
Valhalla calling me <br/>
Oh-ho-oh <br/>
To pluck the strings of destiny <br/>
Oh-ho-oh <br/>
Valhalla calling me <br/>
Valhalla calling me <br/>
 <br/>
[Bridge] <br/>
Wind and the waves will carry me <br/>
Wind and the waves will set me free <br/>
Wind and the waves will carry me <br/>
Wind and the waves will set me free <br/>
 <br/>
[Chorus] <br/>
Oh-ho-oh <br/>
The echoes of eternity <br/>
Oh-ho-oh <br/>
Valhalla calling me <br/>
Oh-ho-oh <br/>
To pluck the strings of destiny <br/>
Oh-ho-oh <br/>
Valhalla calling me <br/>
Valhalla calling me <br/>
 <br/>

##
