# Thor\Tools\Strings  

Provides static methods to operate on strings.





## Methods

| Name | Description |
|------|-------------|
|[interpolate](#stringsinterpolate)||
|[prefix](#stringsprefix)|- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
 - otherwise : returns `''`.|
|[split](#stringssplit)|Split a first element (head) and the rest of the string (tail) against a specified delimiter.|
|[suffix](#stringssuffix)|- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
 - otherwise : returns `''`.|




### Strings::interpolate  

**Description**

```php
 interpolate (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Strings::prefix  

**Description**

```php
public static prefix (void)
```

- If `$str !== '' && $str !== null` :  returns `"$prefix$str"`,
 - otherwise : returns `''`. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Strings::split  

**Description**

```php
public static split (string $stringToSplit, string $delimiter, string $head)
```

Split a first element (head) and the rest of the string (tail) against a specified delimiter. 

 

**Parameters**

* `(string) $stringToSplit`
* `(string) $delimiter`
* `(string) $head`

**Return Values**

`string`

> tail


<hr />


### Strings::suffix  

**Description**

```php
public static suffix (void)
```

- If `$str !== '' && $str !== null` :  returns `"$str$suffix"`,
 - otherwise : returns `''`. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

