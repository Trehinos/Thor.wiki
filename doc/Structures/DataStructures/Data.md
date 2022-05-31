# Thor\Structures\DataStructures\Data  



## Implements:
ArrayAccess, Iterator, Countable, Traversable, Thor\Structures\DataStructures\ListInterface, Thor\Structures\DataStructures\Stack, Thor\Structures\DataStructures\Iterator, Thor\Structures\DataStructures\Queue

## Extend:

Thor\Structures\Collection\Collection

## Methods

| Name | Description |
|------|-------------|
|[dequeue](#datadequeue)||
|[first](#datafirst)||
|[last](#datalast)||
|[penultimate](#datapenultimate)||
|[previous](#dataprevious)||
|[queue](#dataqueue)||
|[second](#datasecond)||

## Inherited methods

| Name | Description |
|------|-------------|
| [__construct](https://secure.php.net/manual/en/thor\structures\collection\collection.__construct.php) | - |
| [__serialize](https://secure.php.net/manual/en/thor\structures\collection\collection.__serialize.php) | - |
| [__unserialize](https://secure.php.net/manual/en/thor\structures\collection\collection.__unserialize.php) | - |
| [changeKeyCase](https://secure.php.net/manual/en/thor\structures\collection\collection.changekeycase.php) | - |
| [chunk](https://secure.php.net/manual/en/thor\structures\collection\collection.chunk.php) | - |
| [column](https://secure.php.net/manual/en/thor\structures\collection\collection.column.php) | - |
| [combine](https://secure.php.net/manual/en/thor\structures\collection\collection.combine.php) | - |
| [count](https://secure.php.net/manual/en/thor\structures\collection\collection.count.php) | - |
| [countValues](https://secure.php.net/manual/en/thor\structures\collection\collection.countvalues.php) | - |
| [current](https://secure.php.net/manual/en/thor\structures\collection\collection.current.php) | - |
| [diff](https://secure.php.net/manual/en/thor\structures\collection\collection.diff.php) | - |
| [diffAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.diffassoc.php) | - |
| [diffKey](https://secure.php.net/manual/en/thor\structures\collection\collection.diffkey.php) | - |
| [diffUAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.diffuassoc.php) | - |
| [diffUKey](https://secure.php.net/manual/en/thor\structures\collection\collection.diffukey.php) | - |
| [fill](https://secure.php.net/manual/en/thor\structures\collection\collection.fill.php) | - |
| [fillKeys](https://secure.php.net/manual/en/thor\structures\collection\collection.fillkeys.php) | - |
| [filter](https://secure.php.net/manual/en/thor\structures\collection\collection.filter.php) | - |
| [flip](https://secure.php.net/manual/en/thor\structures\collection\collection.flip.php) | - |
| [in](https://secure.php.net/manual/en/thor\structures\collection\collection.in.php) | - |
| [intersect](https://secure.php.net/manual/en/thor\structures\collection\collection.intersect.php) | - |
| [intersectAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.intersectassoc.php) | - |
| [intersectKey](https://secure.php.net/manual/en/thor\structures\collection\collection.intersectkey.php) | - |
| [intersectUAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.intersectuassoc.php) | - |
| [intersectUKey](https://secure.php.net/manual/en/thor\structures\collection\collection.intersectukey.php) | - |
| [isList](https://secure.php.net/manual/en/thor\structures\collection\collection.islist.php) | - |
| [kSort](https://secure.php.net/manual/en/thor\structures\collection\collection.ksort.php) | - |
| [key](https://secure.php.net/manual/en/thor\structures\collection\collection.key.php) | - |
| [keyExists](https://secure.php.net/manual/en/thor\structures\collection\collection.keyexists.php) | - |
| [keyFirst](https://secure.php.net/manual/en/thor\structures\collection\collection.keyfirst.php) | - |
| [keyLast](https://secure.php.net/manual/en/thor\structures\collection\collection.keylast.php) | - |
| [keys](https://secure.php.net/manual/en/thor\structures\collection\collection.keys.php) | - |
| [map](https://secure.php.net/manual/en/thor\structures\collection\collection.map.php) | - |
| [merge](https://secure.php.net/manual/en/thor\structures\collection\collection.merge.php) | - |
| [mergeRecursive](https://secure.php.net/manual/en/thor\structures\collection\collection.mergerecursive.php) | - |
| [multiSort](https://secure.php.net/manual/en/thor\structures\collection\collection.multisort.php) | - |
| [natSort](https://secure.php.net/manual/en/thor\structures\collection\collection.natsort.php) | - |
| [next](https://secure.php.net/manual/en/thor\structures\collection\collection.next.php) | - |
| [offsetExists](https://secure.php.net/manual/en/thor\structures\collection\collection.offsetexists.php) | - |
| [offsetGet](https://secure.php.net/manual/en/thor\structures\collection\collection.offsetget.php) | - |
| [offsetSet](https://secure.php.net/manual/en/thor\structures\collection\collection.offsetset.php) | - |
| [offsetUnset](https://secure.php.net/manual/en/thor\structures\collection\collection.offsetunset.php) | - |
| [pad](https://secure.php.net/manual/en/thor\structures\collection\collection.pad.php) | - |
| [pop](https://secure.php.net/manual/en/thor\structures\collection\collection.pop.php) | - |
| [product](https://secure.php.net/manual/en/thor\structures\collection\collection.product.php) | - |
| [push](https://secure.php.net/manual/en/thor\structures\collection\collection.push.php) | - |
| [rand](https://secure.php.net/manual/en/thor\structures\collection\collection.rand.php) | - |
| [range](https://secure.php.net/manual/en/thor\structures\collection\collection.range.php) | - |
| [reduce](https://secure.php.net/manual/en/thor\structures\collection\collection.reduce.php) | - |
| [replace](https://secure.php.net/manual/en/thor\structures\collection\collection.replace.php) | - |
| [replaceRecursive](https://secure.php.net/manual/en/thor\structures\collection\collection.replacerecursive.php) | - |
| [reverse](https://secure.php.net/manual/en/thor\structures\collection\collection.reverse.php) | - |
| [rewind](https://secure.php.net/manual/en/thor\structures\collection\collection.rewind.php) | - |
| [search](https://secure.php.net/manual/en/thor\structures\collection\collection.search.php) | - |
| [shift](https://secure.php.net/manual/en/thor\structures\collection\collection.shift.php) | - |
| [shuffle](https://secure.php.net/manual/en/thor\structures\collection\collection.shuffle.php) | - |
| [slice](https://secure.php.net/manual/en/thor\structures\collection\collection.slice.php) | - |
| [sort](https://secure.php.net/manual/en/thor\structures\collection\collection.sort.php) | - |
| [splice](https://secure.php.net/manual/en/thor\structures\collection\collection.splice.php) | - |
| [sum](https://secure.php.net/manual/en/thor\structures\collection\collection.sum.php) | - |
| [toArray](https://secure.php.net/manual/en/thor\structures\collection\collection.toarray.php) | - |
| [uDiff](https://secure.php.net/manual/en/thor\structures\collection\collection.udiff.php) | - |
| [uDiffAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.udiffassoc.php) | - |
| [uDiffUAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.udiffuassoc.php) | - |
| [uIntersect](https://secure.php.net/manual/en/thor\structures\collection\collection.uintersect.php) | - |
| [uIntersectAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.uintersectassoc.php) | - |
| [uIntersectUAssoc](https://secure.php.net/manual/en/thor\structures\collection\collection.uintersectuassoc.php) | - |
| [uSort](https://secure.php.net/manual/en/thor\structures\collection\collection.usort.php) | - |
| [unique](https://secure.php.net/manual/en/thor\structures\collection\collection.unique.php) | - |
| [unshift](https://secure.php.net/manual/en/thor\structures\collection\collection.unshift.php) | - |
| [valid](https://secure.php.net/manual/en/thor\structures\collection\collection.valid.php) | - |
| [values](https://secure.php.net/manual/en/thor\structures\collection\collection.values.php) | - |
| [walk](https://secure.php.net/manual/en/thor\structures\collection\collection.walk.php) | - |



### Data::dequeue  

**Description**

```php
 dequeue (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Data::first  

**Description**

```php
 first (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Data::last  

**Description**

```php
 last (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Data::penultimate  

**Description**

```php
 penultimate (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Data::previous  

**Description**

```php
 previous (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Data::queue  

**Description**

```php
 queue (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Data::second  

**Description**

```php
 second (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

