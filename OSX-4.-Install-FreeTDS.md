**1. Rename `/usr/local/src/freetds-0.95.13` to `/usr/local/src/freetds`.**

**2. Configure and install FreeTDS with the options shown:**

```
$ cd /usr/local/src/freetds
$ sudo ./configure --prefix=/usr/local/freetds --with-tdsver=7.2 --enable-msdblib --with-unixodbc=/usr/local/unixodbc --with-openssl=/usr/bin/openssl
$ sudo make
$ sudo make install
```

**3. Add the build directory to your $PATH: `/usr/local/freetds`**

**4. Verify FreeTDS configuration:**
* Important ones are conf directory, MS db-lib, TDS version, unixodbc, and OpenSSL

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