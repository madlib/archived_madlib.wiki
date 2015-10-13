## On Mac OS X

- install [Homebrew](http://brew.sh/) 
- install gcc 4.9 and create the link in `/usr/local/bin`, e.g., 
```bash
brew install gcc49
ln -s /usr/local/bin/gcc-4.9 /usr/local/bin/gcc
ln -s /usr/local/bin/g++-4.9 /usr/local/bin/g++
```
- install bison (>= 2.4) and create the link in `/usr/local/bin`. E.g., suppose the version of installed bison is 3.0.4, 
```bash
brew install bison
ln -s /usr/local/Cellar/bison/3.0.4/bin/bison /usr/local/bin/bison
```
- install flex (>= 2.5.35), create the link in `/usr/local/bin` and create the link to the header file `FlexLexer.h` in `/usr/local/include`, e.g., 
```bash
brew install flex
ln -s /usr/local/Cellar/flex/2.5.39/bin/flex /usr/local/bin/flex
ln -s /usr/local/opt/flex/include/FlexLexer.h /usr/local/include/FlexLexer.h
```
- install Pivotal HAWQ, Pivotal Greenplum Database 4.2+ or PostgreSQL (64-bit) 9.2+ with plpython support enabled. Note: plpython may not be enabled in PostgreSQL by default. E.g., 
```bash
brew install postgresql --with-python
```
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
- clone the repository to your local machine: 
```bash
git clone https://github.com/madlib/madlib.git
```
- inside the project root run the following commands
```bash
cd madlib
mkdir build
cd build
cmake ..
make
```
- install madlib in the database. In the build folder run `./src/bin/madpack -p postgres -c $USER@$PGHOST:$PGPORT_94/$PGDATABASE install`
- make sure psql works
    + run `psql`, or equivalently, `psql -d $PGDATABASE`.