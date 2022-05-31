# Session `final class`

**Namesepace** : `Thor\Http\Session`

Common operations on session with an autostart.

## Static methods

### function abort()
Rollbacks changes and terminate the session.

#### Return type

void### function rollback()
Rollbacks changes without terminate the session.

#### Return type

void### function start()
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* bool $regenerateId = false

#### Return type

void### function delete()
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

#### Return type

void### function clear()
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

#### Return type

void### function commit()
Writes changes in SESSION and terminate the session.

#### Return type

void### function remove()
Removes and unsets one element in session.

#### Parameters

* string $name

#### Return type

void### function write()
Sets an element in session

#### Parameters

* string $name
* mixed $value

#### Return type

void### function read()
Reads an element from session.

Returns $default if the element is not found.

#### Parameters

* string $name
* mixed $default = null

#### Return type

mixed
## Public methods

### function abort()
Rollbacks changes and terminate the session.

#### Return type

void### function rollback()
Rollbacks changes without terminate the session.

#### Return type

void### function start()
Starts a session if not started. If $regenerateId is true, it creates a new session ID.

#### Parameters

* bool $regenerateId = false

#### Return type

void### function delete()
Deletes all data in session, commit, and delete the session cookie.
Then start a session with a new ID.

#### Return type

void### function clear()
Clears the current session.
Does not invalidate the cookie, so a start() may retrieve the original data.

#### Return type

void### function commit()
Writes changes in SESSION and terminate the session.

#### Return type

void### function remove()
Removes and unsets one element in session.

#### Parameters

* string $name

#### Return type

void### function write()
Sets an element in session

#### Parameters

* string $name
* mixed $value

#### Return type

void### function read()
Reads an element from session.

Returns $default if the element is not found.

#### Parameters

* string $name
* mixed $default = null

#### Return type

mixed
