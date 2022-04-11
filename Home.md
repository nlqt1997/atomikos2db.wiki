Hi! This is a not so quick but less problematic way to setup 2 Oracle databases in your computer: Using Docker. Here are the steps:
1. Install Git, setup ssh

2. Clone https://github.com/oracle/db-sample-schemas

3. cd to db-sample-schemas/ folder and run this command:
> perl -p -i.bak -e 's#\_\_SUB\_\_CWD\_\_#'$(pwd)'#g' *.sql */\*.sql */\*.dat 

4. Install Docker, run:
> docker login

5. Install SQL*Plus and SQL Developer (DBeaver is an alternative for SQL Developer)

6. Pull image from https://hub.docker.com/_/oracle-database-enterprise-edition

7. Read setup instruction page (very important if you haven't done this before). Do not use values from other websites, they're wrong.

8. Create docker volume (for reuse):
> docker volume create \<oracle-volume-name>

9. Build container:
> docker run -d -it --name \<container-name> -p 1521:1521 --rm -v \<oracle-volume-name>:\<container-mounted-volume> \<oracle-image>:<tag>

Command notes:
- \<oracle-volume-name>: Name of volume, i.e. oracle-volume. When we delete the container, this volume will remain and data won't be lost.
- \<container-name>: Name of container, i.e. oracle. Use this name to start/stop container. Not very important.
- \<container-mounted-volume>: Path of the volume inside the container, i.e. /ORCL. This value is provided in setup instruction page, if you put wrong value, data will be lost after deleting container.
- \<oracle-image>: Oracle image you just pulled from Docker Hub, i.e. store/oracle/database-enterprise
- \<tag>: Version of the oracle image, i.e. 12.2.0.1
- --rm: Use this option if you want docker to automatically delete container after stopping it.

10. Wait for the container's status to become healthy, use this command to check status:
> docker container ls

11.1. Connect to pluggable database with SQL*Plus
> sqlplus sys/\<sys-password>@localhost:1521/\<orclpdb-service-name> as sysdba

Command notes:
- \<sys-password>: Password of sys user, i.e. Oradoc_db1, provided in setup instruction page.
- \<orclpdb-service-name>: Service name of pluggable database, i.e. orclpdb1.localdomain, provided in tnsnames.ora in setup instruction page

11.2. Connect to pluggable database with SQL Developer
Database connection form notes:
- Name: Connection name - your choice
- Database type: Oracle
- User info:
	+ Authentication type: Default
	+ Username: sys
	+ Password: <sys-password>
	+ Role: SYSDBA
- Connection type: Basic
- Detail:
	+ Hostname: localhost
	+ Port: 1521
	+ Service name: <orclpdb-service-name> - see 11.1

12. Run SQL commands
> @\<path-to-hr_main.sql> \<hr-password> users temp \<sys-password> \<path-to-log-foler> localhost:1521/\<orclpdb-service-name>

Command notes:
- \<path-to-hr_main.sql>: Absolute path to hr_main.sql in db-sample-schemas/ folder
- \<sys-password>: See 11.1
- \<path-to-log-foler>: Absolute path to a folder to save logs - your choice
- \<orclpdb-service-name>: Service name of pluggable database, i.e. orclpdb1.localdomain, provided in tnsnames.ora in setup instruction page

13. One database done, now follow steps 9-12 for the second one. 

Notes: HR user has enough permission for the course, avoid using SYS user.

If you want to remove HR user and its data run this SQL query:
> DROP USER hr CASCADE;
