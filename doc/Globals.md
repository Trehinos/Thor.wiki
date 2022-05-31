# Thor\Globals  

Defines some of Thor's common paths.





## Methods

| Name | Description |
|------|-------------|
|[path](#globalspath)|Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globals::CONST_NAME_DIR`.|




### Globals::path  

**Description**

```php
public static path (string $pathString)
```

Substitutes `{CONST_NAME}_DIR` in **$pathString** with corresponding `Globals::CONST_NAME_DIR`. 

### Example :  
```php  
Globals::path('{VAR}exports/export.xlsx'); // === Globals::VAR_DIR . 'exports/export.xlsx'  
``` 

**Parameters**

* `(string) $pathString`

**Return Values**

`string`




<hr />

