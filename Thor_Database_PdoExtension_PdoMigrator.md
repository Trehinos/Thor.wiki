# PdoMigrator `final class`

**Namesepace** : `Thor\Database\PdoExtension\PdoMigrator`

Defines a class which updates current schema with a set of DQL queries.

## Static methods

### function createFromConfiguration : self
Create a PdoMigrator from `thor/res/config/update.yml` and `thor/res/config/database.yml`.

The migration files are loaded from `thor/res/static/{update.migration-folder}/migration_{migrationIndex}.yml`


## Public methods

### function __construct : 


#### Parameters

* Thor\Database\PdoExtension\PdoCollection $pdoCollection
* array $sqlMigrations
* int $migrationIndex

### function migrate : int
Migrates all databases to the specified migrationIndex.

If $nextIndex is explicitly null, it will migrate to the last index.

#### Parameters

* ?int $nextIndex

### function createFromConfiguration : self
Create a PdoMigrator from `thor/res/config/update.yml` and `thor/res/config/database.yml`.

The migration files are loaded from `thor/res/static/{update.migration-folder}/migration_{migrationIndex}.yml`


