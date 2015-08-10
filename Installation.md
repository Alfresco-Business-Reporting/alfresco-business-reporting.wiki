* [Prerequisite](#Prerequisite)
* [Installation](#Installation)
  * [Create a reporting database](#Create a reporting database)
  * [Configure Tomcat for JNDI](#Configure Tomcat for JNDI)
  * [Apply AMP's](#Apply AMP's)

###Prerequisite
* Java 7 or higher
* A working Alfresco 4.2.0 or higher

#Installation

##Create a reporting database
This will be the database where the reporting tool will write its data to.
### MySQL
```
create database alfrescoreporting default character set utf8 collate utf8_bin;
grant all on alfrescoreporting.* to 'alfresco'@'localhost' identified by 'alfresco' with grant option;
grant all on alfrescoreporting.* to 'alfresco'@'localhost.localdomain' identified by 'alfresco' with grant option;
```
### PostgreSQL
```
sudo -u postgres createuser -D -A -P alfresco
sudo -u postgres createdb -O alfresco alfrescoreporting
```
### Oracle
```
$ sqlplus sys as sysdba
SQL> create user username identified by password;
User created.

SQL> grant connect,resource to username;
Grant succeeded.
```
##Configure Tomcat for JNDI
Create `alfresco.xml` under `tomcat/conf/Catalina/localhost/` with the following content:
```
<?xml version="1.0" encoding="UTF-8"?>
<Context>
<Resource defaultTransactionIsolation="-1"
                defaultAutoCommit="true" 
                validationQuery="select 1"
                testOnBorrow="true"
                maxActive="5" maxIdle="3" initialSize="1"
                username="alfresco" password="alfresco"
                url="jdbc:mysql://localhost:3306/alfrescoreporting"
                driverClassName="org.gjt.mm.mysql.Driver"
                type="javax.sql.DataSource"
                auth="Container" 
                name="jdbc/alfrescoReporting"/>
</Context>
```
##Apply AMP's
_Downloads:  
[Alfresco Business Reporting repo AMP](https://github.com/Alfresco-Business-Reporting/alfresco-business-reporting/raw/master/reporting-repo.amp)  
[Alfresco Business Reporting share AMP](https://github.com/Alfresco-Business-Reporting/alfresco-business-reporting/raw/master/reporting-share.amp)_


Create two folders named `amps` and `amps_share` in your `${ALFRESCO_HOME}` (e.g. `/opt/alfresco/`).
Add `reporting-repo.amp` to `amps` and `reporting-share.amp` to `amps_share`.
Run `apply_amps.sh` if you are on Linux or `apply_amps.bat` if you are on Windows, both are located in `${ALFRESCO_HOME}/bin`. 