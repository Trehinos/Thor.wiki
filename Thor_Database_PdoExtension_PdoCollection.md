# PdoCollection `final class`

> **FQN** : `Thor\Database\PdoExtension\PdoCollection`  
> **Extends** : [Collection](Thor_Structures_Collection_Collection)  
> **Implements** : `Traversable`, `Countable`, `Iterator`, `ArrayAccess`  

  Holds a collection of PdoHandlers.

## Summary

### Static methods

* [createFromConfiguration](#createFromConfiguration)() :  Creates the PdoCollection from a configuration array...

### Public methods

* [__construct](#__construct)()
* [add](#add)() :  Adds a new PdoHandler in the collection...
* [get](#get)() :  Gets a PdoHandler from its name...
* [all](#all)() :  Gets all PdoHandlers in this collection...

## Details

### Static methods

#### `createFromConfiguration()`
  Creates the PdoCollection from a configuration array.

##### Parameters

* [DatabasesConfiguration](Thor_Framework_Configurations_DatabasesConfiguration) `$db_config`

##### Return type : `self`

<hr>


### Public methods

#### `__construct()`
<hr>

#### `add()`
  Adds a new PdoHandler in the collection.  
 Fluent method.

##### Parameters

* `string` `$connectionName`
* [PdoHandler](Thor_Database_PdoExtension_PdoHandler) `$handler`

##### Return type : `self`

<hr>

#### `get()`
  Gets a PdoHandler from its name.  
 If the PdoHandler is not found in the collection, this method returns null.

##### Parameters

* `string` `$connectionName = "default"`

##### Return type : [PdoHandler](Thor_Database_PdoExtension_PdoHandler)

<hr>

#### `all()`
  Gets all PdoHandlers in this collection.

##### Return type : `array`

<hr>


