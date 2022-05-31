# DateTimes `final class`

**Namesepace** : `Thor\Tools\DateTimes`

Provides some Date and Time utilities.

## Static methods

### function format : string


#### Parameters

* string $date
* string $from = "Y-m-d"
* string $to = "d/m/Y"

### function getRelativeDateTime : string
Returns a string from a DateTimeInterface, accordingly to relative time
between $relativeTo (default is now) and $date :
- `< 24h` and **today** : "H:i"
- `< 24h` and **yesterday** : "$yesterday H:i"
- `> 24h` : $dateFormat

#### Parameters

* DateTimeInterface $date
* string $dateFormat = "Y-m-d"
* string $yesterday = "Yesterday"
* DateTimeInterface $relativeTo = (not string)

### function period : DatePeriod
Returns a DatePeriod between $start and $end with $interval interval.

Il $end is not specified, it will be the last day of $start's month.

#### Parameters

* DateTimeInterface $start
* ?DateTimeInterface $end = null
* string $interval = "P1D"


## Public methods

### function format : string


#### Parameters

* string $date
* string $from = "Y-m-d"
* string $to = "d/m/Y"

### function getRelativeDateTime : string
Returns a string from a DateTimeInterface, accordingly to relative time
between $relativeTo (default is now) and $date :
- `< 24h` and **today** : "H:i"
- `< 24h` and **yesterday** : "$yesterday H:i"
- `> 24h` : $dateFormat

#### Parameters

* DateTimeInterface $date
* string $dateFormat = "Y-m-d"
* string $yesterday = "Yesterday"
* DateTimeInterface $relativeTo = (not string)

### function period : DatePeriod
Returns a DatePeriod between $start and $end with $interval interval.

Il $end is not specified, it will be the last day of $start's month.

#### Parameters

* DateTimeInterface $start
* ?DateTimeInterface $end = null
* string $interval = "P1D"


