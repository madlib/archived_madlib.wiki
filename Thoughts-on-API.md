This is just a high level summary of what we need to define:

1. Simple SQL methods: no input / no output.

2. Single table scan methods (UDFs or UDAs):
   * Parameters: passed in the function call (example: column name)
   * Data Input: table/view in the FROM clause

3. Driver functions for complex algorithms:
   * Parameters: (to be defined...)
   * Data Input: table/view (to be defined...)
   * Data Output: 
     - predefined table (when the out put is small) could be just the screen too. (to be defined...)
     - new table(s) for each run in a specified schema (to be defined...)