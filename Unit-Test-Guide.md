## How to write your unit test scripts

Unit test scripts are executed by `madpack ... install-check` command. They should perform a series of tests on some of the functions of a MADlib module. These scripts should be located in a specific directory and adhere to the following rules:

* Default location: `./modules/<module_name>/test/`
* Number of test scripts is not limited, but don't go crazy...
* Execution order (of multiple test scripts of a single module) can not be assumed or enforced.
* File names are irrelevant, but the extension should be **sql_in**, e.g. `any_name.sql_in`.
* Use MADLIB_SCHEMA as the placeholder for the schema name of MADlib objetcs (as in other SQL_IN files).
* Do not create any objects in public or any other schemas in order to avoid name clashes. Use the following pattern:
```sql
-- Setup
SET client_min_messages=warning;
DROP SCHEMA IF EXISTS madlib_installcheck CASCADE;
CREATE SCHEMA madlib_installcheck;
set search_path=madlib_installcheck,MADLIB_SCHEMA,public;

-- Test
-- <your test code>

-- Cleanup
DROP SCHEMA IF EXISTS madlib_installcheck CASCADE;
```
* When comparing some test results to known values there may be a need for a user defined error condition. This can be achieved by using `RAISE EXCEPTION` clause in a pl/pgsql block. Example:
```sql
CREATE OR REPLACE FUNCTION test_madlib_module() RETURNS void AS
$$
DECLARE
    c INT;
BEGIN
    SELECT INTO c count(*) FROM pg_class;
    IF c > 0 THEN
        RAISE EXCEPTION 'Invalid record count (%)', c; 
    END IF;
END;
$$ LANGUAGE plpgsql;
```
* Test execution results:
  * If any ERROR condition is encountered the run will stop and the result will be considered as 'FAIL'
  * If no ERROR condition occurres and the logfile does exist the result will be 'PASS'
  * In any other cases the result will be 'ERROR'
* Make sure your test scripts are comprehensive and test each and every UDF/UDA in your module.