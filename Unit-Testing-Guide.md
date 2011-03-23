## Testing C Code
* Also test with `g++` which gives more prudent warnings than the C compiler invoked by `gcc`
  * Use at least `-01` because optimization is needed to find certain types of issues such as uninitialized variables
  * For a list of warning options, see [[http://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html]]
  * `g++ -Wall -Wconversion`