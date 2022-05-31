# Thor\Framework\Daemons\WebCacheCleaner  



## Implements:
Thor\Executable

## Extend:

Thor\Cli\Daemon

## Methods

| Name | Description |
|------|-------------|

## Inherited methods

| Name | Description |
|------|-------------|
|__construct|Construct a new Daemon.|
|execute|Executes the process.|
|executeIfRunnable|Execute the daemon if it is runnable.|
|getEndToday|Gets the end of the active period of the daemon today.|
|getName|Returns the daemon name (MUST match the filename)|
|getPeriodicity|Get daemon periodicity.|
|getStartToday|Gets the start of the active period of the daemon today.|
|instantiate|Instantiate a Daemon from an array.|
|isActive|Returns true if it is active.|
|isEnabled|Returns true if the daemon is enabled.|
|isNowRunnable|Returns true if it is active and lastTime + periodicity > now.|


