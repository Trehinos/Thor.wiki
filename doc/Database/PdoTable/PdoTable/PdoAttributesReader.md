# Thor\Database\PdoTable\PdoTable\PdoAttributesReader  

Class used to read PdoTable\Attributes of a class extending PdoRowInterface.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#pdoattributesreader__construct)||
|[getAttributes](#pdoattributesreadergetattributes)|Returns attributes of the read class.|
|[pdoTableInformation](#pdoattributesreaderpdotableinformation)|Returns attributes of the specified class.|




### PdoAttributesReader::__construct  

**Description**

```php
 __construct (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### PdoAttributesReader::getAttributes  

**Description**

```php
public getAttributes (void)
```

Returns attributes of the read class. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\ReflectionException`


<hr />


### PdoAttributesReader::pdoTableInformation  

**Description**

```php
public static pdoTableInformation (class-string $className)
```

Returns attributes of the specified class. 

 

**Parameters**

* `(class-string) $className`

**Return Values**

`void`


**Throws Exceptions**


`\ReflectionException`


<hr />

