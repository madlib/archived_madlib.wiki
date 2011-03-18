## Do Not edit his document!
## It's content has been moved to jira.madlib.net as Tasks or New Features
## If you want to add a new to do item do it on JIRA [[http://jira.madlib.net]]

### Madpack:
- Add info output about target db and schema during installation/updates etc.

### K-means clustering:
- DONE: Allow dense arrays as input (not SVEC only)
- DONE: Allow the method to start processing a source table w/o a "PointID" column (now it needs both PID and POSITION columns)
- Process dense arrays w/o rewriting them into SVEC.
- Implement other distance measures for k-means. 
- Fix the "goodness of fit" test to be scale, rotation and transition invariant
- Rewrite the following plpgsql stored procedure into C:
   - udf: __kmeans_bestCentroid
   - uda: __kmeans_meanPosition
- Overload main kmeans_run pl/python function with a 2nd version that takes additional dictionary argument to overwrite the algorithm constants (like: sampling_size, max_iterations, etc)

### SVD Matrix Factorisation:
- Add multi-user / multi-session support (output tables based on RUN_ID parameter).
- Modify API to take a table/view name with predefined columns, instead of table and column names as parameters.
- Add validation for all parameters.
- Overload main svdmf_run pl/python function with a 2nd version that takes additional dictionary argument to overwrite the algorithm constants (like: original_step, num_iterations, etc)
- Convert all support tables to temporary tables.

### SVEC
- Support for other base types.
- Indexing on svecs. This requires indexing capability on arrays, which is currently unsupported in GP.  

### Kernel-machines:
- Adjust documentation to our standards.
- Add support for sparse vectors (now it's only array of float8s).
- Prefix support functions with "__"
- Review API, add support for multi-user/session environment.

### Quantile:
- Convert to Python
- Add parameter validation

### Logistic Regression:
- Add measures for the goodness of fit

### Sketches
- Add raw fmsketch and mfvsketch methods, and client-side python to parse it.  This will allow the sketches to be pre-materialized and used in clients (e.g. Wrangler)