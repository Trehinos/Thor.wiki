# PdoTransaction `final class`

> **FQN** : `Thor\Database\PdoExtension\PdoTransaction`  
> **Extends** : [PdoRequester](Thor_Database_PdoExtension_PdoRequester)  

  A PdoRequester with transactions. The queries are only executed at this object destruction or when  commit() is explicitly called.  
 If $autoTransaction is set to false, it will not perform the queries at destruction but only with commit().  
 The DBMS MUST be compatible with transactions.

## Summary

### Public methods

* [__construct](#__construct)()
* [__destruct](#__destruct)()
* [begin](#begin)() :  Sends a beginTransaction() to PDO...
* [commit](#commit)() :  Sends a commit() to PDO...
* [rollback](#rollback)() :  Sends a rollBack() to PDO...

## Details

### Public methods

#### `__construct()`
##### Parameters

* [PdoHandler](Thor_Database_PdoExtension_PdoHandler) `$handler`
* `bool` `$autoTransaction = true`

<hr>

#### `__destruct()`
<hr>

#### `begin()`
  Sends a beginTransaction() to PDO.

<hr>

#### `commit()`
  Sends a commit() to PDO.

<hr>

#### `rollback()`
  Sends a rollBack() to PDO.

<hr>


