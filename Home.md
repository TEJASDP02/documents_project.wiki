# Database postgres

***




## **Installation**

Install postgres13 on linux  
https://linux.how2shout.com/how-to-install-postgresql-13-on-ubuntu-22-04-lts-linux/
``` 
 sudo apt update && sudo apt upgrade  
 curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/apt.postgresql.org.gpg >/dev/null

 echo "deb [arch=amd64] http://apt.postgresql.org/pub/repos/apt/ jammy-pgdg main" | sudo tee /etc/apt/sources.list.d/postgresql.list
 deb [arch=amd64] http://apt.postgresql.org/pub/repos/apt/ jammy-pgdg main

 sudo apt update

 sudo apt install postgresql-13`
 systemctl status postgresql`
 sudo systemctl start postgresql`
 sudo systemctl stop postgresql`

 sudo passwd postgres    ----  ****  --  any passwd

 su - postgres

```
```postgres@user:~$ createuser username     ----------  create any user or set it default to postgres

postgres@user:~$ psql

psql (14.10 (Ubuntu 14.10-0ubuntu0.22.04.1))

Type "help" for help.
```
```postgres= create database aurorads003;

CREATE DATABASE

postgres=# \l
```

``` 
                             List of databases
    Name     |  Owner   | Encoding | Collate | Ctype |   Access privileges   
-------------+----------+----------+---------+-------+-----------------------
 aurorads003 | postgres | UTF8     | en_IN   | en_IN | 
 postgres    | postgres | UTF8     | en_IN   | en_IN | 
 template0   | postgres | UTF8     | en_IN   | en_IN | =c/postgres          +
             |          |          |         |       | postgres=CTc/postgres
 template1   | postgres | UTF8     | en_IN   | en_IN | =c/postgres          +
             |          |          |         |       | postgres=CTc/postgres
(4 rows)
```

```postgres=# \q
postgres@user:~$ exit
logout
```
## **access DB on server** 

```
sudo -i -u postgres psql
passwd  *******
username – postgres
```

to access it locally use pgadmin and use ssh tunneling 
```
cmds-- ssh -L port:localhost:port_of_db username@ipdserver  -----ssh tunneling
```

after accessing db you can perform the required queries!

### **Connectivity check** 

To check if your PostgreSQL database server is running and accepting connections, you can use the pg_isready command or try connecting using psql. Here are examples:

a) cmd:-  
```
pg_isready -h localhost -p 5432
```
This command will check if the PostgreSQL server on localhost and port 5432 is ready to accept connections.

b) cmd :-
```
 psql -h localhost -p 5432 -U postgres -d database_name
```
This command will attempt to connect to the specified database.

Ex :- 
```
psql -h localhost -p 5432 -U postgres -d aurorads0003  
Password for user postgres:

psql (13.13)
Type "help" for help.
```
—--  above result shows connection is successful —--


### **DB configuration**
```
/var/lib/pgsql/13/data/


# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     md5
# IPv4 local connections:
host    all             all             192.168.0.1/24          trust
host    all             all             192.168.0.20/32         trust
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
##host    all           all                                     md5
# Allow From Outside IP Addresses
# 
host    all             all             ip/32                   md5
# 
host    all             all             9ip/32                  md5

#
host    all             all            ip/32                    trust

# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            md5
host    replication     all             ::1/128                 md5
#host    all            all                                     md5
```
Authentication is md5   earlier it was scram,
changed  to md5 from scram  because connectivity issue/error was there .

### **Connectivity error with postgres** 
```
Caused by: javax.resource.ResourceException: Unable to get managed connection for aurorads0003
	at org.jboss.resource.connectionmanager.BaseConnectionManager2.getManagedConnection(BaseConnectionManager2.java:441)
	at org.jboss.resource.connectionmanager.TxConnectionManager.getManagedConnection(TxConnectionManager.java:424)
	at org.jboss.resource.connectionmanager.BaseConnectionManager2.allocateConnection(BaseConnectionManager2.java:496)
	at org.jboss.resource.connectionmanager.BaseConnectionManager2$ConnectionManagerProxy.allocateConnection(BaseConnectionManager2.java:941)
	at org.jboss.resource.adapter.jdbc.WrapperDataSource.getConnection(WrapperDataSource.java:96)
	... 70 more
Caused by: org.jboss.resource.JBossResourceException: Could not create connection; - nested throwable: (org.postgresql.util.PSQLException: The authentication type 10 is not supported. Check that you have configured the pg_hba.conf file to include the client's IP address or subnet, and that it is using an authentication scheme supported by the driver.)


Caused by: org.postgresql.util.PSQLException: The authentication type 10 is not supported. Check that you have configured the pg_hba.conf file to include the client's IP address or subnet, and that it is using an authentication scheme supported by the driver.
```

**Solution:-** This issue is related to PostgreSQL's Host-Based Authentication (pg_hba.conf). The error suggests that the authentication type is not supported or recognized.


**Here are the steps to resolve this issue:**

1.Check pg_hba.conf:

 Locate the pg_hba.conf file on your PostgreSQL server. The file is usually located in the PostgreSQL data directory.
 Edit the pg_hba.conf file and make sure it allows connections from the client's IP address.

2.Update Authentication Method:

  Ensure that the authentication method used in pg_hba.conf is supported by the PostgreSQL driver and is correctly configured. Common 
  methods include trust, md5, or password.


_**Note**_ :- Md5 hash passwords are used in security database (md5 musy be used in postgres configurations)

3.Restart PostgreSQL:

    After making changes to pg_hba.conf, restart the PostgreSQL service to apply the changes.
4.if the issue persist --- Verify JDBC URL:

  Ensure that the JDBC URL in your persistence.xml is correct. The URL should include the correct port, database name, and any other 
 parameters.

### **Example persistence.xml properties:**
```
<property name="hibernate.connection.url" value="jdbc:postgresql://localhost:5432/aurorads0003"/>
<property name="hibernate.connection.driver_class" value="org.postgresql.Driver"/>
<property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect"/>
```

_**Note:-**_
Make sure that the authentication method in pg_hba.conf matches the method configured in your JDBC URL (md5 above).

### **Queries** executed for changing to md5 authentication from scram-sha
```
postgres=# SELECT usename,passwd FROM pg_shadow WHERE usename= 'postgres'; 
 usename  |                                                                passwd                                                                 
----------+---------------------------------------------------------------------------------------------------------------------------------------
 postgres | SCRAM-SHA-256$4096:I50ck4rQEZ0JRW6EKnK+nw==$9xgUF69ZG7+qH+vGwADpvNpGbLZ3i9hVt7eQyVbpRws=:51zU1UxOoBruj2PVhqq38wRdqCCtgoJKR4UTTxmylwY=
(1 row)

postgres=# ALTER USER postgres WITH PASSWORD 'type_passwd_here';
ALTER ROLE
postgres=# SELECT usename,passwd FROM pg_shadow WHERE usename= 'postgres'; 
 usename  |               passwd                
----------+-------------------------------------
 postgres | md51e74d60cd6a61654bc3e096f3afc96ed
(1 row)
```


--------------------------------------------------------------------------------------------------------------------------------------------
**postgresql.conf**(/var/lib/pgsql/data)


#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -
```
listen_addresses = '*'			# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
#superuser_reserved_connections = 3	# (change requires restart)
#unix_socket_directories = '/var/run/postgresql, /tmp'	# comma-separated list of directories
					# (change requires restart)
#unix_socket_group = ''			# (change requires restart)
#unix_socket_permissions = 0777		# begin with 0 to use octal notation
					# (change requires restart)
#bonjour = off				# advertise server via Bonjour
					# (change requires restart)
#bonjour_name = ''			# defaults to the computer name
					# (change requires restart)
```

# - TCP settings -

### see "man tcp" for details
```
#tcp_keepalives_idle = 0		# TCP_KEEPIDLE, in seconds;
					# 0 selects the system default
#tcp_keepalives_interval = 0		# TCP_KEEPINTVL, in seconds;
					# 0 selects the system default
#tcp_keepalives_count = 0		# TCP_KEEPCNT;
					# 0 selects the system default
#tcp_user_timeout = 0			# TCP_USER_TIMEOUT, in milliseconds;
					# 0 selects the system default
```

# - Authentication -
```
#authentication_timeout = 1min		# 1s-600s
password_encryption = md5      # md5 or scram-sha-256 --- this must be set accd to requirement  
#db_user_namespace = off

# GSSAPI using Kerberos
#krb_server_keyfile = 'FILE:${sysconfdir}/krb5.keytab'
#krb_caseins_users = off
```



### use below configuration for SSL 

1. create .crt and .key file and upload on the server and specify here
# - SSL -
```
#ssl = off
#ssl_ca_file = ''
#ssl_cert_file = 'server.crt'
#ssl_crl_file = ''
#ssl_key_file = 'server.key'
#ssl_ciphers = 'HIGH:MEDIUM:+3DES:!aNULL' # allowed SSL ciphers
#ssl_prefer_server_ciphers = on
#ssl_ecdh_curve = 'prime256v1'
#ssl_min_protocol_version = 'TLSv1.2'/ TLSv1.3
#ssl_max_protocol_version = ''
#ssl_dh_params_file = ''
#ssl_passphrase_command = ''
#ssl_passphrase_command_supports_reload = off
```

**how to take dump of DB**
```
database pg_dump

pg_dump -U postgres -h localhost -d aurorads0003 -F c -f aurorads0003.dump
Password: 
```

**restore of DB**
```
database pg_dump

pg_restore -U postgres -h localhost -d aurorads0003 -F c -c -v -f aurorads0003.dump
Password: 
```










































## **Installation**

**Install postgres13 on linux**  
https://linux.how2shout.com/how-to-install-postgresql-13-on-ubuntu-22-04-lts-linux/

``` 
sudo apt update && sudo apt upgrade
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/apt.postgresql.org.gpg >/dev/null

echo "deb [arch=amd64] http://apt.postgresql.org/pub/repos/apt/ jammy-pgdg main" | sudo tee /etc/apt/sources.list.d/postgresql.list
deb [arch=amd64] http://apt.postgresql.org/pub/repos/apt/ jammy-pgdg main

sudo apt update

sudo apt install postgresql-13
systemctl status postgresql
sudo systemctl start postgresql
sudo systemctl stop postgresql

sudo passwd postgres    ----  ****  --  any passwd

su - postgres
```
```
postgres@user:~$ createuser username     ----------  create any user or set it default to postgres
postgres@user:~$ psql
psql (14.10 (Ubuntu 14.10-0ubuntu0.22.04.1))
Type "help" for help.

postgres=# create database aurorads003;
CREATE DATABASE
postgres=# \l
```


```                        List of databases
    Name     |  Owner   | Encoding | Collate | Ctype |   Access privileges   
-------------+----------+----------+---------+-------+-----------------------
 aurorads003 | postgres | UTF8     | en_IN   | en_IN | 
 postgres    | postgres | UTF8     | en_IN   | en_IN | 
 template0   | postgres | UTF8     | en_IN   | en_IN | =c/postgres          +
             |          |          |         |       | postgres=CTc/postgres
 template1   | postgres | UTF8     | en_IN   | en_IN | =c/postgres          +
             |          |          |         |       | postgres=CTc/postgres

(4 rows)
```
```postgres=# \q
postgres@user:~$ exit
logout
```

**access DB on server** 
```
sudo -i -u postgres psql
passwd  *******
username – postgres
```

to access it locally use pgadmin and use ssh tunneling 

```
cmds-- ssh -L port:localhost:port_of_db username@ipdserver  -----ssh tunneling
```
after accessing db you can perform the required queries!


**DB configuration**
```
/var/lib/pgsql/13/data/


# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     md5
# IPv4 local connections:
host    all             all             192.168.0.1/24          trust
host    all             all             192.168.0.20/32         trust
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
##host    all             all                                   md5
# Allow From Outside IP Addresses
# 
host    all             all             ip/32         md5
# 
host    all             all             9ip/32        md5

#
host    all             all            ip/32          trust

# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            md5
host    replication     all             ::1/128                 md5
#host    all            all                                    md5
```


authentication is md5 earlier it was scram,
changed  to md5 from scram  because connectivity issue/error was there .

**Connectivity error with postgres** 
```
Caused by: javax.resource.ResourceException: Unable to get managed connection for aurorads0003
	at org.jboss.resource.connectionmanager.BaseConnectionManager2.getManagedConnection(BaseConnectionManager2.java:441)
	at org.jboss.resource.connectionmanager.TxConnectionManager.getManagedConnection(TxConnectionManager.java:424)
	at org.jboss.resource.connectionmanager.BaseConnectionManager2.allocateConnection(BaseConnectionManager2.java:496)
	at org.jboss.resource.connectionmanager.BaseConnectionManager2$ConnectionManagerProxy.allocateConnection(BaseConnectionManager2.java:941)
	at org.jboss.resource.adapter.jdbc.WrapperDataSource.getConnection(WrapperDataSource.java:96)
	... 70 more
Caused by: org.jboss.resource.JBossResourceException: Could not create connection; - nested throwable: (org.postgresql.util.PSQLException: The authentication type 10 is not supported. Check that you have configured the pg_hba.conf file to include the client's IP address or subnet, and that it is using an authentication scheme supported by the driver.)


Caused by: org.postgresql.util.PSQLException: The authentication type 10 is not supported. Check that you have configured the pg_hba.conf file to include the client's IP address or subnet, and that it is using an authentication scheme supported by the driver.
```

_**Solution:-**_ This issue is related to PostgreSQL's Host-Based Authentication (pg_hba.conf). The error suggests that the authentication type is not supported or recognized.

**Here are the steps to resolve this issue:**

1.Check pg_hba.conf:

 Locate the pg_hba.conf file on your PostgreSQL server. The file is usually located in the PostgreSQL data directory.
 Edit the pg_hba.conf file and make sure it allows connections from the client's IP address.

2.Update Authentication Method:

  Ensure that the authentication method used in pg_hba.conf is supported by the PostgreSQL driver and is correctly configured. Common 
  methods include trust, md5, or password.


Note :- Md5 hash passwords are used in security database (md5 musy be used in postgres configurations)

3.Restart PostgreSQL:

After making changes to pg_hba.conf, restart the PostgreSQL service to apply the changes.

4.if the issue persist --- Verify JDBC URL:

Ensure that the JDBC URL in your persistence.xml is correct. The URL should include the correct port, database name, and any other 
 parameters.

Example persistence.xml properties:

<property name="hibernate.connection.url" value="jdbc:postgresql://localhost:5432/aurorads0003"/>
<property name="hibernate.connection.driver_class" value="org.postgresql.Driver"/>
<property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect"/>

_**Note:-**_
Make sure that the authentication method in pg_hba.conf matches the method configured in your JDBC URL (md5 above).


### **Queries** executed for changing to md5 authentication from scram-sha
```
postgres=# SELECT usename,passwd FROM pg_shadow WHERE usename= 'postgres'; 
 usename  |                                                                passwd                                                                 
----------+---------------------------------------------------------------------------------------------------------------------------------------
 postgres | SCRAM-SHA-256$4096:I50ck4rQEZ0JRW6EKnK+nw==$9xgUF69ZG7+qH+vGwADpvNpGbLZ3i9hVt7eQyVbpRws=:51zU1UxOoBruj2PVhqq38wRdqCCtgoJKR4UTTxmylwY=
(1 row)

postgres=# ALTER USER postgres WITH PASSWORD 'type_passwd_here';
ALTER ROLE
postgres=# SELECT usename,passwd FROM pg_shadow WHERE usename= 'postgres'; 
 usename  |               passwd                
----------+-------------------------------------
 postgres | md51e74d60cd6a61654bc3e096f3afc96ed
(1 row)
```

--------------------------------------------------------------------------------------------------------------------------------------------
**postgresql.conf**(/var/lib/pgsql/data)

#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

```plaintext
listen_addresses = '*'			# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
#superuser_reserved_connections = 3	# (change requires restart)
#unix_socket_directories = '/var/run/postgresql, /tmp'	# comma-separated list of directories
					# (change requires restart)
#unix_socket_group = ''			# (change requires restart)
#unix_socket_permissions = 0777		# begin with 0 to use octal notation
					# (change requires restart)
#bonjour = off				# advertise server via Bonjour
					# (change requires restart)
#bonjour_name = ''			# defaults to the computer name
					# (change requires restart)
```


# - TCP settings -

```# see "man tcp" for details

#tcp_keepalives_idle = 0		# TCP_KEEPIDLE, in seconds;
					# 0 selects the system default
#tcp_keepalives_interval = 0		# TCP_KEEPINTVL, in seconds;
					# 0 selects the system default
#tcp_keepalives_count = 0		# TCP_KEEPCNT;
					# 0 selects the system default
#tcp_user_timeout = 0			# TCP_USER_TIMEOUT, in milliseconds;
					# 0 selects the system default
```
# - Authentication -

``` #authentication_timeout = 1min		# 1s-600s
password_encryption = md5      # md5 or scram-sha-256 --- this must be set accd to requirement  
#db_user_namespace = off

# GSSAPI using Kerberos
#krb_server_keyfile = 'FILE:${sysconfdir}/krb5.keytab'
#krb_caseins_users = off
```



### use below configuration for SSL 
1. create .crt and .key file and upload on the server and specify here
### - SSL -

```
#ssl = off
#ssl_ca_file = ''
#ssl_cert_file = 'server.crt'
#ssl_crl_file = ''
#ssl_key_file = 'server.key'
#ssl_ciphers = 'HIGH:MEDIUM:+3DES:!aNULL' # allowed SSL ciphers
#ssl_prefer_server_ciphers = on
#ssl_ecdh_curve = 'prime256v1'
#ssl_min_protocol_version = 'TLSv1.2'/ TLSv1.3
#ssl_max_protocol_version = ''
#ssl_dh_params_file = ''
#ssl_passphrase_command = ''
#ssl_passphrase_command_supports_reload = off
```

**how to take dump of DB**
```
database pg_dump

pg_dump -U postgres -h localhost -d aurorads0003 -F c -f aurorads0003.dump
Password: 
```
**restore of DB**
```
database pg_dump

pg_restore -U postgres -h localhost -d aurorads0003 -F c -c -v -f aurorads0003.dump
Password: 
```





### **Current databases in postgres **

![](https://github.com/TEJASDP02/documents_project/blob/main/current%20databases.png?raw=true)


