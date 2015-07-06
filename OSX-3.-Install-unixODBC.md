
**1. Rename `/usr/local/src/unixodbc-2.3.2` to `/usr/local/src/unixodbc`.**

**2. Configure and install unixODBC. Set the destination directory as the `--prefix` flag:**

```
$ cd /usr/local/src/unixodbc
$ sudo ./configure --prefix=/usr/local/unixodbc
$ sudo make
$ sudo make install
```

**3. Add the build directory to your $PATH: `/usr/local/unixodbc`**

**4. Verify unixODBC configuration:**
* Verify that the two `.ini` files are located in `/usr/local/unixodbc/etc`

```
$ odbcinst -j
unixODBC 2.3.2
DRIVERS............: /usr/local/unixodbc/etc/odbcinst.ini
SYSTEM DATA SOURCES: /usr/local/unixodbc/etc/odbc.ini
FILE DATA SOURCES..: /usr/local/unixodbc/etc/ODBCDataSources
USER DATA SOURCES..: /Users/Home/.odbc.ini
SQLULEN Size.......: 8
SQLLEN Size........: 8
SQLSETPOSIROW Size.: 8
```


***


\* `sudo` likely won't be needed if you set permissions for `/usr/local`, but it's included here as a failsafe

\* The version number is removed from the src folder name to avoid a potential issue where the "versioned" directory is referenced when running unix commands