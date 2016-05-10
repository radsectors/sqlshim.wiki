There are a few initialization parameters available for advanced configuration of sqlshim.

Here is an example of how they are passed:
```php
SqlShim::init([
  'driver' => "SqlShimFreeTDS",
  'tds_version' => "7.4",
  'autotype_fields' => false,
]);
```

List of parameters:

|   parameter name   |   default value   |   description                                                                       |   |
|--------------------|:-----------------:|-------------------------------------------------------------------------------------|---|
| driver             | SqlShim           | Specify a custom driver definition for whatever reason.                             |   |
| tds_version        | 7.4               | Specify FreeTDS version to use for connection.                                      |   |
| autotype_fields    | false             | **EXPERIMENTAL** Automatically convert numerics to integers, dates to dates, etc... |   |
| odbcini*           | N/A               | **NOT YET SUPPORTED** Specify path to odbc.ini                                      |   |
| odbcinstini*       | N/A               | **NOT YET SUPPORTED** Specify path to odbcinst.ini                                  |   |