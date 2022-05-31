# Thor\Configuration\ConfigurationFromFile  



## Implements:
IteratorAggregate, Traversable, ArrayAccess, Serializable, Countable

## Extend:

Thor\Configuration\Configuration

## Methods

| Name | Description |
|------|-------------|
|[fromFile](#configurationfromfilefromfile)|Gets the configuration from a file in the resources' folder.|
|[loadYml](#configurationfromfileloadyml)||
|[writeTo](#configurationfromfilewriteto)||

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\configuration\configuration.__construct.php) | - |
| [__debugInfo](https://secure.php.net/manual/en/arrayobject.__debuginfo.php) | - |
| [__serialize](https://secure.php.net/manual/en/arrayobject.__serialize.php) | - |
| [__unserialize](https://secure.php.net/manual/en/arrayobject.__unserialize.php) | - |
| [append](https://secure.php.net/manual/en/arrayobject.append.php) | Appends the value |
| [asort](https://secure.php.net/manual/en/arrayobject.asort.php) | Sort the entries by value |
| [count](https://secure.php.net/manual/en/arrayobject.count.php) | Get the number of public properties in the ArrayObject |
| [exchangeArray](https://secure.php.net/manual/en/arrayobject.exchangearray.php) | Exchange the array for another one |
| [get](https://secure.php.net/manual/en/thor\configuration\configuration.get.php) | - |
| [getArrayCopy](https://secure.php.net/manual/en/arrayobject.getarraycopy.php) | Creates a copy of the ArrayObject |
| [getFlags](https://secure.php.net/manual/en/arrayobject.getflags.php) | Gets the behavior flags |
| [getIterator](https://secure.php.net/manual/en/arrayobject.getiterator.php) | Create a new iterator from an ArrayObject instance |
| [getIteratorClass](https://secure.php.net/manual/en/arrayobject.getiteratorclass.php) | Gets the iterator classname for the ArrayObject |
| [ksort](https://secure.php.net/manual/en/arrayobject.ksort.php) | Sort the entries by key |
| [merge](https://secure.php.net/manual/en/thor\configuration\configuration.merge.php) | - |
| [natcasesort](https://secure.php.net/manual/en/arrayobject.natcasesort.php) | Sort an array using a case insensitive &quot;natural order&quot; algorithm |
| [natsort](https://secure.php.net/manual/en/arrayobject.natsort.php) | Sort entries using a &quot;natural order&quot; algorithm |
| [offsetExists](https://secure.php.net/manual/en/arrayobject.offsetexists.php) | Returns whether the requested index exists |
| [offsetGet](https://secure.php.net/manual/en/arrayobject.offsetget.php) | Returns the value at the specified index |
| [offsetSet](https://secure.php.net/manual/en/arrayobject.offsetset.php) | Sets the value at the specified index to newval |
| [offsetUnset](https://secure.php.net/manual/en/arrayobject.offsetunset.php) | Unsets the value at the specified index |
| [serialize](https://secure.php.net/manual/en/arrayobject.serialize.php) | Serialize an ArrayObject |
| [setFlags](https://secure.php.net/manual/en/arrayobject.setflags.php) | Sets the behavior flags |
| [setIteratorClass](https://secure.php.net/manual/en/arrayobject.setiteratorclass.php) | Sets the iterator classname for the ArrayObject |
| [uasort](https://secure.php.net/manual/en/arrayobject.uasort.php) | Sort the entries with a user-defined comparison function and maintain key association |
| [uksort](https://secure.php.net/manual/en/arrayobject.uksort.php) | Sort the entries by keys using a user-defined comparison function |
| [unserialize](https://secure.php.net/manual/en/arrayobject.unserialize.php) | Unserialize an ArrayObject |



### ConfigurationFromFile::fromFile  

**Description**

```php
public static fromFile (string $name, bool $staticResource)
```

Gets the configuration from a file in the resources' folder. 

 

**Parameters**

* `(string) $name`
* `(bool) $staticResource`
: If false (default), search in the res/config/ folder.  
If true, search in the res/static/ folder.  

**Return Values**

`static`




<hr />


### ConfigurationFromFile::loadYml  

**Description**

```php
 loadYml (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### ConfigurationFromFile::writeTo  

**Description**

```php
 writeTo (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

