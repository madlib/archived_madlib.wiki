[updated 12/12/2010 - suggestions are welcome]

1. Coding:
    * Core functionality (SQL, C, Python)
    * Packaging and migrations (follow: [[PackMan notes|https://github.com/madlib/madlib-contrib/wiki/PackMan]])
2. Documentation (using Doxygen tags):
    * User guide (use @namespace tag >> see [[http://doc.madlibrary.org]])
    * Dev reference ([[http://devdoc.madlibrary.org]])
3. Write unit tests:
    * Use PGXS regression tests 
      * ([[Notes from PostgreSQL.org|http://www.postgresql.org/docs/9.0/static/xfunc-c.html]]) 
      * see example in the sketch method
4. Schedule code reviews (use Caleb, Gavin for now, unless you know someone else can help):
    * Initial code review on whole files.
    * Further code review on full files or specific commits.
5. Integration testing and QA:
    * Ask someone (you can open a gitgub issue for tracking purposes)
    * We are looking for resources.