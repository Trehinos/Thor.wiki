# Users `final class`

> **FQN** : `Thor\Framework\Actions\Users`  
> **Extends** : [WebController](Thor_Web_WebController)  

  User forms view and action and list WebController.

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [usersInterface](#usersInterface)()
* [usersTable](#usersTable)()
* [usersTableActions](#usersTableActions)()
* [createForm](#createForm)()
* [createAction](#createAction)()
* [editForm](#editForm)()
* [editAction](#editAction)()
* [passwordForm](#passwordForm)()
* [passwordAction](#passwordAction)()
* [deleteAction](#deleteAction)()
* [userParametersFrom](#userParametersFrom)()
* [userParametersAction](#userParametersAction)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$webServer`

<hr>

#### `usersInterface()`
##### Attributes

* `#[Authorization('manage-user')]`
* `#[Route('users', '/users', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `usersTable()`
##### Attributes

* `#[Authorization('manage-user')]`
* `#[Route('users-table', '/users/table', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `usersTableActions()`
##### Attributes

* `#[Authorization('manage-user')]`
* `#[Route('users-table-actions', '/users/table/actions', HttpMethod "POST")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `createForm()`
##### Attributes

* `#[Authorization('manage-user', 'create-user')]`
* `#[Route('users-create-form', '/users/create/form', HttpMethod "GET")]`
##### Return type : [Response](Thor_Http_Response_Response)

<hr>

#### `createAction()`
##### Attributes

* `#[Authorization('manage-user', 'create-user')]`
* `#[Route('users-create-action', '/users/create/action', HttpMethod "POST")]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `editForm()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Authorization('manage-user', 'edit-user')]`
* `#[Route('users-edit-form', '/users/$public_id/edit/form', HttpMethod "GET", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `editAction()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Authorization('manage-user', 'edit-user')]`
* `#[Route('users-edit-action', '/users/$public_id/edit/action', HttpMethod "POST", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `passwordForm()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Route('users-change-password-form', '/users/$public_id/change-password/form', HttpMethod "GET", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `passwordAction()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Route('users-change-password-action', '/users/$public_id/change-password/action', HttpMethod "POST", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `deleteAction()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Authorization('manage-user', 'remove-user')]`
* `#[Route('users-delete-action', '/users/$public_id/delete/action', HttpMethod "POST", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `userParametersFrom()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Route('user-parameters-form', '/users/$public_id/parameters/form', HttpMethod "GET", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `userParametersAction()`
##### Parameters

* `string` `$public_id`

##### Attributes

* `#[Route('user-parameters-action', '/users/$public_id/parameters/action', HttpMethod "POST", {"public_id":"[A-Za-z0-9-]+"})]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


