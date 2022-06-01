# ConfigurationFromFile `class`

> **FQN** : `Thor\Configuration\ConfigurationFromFile`  
> **Extends** : [Configuration](Thor_Configuration_Configuration)  
> **Implements** : [IteratorAggregate](IteratorAggregate), [Traversable](Traversable), [ArrayAccess](ArrayAccess), [Serializable](Serializable), [Countable](Countable)  

## Static methods

* [get](#get)()
* [fromFile](#fromFile)() : Gets the configuration from a file in the resources' folder...
* [loadYml](#loadYml)()
* [writeTo](#writeTo)()

## Public methods

* [__construct](#__construct)()

## Static methods

### `get()`
#### Parameters

* `mixed` `$args = ""`

#### Return type : `static`

<hr>

### `fromFile()`
Gets the configuration from a file in the resources' folder.

#### Parameters

* `string` `$name`
* `bool` `$staticResource = false`

#### Return type : `static`

<hr>

### `loadYml()`
#### Parameters

* `string` `$name`
* `bool` `$staticResource = false`

#### Return type : `array`

<hr>

### `writeTo()`
#### Parameters

* [Configuration](Thor_Configuration_Configuration) `$configuration`
* `string` `$name`
* `bool` `$staticResource = false`

#### Return type : `bool`

<hr>


## Public methods

### `__construct()`
#### Parameters

* `string` `$filename`
* `bool` `$isStatic = false`

<hr>


