## 1. Introduction
***
The purpose of this document is to define the SQL Interface for MADlib 
algorithms. It should be used as a guide by MADlib developers. 
    
## 2. General Naming Rules
***

### Schema

  All database objects should be created in the default MADlib 
  schema. Use `MADLIB_SCHEMA` as the schema prefix for your tables/views/functions etc. 
  This literal will be replaced during the installation with the target schema name 
  (configured by the user in `Config.yml`). Below code examples use prefix `madlib` 
  for post-installation illustration purposes only.
      
### All Database Objects 

This rule applies to tables, views, functions, function parameters, datatypes, operators, etc.

Names should have lower case characters separated with an underscore.      
    
### Functions & Aggregates

**Module specific routines** ideally should have a common acronym prefix based on the module the belong to. Example: 

 * Multi-Linear Regression function: 
```sql
madlib.mregr_coef(...)
```
 * Naive-Bayes classification: 
```sql
madlib.nb_classify_create_view(...)
```
      
**General purpose routines** should be named without a reference to the source module 
and should be written inside one of the support modules (to be defined...). Example: 

 * Function returning the key of the row for which value is maximal: 
```sql
madlib.argmax (integer key, float8 value)
```

## 3. Function Name Overloading
***      

Applies to both single pass user defined functions (UDAs, UDFs) as well as the multi-pass UDFs (driver functions).

### Different Data Types

Function overloading can be used for different argument data types.
Example: function F1 from module M1 can have the following versions:
      
* TEXT data type example:

```sql
madlib.m1_f1( argset1 TEXT)
```

* NUMERIC data type example:
```sql
madlib.m1_f1( argset1 BIGINT/FLOAT/etc.)
```

_**NOTE**: If function name overloading is not available on a particular DB platform use different function names to perform the same operations on different data types or provide conversion code/instructions for different data types._
         
### Different Argument Sets
 
Overloading mechanism should also be used for different sets of parameters.
For example, if `(reqarg1, ..., reqargN)` is a set of required parameters for
function F1 from module M1, then the following definitions would be correct:
    
* A version for required arguments only:
```sql
madlib.m1_f1( reqarg1, ..., reqargN)
```
        
* A version for both required and optional arguments:
```sql
madlib.m1_f1( reqarg1, ..., reqargN, optarg1, ..., optargN)
```

_**NOTE**: If function name overloading is not available on a particular DB platform use different function names to perform the same operations on different argument sets or use default argument values (if available)._
        
## 4. Multi-Pass User Defined Functions (UDFs)
***      

* Should follow the naming conventions described in (2).    
* Should follow the function overloading rules as described in (3). On Greenplum and PostgreSQL this can be achieved by using pl/Python wrapper UDFs around the same main Python code. 
   
### Input Definition:
    
**Arguments** should be supplied individually in the function calls, for example:            
```sql
SELECT madlib.m1_f1( par1 TEXT/INT/etc, par2 TEXT[]/INT[]/etc, ...)
```
          
**Data** should be passed to the function by reference to a user table or a view, which:
 
  * Can be located in any schema as long as database user executing the function has the read permissions.
  * Should be defined in the method documentation, for example:
```sql
TABLE|VIEW (
  col_x INT, 
  col_y FLOAT, 
  col_z TEXT
)
```
  * All columns of the input view/table which are used by the function should be validated inside the function with the help of support module (to be defined - perhaps part of plpy.py). An example of such a helper function could be:
```python
def validate_column( relation_name, column_name, data_type) returns Boolean
```
    
### Output Definition:

**Summary**             

Each
```
Finished k-means clustering.
Parameters:
 - k = 10 (number of centroids)
 - input_table = my_schema.kmeans_input_table
 - goodness = 1 (GOF test on)
 - run_id = my_test_run
 - output_schema = my_schema
Results: 
 - 10 centroids (goodness of fit = 2.9787570001).
 - table "my_schema"."kmeans_out_centroids_testrun"
 - table "my_schema"."kmeans_out_points_testrun"
Time elapsed: 0 minutes 4.335644 seconds.
```

## 5. Logging Style
***      

## 6. Parameter Validation
***      

* Simple Arguments:
  * Data Type
  * Value Range
* Table/view Reference:
  * Existance (including schema)
  * Data Size
  * Expected structure

## 7. Multi-user execution
***  

* Get a Uniqe ID for output names    
