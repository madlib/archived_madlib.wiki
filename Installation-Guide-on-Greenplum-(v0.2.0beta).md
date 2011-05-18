## Prerequisites:
Software required before installing MADlib:

* Greenplum Database 3.3 or later
* LAPACK library and header files (http://www.netlib.org/lapack/):
  * Mac OSX : lapack comes preinstalled (as part of the Accelerate framework)
  * RedHat/CentOS : lapack comes with with the lapack-devel package 
  * Solaris : lapack comes with the Oracle Performance Studio

These instructions assume your database is installed in `$GPHOME`, and you have sudo access to the database installation user account (default: `gpadmin`).

## Installation from Binaries:

..coming soon!

## Installation from Source:

* Login to the master node using `gpadmin` account and set Greenplum environment:

  ```
  . $GPHOME/greenplum_path.sh
  ```

* Download the latest MADlib source code from Beta or Master branch: https://github.com/madlib/madlib/zipball/master. Unzip it to any location. Let's call it `$MADLIB_SRC`.

* Build MADlib package. 

  **Note!**: by default MADlib installs is `/usr/local/madlib` so if you run this as a non-root user you should chose a different directory, say $HOME/madlib. 

```
   cd $MADLIB_SRC
   ./configure
   cd build/
   cmake -DCMAKE_INSTALL_PREFIX=$HOME/madlib ../src # If you use root account this step can be omitted.
   make
   make install
```

* To install MADlib objects into a database schema:

Let's say you want to install MADlib objects into database DBTEST running on LOCALHOST port 5432 as user GPADMIN into the  default schema (madlib).

```bash
   $HOME/madlib/bin/madpack -p greenplum -c gpadmin@localhost:5432/testdb install
``` 

* To uninstall MADlib objects from a database schema:

  **!WARNING**: This step will drop the designated schema and all other database objects dependent on it.

```bash
   $HOME/madlib/bin/madpack -p greenplum -c gpadmin@localhost:5432/testdb uninstall
``` 

* To check the version of your MADlib tools and database objects run:

```bash
   $HOME/madlib/bin/madpack -p greenplum -c gpadmin@localhost:5432/testdb version
``` 

* Done. Visit [MADlib User Documentation](http://doc.madlib.net) for more info about MADlib functions.