# Thor\Http\Request\RequestFactory  







## Methods

| Name | Description |
|------|-------------|
|[formPost](#requestfactoryformpost)||
|[get](#requestfactoryget)||
|[head](#requestfactoryhead)||
|[http11Request](#requestfactoryhttp11request)|Performs a Request::create() with some default headers|
|[jsonPost](#requestfactoryjsonpost)||
|[jsonPut](#requestfactoryjsonput)||
|[multipart](#requestfactorymultipart)||
|[post](#requestfactorypost)||
|[put](#requestfactoryput)||




### RequestFactory::formPost  

**Description**

```php
 formPost (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::get  

**Description**

```php
 get (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::head  

**Description**

```php
 head (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::http11Request  

**Description**

```php
public static http11Request (\HttpMethod $method, \UriInterface $uri, string $data, array $headers, string $contentType)
```

Performs a Request::create() with some default headers 

 

**Parameters**

* `(\HttpMethod) $method`
* `(\UriInterface) $uri`
* `(string) $data`
* `(array) $headers`
* `(string) $contentType`

**Return Values**

`\Request`

> with headers :  
Host: $uri->getHost()  
Content-length: strlen($data)


<hr />


### RequestFactory::jsonPost  

**Description**

```php
 jsonPost (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::jsonPut  

**Description**

```php
 jsonPut (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::multipart  

**Description**

```php
 multipart (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::post  

**Description**

```php
 post (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### RequestFactory::put  

**Description**

```php
 put (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

