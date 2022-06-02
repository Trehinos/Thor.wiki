# UserCommand `final class`

> **FQN** : `Thor\Framework\Commands\UserCommand`  
> **Extends** : [Command](Thor_Cli_Command)  

  This Command contains user management Thor-Api commands :   - user/create   - user/edit   - user/delete   - user/list

## Summary

### Public methods

* [__construct](#__construct)()
* [createUser](#createUser)() :  Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD ...
* [editUser](#editUser)() :  Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NE...
* [guardPid](#guardPid)()
* [deleteUser](#deleteUser)() :  Thor\Framework user/delete -pid PID ...
* [listUsers](#listUsers)() :  Thor\Framework user/list [-search SEARCH_STRING] ...

## Details

### Public methods

#### `__construct()`
##### Parameters

* `string` `$command`
* `array` `$args`
* [CliKernel](Thor_Cli_CliKernel) `$kernel`

<hr>

#### `createUser()`
  Thor\Framework user/create -username USERNAME -password CLEAR_PASSWORD

<hr>

#### `editUser()`
  Thor\Framework user/create -pid PID [-username NEW_USERNAME] [-password NEW_CLEAR_PASSWORD]

<hr>

#### `guardPid()`
##### Parameters

* `?string` `$pid`

<hr>

#### `deleteUser()`
  Thor\Framework user/delete -pid PID

<hr>

#### `listUsers()`
  Thor\Framework user/list [-search SEARCH_STRING]

<hr>


