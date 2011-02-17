[[Thoughts on Madlib API (Nov 2010)]]

This is just a high level summary of what we need to define:

1. Single table scan methods (UDFs or UDAs):
   * Parameters: passed in the function call (example: column name)
   * Data Input: table/view in the FROM clause
   Not much to define here really.

2. Driver functions for complex algorithms:
   * Parameters: (to be defined...)
   * Data Input: table/view (to be defined...)
   * Data Output: 
     - when the out put is small it could be sent to a predefined table (madlib.<method>_results) or just to the screen. (to be defined...)
     - new table(s) for each run in a specified schema (to be defined...) - example in k-means, this works better if the result set may be large
     - we need to be careful about concurrent invocations and the way that new tables are named.

- generic type/table/column validation
- logging standards