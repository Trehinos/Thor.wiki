# Thor\Http\Response\ResponseInterface  

Representation of an outgoing, server-side response.

Per the HTTP specification, this interface includes properties for
each of the following:

- Protocol version
- Status code and reason phrase
- Headers
- Message body

Responses are considered immutable; all methods that might change state MUST
be implemented such that they retain the internal state of the current
message and return an instance that contains the changed state.  

## Implements:
Thor\Http\MessageInterface



## Methods

| Name | Description |
|------|-------------|
|[getBody](#responseinterfacegetbody)|Gets the body of the message.|
|[getHeader](#responseinterfacegetheader)|Retrieves a message header value by the given case-insensitive name.|
|[getHeaderLine](#responseinterfacegetheaderline)|Retrieves a comma-separated string of the values for a single header.|
|[getHeaders](#responseinterfacegetheaders)|Retrieves all message header values.|
|[getProtocolVersion](#responseinterfacegetprotocolversion)|Retrieves the HTTP protocol version as a string.|
|[getReasonPhrase](#responseinterfacegetreasonphrase)|Gets the response reason phrase associated with the status code.|
|[getStatus](#responseinterfacegetstatus)|Gets the response status.|
|[getStatusCode](#responseinterfacegetstatuscode)|Gets the response status code.|
|[hasHeader](#responseinterfacehasheader)|Checks if a header exists by the given case-insensitive name.|
|[withAddedHeader](#responseinterfacewithaddedheader)|Return an instance with the specified header appended with the given value.|
|[withBody](#responseinterfacewithbody)|Return an instance with the specified message body.|
|[withHeader](#responseinterfacewithheader)|Return an instance with the provided value replacing the specified header.|
|[withProtocolVersion](#responseinterfacewithprotocolversion)|Return an instance with the specified HTTP protocol version.|
|[withStatus](#responseinterfacewithstatus)|Return an instance with the specified status code and, optionally, reason phrase.|
|[withoutHeader](#responseinterfacewithoutheader)|Return an instance without the specified header.|




### ResponseInterface::getBody  

**Description**

```php
public getBody (void)
```

Gets the body of the message. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\StreamInterface`

> Returns the body as a stream.


<hr />


### ResponseInterface::getHeader  

**Description**

```php
public getHeader (string $name)
```

Retrieves a message header value by the given case-insensitive name. 

This method returns an array of all the header values of the given  
case-insensitive header name.  
  
If the header does not appear in the message, this method MUST return an  
empty array. 

**Parameters**

* `(string) $name`
: Case-insensitive header field name.  

**Return Values**

`string[]`

> An array of string values as provided for the given  
header. If the header does not appear in the message, this method MUST  
return an empty array.


<hr />


### ResponseInterface::getHeaderLine  

**Description**

```php
public getHeaderLine (string $name)
```

Retrieves a comma-separated string of the values for a single header. 

This method returns all of the header values of the given  
case-insensitive header name as a string concatenated together using  
a comma.  
  
NOTE: Not all header values may be appropriately represented using  
comma concatenation. For such headers, use getHeader() instead  
and supply your own delimiter when concatenating.  
  
If the header does not appear in the message, this method MUST return  
an empty string. 

**Parameters**

* `(string) $name`
: Case-insensitive header field name.  

**Return Values**

`string`

> A string of values as provided for the given header  
concatenated together using a comma. If the header does not appear in  
the message, this method MUST return an empty string.


<hr />


### ResponseInterface::getHeaders  

**Description**

```php
public getHeaders (void)
```

Retrieves all message header values. 

The keys represent the header name as it will be sent over the wire, and  
each value is an array of strings associated with the header.  
  
    // Represent the headers as a string  
    foreach ($message->getHeaders() as $name => $values) {  
        echo $name . ": " . implode(", ", $values);  
    }  
  
    // Emit headers iteratively:  
    foreach ($message->getHeaders() as $name => $values) {  
        foreach ($values as $value) {  
            header(sprintf('%s: %s', $name, $value), false);  
        }  
    }  
  
While header names are not case-sensitive, getHeaders() will preserve the  
exact case in which headers were originally specified. 

**Parameters**

`This function has no parameters.`

**Return Values**

`string[][]`

> Returns an associative array of the message's headers. Each  
key MUST be a header name, and each value MUST be an array of strings  
for that header.


<hr />


### ResponseInterface::getProtocolVersion  

**Description**

```php
public getProtocolVersion (void)
```

Retrieves the HTTP protocol version as a string. 

The string MUST contain only the HTTP version number (e.g., "1.1", "1.0"). 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### ResponseInterface::getReasonPhrase  

**Description**

```php
public getReasonPhrase (void)
```

Gets the response reason phrase associated with the status code. 

Because a reason phrase is not a required element in a response  
status line, the reason phrase value MAY be null. Implementations MAY  
choose to return the default RFC 7231 recommended reason phrase (or those  
listed in the IANA HTTP Status Code Registry) for the response's  
status code. 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`

> Reason phrase; must return an empty string if none present.


<hr />


### ResponseInterface::getStatus  

**Description**

```php
public getStatus (void)
```

Gets the response status. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`\HttpStatus`

> Status.


<hr />


### ResponseInterface::getStatusCode  

**Description**

```php
public getStatusCode (void)
```

Gets the response status code. 

The status code is a 3-digit integer result code of the server's attempt  
to understand and satisfy the request. 

**Parameters**

`This function has no parameters.`

**Return Values**

`int`

> Status code.


<hr />


### ResponseInterface::hasHeader  

**Description**

```php
public hasHeader (string $name)
```

Checks if a header exists by the given case-insensitive name. 

 

**Parameters**

* `(string) $name`
: Case-insensitive header field name.  

**Return Values**

`bool`

> Returns true if any header names match the given header  
name using a case-insensitive string comparison. Returns false if  
no matching header name is found in the message.


<hr />


### ResponseInterface::withAddedHeader  

**Description**

```php
public withAddedHeader (string $name, string|string[] $value)
```

Return an instance with the specified header appended with the given value. 

Existing values for the specified header will be maintained. The new  
value(s) will be appended to the existing list. If the header did not  
exist previously, it will be added.  
  
This method MUST be implemented in such a way as to retain the  
immutability of the message, and MUST return an instance that has the  
new header and/or value. 

**Parameters**

* `(string) $name`
: Case-insensitive header field name to add.  
* `(string|string[]) $value`
: Header value(s).  

**Return Values**

`static`




**Throws Exceptions**


`\InvalidArgumentException`
> for invalid header names or values.

<hr />


### ResponseInterface::withBody  

**Description**

```php
public withBody (\StreamInterface $body)
```

Return an instance with the specified message body. 

The body MUST be a StreamInterface object.  
  
This method MUST be implemented in such a way as to retain the  
immutability of the message, and MUST return a new instance that has the  
new body stream. 

**Parameters**

* `(\StreamInterface) $body`
: Body.  

**Return Values**

`static`




**Throws Exceptions**


`\InvalidArgumentException`
> When the body is not valid.

<hr />


### ResponseInterface::withHeader  

**Description**

```php
public withHeader (string $name, string|string[] $value)
```

Return an instance with the provided value replacing the specified header. 

While header names are case-insensitive, the casing of the header will  
be preserved by this function, and returned from getHeaders().  
  
This method MUST be implemented in such a way as to retain the  
immutability of the message, and MUST return an instance that has the  
new and/or updated header and value. 

**Parameters**

* `(string) $name`
: Case-insensitive header field name.  
* `(string|string[]) $value`
: Header value(s).  

**Return Values**

`static`




**Throws Exceptions**


`\InvalidArgumentException`
> for invalid header names or values.

<hr />


### ResponseInterface::withProtocolVersion  

**Description**

```php
public withProtocolVersion (void)
```

Return an instance with the specified HTTP protocol version. 

The version string MUST contain only the HTTP version number (e.g.,  
"1.1", "1.0").  
  
This method MUST be implemented in such a way as to retain the  
immutability of the message, and MUST return an instance that has the  
new protocol version. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### ResponseInterface::withStatus  

**Description**

```php
public withStatus (\HttpStatus $status)
```

Return an instance with the specified status code and, optionally, reason phrase. 

If no reason phrase is specified, implementations MAY choose to default  
to the RFC 7231 or IANA recommended reason phrase for the response's  
status code.  
  
This method MUST be implemented in such a way as to retain the  
immutability of the message, and MUST return an instance that has the  
updated status and reason phrase. 

**Parameters**

* `(\HttpStatus) $status`

**Return Values**

`static`




<hr />


### ResponseInterface::withoutHeader  

**Description**

```php
public withoutHeader (string $name)
```

Return an instance without the specified header. 

Header resolution MUST be done without case-sensitivity.  
  
This method MUST be implemented in such a way as to retain the  
immutability of the message, and MUST return an instance that removes  
the named header. 

**Parameters**

* `(string) $name`
: Case-insensitive header field name to remove.  

**Return Values**

`static`




<hr />

