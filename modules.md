[@luke-zhang-04/dateplus](Home.md) / Exports

# @luke-zhang-04/dateplus

## Table of contents

### References

- [default](modules.md#default)

### Enumerations

- [Values](enums/values.md)

### Classes

- [DatePlus](classes/dateplus.md)

### Interfaces

- [DayObj](interfaces/dayobj.md)
- [DaysObj](interfaces/daysobj.md)
- [HoursObj](interfaces/hoursobj.md)
- [MinutesObj](interfaces/minutesobj.md)
- [MonthObj](interfaces/monthobj.md)
- [MonthsObj](interfaces/monthsobj.md)
- [MsObj](interfaces/msobj.md)
- [SecondsObj](interfaces/secondsobj.md)
- [WeeksObj](interfaces/weeksobj.md)
- [YearObj](interfaces/yearobj.md)
- [YearsObj](interfaces/yearsobj.md)

### Type aliases

- [DateFormat](modules.md#dateformat)

### Variables

- [daysReference](modules.md#daysreference)
- [monthsReference](modules.md#monthsreference)
- [oneDay](modules.md#oneday)
- [oneHour](modules.md#onehour)
- [oneMinute](modules.md#oneminute)
- [values](modules.md#values)

### Functions

- [addZeros](modules.md#addzeros)
- [daysToHours](modules.md#daystohours)
- [daysToHrs](modules.md#daystohrs)
- [daysToMins](modules.md#daystomins)
- [daysToMinutes](modules.md#daystominutes)
- [daysToMs](modules.md#daystoms)
- [daysToSeconds](modules.md#daystoseconds)
- [daysToSecs](modules.md#daystosecs)
- [formatDate](modules.md#formatdate)
- [getDateValues](modules.md#getdatevalues)
- [getElapsedDays](modules.md#getelapseddays)
- [getElapsedHours](modules.md#getelapsedhours)
- [getElapsedMinutes](modules.md#getelapsedminutes)
- [getElapsedMs](modules.md#getelapsedms)
- [getElapsedSeconds](modules.md#getelapsedseconds)
- [getElapsedString](modules.md#getelapsedstring)
- [getUtcTime](modules.md#getutctime)
- [getWordDay](modules.md#getwordday)
- [getWordMonth](modules.md#getwordmonth)
- [hoursToDays](modules.md#hourstodays)
- [hoursToMinutes](modules.md#hourstominutes)
- [hoursToMs](modules.md#hourstoms)
- [hoursToSeconds](modules.md#hourstoseconds)
- [hrsToDays](modules.md#hrstodays)
- [hrsToMins](modules.md#hrstomins)
- [hrsToMs](modules.md#hrstoms)
- [hrsToSecs](modules.md#hrstosecs)
- [minsToDays](modules.md#minstodays)
- [minsToHrs](modules.md#minstohrs)
- [minsToMs](modules.md#minstoms)
- [minsToSecs](modules.md#minstosecs)
- [minutesToDays](modules.md#minutestodays)
- [minutesToHours](modules.md#minutestohours)
- [minutesToMs](modules.md#minutestoms)
- [minutesToSeconds](modules.md#minutestoseconds)
- [msToDays](modules.md#mstodays)
- [msToHours](modules.md#mstohours)
- [msToHrs](modules.md#mstohrs)
- [msToMins](modules.md#mstomins)
- [msToMinutes](modules.md#mstominutes)
- [msToSeconds](modules.md#mstoseconds)
- [msToSecs](modules.md#mstosecs)
- [secondsToDays](modules.md#secondstodays)
- [secondsToHours](modules.md#secondstohours)
- [secondsToMinutes](modules.md#secondstominutes)
- [secondsToMs](modules.md#secondstoms)
- [secsToDays](modules.md#secstodays)
- [secsToHrs](modules.md#secstohrs)
- [secsToMins](modules.md#secstomins)
- [secsToMs](modules.md#secstoms)
- [utcToLocal](modules.md#utctolocal)

## References

### default

Renames and exports: [DatePlus](classes/dateplus.md)

## Type aliases

### DateFormat

Ƭ **DateFormat**: ``"y:m:d"`` \| ``"y:d:m"`` \| ``"m:d:y"`` \| ``"m:y:d"`` \| ``"d:m:y"`` \| ``"d:y:m"``

#### Defined in

[src/utils.ts:13](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L13)

## Variables

### daysReference

• `Const` **daysReference**: `Object`

Reference to days of the week, zero indexed

#### Type declaration

| Name | Type |
| :------ | :------ |
| `0` | `string` |
| `1` | `string` |
| `2` | `string` |
| `3` | `string` |
| `4` | `string` |
| `5` | `string` |
| `6` | `string` |

#### Defined in

[src/values.ts:27](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/values.ts#L27)

___

### monthsReference

• `Const` **monthsReference**: `Object`

Reference to months of a year, zero indexed

#### Type declaration

| Name | Type |
| :------ | :------ |
| `0` | `string` |
| `1` | `string` |
| `10` | `string` |
| `11` | `string` |
| `2` | `string` |
| `3` | `string` |
| `4` | `string` |
| `5` | `string` |
| `6` | `string` |
| `7` | `string` |
| `8` | `string` |
| `9` | `string` |

#### Defined in

[src/values.ts:40](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/values.ts#L40)

___

### oneDay

• `Const` **oneDay**: `number`

One day in ms

#### Defined in

[src/values.ts:68](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/values.ts#L68)

___

### oneHour

• `Const` **oneHour**: `number`

One hour in ms

#### Defined in

[src/values.ts:63](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/values.ts#L63)

___

### oneMinute

• `Const` **oneMinute**: `number`

One minutes in ms

#### Defined in

[src/values.ts:58](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/values.ts#L58)

___

### values

• `Const` **values**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `hrsPerDay` | `number` |
| `minsPerHr` | `number` |
| `msPerSec` | `number` |
| `secsPerMin` | `number` |

#### Defined in

[src/values.ts:17](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/values.ts#L17)

## Functions

### addZeros

▸ `Const` **addZeros**(`date`, `seperator?`): `string`

Add's 0s to date (e.g 2020/4/3 => 2020/04/03)

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `date` | `string` | `undefined` | String date to format |
| `seperator` | `string` | "/" | Char the date is seperatred by |

#### Returns

`string`

- Date with zeros

#### Defined in

[src/utils.ts:44](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L44)

___

### daysToHours

▸ `Const` **daysToHours**(`days`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `days` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:342](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L342)

___

### daysToHrs

▸ `Const` **daysToHrs**(`days`): `number`

Converts days to hours

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `days` | `number` | Days to convert |

#### Returns

`number`

Converted hours

#### Defined in

[src/conversions.ts:341](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L341)

___

### daysToMins

▸ `Const` **daysToMins**(`days`): `number`

Converts days to minutes

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `days` | `number` | Days to convert |

#### Returns

`number`

Converted minutes

#### Defined in

[src/conversions.ts:332](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L332)

___

### daysToMinutes

▸ `Const` **daysToMinutes**(`days`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `days` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:333](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L333)

___

### daysToMs

▸ `Const` **daysToMs**(`days`): `number`

Converts days to milliseconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `days` | `number` | Days to convert |

#### Returns

`number`

Converted milliseconds

#### Defined in

[src/conversions.ts:313](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L313)

___

### daysToSeconds

▸ `Const` **daysToSeconds**(`days`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `days` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:324](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L324)

___

### daysToSecs

▸ `Const` **daysToSecs**(`days`): `number`

Converts days to seconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `days` | `number` | Days to convert |

#### Returns

`number`

Converted seconds

#### Defined in

[src/conversions.ts:322](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L322)

___

### formatDate

▸ `Const` **formatDate**(`date`, `format?`, `seperator?`): `string`

Format date into a string in the form YYYY{seperator}MM{seperator}DD

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `date` | `Date` | `undefined` | Date object to format |
| `format` | [DateFormat](modules.md#dateformat) | "y:m:d" | Format of string date |
| `seperator` | `string` | "/" | String to seperate date values with |

#### Returns

`string`

Formatted date

#### Defined in

[src/utils.ts:62](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L62)

___

### getDateValues

▸ `Const` **getDateValues**(`date`, `format?`, `seperator?`): [YearObj](interfaces/yearobj.md)

Gets date values and outputs an object

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `date` | `string` | `undefined` | Date to extract values from, months zero indexed |
| `format` | [DateFormat](modules.md#dateformat) | "y:m:d" | Format of string date |
| `seperator` | `string` | "auto" | Seperator the date works with; leave auto for auto detection, limited to 1 char |

#### Returns

[YearObj](interfaces/yearobj.md)

Object with all values

#### Defined in

[src/utils.ts:84](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L84)

___

### getElapsedDays

▸ `Const` **getElapsedDays**(`date1`, `date2`): `number`

Calculates number of elapsed days between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date1` | `Date` | Starting date object to calculate |
| `date2` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed days

#### Defined in

[src/utils.ts:140](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L140)

___

### getElapsedHours

▸ `Const` **getElapsedHours**(`date1`, `date2`): `number`

Calculates number of elapsed hours between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date1` | `Date` | Starting date object to calculate |
| `date2` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed hours

#### Defined in

[src/utils.ts:150](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L150)

___

### getElapsedMinutes

▸ `Const` **getElapsedMinutes**(`date1`, `date2`): `number`

Calculates number of elapsed minutes between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date1` | `Date` | Starting date object to calculate |
| `date2` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed minutes

#### Defined in

[src/utils.ts:160](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L160)

___

### getElapsedMs

▸ `Const` **getElapsedMs**(`date1`, `date2`): `number`

Calculates number of elapsed milliseconds between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date1` | `Date` | Starting date object to calculate |
| `date2` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed milliseconds

#### Defined in

[src/utils.ts:180](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L180)

___

### getElapsedSeconds

▸ `Const` **getElapsedSeconds**(`date1`, `date2`): `number`

Calculates number of elapsed seconds between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date1` | `Date` | Starting date object to calculate |
| `date2` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed seconds

#### Defined in

[src/utils.ts:170](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L170)

___

### getElapsedString

▸ `Const` **getElapsedString**(`start`, `end`, `approx?`): `string`

Calculates elapsed time between current and previous

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `start` | `Date` | `undefined` | - |
| `end` | `Date` | `undefined` | End date |
| `approx` | `string` | "about" | Text to append to values from days and on, e.g *about* 1 day aga |

#### Returns

`string`

Time difference in string form, e.g "3 seconds ago"

#### Defined in

[src/utils.ts:191](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L191)

___

### getUtcTime

▸ `Const` **getUtcTime**(): `number`

Get the current UTC Time

#### Returns

`number`

UTC Time

#### Defined in

[src/utils.ts:249](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L249)

___

### getWordDay

▸ `Const` **getWordDay**(`numerical`): `string`

Converts numerical day of week into word form (e.g 0 => "Sunday")

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `numerical` | ``0`` \| ``1`` \| ``2`` \| ``3`` \| ``4`` \| ``5`` \| ``6`` | Numerical day of week, 0 indexed (0-6) |

#### Returns

`string`

Stringed day of week

#### Defined in

[src/utils.ts:121](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L121)

___

### getWordMonth

▸ `Const` **getWordMonth**(`numerical`): `string`

Converts numerical month into word form (e.g 0 => "January")

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `numerical` | ``0`` \| ``1`` \| ``2`` \| ``3`` \| ``4`` \| ``5`` \| ``6`` \| ``7`` \| ``8`` \| ``9`` \| ``10`` \| ``11`` | Numerical day of week, 0 indexed (0-11) |

#### Returns

`string`

Stringed worded month

#### Defined in

[src/utils.ts:130](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L130)

___

### hoursToDays

▸ `Const` **hoursToDays**(`hrs`): [DaysObj](interfaces/daysobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hrs` | `number` |

#### Returns

[DaysObj](interfaces/daysobj.md)

#### Defined in

[src/conversions.ts:305](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L305)

___

### hoursToMinutes

▸ `Const` **hoursToMinutes**(`hours`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `hours` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:296](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L296)

___

### hoursToMs

▸ `Const` **hoursToMs**(`hours`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `hours` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:278](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L278)

___

### hoursToSeconds

▸ `Const` **hoursToSeconds**(`hours`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `hours` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:287](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L287)

___

### hrsToDays

▸ `Const` **hrsToDays**(`hrs`): [DaysObj](interfaces/daysobj.md)

Converts hours to days with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hrs` | `number` | Hours to convert |

#### Returns

[DaysObj](interfaces/daysobj.md)

Converted days

#### Defined in

[src/conversions.ts:304](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L304)

___

### hrsToMins

▸ `Const` **hrsToMins**(`hours`): `number`

Converts hours to minutes

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hours` | `number` | Hours to convert |

#### Returns

`number`

Converted minutes

#### Defined in

[src/conversions.ts:295](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L295)

___

### hrsToMs

▸ `Const` **hrsToMs**(`hours`): `number`

Converts hours to milliseconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hours` | `number` | Hours to convert |

#### Returns

`number`

Converted milliseconds

#### Defined in

[src/conversions.ts:276](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L276)

___

### hrsToSecs

▸ `Const` **hrsToSecs**(`hours`): `number`

Converts hours to seconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hours` | `number` | Hours to convert |

#### Returns

`number`

Converted seconds

#### Defined in

[src/conversions.ts:286](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L286)

___

### minsToDays

▸ `Const` **minsToDays**(`mins`): [DaysObj](interfaces/daysobj.md)

Converts minutes to days with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mins` | `number` | Minutes to convert |

#### Returns

[DaysObj](interfaces/daysobj.md)

Converted days

#### Defined in

[src/conversions.ts:267](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L267)

___

### minsToHrs

▸ `Const` **minsToHrs**(`mins`): [HoursObj](interfaces/hoursobj.md)

Converts minutes to hours with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mins` | `number` | Minutes to convert |

#### Returns

[HoursObj](interfaces/hoursobj.md)

Converted hours

#### Defined in

[src/conversions.ts:258](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L258)

___

### minsToMs

▸ `Const` **minsToMs**(`mins`): `number`

Converts hours to milliseconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mins` | `number` | Minutes to convert |

#### Returns

`number`

Converted milliseconds

#### Defined in

[src/conversions.ts:240](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L240)

___

### minsToSecs

▸ `Const` **minsToSecs**(`mins`): `number`

Converts hours to seconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mins` | `number` | Minutes to convert |

#### Returns

`number`

Converted seconds

#### Defined in

[src/conversions.ts:249](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L249)

___

### minutesToDays

▸ `Const` **minutesToDays**(`mins`): [DaysObj](interfaces/daysobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `mins` | `number` |

#### Returns

[DaysObj](interfaces/daysobj.md)

#### Defined in

[src/conversions.ts:268](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L268)

___

### minutesToHours

▸ `Const` **minutesToHours**(`mins`): [HoursObj](interfaces/hoursobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `mins` | `number` |

#### Returns

[HoursObj](interfaces/hoursobj.md)

#### Defined in

[src/conversions.ts:259](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L259)

___

### minutesToMs

▸ `Const` **minutesToMs**(`secs`): [DaysObj](interfaces/daysobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `secs` | `number` |

#### Returns

[DaysObj](interfaces/daysobj.md)

#### Defined in

[src/conversions.ts:241](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L241)

___

### minutesToSeconds

▸ `Const` **minutesToSeconds**(`mins`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `mins` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:250](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L250)

___

### msToDays

▸ `Const` **msToDays**(`ms`): [DaysObj](interfaces/daysobj.md)

Converts milliseconds to days with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | `number` | Milliseconds to convert |

#### Returns

[DaysObj](interfaces/daysobj.md)

Object with days, hours, minutes, seconds, and milliseconds

#### Defined in

[src/conversions.ts:167](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L167)

___

### msToHours

▸ `Const` **msToHours**(`ms`): [HoursObj](interfaces/hoursobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `ms` | `number` |

#### Returns

[HoursObj](interfaces/hoursobj.md)

#### Defined in

[src/conversions.ts:159](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L159)

___

### msToHrs

▸ `Const` **msToHrs**(`ms`): [HoursObj](interfaces/hoursobj.md)

Converts milliseconds to hours with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | `number` | Milliseconds to convert |

#### Returns

[HoursObj](interfaces/hoursobj.md)

Object with hours, minutes, seconds, and milliseconds

#### Defined in

[src/conversions.ts:139](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L139)

___

### msToMins

▸ `Const` **msToMins**(`ms`): [MinutesObj](interfaces/minutesobj.md)

Converts milliseconds to minutes with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | `number` | Milliseconds to convert |

#### Returns

[MinutesObj](interfaces/minutesobj.md)

Object with minutes, seconds, and milliseconds

#### Defined in

[src/conversions.ts:119](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L119)

___

### msToMinutes

▸ `Const` **msToMinutes**(`ms`): [MinutesObj](interfaces/minutesobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `ms` | `number` |

#### Returns

[MinutesObj](interfaces/minutesobj.md)

#### Defined in

[src/conversions.ts:131](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L131)

___

### msToSeconds

▸ `Const` **msToSeconds**(`ms`): [SecondsObj](interfaces/secondsobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `ms` | `number` |

#### Returns

[SecondsObj](interfaces/secondsobj.md)

#### Defined in

[src/conversions.ts:111](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L111)

___

### msToSecs

▸ `Const` **msToSecs**(`ms`): [SecondsObj](interfaces/secondsobj.md)

Converts milliseconds to seconds with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | `number` | Milliseconds to convert |

#### Returns

[SecondsObj](interfaces/secondsobj.md)

Object with seconds and milliseconds

#### Defined in

[src/conversions.ts:107](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L107)

___

### secondsToDays

▸ `Const` **secondsToDays**(`secs`): [DaysObj](interfaces/daysobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `secs` | `number` |

#### Returns

[DaysObj](interfaces/daysobj.md)

#### Defined in

[src/conversions.ts:232](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L232)

___

### secondsToHours

▸ `Const` **secondsToHours**(`secs`): [HoursObj](interfaces/hoursobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `secs` | `number` |

#### Returns

[HoursObj](interfaces/hoursobj.md)

#### Defined in

[src/conversions.ts:223](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L223)

___

### secondsToMinutes

▸ `Const` **secondsToMinutes**(`secs`): [MinutesObj](interfaces/minutesobj.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `secs` | `number` |

#### Returns

[MinutesObj](interfaces/minutesobj.md)

#### Defined in

[src/conversions.ts:214](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L214)

___

### secondsToMs

▸ `Const` **secondsToMs**(`secs`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `secs` | `number` |

#### Returns

`number`

#### Defined in

[src/conversions.ts:205](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L205)

___

### secsToDays

▸ `Const` **secsToDays**(`secs`): [DaysObj](interfaces/daysobj.md)

Converts seconds to days with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `secs` | `number` | Seconds to convert |

#### Returns

[DaysObj](interfaces/daysobj.md)

Converted days

#### Defined in

[src/conversions.ts:231](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L231)

___

### secsToHrs

▸ `Const` **secsToHrs**(`secs`): [HoursObj](interfaces/hoursobj.md)

Converts seconds to hours with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `secs` | `number` | Seconds to convert |

#### Returns

[HoursObj](interfaces/hoursobj.md)

Converted hours

#### Defined in

[src/conversions.ts:222](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L222)

___

### secsToMins

▸ `Const` **secsToMins**(`secs`): [MinutesObj](interfaces/minutesobj.md)

Converts seconds to minutes with remainders

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `secs` | `number` | Seconds to convert |

#### Returns

[MinutesObj](interfaces/minutesobj.md)

Converted minutes

#### Defined in

[src/conversions.ts:213](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L213)

___

### secsToMs

▸ `Const` **secsToMs**(`secs`): `number`

Converts seconds to milliseconds

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `secs` | `number` | Seconds to convert |

#### Returns

`number`

Converted milliseconds

#### Defined in

[src/conversions.ts:204](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/conversions.ts#L204)

___

### utcToLocal

▸ `Const` **utcToLocal**<T\>(`date`): `T`

Convert a utc date to local

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T`: `Date` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `T` | Date to use. Note that the parameter will never be mutated. |

#### Returns

`T`

A new date object with the time converted form UTC

#### Defined in

[src/utils.ts:235](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/utils.ts#L235)
