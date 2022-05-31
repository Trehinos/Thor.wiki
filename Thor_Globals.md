# Globals `final class`

**Namesepace** : `Thor\Globals`

Defines some of Thor's common paths.

## Static methods

### function path()
Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globals::CONST_NAME_DIR`.

### Example :
```php
Globals::path('{VAR}exports/export.xlsx'); // === Globals::VAR_DIR . 'exports/export.xlsx'
```

#### Parameters

* string $pathString

#### Return type

string
## Public methods

### function path()
Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globals::CONST_NAME_DIR`.

### Example :
```php
Globals::path('{VAR}exports/export.xlsx'); // === Globals::VAR_DIR . 'exports/export.xlsx'
```

#### Parameters

* string $pathString

#### Return type

string
