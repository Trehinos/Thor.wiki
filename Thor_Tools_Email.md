# Email `class`

**Namesepace** : `Thor\Tools\Email`



## Static methods

### function normalize : string


#### Parameters

* string $message


## Public methods

### function __construct : 


#### Parameters

* string $from
* string $subject
* string $rawMessage
* array $context = []
* array $headers = []
* int $type = 1

### function file : array


#### Parameters

* string $filepath
* ?string $filename = null

### function from : string


#### Parameters

* ?string $from = null

### function subject : string


#### Parameters

* ?string $subject = null

### function rawMessage : string


#### Parameters

* ?string $rawMessage = null

### function set : static


#### Parameters

* string $varName
* mixed $value = true

### function header : array


#### Parameters

* ?string $header = null
* ?string $value = null

### function to : array


#### Parameters

* ?string $email

### function getMessage : string


### function normalize : string


#### Parameters

* string $message

### function send : bool


### function addPart : string


#### Parameters

* array $headers
* string $body


