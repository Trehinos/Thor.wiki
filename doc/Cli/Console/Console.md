# Thor\Cli\Console\Console  

A class to control Cli output.





## Methods

| Name | Description |
|------|-------------|
|[__construct](#console__construct)|Constructs a new Console with default mode.|
|[__destruct](#console__destruct)|Reset the cursor|
|[bColor](#consolebcolor)|Change Background color.|
|[clear](#consoleclear)|Clear the screen|
|[color](#consolecolor)|Change Foreground color.|
|[echoes](#consoleechoes)|Write all the texts with specified modes/colors.|
|[fColor](#consolefcolor)|Change Foreground color.|
|[mode](#consolemode)|Changes Foreground and Background colors.|
|[write](#consolewrite)|Print a text on the screen.|
|[writeFix](#consolewritefix)|Print a text on the screen.|
|[writeInline](#consolewriteinline)|Print a text on the screen. And locate the cursor at the beginning of the same line.|
|[writeln](#consolewriteln)|Print a text on the screen. Then, print a new line.|




### Console::__construct  

**Description**

```php
public __construct (void)
```

Constructs a new Console with default mode. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Console::__destruct  

**Description**

```php
public __destruct (void)
```

Reset the cursor 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Console::bColor  

**Description**

```php
public bColor (\Color $bc, \Mode|null $mode)
```

Change Background color. 

 

**Parameters**

* `(\Color) $bc`
* `(\Mode|null) $mode`

**Return Values**

`\Console`




<hr />


### Console::clear  

**Description**

```php
public clear (void)
```

Clear the screen 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Console::color  

**Description**

```php
public color (\Color $color, \Mode|null $mode)
```

Change Foreground color. 

 

**Parameters**

* `(\Color) $color`
* `(\Mode|null) $mode`

**Return Values**

`\Console`




<hr />


### Console::echoes  

**Description**

```php
public echoes (\Color|\Mode|\CursorControl|\Stringable|string $elements)
```

Write all the texts with specified modes/colors. 

 

**Parameters**

* `(\Color|\Mode|\CursorControl|\Stringable|string) $elements`

**Return Values**

`$this`




<hr />


### Console::fColor  

**Description**

```php
public fColor (\Color $fc, \Mode|null $mode)
```

Change Foreground color. 

 

**Parameters**

* `(\Color) $fc`
* `(\Mode|null) $mode`

**Return Values**

`\Console`




<hr />


### Console::mode  

**Description**

```php
public mode (\Mode $mode)
```

Changes Foreground and Background colors. 

 

**Parameters**

* `(\Mode) $mode`

**Return Values**

`\Console`




<hr />


### Console::write  

**Description**

```php
public write (string $text)
```

Print a text on the screen. 

 

**Parameters**

* `(string) $text`

**Return Values**

`\Console`




<hr />


### Console::writeFix  

**Description**

```php
public writeFix (string $text, int $minSize, int $direction)
```

Print a text on the screen. 

 

**Parameters**

* `(string) $text`
* `(int) $minSize`
* `(int) $direction`

**Return Values**

`\Console`




<hr />


### Console::writeInline  

**Description**

```php
public writeInline (string $text)
```

Print a text on the screen. And locate the cursor at the beginning of the same line. 

 

**Parameters**

* `(string) $text`

**Return Values**

`\Console`




<hr />


### Console::writeln  

**Description**

```php
public writeln (string $text)
```

Print a text on the screen. Then, print a new line. 

 

**Parameters**

* `(string) $text`

**Return Values**

`\Console`




<hr />

