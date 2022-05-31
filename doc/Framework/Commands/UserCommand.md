# Thor\Framework\Commands\UserCommand  

This Command contains user management Thor-Api commands :
 - user/create
 - user/edit
 - user/delete
 - user/list



## Extend:

Thor\Cli\Command

## Methods

| Name | Description |
|------|-------------|
|[createUser](#usercommandcreateuser)|Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD|
|[deleteUser](#usercommanddeleteuser)|Thor\Framework user/delete -pid PID|
|[editUser](#usercommandedituser)|Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]|
|[guardPid](#usercommandguardpid)||
|[listUsers](#usercommandlistusers)|Thor\Framework user/list [-search SEARCH_STRING]|

## Inherited methods

| Name | Description |
|------|-------------|
|__construct|Construct a new Command in a CliKernel.|
|error|Displays an error and stops the execution of the program.|
|get|Get an argument of this command.|
|getArgs|Get arguments of this command with values from the command line.|
|help|Display this command's help.|
|set|Set an argument of this command.|
|usage|Display this command's usage.|



### UserCommand::createUser  

**Description**

```php
public createUser (void)
```

Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />


### UserCommand::deleteUser  

**Description**

```php
public deleteUser (void)
```

Thor\Framework user/delete -pid PID 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />


### UserCommand::editUser  

**Description**

```php
public editUser (void)
```

Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD] 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />


### UserCommand::guardPid  

**Description**

```php
 guardPid (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### UserCommand::listUsers  

**Description**

```php
public listUsers (void)
```

Thor\Framework user/list [-search SEARCH_STRING] 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`


<hr />

