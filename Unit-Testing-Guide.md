## Unit Test Scripts

Unit test scripts are executed by `madpack ... install-check` command. They should perform a series of tests on some of the functions of a MADlib module. These scripts should be located in a specific directory and adhere to the following rules:

* Location: `./modules/<module_name>/test/`
* There can be any number of the test scripts, but their execution order will be random and can not be assumed.
* File names are irrelevant, but the extension should be **sql_in**, e.g. `any_name.sql_in`.
* On successful execution each script should output the following string: `<<PASS>>` including `<<` and `>>`
* When the test script finds a problem it should output the following string: `<<FAIL>>` including `<<` and `>>`