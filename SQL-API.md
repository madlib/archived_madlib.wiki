## 1. Introduction

The purpose of this document is to define the SQL Interface for MADlib 
algorithms. It should be used as a guide by MADlib developers. 
    
## 2. General Naming Rules

### Schema

  All database objects should be created in the default MADlib 
  schema. Use `MADLIB_SCHEMA` as the schema prefix for your tables/views/functions etc. 
  This literal will be replaced during the installation with the target schema name 
  (configured by the user in `Config.yml`). Below code examples use prefix `madlib` 
  for post-installation illustration purposes only.
      
### All Database Objects 

Applies to tables, views, functions, datatypes, operators, etc.

Should be named using lower case characters separated with an underscore.      
    
### Functions & Aggregates

* **Module specific routines** ideally should have a common acronym prefix based on the module the belong to.

_Example_: 
    * Multi-Linear Regression function: madlib.mregr_coef(...)
    * Naive-Bayes classification: madlib.nb_classify_create_view(...)
      
* **General purpose routines** should be named without a reference to the source module 
  and should be written inside one of the support modules (to be defined...). 
  
_Example_: 
    * Function returning the key of the row for which value is maximal: argmax (integer key, float8 value)
      
### Function Parameters

  Should be named using lower case characters separated with an underscore.      
    
# 3. Function name overloading:

Applies to both single pass user defined functions (UDAs, UDFs) 
as well as the multi-pass UDFs (driver functions).

### Various Data Types

Function overloading can be used for different argument data types.
Example: function F1 from module M1 can have the following versions:
      
* Text data type example:
```sql
madlib.m1_f1( argset1 TEXT)
```

* Numeric data type example:
```sql
madlib.m1_f1( argset1 BIGINT/FLOAT/etc.)
```
         
### Different Argument Sets
 
Overloading mechanism should also be used for different sets of parameters.
Example: if `(reqarg1, ..., reqargN)` is a set of required parameters for
function F1 from module M1, then the following definitions are correct:
    
* Only required arguments:
```sql
madlib.m1_f1( reqarg1, ..., reqargN)
```
        
* Required and optional arguments:
```sql
madlib.m1_f1( reqarg1, ..., reqargN, optarg1, ..., optargN)
```
        
## 4. Multi-pass user defined functions (UDFs)

* Should follow the naming conventions.    
* Follow the function overloading rules, by using pl/Python wrappers around the main Python function.
   
**4.1. Input Definition:**
    
* _Arguments:_ should be supplied individually in the function call, example:            
```sql
SELECT madlib.m1_f1( par1 TEXT/INT/etc., par2 TEXT[]/INT[]/etc.)...
```
          
* _Data:_ should be passed to the function by reference to a user table or a view, which:
 
  * Can be located in any schema as long as user executing the function has the read permissions.
  * Should be defined in the method specification, for example:
```sql
TABLE|VIEW (
  x INT, 
  y FLOAT, 
  z TEXT, 
  ... 
)
```
  * Should be validated inside the function by using helper module (to be defined - maybe plpy.py).
    
**4.2. Output Definition:**

* _Summary:_             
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

## 6. Parameter Validation

## 7. Multi-user execution
