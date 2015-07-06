
### Symlinks

For each of the PHP dependencies below, you have the option of compiling to a directory with or without the version number in the folder name. For example, when you configure LibPNG, your dist directory can be named `libpng-1.6.17` or simply `libpng`. If you use the version number, there's an additional step of creating a symlink. The benefit of this approach is that it simplifies upgrading to a newer version later on.

In the steps below, we'll assume you've chosen to include the version numbers in your dest directories. If you prefer to go "version-less", you can optionally strip off the version numbers from your src directories now in `/usr/local/src` and skip the symlink step for each dependency below.


### Installation Steps

The steps for each dependency are the same:
* cd into the src directory for the package you're installing
* run `sudo ./configure` with a `--prefix` flag set to `/usr/local/...` and the name/version of the package
* run `sudo make`
* run `sudo make install`
* create a symlink if needed

\* Again, `sudo` is probably optional and is shown here as a failsafe  
\* Version numbers are as of **2015-07-06**


### LibJPEG

```
$ cd /usr/local/src/jpeg-9a
$ sudo ./configure --prefix=/usr/local/libjpeg-9a
$ sudo make
$ sudo make install
$ sudo ln -s /usr/local/libjpeg-9a /usr/local/libjpeg
```


### LibPNG

```
$ cd /usr/local/src/libpng-1.6.7
$ sudo ./configure --prefix=/usr/local/libpng-1.6.7
$ sudo make
$ sudo make install
$ sudo ln -s /usr/local/libjpeg-1.6.7 /usr/local/libpng
```


### LibMCrypt

```
$ cd /usr/local/src/libmcrypt-2.5.8
$ sudo ./configure --prefix=/usr/local/libmcrypt-2.5.8
$ sudo make
$ sudo make install
$ sudo ln -s /usr/local/libmcrypt-2.5.8 /usr/local/libmcrypt
```


### FreeType

```
$ cd /usr/local/src/freetype-2.6
$ sudo ./configure --prefix=/usr/local/freetype-2.6
$ sudo make
$ sudo make install
$ sudo ln -s /usr/local/freetype-2.6 /usr/local/freetype
```


### Autoconf

* Autoconf installation may be optional but is probably needed (anyone know for sure?)

* Along with the same steps shown above for each package, you also need to **add Autoconf to your $PATH: `/usr/local/autoconf/bin`**

```
$ cd /usr/local/src/autoconf-2.6.9
$ sudo ./configure --prefix=/usr/local/autoconf-2.6.9
$ sudo make
$ sudo make install
$ sudo ln -s /usr/local/autoconf-2.6.9 /usr/local/autoconf

# remember to add autoconf to $PATH
```

