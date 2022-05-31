# Session `final class`

**Namespace** : `Thor\Http\Session`

Common operations on session with an autostart...
## Static methods

* [abort](#abort)() : Rollbacks changes and terminate the session...
* [rollback](#rollback)() : Rollbacks changes without terminate the session...
* [start](#start)() : Starts a session if not started...
* [delete](#delete)() : Deletes all data in session, commit, and delete the session cookie...
* [clear](#clear)() : Clears the current session...
* [commit](#commit)() : Writes changes in SESSION and terminate the session...
* [remove](#remove)() : Removes and unsets one element in session...
* [write](#write)() : ...
* [read](#read)() : Reads an element from session...

## Public methods

* [abort](#abort)() : Rollbacks changes and terminate the session...
* [rollback](#rollback)() : Rollbacks changes without terminate the session...
* [start](#start)() : Starts a session if not started...
* [delete](#delete)() : Deletes all data in session, commit, and delete the session cookie...
* [clear](#clear)() : Clears the current session...
* [commit](#commit)() : Writes changes in SESSION and terminate the session...
* [remove](#remove)() : Removes and unsets one element in session...
* [write](#write)() : ...
* [read](#read)() : Reads an element from session...

## Static methods

### `abort()`
Rollbacks changes and terminate the session.  

### `rollback()`
Rollbacks changes without terminate the session.  

### `start()`
Starts a session if not started. If $regenerateId is true, it creates a new session ID.  

#### Parameters

* `bool $regenerateId = false`

### `delete()`
Deletes all data in session, commit, and delete the session cookie.  
Then start a session with a new ID.  

### `clear()`
Clears the current session.  
Does not invalidate the cookie, so a start() may retrieve the original data.  

### `commit()`
Writes changes in SESSION and terminate the session.  

### `remove()`
Removes and unsets one element in session.  

#### Parameters

* `string $name`

### `write()`
Sets an element in session  

#### Parameters

* `string $name`
* `mixed $value`

### `read()`
Reads an element from session.  
Returns $default if the element is not found.  

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`


## Public methods

### `abort()`
Rollbacks changes and terminate the session.  

### `rollback()`
Rollbacks changes without terminate the session.  

### `start()`
Starts a session if not started. If $regenerateId is true, it creates a new session ID.  

#### Parameters

* `bool $regenerateId = false`

### `delete()`
Deletes all data in session, commit, and delete the session cookie.  
Then start a session with a new ID.  

### `clear()`
Clears the current session.  
Does not invalidate the cookie, so a start() may retrieve the original data.  

### `commit()`
Writes changes in SESSION and terminate the session.  

### `remove()`
Removes and unsets one element in session.  

#### Parameters

* `string $name`

### `write()`
Sets an element in session  

#### Parameters

* `string $name`
* `mixed $value`

### `read()`
Reads an element from session.  
Returns $default if the element is not found.  

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`


