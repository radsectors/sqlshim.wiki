
**1. Rename `/usr/local/src/unixodbc-2.3.2` to `/usr/local/src/unixodbc`.**

**2. Configure and install unixODBC. Set the destination directory as the `--prefix` flag:**

```
$ cd /usr/local/src/unixodbc
$ sudo ./configure --prefix=/usr/local/unixodbc
$ sudo make
$ sudo make install
```

**3. Add the build directory to your $PATH: `/usr/local/unixodbc`**

\* `sudo` likely won't be needed if you set permissions for `/usr/local`, but it's included here as a failsafe

\* The version number is removed from the src folder name to avoid a potential issue where the "versioned" directory is referenced when running unix commands
