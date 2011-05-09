* [[MADlib Installer Guide (v0.1alpha)]]

## Contents:
1. Overview 
2. Updating MADlib Version
3. Adding a Method to MADlib Package
4. Adding a DB Port to MADlib Package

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
        configyml.py       # yaml files helper
    ...
./ports/               # Port specific files
    greenplum/             # General dir for port specific code and config
        config/                # Config dir for greenplum port
            Methods.yml            # list of all MADlib methods for this port (greenplum)
        ...
```

### 1.1. Config files:

* **Ports.yml** - list of DB ports that MADlib will be compiled for.
* **Version.yml** - current MADlib version.
* **ports/_DBPortID_.yml** - list of the MADlib methods supported by DBPortID (eg. pg90.yml).
* **ports/_DBPortID_.mk** - Makefile template for a specific DB port (eg. pg90.mk).

## 2. Updating MADlib Version

To set a new release number for MADlib edit `Version.yml` file located in `./config` dir.

Example `Version.yml` file:
```
version: 0.1.0beta
```
 
## 3. Adding a Method to MADlib Package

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

## 4. Adding a DB Port to MADlib Package

Say, you'd like to add a new DB port to MADlib installer, for example `PostgreSQL 10.0`. Apart from creating a source code version compatibile with this DB version, you will need to:

* 4.1. Edit `Ports.yml` and add new yml element:

```yml
    - name:   PostgreSQL 10.0
      id:     pg100
      src:    pg_gp
      dbapi2: pygresql.pgdb
```

* 4.2. Create the `ports/DBport.yml` and `ports/DBport.mk` config files for the new DB port.