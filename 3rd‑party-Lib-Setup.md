### Install PHP Extension and dependencies
Apt: `apt-get install php*-sybase`<br>
Yum: `yum install php-mssql`<br>

Your package manager should also install FreeTDS, Sybase libs, and any other required libraries you don't yet have.

<br><br>
...and you're done.

***

# Legacy FreeTDS/unixODBC Setup Instructions

If you'd like to use **odbc** instead of the default **dblib/sybase** drivers, then you'll need to take a few more steps:
### Install ODBC
Apt: `sudo apt-get install unixodbc`<br>
Yum: `sudo yum install unixodbc`<br>

### Configure ODBC for a DSN-less configuration
1. Locate  `libtdsodbc.so` and `libtdsS.so` (usually `/usr/local/lib/libtdsodbc.so`).

2. Copy the following into odbcinst.ini (usually `/etc/odbcinst.ini`) being sure to replace the `/path/to/libtdsodbc.so` with the correct path to your `libtdsodbc.so`

```ini
[ODBC Drivers]
sqlshim = Installed

[sqlshim]
Driver = /path/to/libtdsodbc.so
```

3. Add this function call after autoload/include.
```php
radsectors\sqlshim::config(["prefix" => "odbc"]);
```

See also: [ODBC DSN-less configuration](http://www.freetds.org/userguide/dsnless.htm)