
### freetds.conf

**1. Configure your servername in `/usr/local/freetds/etc/freetds.conf`**
* You can optionally remove the servername templates provided in the file

```
[your_custom_tds_servername]
host = your.server.host.net
port = 1433
tds version = 7.2
```

### odbc.ini

**2. Configure your unixODBC data sources in `/usr/local/unixodbc/etc/odbc.ini`**
* Important: **Servername** must match the Servername you entered in `freetds.conf`
* Important: The property name in **ODBC Data Sources** must match the name you assign to your odbc dsn (in brackets)
* The driver path must point to the FreeTDS build directory as shown
* Note that there are two unixODBC config files; both are needed and contain different things

```
[your_custom_unixodbc_dsn]
Driver = /usr/local/freetds/lib/libtdsodbc.so
Description = your_custom_description
Trace = No
Servername = your_custom_tds_servername
Database = your_database_name

[ODBC Data Sources]
your_custom_unixodbc_dsn = FreeTDS
```

### odbcinst.ini

**3. Configure your TDS driver in `/usr/local/unixodbc/etc/odbcinst.ini`**
* The driver label, property name in `[ODBC Drivers]`, and property value at the bottom of `odbc.ini` should all be `FreeTDS`
* The Driver and Setup paths should be identical and exactly as shown

```
[FreeTDS]
Description = TDS Driver (Sybase/MSSQL)
Driver = /usr/local/freetds/lib/libtdsodbc.so
Setup = /usr/local/freetds/lib/libtdsodbc.so
FileUsage = 1

[ODBC Drivers]
FreeTDS = Installed
```


### Verify ODBC

**4. Confirm the ODBC config worked correctly:**

```
$ odbcinst -q -s
[your_custom_unixodbc_dsn]
```

```
$ odbcinst -q -d
[FreeTDS]
[ODBC Drivers]
```


### Verify Connection

**5. You should now be able to connect to your database from the command line:**

```
$ tsql -S 'your.server.host.net:1433' -U 'username@host' -P 'password123' -D 'DatabaseName'
locale is "en_US.UTF-8"
locale charset is "UTF-8"
using default charset "UTF-8"
Setting DatabaseName as default database in login packet
1>
```

