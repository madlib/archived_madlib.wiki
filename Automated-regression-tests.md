## Goal of regressions:
The goal of this portion of the project is to generate framework for nightly mad-lib regressions. These regressions will test the integrity of the installation script and compatibility across platforms and databases.

## Platforms:
The initial version of the regression will test the library on in the following environments:
MacOS, Linux, Suse, Solaris.
Those are the platforms supported by our current QA infrastructure.

## DBs:
As the first step the regressions will be done on Greenplum. At later stages we will expand the system to postgres. 

## Current Test Infrastructure:
First step we will implement going through the installation scrip and checking log for error messages. Notification email with the message and OS name will be send to med-lib mailing list. As the step two will add tests of few selective algorithm with the focus on execution on accuracy of the results. 