# Thor\Http\Session  

Common operations on session with an autostart.





## Methods

| Name | Description |
|------|-------------|
|[abort](#sessionabort)|Rollbacks changes and terminate the session.|
|[clear](#sessionclear)|Clears the current session.|
|[commit](#sessioncommit)|Writes changes in SESSION and terminate the session.|
|[delete](#sessiondelete)|Deletes all data in session, commit, and delete the session cookie.|
|[read](#sessionread)|Reads an element from session.|
|[remove](#sessionremove)|Removes and unsets one element in session.|
|[rollback](#sessionrollback)|Rollbacks changes without terminate the session.|
|[start](#sessionstart)|Starts a session if not started. If $regenerateId is true, it creates a new session ID.|
|[write](#sessionwrite)|Sets an element in session|




### Session::abort  

**Description**

```php
public static abort (void)
```

Rollbacks changes and terminate the session. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::clear  

**Description**

```php
public static clear (void)
```

Clears the current session. 

Does not invalidate the cookie, so a start() may retrieve the original data. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::commit  

**Description**

```php
public static commit (void)
```

Writes changes in SESSION and terminate the session. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::delete  

**Description**

```php
public static delete (void)
```

Deletes all data in session, commit, and delete the session cookie. 

Then start a session with a new ID. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::read  

**Description**

```php
public static read (void)
```

Reads an element from session. 

Returns $default if the element is not found. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::remove  

**Description**

```php
public static remove (void)
```

Removes and unsets one element in session. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::rollback  

**Description**

```php
public static rollback (void)
```

Rollbacks changes without terminate the session. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::start  

**Description**

```php
public static start (void)
```

Starts a session if not started. If $regenerateId is true, it creates a new session ID. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Session::write  

**Description**

```php
public static write (void)
```

Sets an element in session 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

