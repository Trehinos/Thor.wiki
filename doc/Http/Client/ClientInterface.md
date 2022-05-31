# Thor\Http\Client\ClientInterface  







## Methods

| Name | Description |
|------|-------------|
|[sendRequest](#clientinterfacesendrequest)|Sends a PSR-7 request and returns a PSR-7 response.|




### ClientInterface::sendRequest  

**Description**

```php
public sendRequest (\RequestInterface $request)
```

Sends a PSR-7 request and returns a PSR-7 response. 

 

**Parameters**

* `(\RequestInterface) $request`

**Return Values**

`\ResponseInterface`




**Throws Exceptions**


`\ClientExceptionInterface`
> If an error happens while processing the request.

<hr />

