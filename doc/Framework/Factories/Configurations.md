# Thor\Framework\Factories\Configurations  

This class loads configuration files from thor/res/{static/config}/*yml files
and keep their in memory accessible statically.





## Methods

| Name | Description |
|------|-------------|
|[getBaseConfiguration](#configurationsgetbaseconfiguration)||
|[getConsoleConfiguration](#configurationsgetconsoleconfiguration)|Loads the configuration for Console context (thor.php entry point).|
|[getDaemonsConfig](#configurationsgetdaemonsconfig)|Gets the configuration of a daemon.|
|[getHttpConfiguration](#configurationsgethttpconfiguration)|Loads the configuration for Http context (api.php entry point).|
|[getWebConfiguration](#configurationsgetwebconfiguration)|Loads the configuration for Web context (index.php entry point).|




### Configurations::getBaseConfiguration  

**Description**

```php
 getBaseConfiguration (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Configurations::getConsoleConfiguration  

**Description**

```php
public static getConsoleConfiguration (void)
```

Loads the configuration for Console context (thor.php entry point). 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\Configuration`




<hr />


### Configurations::getDaemonsConfig  

**Description**

```php
public static getDaemonsConfig (string|null $fileName)
```

Gets the configuration of a daemon. 

If no filename is given, loads all daemons configurations. 

**Parameters**

* `(string|null) $fileName`

**Return Values**

`\Configuration`




<hr />


### Configurations::getHttpConfiguration  

**Description**

```php
public static getHttpConfiguration (void)
```

Loads the configuration for Http context (api.php entry point). 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Configurations::getWebConfiguration  

**Description**

```php
public static getWebConfiguration (void)
```

Loads the configuration for Web context (index.php entry point). 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

