# Globals `final class`

> **Namespace** : `Thor\Globals`

Defines some of Thor's common paths.

## Class constants

* `CODE_DIR` = /home/seb/thor/thor/../
* `BIN_DIR` = /home/seb/thor/thor/../bin/
* `RESOURCES_DIR` = /home/seb/thor/thor/../app/res/
* `CONFIG_DIR` = /home/seb/thor/thor/../app/res/config/
* `STATIC_DIR` = /home/seb/thor/thor/../app/res/static/
* `THOR_DIR` = /home/seb/thor/thor/../thor/
* `WEB_DIR` = /home/seb/thor/thor/../web/
* `VENDORS_DIR` = /home/seb/thor/thor/../vendors/
* `VAR_DIR` = /home/seb/thor/thor/../var/

## Static methods

* [path](#path)() : Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globa...

## Static methods

### `path()`
Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globals::CONST_NAME_DIR`.

### Example :
```php
Globals::path('{VAR}exports/export.xlsx'); // === Globals::VAR_DIR . 'exports/export.xlsx'
```

#### Parameters

* `string $pathString`

#### Return type : `string`

<hr>


