1. Rename ```config-sample.php``` to ```config.php```.
2. Install composer dependencies with `--dev` flag. `composer install --dev`
3. Run ```vendor/bin/phpunit -c phpunit.xml```

**Note:** the public Northwind database I was using for unit testing seems to have been taken down, so you'll have to set your testing credentials to point to your own Northwind database.