# Email `class`

**Namesepace** : `Thor\Tools\Email`



## Static methods

### function normalize()


#### Parameters

* string $message

#### Return type

string
## Public methods

### function __construct()


#### Parameters

* string $from
* string $subject
* string $rawMessage
* array $context = []
* array $headers = []
* int $type = 1

#### Return type

### function file()


#### Parameters

* string $filepath
* ?string $filename = null

#### Return type

array### function from()


#### Parameters

* ?string $from = null

#### Return type

string### function subject()


#### Parameters

* ?string $subject = null

#### Return type

string### function rawMessage()


#### Parameters

* ?string $rawMessage = null

#### Return type

string### function set()


#### Parameters

* string $varName
* mixed $value = true

#### Return type

static### function header()


#### Parameters

* ?string $header = null
* ?string $value = null

#### Return type

array### function to()


#### Parameters

* ?string $email

#### Return type

array### function getMessage()


#### Return type

string### function normalize()


#### Parameters

* string $message

#### Return type

string### function send()


#### Return type

bool### function addPart()


#### Parameters

* array $headers
* string $body

#### Return type

string
