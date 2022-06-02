# Configuration `final class`

> **FQN** : `Thor\Framework\Actions\Configuration`  
> **Extends** : [WebController](Thor_Web_WebController)  

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [configView](#configView)()
* [saveConfig](#saveConfig)()
* [databaseView](#databaseView)()
* [saveDatabase](#saveDatabase)()
* [securityView](#securityView)()
* [saveSecurity](#saveSecurity)()
* [notImplemented](#notImplemented)()

## Details

### Public methods

#### `configView()`
##### Attributes

* `#[Route('config-config', '/config/general')]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `saveConfig()`
##### Attributes

* `#[Route('config-save', '/config-save/general', HttpMethod "POST")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `databaseView()`
##### Attributes

* `#[Route('database-config', '/config/database')]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `saveDatabase()`
##### Attributes

* `#[Route('database-save', '/config-save/database', HttpMethod "POST")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `securityView()`
##### Attributes

* `#[Route('security-config', '/config/security')]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `saveSecurity()`
##### Attributes

* `#[Route('security-save', '/config-save/security', HttpMethod "POST")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `notImplemented()`
##### Attributes

* `#[Route('config-not-implemented', '/config/not-implemented')]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>


