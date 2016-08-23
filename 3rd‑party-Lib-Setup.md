### Install FreeTDS
Aptitude: ```apt-get install freetds-common```<br>
Yum:      ```yum install freetds```<br>

### Install PDO for PHP
Aptitude: ```apt-get install php5-sybase```<br>
Yum:      ```yum install php-mssql```<br>


<br><br><br>
...and you're done. Unless you're using **odbc** instead of the default **dblib/sybase/mssql** drivers, then you'll need to take a few more steps:
### Install ODBC
Aptitude: ```apt-get install unixodbc```<br>
Yum:      ```yum install unixodbc```<br>

### Configure ODBC for a DSN-less configuration
1. Locate  ```libtdsodbc.so``` and ```libtdsS.so``` (usually ```/usr/local/lib/libtdsodbc.so```).

2. Copy the following into odbcinst.ini (usually ```/etc/odbcinst.ini```) being sure to replace the `/path/to/libtdsodbc.so` with the correct path to your `libtdsodbc.so`

```ini
[ODBC Drivers]
sqlshim = Installed

[sqlshim]
Driver = /path/to/libtdsodbc.so
```

See also: [ODBC DSN-less configuration](http://www.freetds.org/userguide/dsnless.htm)