# Thor\Tools\Arrays  







## Methods

| Name | Description |
|------|-------------|
|[turnOver](#arraysturnover)|Transform an array
[
     0 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     1 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     2 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     3 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     ...
]
into an array
[
     'KEY' => [0 => 'VALUE', 1 => '', 2 => '', 3 => ''...],
     'KEY2' => [0 => 'VALUE', 1 => '', 2 => '', 3 => ''...],
     ...
]|




### Arrays::turnOver  

**Description**

```php
public static turnOver (array $input)
```

Transform an array
[
     0 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     1 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     2 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     3 => ['KEY' => 'VALUE', 'KEY2' => '', ...],
     ...
]
into an array
[
     'KEY' => [0 => 'VALUE', 1 => '', 2 => '', 3 => ''...],
     'KEY2' => [0 => 'VALUE', 1 => '', 2 => '', 3 => ''...],
     ...
] 

 

**Parameters**

* `(array) $input`

**Return Values**

`array`

> empty array if $input is invalid.


<hr />

