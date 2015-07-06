**1. Rename `/usr/local/src/freetds-0.95.13` to `/usr/local/src/freetds`.**

**2. Configure and install FreeTDS with the options shown:**

```
$ cd /usr/local/src/freetds
$ sudo ./configure --prefix=/usr/local/freetds --with-tdsver=7.2 --enable-msdblib --with-unixodbc=/usr/local/unixodbc --with-openssl=/usr/bin/openssl
$ sudo make
$ sudo make install
```

**3. Add the build directory to your $PATH: `/usr/local/freetds`**

\* `sudo` likely won't be needed if you set permissions for `/usr/local`, but it's included here as a failsafe

\* The version number is removed from the src folder name to avoid a potential issue where the "versioned" directory is referenced when running unix commands