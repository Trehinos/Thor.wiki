# Thor\Debug\LoggerInterface  

Describes a logger instance.

The message MUST be a string or object implementing __toString().

The message MAY contain placeholders in the form: {foo} where foo
will be replaced by the context data in key "foo".

The context array can contain arbitrary data, the only assumption that
can be made by implementors is that if an Exception instance is given
to produce a stack trace, it MUST be in a key named "exception".

See https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md
for the full interface specification.  





## Methods

| Name | Description |
|------|-------------|
|[alert](#loggerinterfacealert)|Action must be taken immediately.|
|[critical](#loggerinterfacecritical)|Critical conditions.|
|[debug](#loggerinterfacedebug)|Detailed debug information.|
|[emergency](#loggerinterfaceemergency)|System is unusable.|
|[error](#loggerinterfaceerror)|Runtime errors that do not require immediate action but should typically
be logged and monitored.|
|[info](#loggerinterfaceinfo)|Interesting events.|
|[log](#loggerinterfacelog)|Logs with an arbitrary level.|
|[notice](#loggerinterfacenotice)|Normal but significant events.|
|[warning](#loggerinterfacewarning)|Exceptional occurrences that are not errors.|




### LoggerInterface::alert  

**Description**

```php
public alert (\Stringable|string $message, array $context)
```

Action must be taken immediately. 

Example: Entire website down, database unavailable, etc. This should  
trigger the SMS alerts and wake you up. 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::critical  

**Description**

```php
public critical (\Stringable|string $message, array $context)
```

Critical conditions. 

Example: Application component unavailable, unexpected exception. 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::debug  

**Description**

```php
public debug (\Stringable|string $message, array $context)
```

Detailed debug information. 

 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::emergency  

**Description**

```php
public emergency (\Stringable|string $message, array $context)
```

System is unusable. 

 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::error  

**Description**

```php
public error (\Stringable|string $message, array $context)
```

Runtime errors that do not require immediate action but should typically
be logged and monitored. 

 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::info  

**Description**

```php
public info (\Stringable|string $message, array $context)
```

Interesting events. 

Example: User logs in, SQL logs. 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::log  

**Description**

```php
public log (\LogLevel $level, \Stringable|string $message, array $context)
```

Logs with an arbitrary level. 

 

**Parameters**

* `(\LogLevel) $level`
* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::notice  

**Description**

```php
public notice (\Stringable|string $message, array $context)
```

Normal but significant events. 

 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />


### LoggerInterface::warning  

**Description**

```php
public warning (\Stringable|string $message, array $context)
```

Exceptional occurrences that are not errors. 

Example: Use of deprecated APIs, poor use of an API, undesirable things  
that are not necessarily wrong. 

**Parameters**

* `(\Stringable|string) $message`
* `(array) $context`

**Return Values**

`void`




<hr />

