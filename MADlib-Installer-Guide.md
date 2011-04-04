* [[MADlib Installer Guide (v0.1alpha)]]

## Contents:
1. Installer Overview 
2. Updating MADlib Version
2. Adding a Method to MADlib Package
3. Adding a DB Port to MADlib Package

# 1. Installer Overview

MADlib installer consists of the config files and scripts located in `./config` directory:
```bash
./config/
   Ports.yml
   Version.yml
   madpack/
      build.py
      configyml.py
      ...
   ports/
      pg90.yml
      pg90.mk
      gp40.yml
      gp40.mk
      ...
```

## 1.1. Config files:

* **Ports.yml** - list of DB ports that MADlib will be compiled for.
* **Version.yml** - current MADlib version.
* **ports/[DBPortID].yml** - list of the MADlib methods supported by DBPortID (eg. pg90.yml).
* **ports/[DBPortID].mk** - Makefile template for a specific DB port (eg. pg90.mk).