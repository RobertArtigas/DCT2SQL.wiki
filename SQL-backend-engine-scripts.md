There might be some additional backend engine SQL specific that you might need for initializing fields from the SQL side.
Something that returns a UTC timestamp and something that returns a GUID/UUID.
I mostly work with PostgreSQL so I can show the ones that I use.
You can use them as examples to build your own for your backend.
The internet might have additional examples available.

## Engine: Mimer

## Engine: MSSQL

## Engine: MYSQL

## Engine: PostgreSQL
These script examples are from one of my PostgreSQL application database.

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
SELECT array_to_string( <BR/>
    ARRAY ( <BR/>
        SELECT substring( <BR/>
            '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ' <BR/>
            FROM (ceil(random()*62))::int FOR 1 <BR/>
        ) <BR/>
        FROM generate_series(1, $1) <BR/>
    ),  <BR/>
    '' <BR/>
) <BR/>
$BODY$; <BR/>
ALTER FUNCTION define.ryb_sf_random_string(integer) OWNER TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO res_admin; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO postgres; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO PUBLIC; <BR/>
GRANT EXECUTE ON FUNCTION define.ryb_sf_random_string(integer) TO res_dba WITH GRANT OPTION; <BR/>
 <BR/>

## Engine: SQLAnywhere


