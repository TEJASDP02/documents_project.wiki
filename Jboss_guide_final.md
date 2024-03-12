

# Jbosseap5.2


Here are two method of installing jboss, one is installing it as a service on the server and second is using the zip .
We are currently using the zip in the server that we are working on and using 
**./run.sh -b 0.0.0.0**   cmd to run it and access the application using the domain name configured.

### **Steps to setup jboss**  
1. Upload the zip of jbosseap5.2 in the server and unzip it using commands.
_**Note:-**_ Java 1.8/1.7  is a pre-requisite for jboss.

  2. Set the configuration for jboss according to the below link 

Link :- 




### Logs for jboss

Path is - jboss-as/server/log/server/log  
This is where all the application logs are stored 

Use cmd -  tail 0f server.log to see the live logs.



**Running jboss as a service** 

we have created init.d scripts for the jboss to be run and manage it accordingly like - start, stop, restart.  

Here is the script for the server that we are using 


—----------------------------------
```
#!/bin/bash
#chkconfig jboss


JBOSS_HOME="/home/bsharma/jbosseap5.2/jboss-eap-5.2/jboss-as"    —- set it accordingly 
JAVAPTH="/home/bsharma/jdk1.8.0_77/bin"     —-set it accordingly 
JBOSS_USER="root"

#JMX_CREDETIALS_FILE="$JBOSS_HOME/server/$JBOSS_PROFILE/conf/props/jmx-console-users.properties"
JMX_CREDETIALS_FILE="$JBOSS_HOME/server/default/conf/props/jmx-console-users.properties"
JMX_USER=$(cat $JMX_CREDETIALS_FILE | grep -v '#' | cut -d '=' -f 1 | head -n 1)
JMX_PWD="$(cat $JMX_CREDETIALS_FILE | grep -v '#' | cut -d '=' -f 2 | head -n 1 | tr -d '\r')"



 JBOSS_BIND_ADDR=${JBOSS_BIND_ADDR:-"0.0.0.0"}
# porta do JNDI service do JBoss (usada para shutdown)
  JBOSS_JNP_PORT=${JBOSS_JNP_PORT:-"1099"}

JBOSS_ADMIN_USER=${JMX_USER:-"admin"}
JBOSS_ADMIN_PWD=${JMX_PWD:-"admin"}




JBOSS_CMD_START="$JBOSS_HOME/bin/run.sh -b 0.0.0.0 "
#JBOSS_CMD_START="$JBOSS_HOME/bin/run.sh -c p1 -b 0.0.0.0"
JBOSS_CMD_STOP="$JAVAPTH/java -classpath $JBOSS_HOME/bin/shutdown.jar:$JBOSS_HOME/client/jnet.jar org.jboss.Shutdown --shutdown -s jnp://$JBOSS_BIND_ADDR:$JBOSS_JNP_PORT -u $JBOSS_ADMIN_USER -p $JBOSS_ADMIN_PWD"

case "$1" in
  start)
    sudo su - $JBOSS_USER -c "$JBOSS_CMD_START" &
    ;;
  stop)
    sudo su - $JBOSS_USER -c "$JBOSS_CMD_STOP"
    ;;
  restart)
    $0 stop
    sleep 5
    $0 start
    ;;
  *)
    echo "Usage: $0 {start|stop|restart}"
    exit 1
    ;;
esac

exit 0
```
—-----------------------------------------------------

Below is the script used for production:-

—-----------------------------------
```
#!/bin/sh
# chkconfig: 345 90 10
# description: JBoss EAP 5 Service
#
# JBoss Control Script
# To use this script run it as root - it will switch to the specified user
#
# Either modify this script for your requirements or just ensure that
# the following variables are set correctly before calling the script.


# JBoss Home
 JBOSS_HOME="/home/jboss/bfs2"
# Java Home has to be set here as well since we have multiple java versions on the server
 JAVA_HOME="/home/software/java7/jdk1.7.0_80"
# Ports Binding set
 JBOSS_SERVICE_BIND=${JBOSS_SERVICE_BIND:-"ports-default"}
# define o profile (nome da instancia) usada para iniciar o jboss
 JBOSS_PROFILE=${JBOSS_PROFILE:-"p1"}
# define o ip onde jboss farah o bind
 JBOSS_BIND_ADDR=${JBOSS_BIND_ADDR:-"0.0.0.0"}
# porta do JNDI service do JBoss (usada para shutdown)
 JBOSS_JNP_PORT=${JBOSS_JNP_PORT:-"1099"}
# LOG4J Level (FATAL ERROR WARN INFO DEBUG TRACE ALL OFF)
 JBOSS_LOG_LEVEL=${JBOSS_LOG_LEVEL:-"INFO"}
# Dir. de logs
 JBOSS_LOG_DIR=${JBOSS_LOG_DIR:-"$JBOSS_HOME/server/$JBOSS_PROFILE/log"}
# define the user under which  jboss will run, or use 'RUNASIS' to run as the current user
 JBOSS_USER=${JBOSS_USER:-"jboss"}
# clear work and tmp dirs?
 CLEAR_WORK_TMP="Y"


# Clustering Configs
# Fill these only when using profiling supporting clustering. Otherise they'll be ignored by the script
#    -g, --partition=<name>        HA Partition name (default=DefaultDomain)
#    -m, --mcast_port=<ip>         UDP multicast port; only used by JGroups
#    -u, --udp=<ip>                UDP multicast address
#    -Djboss.default.jgroups.stack=udp|udp-async|udp-sync|tcp|tcp-sync
#  CLUSTER_PARTITION=${CLUSTER_PARTITION:-"DefaultPartition"}
#  CLUSTER_JGROUPS_STACK=${CLUSTER_JGROUPS_STACK:-"udp"}
#  CLUSTER_UDP_MCAST_ADDR=${CLUSTER_UDP_MCAST_ADDR:-"228.11.11.11"}
#  CLUSTER_UDP_MCAST_PORT=${CLUSTER_UDP_MCAST_PORT:-"55225"}


# JMX Credentials
 JMX_CREDETIALS_FILE="$JBOSS_HOME/server/$JBOSS_PROFILE/conf/props/jmx-console-users.properties"
 JMX_USER=$(cat $JMX_CREDETIALS_FILE | grep -v '#' | cut -d '=' -f 1 | head -n 1)
 JMX_PWD="$(cat $JMX_CREDETIALS_FILE | grep -v '#' | cut -d '=' -f 2 | head -n 1 | tr -d '\r')"


 JBOSS_ADMIN_USER=${JMX_USER:-"admin"}
 JBOSS_ADMIN_PWD=${JMX_PWD:-"admin"}


# make sure java is in your path
 JAVAPTH=${JAVAPTH:-"$JAVA_HOME/bin"}
# define the classpath for the shutdown class
 JBOSSCP=${JBOSSCP:-"$JBOSS_HOME/bin/shutdown.jar:$JBOSS_HOME/client/jnet.jar"}


# If this will be CLUSTERED add:  -g EQP -u 239.255.100.100 -Djboss.messaging.ServerPeerID=1
JBOSSSH=${JBOSSSH:-"$JBOSS_HOME/bin/run.sh -c $JBOSS_PROFILE -b $JBOSS_BIND_ADDR"}


# get the current user
 CURRENT_USER=`whoami`


if [ "$JBOSS_USER" = "RUNASIS" -o "$JBOSS_USER" = "$CURRENT_USER"  ]; then
 SUBIT=""
else
 SUBIT="su - $JBOSS_USER -c "
 SUBIT="su -l $JBOSS_USER -c "
fi


if [ -n "$JBOSS_CONSOLE" -a ! -d "$JBOSS_CONSOLE" ]; then
 # ensure the file exists
 touch $JBOSS_CONSOLE
 if [ ! -z "$SUBIT" ]; then
   chown $JBOSS_USER $JBOSS_CONSOLE
 fi
fi


if [ -n "$JBOSS_CONSOLE" -a ! -f "$JBOSS_CONSOLE" ]; then
 echo "WARNING: location for saving console log invalid: $JBOSS_CONSOLE"
 echo "WARNING: ignoring it and using /dev/null"
 JBOSS_CONSOLE="/dev/null"
fi


#define what will be done with the console log
JBOSS_CONSOLE=${JBOSS_CONSOLE:-"/dev/null"}


JBOSS_JVM_PROP="-Djboss.service.binding.set=$JBOSS_SERVICE_BIND"
JBOSS_JVM_PROP="$JBOSS_JVM_PROP -Djboss.server.log.threshold=$JBOSS_LOG_LEVEL"
JBOSS_JVM_PROP="$JBOSS_JVM_PROP -Djboss.server.log.dir=$JBOSS_LOG_DIR"


JBOSS_CMD_START="$JBOSSSH $JBOSS_JVM_PROP"


JBOSS_CMD_STOP=${JBOSS_CMD_STOP:-"java -classpath $JBOSSCP org.jboss.Shutdown --shutdown \
                                 -s jnp://$JBOSS_BIND_ADDR:$JBOSS_JNP_PORT \
                                 -u $JBOSS_ADMIN_USER -p $JBOSS_ADMIN_PWD"}


if [ -z "`echo $PATH | grep $JAVAPTH`" ]; then
  export PATH=$PATH:$JAVAPTH
fi


if [ $# != 1  ]; then
  echo "Usage: $0 start|stop|restart|kill|status "
  exit 1
fi


if [ ! -d "$JBOSS_HOME" ]; then
  echo JBOSS_HOME does not exist as a valid directory : $JBOSS_HOME
  exit 1
fi


function cleanWorkTmp()
{
  echo "Cleaning work and tmp dirs from ${JBOSS_PROFILE}"


  rm -Rf "$JBOSS_HOME/server/${JBOSS_PROFILE}/work"
  rm -Rf "$JBOSS_HOME/server/${JBOSS_PROFILE}/tmp"
}


function jbossPID()
{
  # try get the JVM PID
  local jbossPID="x"
  jbossPID=$(ps -eo pid,cmd | grep "org.jboss.Main" | grep "${JBOSS_BIND_ADDR} " | grep "${JBOSS_PROFILE}" | grep -v grep | cut -c1-6)
  echo "$jbossPID"
}


case "$1" in
start)
  cd $JBOSS_HOME/bin


  PID=$(jbossPID)
  if [ "x$PID" = "x" ]
  then
     echo "Starting JBoss instance: $JBOSS_PROFILE bound to: $JBOSS_BIND_ADDR"
     echo $JBOSS_CMD_START
     if [ -z "$SUBIT" ]; then
        eval $JBOSS_CMD_START >${JBOSS_CONSOLE} 2>&1 &
     else
        $SUBIT "$JBOSS_CMD_START >${JBOSS_CONSOLE} 2>&1 &"
     fi
  else
     echo "JBoss instance: $JBOSS_PROFILE bound to: $JBOSS_BIND_ADDR is already running. JBoss Process ID: $PID"
  fi
  ;;
stop)
  echo "Stopping JBoss instance: $JBOSS_PROFILE bound to: $JBOSS_BIND_ADDR"


  if [ -z "$SUBIT" ]; then
      $JBOSS_CMD_STOP
  else
      $SUBIT "$JBOSS_CMD_STOP"
  fi


  sleep 10


  if [ "$CLEAR_WORK_TMP" = "Y" ]; then
     cleanWorkTmp
  fi
  ;;
kill)
  echo "trying halt the JVM process..."


  # try get the JVM PID
  PID=$(jbossPID)
  if [ "x$PID" = "x" ]
  then
     echo "JBoss instance: $JBOSS_PROFILE not runing! JVM process not found!"
  else
     echo "Killing JBoss Process ID: $PID"
     kill -9 $PID
  fi


  if [ "$CLEAR_WORK_TMP" = "Y" ]; then
     cleanWorkTmp
  fi
  ;;
restart)
  $0 stop
  $0 start
  ;;
status)
  # try get the JVM PID
  PID=$(jbossPID)
  if [ "x$PID" = "x" ]
  then
     echo "JBoss instance: $JBOSS_PROFILE not runing! JVM process not found!"
  else
     echo "JBoss instance: $JBOSS_PROFILE bound to: $JBOSS_BIND_ADDR found and running."
     echo "JBoss Process ID: $PID"
  fi
  ;;
*)
  echo "usage: $0 start|stop|restart|kill|status"
esac
```
—-----------------------------------------------------

**CMD’S used**

/etc/init.d/jboss start   —--- to start jboss

/etc/init.d/jboss stop —----- to stop jboss

/etc/init.d/jboss restart —-  to restart jboss  




**For production**

(use start/stop/status)  
/etc/init.d/jboss-p1  start  
/etc/init.d/jboss-p2  start  
/etc/init.d/jboss-p3  start  
/etc/init.d/jboss-p4  start  

