# Globals `final class`

> **FQN** : `Thor\Globals`  

  Defines some of Thor's common paths.

## Summary

### Class constants

* `CODE_DIR` = '/home/seb/thor2/thor/../'
* `BIN_DIR` = '/home/seb/thor2/thor/../bin/'
* `RESOURCES_DIR` = '/home/seb/thor2/thor/../app/res/'
* `CONFIG_DIR` = '/home/seb/thor2/thor/../app/res/config/'
* `STATIC_DIR` = '/home/seb/thor2/thor/../app/res/static/'
* `THOR_DIR` = '/home/seb/thor2/thor/../thor/'
* `WEB_DIR` = '/home/seb/thor2/thor/../web/'
* `VENDORS_DIR` = '/home/seb/thor2/thor/../vendors/'
* `VAR_DIR` = '/home/seb/thor2/thor/../var/'

### Static methods

* [path](#path)() :  Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Glob...

## Details

### Static methods

#### `path()`
  Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globals::CONST_NAME_DIR`.  
 ### Example :  ```php  Globals::path('{VAR}exports/export.xlsx'); // === Globals::VAR_DIR . 'exports/export.xlsx'  ```

##### Parameters

* `string` `$pathString`

##### Return type : `string`

<hr>


