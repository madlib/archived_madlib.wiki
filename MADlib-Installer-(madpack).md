* [[MADlib Installer Guide (v0.1alpha)]]

## Contents:
1. Overview 
2. Config files
3. Updating MADlib Version
4. Adding a Method to MADlib Package
5. Adding a DB Port to MADlib Package

## 1. Overview

MADlib installer consists of the following scripts and config files:
```bash
./bin/madpack          # Main madpack executable 
./config/              # Default config dir   
    Methods.yml            # list of all MADlib methods
    Ports.yml              # list of supported database ports (example: postrgres, greenplum)
    Version.yml            # MADlib version info
./python/              # General Python code dir   
    madpack/               # madpack support modules
        configyml.py           # yaml files helper
    ...
./ports/               # Port specific files
    greenplum/             # General dir for port specific code and config
        config/                # Config dir for greenplum port
            Methods.yml            # list of all MADlib methods for this port (greenplum)
        ...
```

## 2. Config files

### 2.1 Ports.yml
List of database ports supported by MADlib. Attributes:

- name   : descriptive name of the new DB port
- id     : ID of this port (used in the port specs file <id>.yml)
- dbapi2 : Python API module for this port (DBAPI2 compliant: http://www.python.org/dev/peps/pep-0249/)

Example:
```yml
ports:
    - name:   PostgreSQL
      id:     postgres
      dbapi2: pygresql.pgdb
    - name:   Greenplum DB
      id:     greenplum
      dbapi2: pygresql.pgdb
```

### 2.2 Version.yml
Keeps current MADlib version.

Example:
```yml
version: v0.1.1beta
```

### 2.3 Methods.yml
List of all MADlib methods and their dependencies. There us a default version of this file located in `./config` dir and used if no DB port specific Methods.yml exist. The port specific version (if exists) can be found in `./ports/PORTID/config` directory.

Example:
```yml
methods:
    - name:    sketch
    - name:    bayes
    - name:    k-means
      depends: ['svec']
    - name:    svec
```

portid/config/Methods.yml
List of MADlib methods and their dependencies for a specific database port.

## 3. Updating MADlib Version

To set a new release number for MADlib edit `Version.yml` file located in `./config` dir.

Example `Version.yml` file:
```
version: 0.1.0beta
```
 
## 4. Adding a Method to MADlib Package

To add a new method to MADlib installer edit `ports/[DBPortID].yml` file for each DB port that should receive the new method and add a new line. 

Example `pg90.yml` file:
```yml
...
# List of methods to compile:
methods:
    - name: sketch
    - name: profile
    - name: bayes
    - name: k-means
    - name: kernel-machines
...
```

## 5. Adding a DB Port to MADlib Package

Say, you'd like to add a new DB port to MADlib installer, for example `PostgreSQL 10.0`. Apart from creating a source code version compatibile with this DB version, you will need to:

* 4.1. Edit `Ports.yml` and add new yml element:

```yml
    - name:   PostgreSQL 10.0
      id:     pg100
      src:    pg_gp
      dbapi2: pygresql.pgdb
```

* 4.2. Create the `ports/DBport.yml` and `ports/DBport.mk` config files for the new DB port.