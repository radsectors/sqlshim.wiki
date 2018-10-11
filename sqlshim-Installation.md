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
3. Install [#rd-party libs](https://github.com/radsectors/sqlshim/wiki/3rd%E2%80%91party-Lib-Setup)

## Manual Installation
1. Download the latest [release](https://github.com/radsectors/sqlshim/releases).
2. Extract ```src/sqlshim.php``` and ```src/globals.php```.
3. Include it.
```php
require 'src/sqlshim.php';
```
4. Install [#rd-party libs](https://github.com/radsectors/sqlshim/wiki/3rd%E2%80%91party-Lib-Setup)
