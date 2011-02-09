### Config files:

* /etc/httpd/conf/httpd.conf (Apache)
* /etc/aliases (Email Lists)

### Scripts:

* /var/www/html 
* /var/www/cgi-bin

### Software:

* /opt/git 
* /opt/fecru-2.4.3 (Fisheye/Crucible)
* /opt/doxygen-1.7.2

### AutoStart: 

* Guide: [[auto-start-atlassian-fisheyecrucible|http://blog.bitcab.com/2010/02/auto-start-atlassian-fisheyecrucible-on.html]]
* /etc/init.d/fisheye
```
#!/bin/bash
# Crucible/Fisheye startup script
# chkconfig: 345 90 90
# description: Atlassian Crucible

CRUCIBLE_USER=fisheye
CRUCIBLE_HOME=/opt/fecru-2.4.3/bin

RETVAL=0
prog=crucible
pidfile=/var/lock/subsys/crucible

start() {
echo -n $"\nStarting $prog: "
if [ "x$USER" != "x$CRUCIBLE_USER" ]; then
su - $CRUCIBLE_USER -c "$CRUCIBLE_HOME/fisheyectl.sh start"
else
$CRUCIBLE_HOME/fisheyectl.sh start
fi

echo
[ $RETVAL = 0 ] && touch $pidfile
sleep 3

return $RETVAL
}
stop() {
echo -n $"\nShutting down $prog: "
if [ "x$USER" != "x$CRUCIBLE_USER" ]; then
su - $CRUCIBLE_USER -c "$CRUCIBLE_HOME/fisheyectl.sh stop"
else
$CRUCIBLE_HOME/fisheyectl.sh stop
fi

echo
rm -f $pidfile
return $RETVAL
}

case "$1" in
start)
start
;;
stop)
stop
;;
restart)
stop
sleep 10
start
;;
*)
echo "Usage: $0 {start|stop|restart}"
esac

exit 0
```