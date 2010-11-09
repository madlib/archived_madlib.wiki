[[Gavin's excellent design document|doc/package_manager]] lays out a number of the issues we need to wrestle with.  We should keep updating that document as we move forward.  This wiki is for notes and discussion.

**JMH Notes, 11/9**

* There is uncertainty in the Python package management world, which includes [[pypi|http://pypi.python.org]], [[pip|http://pip.openplans.org]], and a new entrant: [[pypm|http://code.activestate.com/pypm]].  Although I suggest we embrace Python as our scripting environment, I think we'd best avoid its package managers for now.

* Python has a nice thing called [[Virtualenv|http://pypi.python.org/pypi/virtualenv]] that allows you to set up an "installation sandbox" with your own versions of stuff.  I think we should stick with this general notion if possible: allow for custom install dirs, schemas, etc.  The main gotcha is the security of C extensions, which compromise the entire DB installation.

* In linux package manager land, we pick two things: the package format (rpm vs. deb) and the repository tools (rpm, yum, apt, dpkg, up2date).

* The typical linux package managers orchestrate shell scripts, and hence we can fire up make or python at install/uninstall time.  My general inclination is to go for rpm or apt packages, but with a stylized installer harness written in python to do database access, testing, etc.  Then that harness can be extended via python inheritance to be customized to different platforms.

