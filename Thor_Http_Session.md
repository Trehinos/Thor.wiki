# Session `final class`

**Namesepace** : `Thor\Http\Session`

Common operations on session with an autostart.

## Static methods

* [abort](#abort)() : Rollbacks changes and terminate the session.

* [rollback](#rollback)() : Rollbacks changes without terminate the session.

* [start](#start)() : Starts a session if not started. If $regenerateId is true, it creates a new session ID.

* [delete](#delete)() : Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

* [clear](#clear)() : Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

* [commit](#commit)() : Writes changes in SESSION and terminate the session.

* [remove](#remove)() : Removes and unsets one element in session.

* [write](#write)() : Sets an element in session

* [read](#read)() : Reads an element from session.  
  Returns $default if the element is not found.


## Public methods

* [abort](#abort)() : Rollbacks changes and terminate the session.

* [rollback](#rollback)() : Rollbacks changes without terminate the session.

* [start](#start)() : Starts a session if not started. If $regenerateId is true, it creates a new session ID.

* [delete](#delete)() : Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

* [clear](#clear)() : Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

* [commit](#commit)() : Writes changes in SESSION and terminate the session.

* [remove](#remove)() : Removes and unsets one element in session.

* [write](#write)() : Sets an element in session

* [read](#read)() : Reads an element from session.  
  Returns $default if the element is not found.


## Static methods

### `abort()`
Rollbacks changes and terminate the session.

#### Return type : `void`

### `rollback()`
Rollbacks changes without terminate the session.

#### Return type : `void`

### `start()`
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* `bool $regenerateId = false`

#### Return type : `void`

### `delete()`
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

#### Return type : `void`

### `clear()`
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

#### Return type : `void`

### `commit()`
Writes changes in SESSION and terminate the session.

#### Return type : `void`

### `remove()`
Removes and unsets one element in session.

#### Parameters

* `string $name`

#### Return type : `void`

### `write()`
Sets an element in session

#### Parameters

* `string $name`
* `mixed $value`

#### Return type : `void`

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

#### Return type : `void`

### `rollback()`
Rollbacks changes without terminate the session.

#### Return type : `void`

### `start()`
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* `bool $regenerateId = false`

#### Return type : `void`

### `delete()`
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

#### Return type : `void`

### `clear()`
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

#### Return type : `void`

### `commit()`
Writes changes in SESSION and terminate the session.

#### Return type : `void`

### `remove()`
Removes and unsets one element in session.

#### Parameters

* `string $name`

#### Return type : `void`

### `write()`
Sets an element in session

#### Parameters

* `string $name`
* `mixed $value`

#### Return type : `void`

### `read()`
Reads an element from session.  
  Returns $default if the element is not found.

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`


