* [Setup documentation](setup)
* Application
  * [Entry points, Kernel and application](entry-points-&-Kernels)
    * [ⓘ How to : create a custom kernel](entry-points#custom-kernels)
  * [Resources](resources) : configuration, static data and views.
    * [ⓘ How to : read a configuration/resource file](resources#how-to-read-a-yaml-resource-file-)
* Thor libraries
  * [Classes documentation](documentation)
  * In details :
    * [Database](Database)
      * [Database configuration](Database#database-configuration)
      * [PdoExtension](Database#pdoextension-public-api)
      * [PdoTable](Database#pdotable-public-api)
        * [ⓘ How to : create an user class linked to a table](Database#example--create-a-user-class-linked-to-a-table-in-db)  
      > Use ```CrudHelper``` to create a DAO easily.
    * [Http module](http) and [routing](routing)
    * [Cli module](cli)
    - [Console utility class](cli#console-class-final)
    - [Create a daemon](cli#example--create-a-daemon-and-cron-daemonscheduler)
    - [ⓘ How to : define a command](cli#how-to-define-a-command-)
