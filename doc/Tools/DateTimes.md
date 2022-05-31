# Thor\Tools\DateTimes  

Provides some Date and Time utilities.





## Methods

| Name | Description |
|------|-------------|
|[format](#datetimesformat)||
|[getRelativeDateTime](#datetimesgetrelativedatetime)|Returns a string from a DateTimeInterface, accordingly to relative time
between $relativeTo (default is now) and $date :
- `< 24h` and **today** : "H:i"
- `< 24h` and **yesterday** : "$yesterday H:i"
- `> 24h` : $dateFormat|
|[period](#datetimesperiod)|Returns a DatePeriod between $start and $end with $interval interval.|




### DateTimes::format  

**Description**

```php
 format (void)
```

 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DateTimes::getRelativeDateTime  

**Description**

```php
public static getRelativeDateTime (void)
```

Returns a string from a DateTimeInterface, accordingly to relative time
between $relativeTo (default is now) and $date :
- `< 24h` and **today** : "H:i"
- `< 24h` and **yesterday** : "$yesterday H:i"
- `> 24h` : $dateFormat 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DateTimes::period  

**Description**

```php
public static period (void)
```

Returns a DatePeriod between $start and $end with $interval interval. 

Il $end is not specified, it will be the last day of $start's month. 

**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\Exception`
> if $interval is not a valid interval string.

<hr />

