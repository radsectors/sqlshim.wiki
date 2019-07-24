## Install with [Composer](https://getcomposer.org/) (recommended)
See [getcomposer.org](https://getcomposer.org/doc/00-intro.md) if you are unfamiliar with Composer.

1. Require sqlshim
```bash
composer require "radsectors/sqlshim:dev-master"
```
2. Include autoloader
```php
require 'vendor/autoload.php';
```

## Manual Installation
1. Download the latest [release](https://github.com/radsectors/sqlshim/releases).
2. Extract ```src/sqlshim.php``` and ```src/globals.php```.
3. Include it.
```php
require 'src/sqlshim.php';
```

### Install Sybase PHP Extension and dependencies
Debian-based: `sudo apt-get install php-sybase`<br>
Red Hat-based: `sudo yum install php-mssql`<br>
Windows (lol): [see Sybase documentation...](http://infocenter.sybase.com/help/index.jsp?topic=/com.sybase.help.sqlanywhere.12.0.1/dbprogramming/php-windows-install.html)

Your package manager should also install FreeTDS, Sybase, and any other required libraries you don't have yet.
