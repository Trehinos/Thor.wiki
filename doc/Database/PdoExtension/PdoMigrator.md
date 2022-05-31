# Thor\Database\PdoExtension\PdoMigrator  

Defines a class which updates current schema with a set of DQL queries.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#pdomigrator__construct)||
|[createFromConfiguration](#pdomigratorcreatefromconfiguration)|Create a PdoMigrator from `thor/res/config/update.yml` and `thor/res/config/database.yml`.|
|[migrate](#pdomigratormigrate)|Migrates all databases to the specified migrationIndex.|




### PdoMigrator::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoMigrator::createFromConfiguration  

**Description**

```php
public static createFromConfiguration (void)
```

Create a PdoMigrator from `thor/res/config/update.yml` and `thor/res/config/database.yml`. 

The migration files are loaded from `thor/res/static/{update.migration-folder}/migration_{migrationIndex}.yml` 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoMigrator::migrate  

**Description**

```php
public migrate (void)
```

Migrates all databases to the specified migrationIndex. 

If $nextIndex is explicitly null, it will migrate to the last index. 

**Parameters**

`This function has no parameters.`

**Return Values**

`int`

> the last index migrated.


<hr />

