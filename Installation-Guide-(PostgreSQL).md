## Prerequisites:
The following software must be installed before proceeding with the **Installation Steps**:

* Database: Greenplum 8.2 or higher
* Other software: LAPACK (http://www.netlib.org/lapack/)

## Installation Steps:
These instructions assume your database is installed in `$PGHOME` (example: /Library/PostgreSQL/9.0), and you have sudo access to the database installation user account (default: `postgres`).

1. Login to the server using `postgres` account and add `$PGHOME/bin` to your PATH.

2. Prepare your database and schema designated for MADlib installation:

    a) If the database does not exist, create it: 
```bash
     $> createdb <db_name>
```
    b) Create target schema (default: madlib): 
```sql
     sql> CREATE SCHEMA <schema_name>;  
```
    c) Create database languages: 
```sql
     sql> CREATE LANGUAGE plpgsql;  
     sql> CREATE LANGUAGE plpythonu;  
```

3. Make sure you have Python `setuptools` installed:
```bash
     $> cd /tmp
     $> wget http://pypi.python.org/packages/2.6/s/setuptools/setuptools-0.6c11-py2.6.egg#md5=bfa92100bd772d5a213eedd356d64086
     $> sh setuptools-0.6c11-py2.6.egg
```
Note!: If you are using a Mac you are probably missing `wget`. You can either install it or just copy the above link to your browser and download setuptools egg file. Then go to the download directory and run `sh setuptools-0.6c11-py2.6.egg`.

4. Install the following python libraries used by the madlib installer. 
```bash
     $> $GPHOME/ext/python/bin/easy_install argparse hashlib sqlparse pygresql pyyaml
```

5. Download and uncompress madlib repository from `https://github.com/madlib/madlib/archives/master` or use git to clone it from `git@github.com:madlib/madlib.git`.

6. Change directory to the `madlib` root and edit the `madpy/Config.yml` file to reflect your installation:
```bash
     $> vi madpy/Config.yml
```
    * Note #1: Make sure to verify `connect_args`.
    * Note #2: Set `target_schema` according to step 2b).

7. From the `madlib` directory run the Python install command. This step deploys MADlib libraries into the target directories:
```bash
     $> python setup.py install
```

8. Now that the python libraries are installed and the database is ready, it's time to build the database extensions and install them.  
**Note!** : If you uncommented `post_hook = greenplum.py` you will be asked for a full path to your `host_file` to automatically deploy C shared objects on your Greenplum cluster. Find your `host_file` location before running this:
```bash
     $> export C_INCLUDE_PATH=$PGHOME/include/
     $> madpack install
```

9. To test your installation you can run the following command to list all the functions installed in your MADlib designated schema:
```bash
     psql -d <db_name> -c "\df <schema_name>.*"
```

10. Done. Visit [MADlib User Documentation](http://doc.madlib.net) for more info.