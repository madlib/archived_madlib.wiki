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

**Execution Summary**             

Each multi-pass UDF should generate a summary (TEXT) of the following form:

```
[MODULE/METHOD/FUCTION NAME] has completed.
Parameters:
 - [parameter_name] = [parameter_value] (explanation if needed)
 - ...
Results: 
 - [critical information point]
 - ...
 - [output table(s) name] 
Time elapsed: X minutes Y seconds.
```

_NOTE: it may be useful to add an option of generating this summary in XML or YML format for easy integration._

**Output Structure for Small Data Set**

When dealing with **small** output it is recommended to store it in a single predefined table located in `madlib` schema. 
This table should be created during the installation of the module and should have a Primary Key column set
to make the retrieval of the results possible and easy. See (7) for more info on the PK. 

Example summary:

```
SV Classification has completed.
Parameters:
 - input_table = my_schema.sv_train_data
 - model_id / run_id = test1
 - parallel = True
Results: 
 - 320 data points in the model
 - table: madlib.sv_model WHERE id = 'test1'
 - table: madlib.sv_results WHERE id between 'test10' and 'test11'
Time elapsed: 0 minutes 5 seconds.
```

**Output Structure for Large Data Set**

When dealing with **large** output it's better to direct it into a separate user defined table located 
in `madlib` schema. This table should be created during the execution of the function and it's name should be 
returned in the output summary for easy retrieval. This table (or set of tables) must have a unique name in order 
to avoid collisions with existing database tables. See (7) for more information on this. 

Example summary:

```
K-Means Clustering has completed.
Parameters:
 - k = 10 (number of centroids)
 - input_table = my_schema.data_set_1
 - goodness = 1 (GOF test on)
 - run_id = test1
 - output_schema = my_schema
Results: 
 - 10 centroids (goodness of fit = 2.9787570001).
 - table: my_schema.kmeans_out_centroids_test1
 - table: my_schema.kmeans_out_points_test1
Time elapsed: 0 minutes 10 seconds.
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

## 7. Multi-User and Parallel Execution
***  

* Get a Uniqe ID for output names    
The RUN_ID label can be provided by the user
as a function argument, but if not provided it should be generated automatically should be returned to the user 
at the end of the execution. 