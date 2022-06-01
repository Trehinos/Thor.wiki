# HttpMethod `enum`

> **Implements** : [UnitEnum](UnitEnum), [BackedEnum](BackedEnum)  
> **Namespace** : `Thor\Http\Request\HttpMethod`

This enumeration lists all valid HTTP Methods as defined by RFC-7231.

## Cases

* `GET` = GET
* `POST` = POST
* `PUT` = PUT
* `DELETE` = DELETE
* `HEAD` = HEAD
* `TRACE` = TRACE
* `CONNECT` = CONNECT
* `OPTIONS` = OPTIONS
## Public properties

* $name `:string`
* $value `:string`

## Static methods

* [cases](#cases)()
* [from](#from)()
* [tryFrom](#tryFrom)()

## Public methods

* [hasBody](#hasBody)()
* [responseHasBody](#responseHasBody)()
* [isSafe](#isSafe)()
* [isIdempotent](#isIdempotent)()
* [compatibleWithCache](#compatibleWithCache)()
* [compatibleWithHtml](#compatibleWithHtml)()

## Static methods

### `cases()`
#### Return type : `array`

<hr>

### `from()`
#### Parameters

* string|int `$value`

#### Return type : `static`

<hr>

### `tryFrom()`
#### Parameters

* string|int `$value`

#### Return type : `?static`

<hr>


## Public methods

### `hasBody()`
#### Return type : `bool`

<hr>

### `responseHasBody()`
#### Return type : `bool`

<hr>

### `isSafe()`
#### Return type : `bool`

<hr>

### `isIdempotent()`
#### Return type : `bool`

<hr>

### `compatibleWithCache()`
#### Return type : `bool`

<hr>

### `compatibleWithHtml()`
#### Return type : `bool`

<hr>


