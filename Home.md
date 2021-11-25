# Thor documentation
(WORK IN PROGRESS)

## Application

- [Entry points, Kernel and application](struct_entries.md)
  - [ⓘ How to : create a custom kernel](struct_entries.md#custom-kernels)
  - [CLI commands entry point](struct_entries.md#cli-entry-point) (todo)
  - [CLI daemons entry point](struct_entries.md#the-daemonscheduler) (todo)
  - [HTTP entry point](struct_entries.md#the-http-entry-point) (todo)

- [Resources](struct_resources) : configuration, static data and views.
  - [ⓘ How to : read a configuration/resource file](struct_resources#how-to-read-a-yaml-resource-file-)
  
- Variable files (todo)
  - Cache (todo)
  - Logs (todo)

## Thor libraries

![Database module](https://i.ibb.co/gTpSyvM/Class-Model-Description-DB.png)

- [Database](thor_database)
  - [Database configuration](thor_database#database-configuration)
  - [PdoExtension](thor_database#pdoextension-public-api)
  - [PdoTable](thor_database#pdotable-public-api)
  - [ⓘ How to : create an user class linked to a table](thor_database#example--create-a-user-class-linked-to-a-table-in-db)  
    > Use ```CrudHelper``` to create a DAO easily.
- [Http module](thor_http.md) and [routing](thor_routing)
- [Cli module](thor_cli)
    - [Console utility class](thor_cli.md#console-class-final)
    - [Create a daemon](thor_cli#example--create-a-daemon-and-cron-daemonscheduler)
    - [ⓘ How to : define a command](thor_cli#how-to-define-a-command-)
- Logger (todo)
- Extend Twig and Html utilities (todo)
- Security (todo)
- Validation utilities (todo)

## Thor API

![Database module](https://i.ibb.co/kcxjhpY/Api-Model-Description.png)
