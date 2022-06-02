# HttpSecurity `class`

> **FQN** : `Thor\Framework\Security\HttpSecurity`  
> **Extends** : [Security](Thor_Security_Security)  
> **Implements** : [SecurityInterface](Thor_Security_SecurityInterface)  

  Default HTTP security context.

## Summary

### Public methods

* [__construct](#__construct)()
* [protect](#protect)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [PdoRequester](Thor_Database_PdoExtension_PdoRequester) `$requester`
* `array` `$firewalls = []`

<hr>

#### `protect()`
##### Parameters

* [ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `$request`

##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


