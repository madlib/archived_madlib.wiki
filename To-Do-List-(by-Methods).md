### K-means clustering:
- DONE: Allow dense arrays as input (not SVEC only)
- Allow the method to start processing a source table w/o a "PointID" column (now it needs both PID and POSITION columns)
- Implement other distance measures for k-means. Also in the document indicate which distance is being used (Euclidean)
- Fix the "goodness of fit" test to be scale, rotation and transition invariant
- Rewrite the following plpgsql stored procedure into C:
   - func: _kmeans_bestCentroid
   - agg: _kmeans_meanPosition

### SGD Matrix Factorisation:
- Add multi-user / multi-session support (see k-means for hints - run_id).
- Modify API to take a table/view name with predefined columns.
