# 4.9 Document onboarding new clients



### The onboarding procedure for a new client involves the following technical steps:

### <u>**Step 1:**</u>  
Execute the database creation script.

Below is the script accompanied by a detailed explanation.

prod DB_script 

This script interacts with a PostgreSQL database13 to create new databases and update records within them.  


—-------------------------------------------------------------  
```
set -e
set -u

PSQL=/usr/pgsql-13/bin/psql
USER=postgres
HOST=localhost
PORT=5432

while [[ ${answer:=y} = [Yy] ]]
do
read -r -p "Enter an environment number (please proceed with zeros if needed. ex: 0097): " database_number;

#This prompts the user to enter an environment number. The entered value is stored in the database_number variable.


$PSQL -h $HOST -p $PORT -U $USER -c "CREATE DATABASE \"auroraDS$database_number\" TEMPLATE \"auroraDS0097\"";
#This uses the psql command to create a new PostgreSQL database named "auroraDS" followed by the entered database_number. The new database is created based on the template "auroraDS0097".

$PSQL -h $HOST -p $PORT -U $USER -d auroraDS$database_number -c "UPDATE contactmech SET email = 'inquiry$database_number@companioncabinet.com' WHERE email like 'inquiry0097@companioncabinet.com'";

#This is updating records in the newly created database. Specifically, it updates the 'email' field in the 'contactmech' table, replacing 'inquiry0097@companioncabinet.com' with a similar email address based on the entered database_number.

echo "Confirm this is the correct info";
echo "Database name: auroraDS$database_number";
$PSQL -h $HOST -p $PORT -U $USER -d auroraDS$database_number -c "SELECT email FROM contactmech WHERE email like '%inquiry%'";

#confirmation
read -r -p "Do you want to create another environment (y/n)? " answer;
done
```
—-----------------------------------------------


The aforementioned script is responsible for the creation of a new database (referred to as "auroraDS****") by utilizing "auroraDS0097" as a template. Additionally, it facilitates the generation of an email ID (structured as "%inquiry%") for the purpose of login authentication. This process involves updating records within the newly created databases based on user input


_**Note:**_ Currently, a uniform password is employed across all databases.(same as used for prod env)



### <u>**Step 2:**</u>  
Incorporate the aforementioned details into the security database through the execution of queries. For instance:
Ex:- 
```
INSERT INTO security.sso (active, enabled, hashedpassword, optlock, persistenceunitname, username) VALUES ('true', 'true', 'hashedpassword ’', 0, 'auroraDS****', 'inquiry****@companioncabinet.com');
```

_**Note:**_ This step can alternatively be integrated into the previously described script to automate the process.


For generating the hashed password, utilize the following link:
Link:- https://passwordsgenerator.net/md5-hash-generator/



### <u>**Step 3:**</u>  
Generate a fresh WAR (Web Archive) file containing the updated database and concurrently modify the *-ds.xml file within JBoss, incorporating the new database connection information, or alternatively, replace it with a new *-ds.xml file.



### <u>**Step 4:**</u>  
Halt/stop the JBoss server, deploy the recently generated WAR file, and subsequently restart the JBoss server. This process ensures the comprehensive update of all connection strings for the new database or customer.


### <u>**Step 5:**</u>  
Access the system by logging in using the newly assigned username and password.





## Illustration of onboarding a new client:

```
[root@2024-server home]# ./onboardnewclient.sh
Enter an environment number (please proceed with zeros if needed. ex: 0097): 0101
Password for user postgres:
CREATE DATABASE
Password for user postgres:
UPDATE 1
Confirm this is the correct info
Database name: auroraDS0101
Password for user postgres:
email
----------------------------------
inquiry0101@companioncabinet.com
(1 row)
Do you want to create another environment (y/n)? n

sudo -i -u postgres psql
postgres=# \l
                                     List of databases
      Name       |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------------+----------+----------+-------------+-------------+-----------------------
 auroraDS0003    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 auroraDS0041    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 auroraDS0091    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 auroraDS0092    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 auroraDS0093    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 auroraDS0101    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 auroraDS0102    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 aurorads0097    | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres        | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 security        | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 
postgres=# \c security
security=# INSERT INTO security.sso (active, enabled, hashedpassword, optlock, persistenceunitname, username) VALUES ('true', 'true', '654412d2ffd48525ee88fcef63c9***', 0, 'auroraDS102', 'inquiry0102@companioncabinet.com');
INSERT 0 1
```
After that we deployed a new war file with updated database configuration.




## Modified script 
```
set -e
set -u

PSQL=/usr/pgsql-13/bin/psql
USER=postgres
HOST=localhost
PORT=5432

while [[ ${answer:=y} = [Yy] ]]
do
  read -r -p "Enter an environment number (please proceed with zeros if needed. ex: 0097): " database_number;

  # This prompts the user to enter an environment number. The entered value is stored in the database_number variable.

  $PSQL -h $HOST -p $PORT -U $USER -c "CREATE DATABASE \"auroraDS$database_number\" TEMPLATE \"auroraDS0097\"";
  # This uses the psql command to create a new PostgreSQL database named "auroraDS" followed by the entered database_number. The new database is created based on the template "auroraDS0097".

  $PSQL -h $HOST -p $PORT -U $USER -d auroraDS$database_number -c "UPDATE contactmech SET email = 'inquiry$database_number@companioncabinet.com' WHERE email like 'inquiry0097@companioncabinet.com'";
  # This is updating records in the newly created database. Specifically, it updates the 'email' field in the 'contactmech' table, replacing 'inquiry0097@companioncabinet.com' with a similar email address based on the entered database_number.

  echo "Confirm this is the correct info";
  echo "Database name: auroraDS$database_number";
  $PSQL -h $HOST -p $PORT -U $USER -d auroraDS$database_number -c "SELECT email FROM contactmech WHERE email like '%inquiry%'";

  # Inserting into security.sso table with manually entered hashed password
  read -r -p "Enter the hashed password: " hashed_password;
  $PSQL -h $HOST -p $PORT -U $USER -d auroraDS$database_number -c "INSERT INTO security.sso (active, enabled, hashedpassword, optlock, persistenceunitname, username) VALUES ('true', 'true', '$hashed_password', 0, 'auroraDS$database_number', 'inquiry$database_number@companioncabinet.com');"
  # Confirmation
  read -r -p "Do you want to create another environment (y/n)? " answer;
done
```