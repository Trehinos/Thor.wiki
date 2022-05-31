# Thor\Database\PdoExtension\PdoHandler  

This class offer a PDO wrapper, to differ the database connection from the object instantiation.

Use PdoHandler->getPdo() to get the PDO object and connect to the database.  





## Methods

| Name | Description |
|------|-------------|
|[__construct](#pdohandler__construct)|Constructs a new PdoHandler.|
|[getDriverName](#pdohandlergetdrivername)||
|[getPdo](#pdohandlergetpdo)|Returns the current PDO object or constructs it with the PdoHandler parameters.|
|[isConnected](#pdohandlerisconnected)|Returns true if PDO object has been constructed, false otherwise.|




### PdoHandler::__construct  

**Description**

```php
public __construct (void)
```

Constructs a new PdoHandler. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoHandler::getDriverName  

**Description**

```php
 getDriverName (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoHandler::getPdo  

**Description**

```php
public getPdo (void)
```

Returns the current PDO object or constructs it with the PdoHandler parameters. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\PDOException`


<hr />


### PdoHandler::isConnected  

**Description**

```php
public isConnected (void)
```

Returns true if PDO object has been constructed, false otherwise. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

