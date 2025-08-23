
## Engine: Mimer

## Engine: MSSQL

## Engine: MYSQL

## Engine: PostgreSQL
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
### define.ryb_sf_random_string(integer)

## Engine: SQLAnywhere


