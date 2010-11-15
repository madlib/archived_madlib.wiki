[[Gavin's excellent design document|https://github.com/madlib/madlib-contrib/tree/master/doc/package_manager/]] lays out a number of the issues we need to wrestle with.  We should keep updating that document as we move forward.  This wiki is for notes and discussion.

**JMH Notes, 11/9**

* We have a basic fork in the road: OS package manager, or scripting-language (i.e. Python) package manager.  The former will make it annoying to port to OS X and other platforms.  The latter is annoying because Python has a bad ecosystem for package management (relative to, say, Perl and Ruby.)

* There is uncertainty in the Python package management world, which includes [[pypi|http://pypi.python.org]], [[pip|http://pip.openplans.org]], and a new commercial entrant: [[pypm|http://code.activestate.com/pypm]].  Looks like pypm is only available as part of ActivePython, so it's a non-starter.  There is a plan to add some new distutils version in the upcoming version of Python.  So pip is probably the best choice for now, but there's lots of churn.

* As an aside, python has a nice thing called [[Virtualenv|http://pypi.python.org/pypi/virtualenv]] that allows you to set up an "installation sandbox" with your own versions of stuff.  I think we should stick with this general notion if possible: allow for custom install dirs, schemas, etc.  The main gotcha is the security of C extensions, which compromise the entire DB installation.

* In linux package manager land, we pick two things: the package format (rpm vs. deb) and the repository tools (rpm, yum, apt, dpkg, up2date).  Sounds like rpm is the winner for enterprise installations, and likely the right choice if we go that route.

* The typical linux package managers orchestrate shell scripts, and hence we can fire up make or python at install/uninstall time.  My general inclination is to go for rpm or apt packages, but with a stylized installer harness written in python to do database access, testing, etc.  Then that harness can be extended via python inheritance to be customized to different platforms.

* I sure would like to support OS X without having to support two package managers.  It's only really important at the low end, so we could abandon it, but that would bum me out.


** Followup, end of 11/9 **

* It's trivial to set up an RPM or whatnot.  The issue is to write an *installer* framework once we're local -- something to replace the usual "configure;make install" commands.  I.e. a simple standard for scripting or config-files that will connect to the DBMS, run SQL scripts, shovel files off to remote nodes, etc. Then we need to be able to detect *what we've installed in the database*.  This requires something like Rails' config/database.yml to connect, and maybe something like Rails migrations to do install/uninstall. Maybe we look at Django?

* Django is standardizing on a migrations package called South.  That's fine, but more than we need.  We don't really need migrations in full, in the sense that we don't need to rollback to arbitrary past states.  We just want a couple simple things:
  * The DBMS should be self-documenting w.r.t. the madlib version currently installed, so the installer can interrogate and see what's there.
  * Like migrations, we need a framework for uninstall scripts that complement install scripts.  This can be a simple coding convention, I think, perhaps by subclassing in Python.
  * See [[this link|http://docs.djangoproject.com/en/dev/topics/db/sql/#executing-custom-sql-directly]] for discussion/examples on using Django for raw DB connectivity.
* Maybe the [[Python DB:API|http://www.python.org/dev/peps/pep-0249/]] is sufficiently standard that we can count on people knowing how to configure their DBMS with it?

** Short-term plan **

Using South as a syntax model, write a standalone template for invertable SQL installations.  Once that works, try an rpm that builds, installs, and uninstalls profile and sketch.  Then break it down to separate methods: do the same for just sketch, and then for just profile (but profile requires sketch and drags it in as a dependency.)