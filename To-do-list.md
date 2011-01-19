### K-means clustering:
   - Add support for dense arrays (now it's only SVEC)
   - Allow the method to start processing a source table w/o a "PointID" column (now it needs both PID and POSITION columns)
   - Implement other distance measures for k-means. Also in the document indicate which distance is being used (Euclidean)
   - Fix the "goodness of fit" test to be scale, rotation and transition invariant
   - Rewrite the following plpgsql stored procedure into C:
      - func: _kmeans_bestCentroid
      - agg: _kmeans_meanPosition

