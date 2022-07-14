<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# DateTime

## Property Descriptions

### epoch

```gdscript
var epoch: int
```

- **Setter**: `set_epoch`

The [unix timestamp](https://www.unixtimestamp.com/) (time in seconds since the 1st of Jan 1970, 00:00:00)

### second

```gdscript
var second: int
```

The second in the current minute

### minute

```gdscript
var minute: int
```

The minute in the current hour

### hour

```gdscript
var hour: int
```

The hour in the current day

### day

```gdscript
var day: int
```

The day in the current month

### julian

```gdscript
var julian: int
```

The day in the current year

### month

```gdscript
var month: int
```

The month in the current year

### year

```gdscript
var year: int
```

The current year

### weekday

```gdscript
var weekday: int
```

The day in the current week

### weekday\_name

```gdscript
var weekday_name: String
```

The name of the current weekday

### month\_name

```gdscript
var month_name: String
```

The name of the current month

### dst

```gdscript
var dst: bool
```

Whether or not this datetime is using daylight savings time

## Method Descriptions

### set\_epoch

```gdscript
func set_epoch(new_epoch: int) -> void
```

Update the the current epoch of the DateTime object

**Args:**

- new_epoch (`int`): The new [unix timestamp](https://www.unixtimestamp.com/) epoch
  (time in seconds since the 1st of Jan 1970, 00:00:00)

### add\_time

```gdscript
func add_time(delta: Dictionary) -> DateTime
```

Return a copy of this DateTime with the given timedelta dictionary _added_ to it

**Args:**

- delta (`Dictionary`): A dictionary of date and time deltas
  Accepts the following keys:

  - `year`:   The datetime year
  - `month`:  The datetime month
  - `day`:    The datetime day of the month
  - `hour`:   The datetime hour (24hr clock)
  - `minute`: The datetime minute
  - `second`: The datetime second

### replace

```gdscript
func replace(data: Dictionary) -> DateTime
```

Return a copy of this DateTime with values _replaced_ by ones from the given data Dictionary

**Args:**

- data (`Dictionary`): A dictionary of values to replace on the DateTime copy.
  Accepts the following keys:

  - `year`:   The datetime year
  - `month`:  The datetime month
  - `day`:    The datetime day of the month
  - `hour`:   The datetime hour (24hr clock)
  - `minute`: The datetime minute
  - `second`: The datetime second

### add\_years

```gdscript
func add_years(years: int) -> DateTime
```

Return a copy of this DateTime with a given number of years added to it

**Args:**

- years (`int`): The number of years to add to the DateTime copy

### add\_months

```gdscript
func add_months(months: int) -> DateTime
```

Return a copy of this DateTime with a given number of months added to it

**Args:**

- months (`int`): The number of months to add to the DateTime copy

### add\_days

```gdscript
func add_days(days: int) -> DateTime
```

Return a copy of this DateTime with a given number of days added to it

**Args:**

- days (`int`): The number of days to add to the DateTime copy

### add\_hours

```gdscript
func add_hours(hours: int) -> DateTime
```

Return a copy of this DateTime with a given number of hours added to it

**Args:**

- hours (`int`): The number of hours to add to the DateTime copy

### add\_minutes

```gdscript
func add_minutes(minutes: int) -> DateTime
```

Return a copy of this DateTime with a given number of minutes added to it

**Args:**

- minutes (`int`): The number of minutes to add to the DateTime copy

### add\_seconds

```gdscript
func add_seconds(seconds: int) -> DateTime
```

Return a copy of this DateTime with a given number of seconds added to it

**Args:**

- seconds (`int`): The number of seconds to add to the DateTime copy

### strftime

```gdscript
func strftime(format: String = "%a %b %d %H:%M:%S %Y") -> String
```

Construct a string representing the datetime with a given format string

**Args:**

- format (`String`) (default: `"%a %b %d %H:%M:%S %Y"`): String representing how to format the string.

  Accepts the following tokens:

  - `%a`: Weekday name abbreviated (mon, tue ...)
  - `%A`: Weekday full name (monday, tuesday ...)
  - `%w`: Weekday as a decimal number, where 0 is Sunday and 6 is Saturday.
  - `%d`: Day of the month as a zero-padded decimal number. (01, 31 ...)
  - `%D`: Day of the month as an ordinal. (1st, 23rd ...)
  - `%b`: Month name abbreviated (jan, feb ...)
  - `%B`: Month full name (january, february ...)
  - `%m`: Month as a zero-padded decimal number (01, 02 ...)
  - `%y`: Year without century as a zero-padded decimal number (22, 99 ...)
  - `%Y`: Year with century as a decimal number (2022, 1996 ...)
  - `%H`: Hour (24-hour clock) as a zero-padded decimal number (00, 24 ...)
  - `%I`: Hour (12-hour clock) as a zero-padded decimal number (12, 01 ...)
  - `%p`: AM or PM
  - `%M`: Minute as a zero-padded decimal number (01, 59 ...)
  - `%S`: Second as a zero-padded decimal number (03, 45 ...)
  - `%j`: Day of the year as a zero-padded decimal number (001, 234 ...)
  - `%U`: Week number of the year (Sunday as the first day of the week) as a zero-padded decimal number.
    All days in a new year preceding the first Sunday are considered to be in week 0 (01, 53 ...)
  - `%W`: Week number of the year (Monday as the first day of the week) as a zero-padded decimal number.
    All days in a new year preceding the first Monday are considered to be in week 0 (01, 53 ...)
  - `%%`: A literal '%' character.

### isoformat

```gdscript
func isoformat(sep: String = "T", timespec: String = "seconds") -> String
```

Return a string representing the date and time in ISO 8601 format

**Args:**

- sep (`String`): The seperator to use between the date and time components
- timespec (`String`) (default: `"seconds"`): The number of components of the time to include.
  Accepted values are `"hours"`, `"minutes"`, `"seconds"`

### now <small>(static)</small>

```gdscript
func now() -> DateTime
```

Construct a DateTime object from the current unix timestamp

### from\_timestamp <small>(static)</small>

```gdscript
func from_timestamp(timestamp: int, dst: bool = false) -> DateTime
```

Construct a DateTime object from a unix timestamp
**Args:**

- timestamp (`int`): The new [unix timestamp](https://www.unixtimestamp.com/) to use.
  (time in seconds since the 1st of Jan 1970, 00:00:00)
- dst (`bool`) (default: `false`): Whether the datetime object should use daylight savings time

### datetime <small>(static)</small>

```gdscript
func datetime(datetime: Dictionary) -> DateTime
```

Construct a DateTime object from a data dictionary
**Args:**

- datetime: A Dictionary of datetime information.
  Accepts the following keys:

  - `year`:   The datetime year
  - `month`:  The datetime month
  - `day`:    The datetime day of the month
  - `hour`:   The datetime hour (24hr clock)
  - `minute`: The datetime minute
  - `second`: The datetime second
  - `dst`:    Whether the datetime uses daylight saving time

### strptime <small>(static)</small>

```gdscript
func strptime(date_string: String, format = "%a %b %d %H:%M:%S %Y") -> DateTime
```

Construct a DateTime object from a string

**Args:**

- date_string (`String`): The datetime string
- format (`String`) (default: `"%a %b %d %H:%M:%S %Y"`): String representing how to parse the datetime.

  Accepts the following tokens:

  - `%a`: Weekday name abbreviated (mon, tue ...)
  - `%A`: Weekday full name (monday, tuesday ...)
  - `%w`: Weekday as a decimal number, where 0 is Sunday and 6 is Saturday.
  - `%d`: Day of the month as a zero-padded decimal number. (01, 31 ...)
  - `%D`: Day of the month as an ordinal. (1st, 23rd ...)
  - `%b`: Month name abbreviated (jan, feb ...)
  - `%B`: Month full name (january, february ...)
  - `%m`: Month as a zero-padded decimal number (01, 02 ...)
  - `%y`: Year without century as a zero-padded decimal number (22, 99 ...)
  - `%Y`: Year with century as a decimal number (2022, 1996 ...)
  - `%H`: Hour (24-hour clock) as a zero-padded decimal number (00, 24 ...)
  - `%I`: Hour (12-hour clock) as a zero-padded decimal number (12, 01 ...)
  - `%p`: AM or PM
  - `%M`: Minute as a zero-padded decimal number (01, 59 ...)
  - `%S`: Second as a zero-padded decimal number (03, 45 ...)
  - `%j`: Day of the year as a zero-padded decimal number (001, 234 ...)
  - `%U`: Week number of the year (Sunday as the first day of the week) as a zero-padded decimal number.
    All days in a new year preceding the first Sunday are considered to be in week 0 (01, 53 ...)
  - `%W`: Week number of the year (Monday as the first day of the week) as a zero-padded decimal number.
    All days in a new year preceding the first Monday are considered to be in week 0 (01, 53 ...)
  - `%%`: A literal '%' character.

### from\_isoformat <small>(static)</small>

```gdscript
func from_isoformat(date_string: String) -> DateTime
```

Construct a datetime from an ISO format string

Accepts the following format: `YYYY-MM-DD[*HH[:MM[:SS]]`,
where '\*' is any single character (including whitespace)

**Args:**

- date_string (`String`): The iso-formatted string to parse