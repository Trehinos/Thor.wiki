# PdoMigrator `final class`

> **FQN** : `Thor\Database\PdoExtension\PdoMigrator`  

  Defines a class which updates current schema with a set of DQL queries.

## Summary

### Static methods

* [createFromConfiguration](#createFromConfiguration)() :  Create a PdoMigrator from `thor/res/config/update...

### Public methods

* [__construct](#__construct)()
* [migrate](#migrate)() :  Migrates all databases to the specified migrationIndex...

## Details

### Static methods

#### `createFromConfiguration()`
  Create a PdoMigrator from `thor/res/config/update.yml` and `thor/res/config/database.yml`.  
 The migration files are loaded from `thor/res/static/{update.migration-folder}/migration_{migrationIndex}.yml`

##### Return type : `self`

<hr>


### Public methods

#### `__construct()`
##### Parameters

* [PdoCollection](Thor_Database_PdoExtension_PdoCollection) `$pdoCollection`
* `array` `$sqlMigrations`
* `int` `$migrationIndex`

<hr>

#### `migrate()`
  Migrates all databases to the specified migrationIndex.  
 If $nextIndex is explicitly null, it will migrate to the last index.

##### Parameters

* `?int` `$nextIndex`

##### Return type : `int`

<hr>


