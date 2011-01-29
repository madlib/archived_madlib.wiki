### Prerequisites:
The following software must be installed before proceeding with the **Installation Steps**:
1. Database: Greenplum 3.3 or higher
2. Other software: LAPACK (http://www.netlib.org/lapack/)

### Installation Steps:
These instructions assume your database is installed in `$GPHOME`, and you have sudo access to the database installation user account (default: `gpadmin`).

1. Login to the master server using `gpadmin` account and set Greenplum environment:
```bash
     $> $GPHOME/greenplum_path.sh
```

2. Make sure you have Python `setuptools` installed:
```bash
     $> cd /tmp
     $> wget http://pypi.python.org/packages/2.6/s/setuptools/setuptools-0.6c11-py2.6.egg#md5=bfa92100bd772d5a213eedd356d64086
     $> sh setuptools-0.6c11-py2.6.egg
```
**Note!** : If you are using a Mac you are probably missing WGET. In that case just copy the above link to your browser and download setuptools egg file. Then CD to the download directory and run `sh setuptools-0.6c11-py2.6.egg`.

2. Install python libraries used by the madlib installer. 
```bash
     $> $GPHOME/ext/python/bin/easy_install argparse hashlib sqlparse 
```
If you are running on PostgreSQL you may be missing pyyml & pygresql, so please run:
```bash
     $> $GPHOME/ext/python/bin/easy_install pyyml pygresql
```

3. Download and uncompress madlib-contrib repository from `https://github.com/madlib/madlib-contrib/archives/master` or use git to clone it from `git@github.com:madlib/madlib-contrib.git`.

4. Change directory to the `madlib-contrib` root and edit the `madpy/Config.yml` file to reflect your installation:
```bash
     $> vi madpy/Config.yml
```
**Note!** : If you are running PostgreSQL or Greenplum single-node installation, you only need to review `connect_args` and `target_schema`. If you are running a Greenplum multinode-cluster cluster make sure to also uncomment the following parameter for automated deployment of C shared objects on your cluster nodes `post_hook = greenplum.py`.

5. From the `madlib-contrib` directory run the Python install command. This step deploys MADlib binaries into the Python distutils framework:
```bash
     $> python setup.py install
```

6. Make sure your database and schema (target_schema) designated for MADlib in Config.yml are prepared:

    a) If the database does not exist, create it: 
```bash
     $> createdb <database_name>
```
    b) Create target_schema: 
```sql
     sql> CREATE SCHEMA <target_schema>;  
```
    c) Create database languages: 
```sql
     sql> CREATE LANGUAGE plpgsql;  
     sql> CREATE LANGUAGE plpythonu;  
```

7. Now that the python libraries are installed and the database is ready, it's time to build the database extensions and install them.  
```bash
     $> export CFLAGS="-L$GPHOME/ext/python/lib/ -L$GPHOME/lib/"
     $> export C_INCLUDE_PATH=$GPHOME/include/
     $> madpack install
```
**Note!** : If you used `post_hook = greenplum.py` you will be asked for a full path to your `host_file` to automatically deploy C shared objects on your Greenplum cluster.

8. To test your installation you can run the following command to list all the functions installed in your MADlib designated schema:
```bash
     psql -d <database_name> -c "\df <target_schema>.*"
```