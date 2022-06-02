# Permissions `final class`

> **FQN** : `Thor\Framework\Actions\Permissions`  
> **Extends** : [WebController](Thor_Web_WebController)  

  User permissions view and action and list WebController.

## Summary

### Public properties

* $method `:Thor\Http\Request\HttpMethod`
* $uri `:Thor\Http\UriInterface`

### Public methods

* [__construct](#__construct)()
* [permissionsForm](#permissionsForm)()
* [permissionsAction](#permissionsAction)()
* [addPermissionLine](#addPermissionLine)()

## Details

### Public methods

#### `__construct()`
##### Parameters

* [WebServer](Thor_Web_WebServer) `$webServer`

<hr>

#### `permissionsForm()`
##### Attributes

* `#[Authorization('manage-user')]`
* `#[Route('manage-permissions', '/permissions/form')]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `permissionsAction()`
##### Attributes

* `#[Authorization('manage-permissions')]`
* `#[Route('permissions-update', '/permissions/action', HttpMethod "POST")]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>

#### `addPermissionLine()`
##### Attributes

* `#[Authorization('manage-permissions', 'create-user')]`
* `#[Route('permission-line', '/permission/line', HttpMethod "GET")]`
##### Return type : [ResponseInterface](Thor_Http_Response_ResponseInterface)

<hr>


