If anyone is good at writing unit tests, please feel free to check out my lame little test suite and write more tests, improve the existing ones. The most useful tests seem to be the ones where you can compare output between sqlshim and sqlsrv, which will obviously be Windows-only. But it would also be good to have a set of Linux-compatible tests that simply ensure basic functionality.

Submit a pull request!

1. Rename ```config-sample.php``` to ```config.php```.
2. Install composer dependencies with `--dev` flag. `composer install --dev`
3. Run ```vendor/bin/phpunit -c phpunit.xml```