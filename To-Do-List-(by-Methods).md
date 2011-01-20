### K-means clustering:
- DONE: Allow dense arrays as input (not SVEC only)
- Allow the method to start processing a source table w/o a "PointID" column (now it needs both PID and POSITION columns)
- Implement other distance measures for k-means. 
- Fix the "goodness of fit" test to be scale, rotation and transition invariant
- Rewrite the following plpgsql stored procedure into C:
   - udf: __kmeans_bestCentroid
   - uda: __kmeans_meanPosition
- Overload main kmeans_run pl/python function with a 2nd version that takes additional dictionary argument to overwrite the algorithm constants (like: sampling_size, max_iterations, etc)

### SGD Matrix Factorisation:
- Add multi-user / multi-session support (output tables based on RUN_ID parameter).
- Modify API to take a table/view name with predefined columns, instead of table and column names as parameters.
- Add validation for all parameters.
- Overload main sgdmf_run pl/python function with a 2nd version that takes additional dictionary argument to overwrite the algorithm constants (like: original_step, num_iterations, etc)
- Convert all support tables to temporary tables.
