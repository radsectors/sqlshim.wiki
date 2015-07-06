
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
$ tsql -C
Compile-time settings (established with the "configure" script)
                            Version: freetds v0.95.13
             freetds.conf directory: /usr/local/freetds/etc
     MS db-lib source compatibility: yes
        Sybase binary compatibility: no
                      Thread safety: yes
                      iconv library: yes
                        TDS version: 7.2
                              iODBC: no
                           unixodbc: yes
              SSPI "trusted" logins: no
                           Kerberos: no
                            OpenSSL: yes
                             GnuTLS: no
```


***


\* `sudo` likely won't be needed if you set permissions for `/usr/local`, but it's included here as a failsafe

\* The version number is removed from the src folder name to avoid a potential issue where the "versioned" directory is referenced when running unix commands