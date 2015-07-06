1. Make sure FreeTDS isn't already installed:  
  * `tsql -C` should return `command not found`

2. Make sure unixODBC isn't already installed:  
  * `odbcinst -j` should return `command not found`

3. Check the PHP binary path:  
   * `which php` should return `/usr/bin/php`

4. Check your current `$PATH` for later reference:  
   * `echo $PATH`

5. Choose a location for saving raw source files:  
   * this will prevent having to re-download if something goes wrong
   * path assumed for later instructions: `/Users/$LOGNAME/Downloads/sqlshim-src`

6. Create a directory for configuring source files:  
   * `sudo mkdir -p /usr/local/src`

7. Make yourself the owner of the local system directory:
   * `sudo chown -R $LOGNAME:staff /usr/local`