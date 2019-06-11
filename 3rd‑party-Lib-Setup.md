### Install PHP Extension and dependencies
Debian-based: `sudo apt-get install php-sybase`<br>
Red Hat-based: `sudo yum install php-mssql`<br>
Windows (lol): [see Sybase documentation...](http://infocenter.sybase.com/help/index.jsp?topic=/com.sybase.help.sqlanywhere.12.0.1/dbprogramming/php-windows-install.html)

Your package manager should also install FreeTDS, Sybase libs, and any other required libraries you don't yet have.

<br>
...and you're done.

***

# Legacy FreeTDS/unixODBC Setup Instructions

If you'd like to use **odbc** instead of the default **dblib/sybase** drivers, then you'll need to take a few more steps:
### Install ODBC
Apt: `sudo apt-get install unixodbc freetds-common`<br>
Yum: `sudo yum install unixodbc freetds`<br>

### Configure ODBC for a DSN-less configuration
1. Locate  `libtdsodbc.so` and `libtdsS.so` (usually `/usr/local/lib/libtdsodbc.so`).

2. Copy the following into odbcinst.ini (usually `/etc/odbcinst.ini`) being sure to replace the `/path/to/libtdsodbc.so` with the correct path to your `libtdsodbc.so`

```ini
[ODBC Drivers]
sqlshim = Installed

[sqlshim]
Driver = /path/to/libtdsodbc.so
```
_See also: [ODBC DSN-less configuration](http://www.freetds.org/userguide/dsnless.htm)_

3. Add config line after autoload/include.
```php
radsectors\sqlshim::config(["prefix" => "odbc"]);
```