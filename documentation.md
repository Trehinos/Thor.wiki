# Thor's classes documentation

## Summary

* [Thor](#Thor-module) module
* [Thor\Cache](#ThorCache-module) module
* [Thor\Cli](#ThorCli-module) module
* [Thor\Configuration](#ThorConfiguration-module) module
* [Thor\Database](#ThorDatabase-module) module
* [Thor\Debug](#ThorDebug-module) module
* [Thor\FileSystem](#ThorFileSystem-module) module
* [Thor\Framework](#ThorFramework-module) module
* [Thor\Http](#ThorHttp-module) module
* [Thor\Security](#ThorSecurity-module) module
* [Thor\Stream](#ThorStream-module) module
* [Thor\Structures](#ThorStructures-module) module
* [Thor\Tools](#ThorTools-module) module
* [Thor\Validation](#ThorValidation-module) module
* [Thor\Web](#ThorWeb-module) module

## Modules

### Thor module
* [Thor\Application](Thor_Application) `final class`
* [Thor\Env](Thor_Env) `enum`
* [Thor\Executable](Thor_Executable) `interface`
* [Thor\Globals](Thor_Globals) `final class`
* [Thor\KernelInterface](Thor_KernelInterface) `interface`
* [Thor\Thor](Thor_Thor) `final class`
### Thor\Cache module
* [Thor\Cache\Cache](Thor_Cache_Cache) `class`
* [Thor\Cache\CacheInterface](Thor_Cache_CacheInterface) `interface`
* [Thor\Cache\CacheItem](Thor_Cache_CacheItem) `class`
### Thor\Cli module
* [Thor\Cli\Automaton](Thor_Cli_Automaton) `abstract class`
* [Thor\Cli\CliKernel](Thor_Cli_CliKernel) `final class`
* [Thor\Cli\Command](Thor_Cli_Command) `abstract class`
* [Thor\Cli\Daemon](Thor_Cli_Daemon) `abstract class`
* [Thor\Cli\DaemonScheduler](Thor_Cli_DaemonScheduler) `final class`
* [Thor\Cli\DaemonState](Thor_Cli_DaemonState) `final class`
* [Thor\Cli\Repl](Thor_Cli_Repl) `final class`
* [Thor\Cli\Console\Color](Thor_Cli_Console_Color) `enum`
* [Thor\Cli\Console\Console](Thor_Cli_Console_Console) `class`
* [Thor\Cli\Console\CursorControl](Thor_Cli_Console_CursorControl) `class`
* [Thor\Cli\Console\FixedOutput](Thor_Cli_Console_FixedOutput) `class`
* [Thor\Cli\Console\Mode](Thor_Cli_Console_Mode) `enum`
### Thor\Configuration module
* [Thor\Configuration\Configuration](Thor_Configuration_Configuration) `class`
* [Thor\Configuration\ConfigurationFromFile](Thor_Configuration_ConfigurationFromFile) `class`
* [Thor\Configuration\ThorConfiguration](Thor_Configuration_ThorConfiguration) `final class`
### Thor\Database module
* [Thor\Database\PdoExtension\PdoArrayCrud](Thor_Database_PdoExtension_PdoArrayCrud) `final class`
* [Thor\Database\PdoExtension\PdoCollection](Thor_Database_PdoExtension_PdoCollection) `final class`
* [Thor\Database\PdoExtension\PdoHandler](Thor_Database_PdoExtension_PdoHandler) `final class`
* [Thor\Database\PdoExtension\PdoMigrator](Thor_Database_PdoExtension_PdoMigrator) `final class`
* [Thor\Database\PdoExtension\PdoRequester](Thor_Database_PdoExtension_PdoRequester) `class`
* [Thor\Database\PdoExtension\PdoTransaction](Thor_Database_PdoExtension_PdoTransaction) `final class`
* [Thor\Database\PdoTable\Criteria](Thor_Database_PdoTable_Criteria) `final class`
* [Thor\Database\PdoTable\CrudHelper](Thor_Database_PdoTable_CrudHelper) `final class`
* [Thor\Database\PdoTable\CrudInterface](Thor_Database_PdoTable_CrudInterface) `interface`
* [Thor\Database\PdoTable\HasId](Thor_Database_PdoTable_HasId) `interface`
* [Thor\Database\PdoTable\HasIdTrait](Thor_Database_PdoTable_HasIdTrait) `trait`
* [Thor\Database\PdoTable\HasPublicId](Thor_Database_PdoTable_HasPublicId) `interface`
* [Thor\Database\PdoTable\HasPublicIdTrait](Thor_Database_PdoTable_HasPublicIdTrait) `trait`
* [Thor\Database\PdoTable\SchemaHelper](Thor_Database_PdoTable_SchemaHelper) `final class`
* [Thor\Database\PdoTable\Driver\DriverInterface](Thor_Database_PdoTable_Driver_DriverInterface) `interface`
* [Thor\Database\PdoTable\Driver\MySql](Thor_Database_PdoTable_Driver_MySql) `class`
* [Thor\Database\PdoTable\Driver\Sqlite](Thor_Database_PdoTable_Driver_Sqlite) `class`
* [Thor\Database\PdoTable\PdoTable\AbstractPdoRow](Thor_Database_PdoTable_PdoTable_AbstractPdoRow) `abstract class`
* [Thor\Database\PdoTable\PdoTable\BasePdoRow](Thor_Database_PdoTable_PdoTable_BasePdoRow) `abstract class`
* [Thor\Database\PdoTable\PdoTable\BasePdoTable](Thor_Database_PdoTable_PdoTable_BasePdoTable) `abstract class`
* [Thor\Database\PdoTable\PdoTable\PdoAttributesReader](Thor_Database_PdoTable_PdoTable_PdoAttributesReader) `final class`
* [Thor\Database\PdoTable\PdoTable\PdoRowConverter](Thor_Database_PdoTable_PdoTable_PdoRowConverter) `final class`
* [Thor\Database\PdoTable\PdoTable\PdoRowException](Thor_Database_PdoTable_PdoTable_PdoRowException) `class`
* [Thor\Database\PdoTable\PdoTable\PdoRowInterface](Thor_Database_PdoTable_PdoTable_PdoRowInterface) `interface`
* [Thor\Database\PdoTable\PdoTable\PdoRowTrait](Thor_Database_PdoTable_PdoTable_PdoRowTrait) `trait`
* [Thor\Database\PdoTable\PdoTable\Attributes\PdoColumn](Thor_Database_PdoTable_PdoTable_Attributes_PdoColumn) `class`
* [Thor\Database\PdoTable\PdoTable\Attributes\PdoForeignKey](Thor_Database_PdoTable_PdoTable_Attributes_PdoForeignKey) `class`
* [Thor\Database\PdoTable\PdoTable\Attributes\PdoIndex](Thor_Database_PdoTable_PdoTable_Attributes_PdoIndex) `class`
* [Thor\Database\PdoTable\PdoTable\Attributes\PdoTable](Thor_Database_PdoTable_PdoTable_Attributes_PdoTable) `class`
* [Thor\Database\PdoTable\TableType\ArrayType](Thor_Database_PdoTable_TableType_ArrayType) `class`
* [Thor\Database\PdoTable\TableType\BaseType](Thor_Database_PdoTable_TableType_BaseType) `abstract class`
* [Thor\Database\PdoTable\TableType\BooleanType](Thor_Database_PdoTable_TableType_BooleanType) `class`
* [Thor\Database\PdoTable\TableType\IntegerType](Thor_Database_PdoTable_TableType_IntegerType) `class`
* [Thor\Database\PdoTable\TableType\SqlType](Thor_Database_PdoTable_TableType_SqlType) `class`
* [Thor\Database\PdoTable\TableType\StringType](Thor_Database_PdoTable_TableType_StringType) `class`
* [Thor\Database\PdoTable\TableType\TableTypeInterface](Thor_Database_PdoTable_TableType_TableTypeInterface) `interface`
### Thor\Debug module
* [Thor\Debug\LogLevel](Thor_Debug_LogLevel) `enum`
* [Thor\Debug\Logger](Thor_Debug_Logger) `final class`
* [Thor\Debug\LoggerInterface](Thor_Debug_LoggerInterface) `interface`
### Thor\FileSystem module
* [Thor\FileSystem\File](Thor_FileSystem_File) `class`
* [Thor\FileSystem\FileSystem](Thor_FileSystem_FileSystem) `final class`
* [Thor\FileSystem\Folder](Thor_FileSystem_Folder) `final class`
### Thor\Framework module
* [Thor\Framework\Actions\Api](Thor_Framework_Actions_Api) `final class`
* [Thor\Framework\Actions\Assets](Thor_Framework_Actions_Assets) `final class`
* [Thor\Framework\Actions\Configuration](Thor_Framework_Actions_Configuration) `final class`
* [Thor\Framework\Actions\Main](Thor_Framework_Actions_Main) `final class`
* [Thor\Framework\Actions\Permissions](Thor_Framework_Actions_Permissions) `final class`
* [Thor\Framework\Actions\Security](Thor_Framework_Actions_Security) `final class`
* [Thor\Framework\Actions\Users](Thor_Framework_Actions_Users) `final class`
* [Thor\Framework\Commands\CoreCommand](Thor_Framework_Commands_CoreCommand) `final class`
* [Thor\Framework\Commands\DaemonCommand](Thor_Framework_Commands_DaemonCommand) `final class`
* [Thor\Framework\Commands\Project](Thor_Framework_Commands_Project) `final class`
* [Thor\Framework\Commands\UserCommand](Thor_Framework_Commands_UserCommand) `final class`
* [Thor\Framework\Configurations\CommandsConfiguration](Thor_Framework_Configurations_CommandsConfiguration) `final class`
* [Thor\Framework\Configurations\DatabasesConfiguration](Thor_Framework_Configurations_DatabasesConfiguration) `final class`
* [Thor\Framework\Configurations\KernelsConfiguration](Thor_Framework_Configurations_KernelsConfiguration) `final class`
* [Thor\Framework\Configurations\LanguageDictionary](Thor_Framework_Configurations_LanguageDictionary) `final class`
* [Thor\Framework\Configurations\RoutesConfiguration](Thor_Framework_Configurations_RoutesConfiguration) `final class`
* [Thor\Framework\Configurations\SecurityConfiguration](Thor_Framework_Configurations_SecurityConfiguration) `final class`
* [Thor\Framework\Configurations\TwigConfiguration](Thor_Framework_Configurations_TwigConfiguration) `final class`
* [Thor\Framework\Daemons\WebCacheCleaner](Thor_Framework_Daemons_WebCacheCleaner) `final class`
* [Thor\Framework\Factories\AssetsListFactory](Thor_Framework_Factories_AssetsListFactory) `final class`
* [Thor\Framework\Factories\Configurations](Thor_Framework_Factories_Configurations) `final class`
* [Thor\Framework\Factories\HttpServerFactory](Thor_Framework_Factories_HttpServerFactory) `final class`
* [Thor\Framework\Factories\RouterFactory](Thor_Framework_Factories_RouterFactory) `final class`
* [Thor\Framework\Factories\SecurityFactory](Thor_Framework_Factories_SecurityFactory) `final class`
* [Thor\Framework\Factories\ServerRequestFactory](Thor_Framework_Factories_ServerRequestFactory) `final class`
* [Thor\Framework\Factories\TwigFactory](Thor_Framework_Factories_TwigFactory) `final class`
* [Thor\Framework\Factories\TwigFilterFactory](Thor_Framework_Factories_TwigFilterFactory) `final class`
* [Thor\Framework\Factories\TwigFunctionFactory](Thor_Framework_Factories_TwigFunctionFactory) `final class`
* [Thor\Framework\Factories\WebServerFactory](Thor_Framework_Factories_WebServerFactory) `final class`
* [Thor\Framework\Managers\UserManager](Thor_Framework_Managers_UserManager) `final class`
* [Thor\Framework\Security\DatabaseUserProvider](Thor_Framework_Security_DatabaseUserProvider) `class`
* [Thor\Framework\Security\DbUser](Thor_Framework_Security_DbUser) `class`
* [Thor\Framework\Security\HttpSecurity](Thor_Framework_Security_HttpSecurity) `class`
### Thor\Http module
* [Thor\Http\HttpController](Thor_Http_HttpController) `abstract class`
* [Thor\Http\HttpKernel](Thor_Http_HttpKernel) `class`
* [Thor\Http\Message](Thor_Http_Message) `class`
* [Thor\Http\MessageInterface](Thor_Http_MessageInterface) `interface`
* [Thor\Http\ProtocolVersion](Thor_Http_ProtocolVersion) `enum`
* [Thor\Http\Session](Thor_Http_Session) `final class`
* [Thor\Http\Uri](Thor_Http_Uri) `class`
* [Thor\Http\UriInterface](Thor_Http_UriInterface) `interface`
* [Thor\Http\Client\ClientExceptionInterface](Thor_Http_Client_ClientExceptionInterface) `interface`
* [Thor\Http\Client\ClientInterface](Thor_Http_Client_ClientInterface) `interface`
* [Thor\Http\Client\CurlClient](Thor_Http_Client_CurlClient) `final class`
* [Thor\Http\Client\HttpClient](Thor_Http_Client_HttpClient) `abstract class`
* [Thor\Http\Client\NetworkExceptionInterface](Thor_Http_Client_NetworkExceptionInterface) `interface`
* [Thor\Http\Client\RequestExceptionInterface](Thor_Http_Client_RequestExceptionInterface) `interface`
* [Thor\Http\Request\HttpMethod](Thor_Http_Request_HttpMethod) `enum`
* [Thor\Http\Request\JsonRequest](Thor_Http_Request_JsonRequest) `class`
* [Thor\Http\Request\Request](Thor_Http_Request_Request) `class`
* [Thor\Http\Request\RequestFactory](Thor_Http_Request_RequestFactory) `final class`
* [Thor\Http\Request\RequestInterface](Thor_Http_Request_RequestInterface) `interface`
* [Thor\Http\Request\ServerRequest](Thor_Http_Request_ServerRequest) `class`
* [Thor\Http\Request\ServerRequestInterface](Thor_Http_Request_ServerRequestInterface) `interface`
* [Thor\Http\Request\UploadError](Thor_Http_Request_UploadError) `enum`
* [Thor\Http\Request\UploadedFile](Thor_Http_Request_UploadedFile) `class`
* [Thor\Http\Request\UploadedFileInterface](Thor_Http_Request_UploadedFileInterface) `interface`
* [Thor\Http\Response\HttpStatus](Thor_Http_Response_HttpStatus) `enum`
* [Thor\Http\Response\Response](Thor_Http_Response_Response) `class`
* [Thor\Http\Response\ResponseFactory](Thor_Http_Response_ResponseFactory) `final class`
* [Thor\Http\Response\ResponseInterface](Thor_Http_Response_ResponseInterface) `interface`
* [Thor\Http\Routing\Route](Thor_Http_Routing_Route) `final class`
* [Thor\Http\Routing\Router](Thor_Http_Routing_Router) `final class`
* [Thor\Http\Server\ControllerHandler](Thor_Http_Server_ControllerHandler) `class`
* [Thor\Http\Server\HttpServer](Thor_Http_Server_HttpServer) `class`
* [Thor\Http\Server\MiddlewareInterface](Thor_Http_Server_MiddlewareInterface) `interface`
* [Thor\Http\Server\RequestHandlerInterface](Thor_Http_Server_RequestHandlerInterface) `interface`
### Thor\Security module
* [Thor\Security\Firewall](Thor_Security_Firewall) `class`
* [Thor\Security\PasswordHasher](Thor_Security_PasswordHasher) `final class`
* [Thor\Security\ProtectWithFirewalls](Thor_Security_ProtectWithFirewalls) `trait`
* [Thor\Security\Security](Thor_Security_Security) `abstract class`
* [Thor\Security\SecurityInterface](Thor_Security_SecurityInterface) `interface`
* [Thor\Security\Authentication\AuthenticatorInterface](Thor_Security_Authentication_AuthenticatorInterface) `interface`
* [Thor\Security\Authentication\SessionAuthenticator](Thor_Security_Authentication_SessionAuthenticator) `class`
* [Thor\Security\Authorization\Authorization](Thor_Security_Authorization_Authorization) `class`
* [Thor\Security\Authorization\HasPermissions](Thor_Security_Authorization_HasPermissions) `interface`
* [Thor\Security\Identity\BaseUser](Thor_Security_Identity_BaseUser) `class`
* [Thor\Security\Identity\HasParameters](Thor_Security_Identity_HasParameters) `interface`
* [Thor\Security\Identity\HasPassword](Thor_Security_Identity_HasPassword) `interface`
* [Thor\Security\Identity\IdentityInterface](Thor_Security_Identity_IdentityInterface) `interface`
* [Thor\Security\Identity\MultipleProvider](Thor_Security_Identity_MultipleProvider) `class`
* [Thor\Security\Identity\ProviderInterface](Thor_Security_Identity_ProviderInterface) `interface`
### Thor\Stream module
* [Thor\Stream\Stream](Thor_Stream_Stream) `class`
* [Thor\Stream\StreamInterface](Thor_Stream_StreamInterface) `interface`
### Thor\Structures module
* [Thor\Structures\BinaryNode](Thor_Structures_BinaryNode) `class`
* [Thor\Structures\BinaryOrder](Thor_Structures_BinaryOrder) `enum`
* [Thor\Structures\Container](Thor_Structures_Container) `class`
* [Thor\Structures\ContainerInterface](Thor_Structures_ContainerInterface) `interface`
* [Thor\Structures\Item](Thor_Structures_Item) `class`
* [Thor\Structures\ItemInterface](Thor_Structures_ItemInterface) `interface`
* [Thor\Structures\Collection\Collection](Thor_Structures_Collection_Collection) `class`
* [Thor\Structures\Collection\FilterMode](Thor_Structures_Collection_FilterMode) `enum`
* [Thor\Structures\Collection\KeyCase](Thor_Structures_Collection_KeyCase) `enum`
* [Thor\Structures\Collection\SortFlag](Thor_Structures_Collection_SortFlag) `enum`
* [Thor\Structures\Collection\SortOrder](Thor_Structures_Collection_SortOrder) `enum`
* [Thor\Structures\Collection\UniqueSortFlag](Thor_Structures_Collection_UniqueSortFlag) `enum`
* [Thor\Structures\DataStructures\Data](Thor_Structures_DataStructures_Data) `class`
* [Thor\Structures\DataStructures\Iterator](Thor_Structures_DataStructures_Iterator) `interface`
* [Thor\Structures\DataStructures\ListInterface](Thor_Structures_DataStructures_ListInterface) `interface`
* [Thor\Structures\DataStructures\Queue](Thor_Structures_DataStructures_Queue) `interface`
* [Thor\Structures\DataStructures\Stack](Thor_Structures_DataStructures_Stack) `interface`
* [Thor\Structures\Promise\Promise](Thor_Structures_Promise_Promise) `class`
* [Thor\Structures\Promise\PromiseState](Thor_Structures_Promise_PromiseState) `enum`
### Thor\Tools module
* [Thor\Tools\Arrays](Thor_Tools_Arrays) `final class`
* [Thor\Tools\DataTables](Thor_Tools_DataTables) `final class`
* [Thor\Tools\DateTimes](Thor_Tools_DateTimes) `final class`
* [Thor\Tools\DynamicYaml](Thor_Tools_DynamicYaml) `final class`
* [Thor\Tools\Email](Thor_Tools_Email) `class`
* [Thor\Tools\Guid](Thor_Tools_Guid) `final class`
* [Thor\Tools\PdoArray2Spreadsheet](Thor_Tools_PdoArray2Spreadsheet) `final class`
* [Thor\Tools\PlaceholderFormat](Thor_Tools_PlaceholderFormat) `enum`
* [Thor\Tools\Strings](Thor_Tools_Strings) `final class`
* [Thor\Tools\Spreadsheet\Builder](Thor_Tools_Spreadsheet_Builder) `final class`
* [Thor\Tools\Spreadsheet\FileType](Thor_Tools_Spreadsheet_FileType) `enum`
* [Thor\Tools\Spreadsheet\Style](Thor_Tools_Spreadsheet_Style) `final class`
* [Thor\Tools\Spreadsheet\StyleApplier](Thor_Tools_Spreadsheet_StyleApplier) `interface`
* [Thor\Tools\Spreadsheet\StyleCollection](Thor_Tools_Spreadsheet_StyleCollection) `class`
### Thor\Validation module
* [Thor\Validation\FilterInterface](Thor_Validation_FilterInterface) `interface`
* [Thor\Validation\Gap](Thor_Validation_Gap) `class`
* [Thor\Validation\ValidatorInterface](Thor_Validation_ValidatorInterface) `interface`
* [Thor\Validation\Filters\RegexFilter](Thor_Validation_Filters_RegexFilter) `class`
### Thor\Web module
* [Thor\Web\Headers](Thor_Web_Headers) `final class`
* [Thor\Web\Html](Thor_Web_Html) `final class`
* [Thor\Web\MultiAjax](Thor_Web_MultiAjax) `class`
* [Thor\Web\Node](Thor_Web_Node) `class`
* [Thor\Web\NodeInterface](Thor_Web_NodeInterface) `interface`
* [Thor\Web\TextNode](Thor_Web_TextNode) `final class`
* [Thor\Web\WebController](Thor_Web_WebController) `abstract class`
* [Thor\Web\WebKernel](Thor_Web_WebKernel) `class`
* [Thor\Web\WebServer](Thor_Web_WebServer) `class`
* [Thor\Web\Assets\Asset](Thor_Web_Assets_Asset) `class`
* [Thor\Web\Assets\AssetInterface](Thor_Web_Assets_AssetInterface) `interface`
* [Thor\Web\Assets\AssetType](Thor_Web_Assets_AssetType) `enum`
* [Thor\Web\Assets\CachedAsset](Thor_Web_Assets_CachedAsset) `class`
* [Thor\Web\Assets\MergedAsset](Thor_Web_Assets_MergedAsset) `class`
* [Thor\Web\Form\Form](Thor_Web_Form_Form) `abstract class`
* [Thor\Web\Form\FormInterface](Thor_Web_Form_FormInterface) `interface`
* [Thor\Web\Form\Field\AbstractField](Thor_Web_Form_Field_AbstractField) `abstract class`
* [Thor\Web\Form\Field\FieldInterface](Thor_Web_Form_Field_FieldInterface) `interface`
* [Thor\Web\Form\Field\InputField](Thor_Web_Form_Field_InputField) `class`
* [Thor\Web\Form\Field\PasswordField](Thor_Web_Form_Field_PasswordField) `class`
* [Thor\Web\Form\Field\SelectField](Thor_Web_Form_Field_SelectField) `class`
* [Thor\Web\Form\Field\TextField](Thor_Web_Form_Field_TextField) `class`
