Installation Guide for MADlib<sup>&reg;</sup>
=================

<!-- relevant  -->
<!-- MADlib-getting-started-guide -->
## Quick Start With Binaries

1. Download the MADlib binary

    - Postgres:
        * on OSX download the [.dmg binary](http://bitcast-a.v1.o1.sjc1.bitgravity.com/greenplum/MADlib/files/madlib-1.8-Darwin.dmg) from madlib.net
        * on Redhat/CentOS download the [.rpm binary](http://bitcast-a.v1.o1.sjc1.bitgravity.com/greenplum/MADlib/files/madlib-1.8-Linux.rpm) from madlib.net

    - Pivotal Greenplum Database:
        * on Redhat/CentOS download the .gppkg binary from subscribe.net

2.  Install the package at the OS level. 

    - Postgres:
        * on OSX double click the installer package
        * on Redhat / CentOS run the following as root:
            
                    yum install <madlib_package> --nogpgcheck

    - Pivotal Greenplum Database:
        * on Redhat / CentOS run the following as gpadmin

                    gppkg install <madlib_package>

3.  Ensure that the environment is setup for you database deployment and that the database is up and running.
    
    - Ensure that psql, postgres, and pg_config are in your path

            which psql
            which postgres
            which pg_config

    - Ensure that the database is started and running

            psql –c 'select version()' -c

    The above may need user/port/password setting depending on how the database has been configured.

4.  Run the MADlib deployment utility to deploy madlib into each database that you want to use it in:
    - Postgres:
  
            /usr/local/madlib/bin/madpack –p postgres

    - Pivotal Greenplum Database:

            /usr/local/madlib/bin/madpack –p greenplum

    The above may need user/port/password setting depending on how the database has been configured.

5. Test your installation to validate proper installation

    - Postgres:

              /usr/local/madlib/bin/madpack –p postgres install-check

    - Pivotal Greenplum Database:

              /usr/local/madlib/bin/madpack –p greenplum install-check

    The above may need user/port/password setting depending on how the database has been configured.


<!-- relevant -->
<!-- building-madlib-from-source -->
<!-- installation-guide -->
## Compile from source

### Prerequisites

Requirements for installing MADlib: 

- gcc 
- flex (>= 2.5.35)
- bison (>= 2.4) -- (**verify this**)
- An installed version of Pivotal HAWQ, Pivotal Greenplum Database 4.2+ or PostgreSQL (64-bit) 9.2+ with plpython support enabled. Note: plpython may not be enabled in PostgreSQL by default.

##### Single Node

_HAWQ >= 1.2, Greenplum >= 4.2 or PostgreSQL >= 9.2_

**(WIP)**


##### Multi-Node Cluster

_HAWQ >= 1.2 or Greenplum >= 4.2 on Red Hat / CentOS Linux_

**(WIP)**

### Installing MADlib
In the `$MADLIB_ROOT` run the following commands
```bash
mkdir build
cd build
cmake ..
make
```

### Deploying MADlib

Steps to follow: 

1. Set environment variables for postgres, in particular, `$PGHOST`, `PGDATA`, `$PGPORT_94` and `$PGDATABASE`. For example, create the folder `database` in your `$HOME` and set those variables as follows,
    - set environment variables for postgres, in particular, `$PGHOST`, `PGDATA`, `$PGPORT_94` and `$PGDATABASE`. For example, create the folder `database` in your `$HOME` and set those variables as follows,
    ```bash
    export PGHOME_94=$HOME/database/binaries/pg94
    export PGDATA_94=$HOME/database/data/pg94
    export PGPORT_94=5094
    export PGHOME=$PGHOME_94
    export PGDATA=$PGDATA_94
    export PGPORT=$PGPORT_94
    export MASTER_HOSTNAME=127.0.0.1
    export PGHOST=$MASTER_HOSTNAME
    export PGDATABASE=madlibtest
    ```
    - finish creating the datbabase: `initdb`
    - start a PostgreSQL server: `pg_ctl -D $PGDATA -l /tmp/pg94_log start`
    - create a new PostgreSQL database: `createdb $PGDATABASE`
2. Install MADlib into the database with MADlib package manager `madpack` located under `$BUILD_ROOT/src/bin`. In this case, `$BUILD_ROOT` is just `$MADLIB_ROOT/build` since we `make` everything inside the `build` folder.
    - to install, run `$BUILD_ROOT/src/bin/madpack -p postgres -c $USER@$PGHOST:$PGPORT_94/$PGDATABASE install`
    - to make sure that the installation is successful, run `$BUILD_ROOT/src/bin/madpack -p postgres -c $USER@$PGHOST:$PGPORT_94/$PGDATABASE install-check`
    - for more information on the usage of `madpack`, run `$BUILD_ROOT/src/bin/madpack --help`

