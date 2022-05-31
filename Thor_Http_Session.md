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

<hr>

### `rollback()`
Rollbacks changes without terminate the session.

<hr>

### `start()`
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* `bool $regenerateId = false`

<hr>

### `delete()`
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

<hr>

### `clear()`
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

<hr>

### `commit()`
Writes changes in SESSION and terminate the session.

<hr>

### `remove()`
Removes and unsets one element in session.

#### Parameters

* `string $name`

<hr>

### `write()`
Sets an element in session

#### Parameters

* `string $name`
* `mixed $value`

<hr>

### `read()`
Reads an element from session.

Returns $default if the element is not found.

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

<hr>


## Public methods

### `abort()`
Rollbacks changes and terminate the session.

<hr>

### `rollback()`
Rollbacks changes without terminate the session.

<hr>

### `start()`
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* `bool $regenerateId = false`

<hr>

### `delete()`
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

<hr>

### `clear()`
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

<hr>

### `commit()`
Writes changes in SESSION and terminate the session.

<hr>

### `remove()`
Removes and unsets one element in session.

#### Parameters

* `string $name`

<hr>

### `write()`
Sets an element in session

#### Parameters

* `string $name`
* `mixed $value`

<hr>

### `read()`
Reads an element from session.

Returns $default if the element is not found.

#### Parameters

* `string $name`
* `mixed $default = null`

#### Return type : `mixed`

<hr>


