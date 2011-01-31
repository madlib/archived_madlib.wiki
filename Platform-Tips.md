## Solaris 5.10

 *   gcc 3.4.3 (sic!, shipped with Solaris 10)
 *   Oracle Solaris Studio 12.2 (freely available)
    *   This provides liblapack as part of libsunperf
 *   Some patches (attached, also as note to self):
    *   By default, gcc on Solaris is setup to pass option "-z text" to the linker when "-shared" is present. From briefly glancing over the man pages I think this is wrong. We therefore override the specs.
    *   There is a bug in the Sun/Oracle-provided math_c99.h, see http://gcc.gnu.org/PR19933, requiring a patch in our student.c