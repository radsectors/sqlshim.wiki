**OS X Users:** *Extensive* Notes from [@preflight](https://github.com/preflight)'s OS X setup adventures can be found [here](https://github.com/radsectors/sqlshim/wiki/OS-X-Stack-Configuration).

### Install FreeTDS
Aptitude: ```apt-get isntall freetds-common```<br>
Yum:      ```yum install freetds```<br>

### Install PDO for PHP
Aptitude: ```apt-get install php5-sybase```<br>
Yum:      ```yum install php-pdo```<br>

### Install ODBC
Aptitude: ```apt-get install unixodbc```<br>
Yum:      ```yum install unixodbc```<br>

### Configure ODBC
1. Locate ```libtdsodbc.so``` and ```libtdsS.so``` (usually ```/usr/local/lib/libtdsodbc.co```).

2. Find and copy the following into odbcinst.ini (usually ```/etc/odbcinst.ini```).

```ini
[ODBC Drivers]
FreeTDS = Installed

[FreeTDS]
Driver = /path/to/libtdsodbc.so
```