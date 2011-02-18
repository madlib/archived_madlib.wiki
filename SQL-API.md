### 1. Introduction

The purpose of this document is to define the SQL Interface for MADlib 
algorithms. It should be used as a reference guide by MADlib developers.
    
### 2. General Naming Conventions

* Schema  
> All installed database objects should be created in the default MADlib 
schema. Always use `MADLIB_SCHEMA` as the prefix for MADlib db objects. 
This literal will be replaced during the installation with the user 
configured target schema name.
      
* Database Objects (tables, views, datatypes etc.)
  > Should be named using lower case characters separated with an underscore.      
    
* Functions/Aggregates  

  > Should be named using lower case characters separated with an underscore.
      
  > Routines specific to a particular MADlib module ideally should have an 
acronym of this module as the prefix (e.g. Naive-Bayes classification 
function can start with "nb_", multiple linear regression with "mregr_").
      
  * General purpose routines should be named without a reference to the source
module. They should be placed inside one of the support modules. Example:
function "argmax (integer key, float8 value)".
      
* Function Parameters
  Should be named using lower case characters separated with an underscore.      
    
### 3. Function name overloading:

    This applies to both single pass user defined functions (UDAs, UDFs) 
    as well as the multi-pass UDFs (driver functions).

    * Should use the overloading mechanism for different argument data types.

      Example: function F1 from module M1 can have the following versions:
      
        Text data type version:
        - madlib.m1_f1( argset1 TEXT)

        Numberic data type version:
        - madlib.m1_f1( argset1 BIGINT)
        - madlib.m1_f1( argset1 FLOAT)
        etc.
      
    * Should use the overloading mechanism for different sets of parameters.
    
      Example: if (reqarg1, ..., reqargN) is a set of required parameters for
      function F1 from module M1, then the following definitions are correct:
    
        Required argument set only version:
        - madlib.m1_f1( reqarg1, ..., reqargN)
        
        Optional argument set version:
        - madlib.m1_f1( reqarg1, ..., reqargN, optarg1, ..., optargN)
        
4) Multi-pass user defined functions (UDFs)

    * Should follow the naming conventions.
    
    * Can be overloaded, by using pl/Python wrappers around the main Python 
      function.
    
    * Input:
    
        - Parameters: 
        
          Should be supplied individually in the function call, example:            
          `SELECT madlib.m1_f1( par1 TEXT/INT/etc., par2 TEXT[]/INT[]/etc.)'
          
        - Data:
        
          Data is usually passed to the function in the form of a reference to
          a user table or a view.
    
    
    * Output:

5) Logging Style

6) Parameter Validation

7) Multi-user execution
