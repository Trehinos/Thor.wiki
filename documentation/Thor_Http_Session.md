# Session `final class`

**Namesepace** : `Thor\Http\Session`

Common operations on session with an autostart.

## Static methods

### function abort : void
Rollbacks changes and terminate the session.

### function rollback : void
Rollbacks changes without terminate the session.

### function start : void
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* bool $regenerateId = false

### function delete : void
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

### function clear : void
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

### function commit : void
Writes changes in SESSION and terminate the session.

### function remove : void
Removes and unsets one element in session.

#### Parameters

* string $name

### function write : void
Sets an element in session

#### Parameters

* string $name
* mixed $value

### function read : mixed
Reads an element from session.

Returns $default if the element is not found.

#### Parameters

* string $name
* mixed $default = null


## Public methods

### function abort : void
Rollbacks changes and terminate the session.

### function rollback : void
Rollbacks changes without terminate the session.

### function start : void
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* bool $regenerateId = false

### function delete : void
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

### function clear : void
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

### function commit : void
Writes changes in SESSION and terminate the session.

### function remove : void
Removes and unsets one element in session.

#### Parameters

* string $name

### function write : void
Sets an element in session

#### Parameters

* string $name
* mixed $value

### function read : mixed
Reads an element from session.

Returns $default if the element is not found.

#### Parameters

* string $name
* mixed $default = null


