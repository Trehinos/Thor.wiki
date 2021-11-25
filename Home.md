# Thor documentation
(WORK IN PROGRESS)

## Application

- [Entry points, Kernel and application](entry-points)
  - [ⓘ How to : create a custom kernel](entry-points#custom-kernels)
  - [CLI commands entry point](entry-points#cli-entry-point) (todo)
  - [CLI daemons entry point](entry-points#the-daemonscheduler) (todo)
  - [HTTP entry point](entry-points#the-http-entry-point) (todo)

- [Resources](resources) : configuration, static data and views.
  - [ⓘ How to : read a configuration/resource file](resources#how-to-read-a-yaml-resource-file-)
  
- Variable files (todo)
  - Cache (todo)
  - Logs (todo)

## Thor libraries

![Database module](https://i.ibb.co/WP9ws6J/Class-Model-Description-Complete.png)

- [Database](Database)
  - [Database configuration](Database#database-configuration)
  - [PdoExtension](Database#pdoextension-public-api)
  - [PdoTable](Database#pdotable-public-api)
  - [ⓘ How to : create an user class linked to a table](Database#example--create-a-user-class-linked-to-a-table-in-db)  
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
