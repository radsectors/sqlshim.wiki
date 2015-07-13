
### Config Options

The base configuration options you need for your PHP build will probably vary somewhat from what is shown below. Options that are relevant to the ODBC config are highlighted below. Reviewing all of the available config options is highly recommended:

```
$ cd /usr/local/src/php-5.6.10
$ ./configure --help
```

Here are two great resources for understanding the build process:
* PHP Internals: [Building PHP](http://www.phpinternalsbook.com/build_system/building_php.html)
* Patrick Bougie: [Compiling PHP](http://mac-dev-env.patrickbougie.com/php/)

Here are the options that need to be set for sqlshim:

* `--prefix=/usr/local/php-5.6.10`
* `--with-config-file-path=/usr/local/php-5.6.10/etc`
* `--with-openssl`
* `--with-freetype-dir=/usr/local/freetype`
* `--with-jpeg-dir=/usr/local/libjpeg`
* `--with-mcrypt=/usr/local/libmcrypt`
* `--with-png-dir=/usr/local/libpng`
* `--with-unixODBC=/usr/local/unixodbc`
* `--with-mssql=/usr/local/freetds`
* `--with-pdo-dblib=/usr/local/freetds`
* `--with-pdo-odbc=unixODBC,/usr/local/unixodbc`

And the additional options we'll set; your mileage may vary:

* `--enable-bcmath`
* `--enable-mbstring`
* `--enable-sockets`
* `--enable-zip`
* `--with-apxs2`
* `--with-bz2`
* `--with-curl`
* `--with-gd`
* `--with-imap-ssl`
* `--with-mysql`
* `--with-mysqli`
* `--with-pear`
* `--with-pdo-mysql`
* `--with-xmlrpc`
* `--with-xsl`
* `--with-zlib`
* `--enable-soap`


### Build Steps

And now executing the actual build:

```
$ cd /usr/local/src/php-5.6.10

$ sudo ./configure --prefix=/usr/local/php-5.6.10 --with-config-file-path=/usr/local/php-5.6.10/etc --enable-bcmath --enable-mbstring --enable-sockets --enable-zip --with-apxs2 --with-bz2 --with-curl --with-freetype-dir=/usr/local/freetype --with-gd --with-imap-ssl --with-jpeg-dir=/usr/local/libjpeg --with-mcrypt=/usr/local/libmcrypt --with-mysql --with-mysqli --with-pear --with-pdo-mysql --with-png-dir=/usr/local/libpng --with-openssl --with-xmlrpc --with-xsl --with-zlib --with-unixODBC=/usr/local/unixodbc --with-mssql=/usr/local/freetds --with-pdo-dblib=/usr/local/freetds --with-pdo-odbc=unixODBC,/usr/local/unixodbc --enable-soap

$ sudo make

// testing is optional; takes 10+ minutes
$ make test

$ sudo make install

$ sudo ln -s /usr/local/php-5.6.10 /usr/local/php
```


### Post-Build

*Attribution:* These are the same post-build steps covered in Patrick Bougie's [guide](http://mac-dev-env.patrickbougie.com/php/). Following his guide should produce the same results.

First, add the PHP binary directory to your `$PATH`: `/usr/local/php/bin` and run `which php` to ensure your build is overriding the preinstalled PHP version.

The PHP build doesn't automatically create a `php.ini` config, but it does provide a template named `php.ini-development` in the root directory of the PHP source at `/sr/local/src/php-5.6.10/php.ini-development`. Copy this file and rename it `php.ini`:

```
cp php.ini-development /usr/local/php/etc/php.ini
```

Next, set the location of the config file for PECL and PEAR:

```
/usr/local/php/bin/pecl config-set php_ini /usr/local/php/etc/php.ini
/usr/local/php/bin/pear config-set php_ini /usr/local/php/etc/php.ini
```

Depending on your Apache setup, there may be an extra step needed for your `httpd.conf` file. Consult Bougie's guide if needed.












