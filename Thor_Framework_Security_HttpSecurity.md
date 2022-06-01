# HttpSecurity `class`

> **Extends** : [Security](Thor\Security\Security)  
> **Implements** : [SecurityInterface](Thor_Security_SecurityInterface)  
> **Namespace** : `Thor\Framework\Security\HttpSecurity`

Default HTTP security context.

## Public methods

* [__construct](#__construct)()
* [protect](#protect)()

## Public methods

### `__construct()`
#### Parameters

* `Thor\Database\PdoExtension\PdoRequester $requester`
* `array $firewalls = []`

<hr>

### `protect()`
#### Parameters

* `Thor\Http\Request\ServerRequestInterface $request`

#### Return type : `?Thor\Http\Response\ResponseInterface`

<hr>


