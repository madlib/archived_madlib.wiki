## Prerequisites:
Software required before installing MADlib:

* Greenplum Database 3.3 or later OR PostgreSQL 8.4 or later
* LAPACK library and header files (http://www.netlib.org/lapack/):
  * Mac OSX : lapack comes preinstalled (as part of the Accelerate framework)
  * RedHat/CentOS : lapack comes with with the lapack-devel package 
  * Solaris : lapack comes with the Oracle Performance Studio
* cmake 2.6.3 or higher

## Installing from Binaries:

..coming soon!

## Installing from Source:

1. Source your database environment:
   * **Greenplum**: Login to the master node using `gpadmin` account and set Greenplum environment:
```
   . $GPHOME/greenplum_path.sh
```
   * **PostgreSQL**: Login to the database server and make sure the right pg_config is accesible, e.g.:
```
   export PATH=$PATH:/Library/PostgreSQL/9.0/bin
```

2. Download the latest MADlib source code from Beta or Master branch: https://github.com/madlib/madlib/zipball/master. Unzip it to any location. Let's call it `$MADLIB_SRC`.

3. Build MADlib package. 
<br>**NOTE!**: by default MADlib installs in `/usr/local/madlib` so if you run this as a non-root user you should chose a different directory, say $HOME/madlib. 
```
   cd $MADLIB_SRC
   # ./configure is a wrapper around cmake. As such, you can supply CMake arguments,
   # e.g., a custom installation directory:
   # ./configure -DCMAKE_INSTALL_PREFIX=$HOME/madlib
   ./configure
   cd build/
   make install
```

4. Push MADlib package to the segment nodes using Greenplum database utilities:
```
   cd $HOME
   tar -cvf ./madlib.tar ./madlib
   gpscp -f seg_host_file ./madlib.tar =:$HOME
   gpssh -f seg_host_file << EOF
      cd $HOME
      tar -xvf ./madlib.tar
      rm -f ./madlib.tar
   EOF
```

5. To install MADlib objects into a database schema (for example: host=localhost:5432, db=testdb, user=gpadmin) run:
<br>```
   $HOME/madlib/bin/madpack -p greenplum -c gpadmin@localhost:5432/testdb install
``` 

* Done. Visit [MADlib User Documentation](http://doc.madlib.net) for more info about MADlib functions.