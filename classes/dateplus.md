[@luke-zhang-04/dateplus](../Home.md) / [Exports](../modules.md) / DatePlus

# Class: DatePlus

Dateplus - A class and namespace program to assist with date manipulation

## Hierarchy

- `Date`

  ↳ **DatePlus**

## Table of contents

### Constructors

- [constructor](dateplus.md#constructor)

### Properties

- [getVarDate](dateplus.md#getvardate)

### Methods

- [[Symbol.toPrimitive]](dateplus.md#[symbol.toprimitive])
- [addZeros](dateplus.md#addzeros)
- [formatDate](dateplus.md#formatdate)
- [getDate](dateplus.md#getdate)
- [getDay](dateplus.md#getday)
- [getElapsedDays](dateplus.md#getelapseddays)
- [getElapsedHours](dateplus.md#getelapsedhours)
- [getElapsedMinutes](dateplus.md#getelapsedminutes)
- [getElapsedMs](dateplus.md#getelapsedms)
- [getElapsedSeconds](dateplus.md#getelapsedseconds)
- [getElapsedString](dateplus.md#getelapsedstring)
- [getFullYear](dateplus.md#getfullyear)
- [getHours](dateplus.md#gethours)
- [getMilliseconds](dateplus.md#getmilliseconds)
- [getMinutes](dateplus.md#getminutes)
- [getMonth](dateplus.md#getmonth)
- [getSeconds](dateplus.md#getseconds)
- [getTime](dateplus.md#gettime)
- [getTimezoneOffset](dateplus.md#gettimezoneoffset)
- [getUTCDate](dateplus.md#getutcdate)
- [getUTCDay](dateplus.md#getutcday)
- [getUTCFullYear](dateplus.md#getutcfullyear)
- [getUTCHours](dateplus.md#getutchours)
- [getUTCMilliseconds](dateplus.md#getutcmilliseconds)
- [getUTCMinutes](dateplus.md#getutcminutes)
- [getUTCMonth](dateplus.md#getutcmonth)
- [getUTCSeconds](dateplus.md#getutcseconds)
- [getWordDay](dateplus.md#getwordday)
- [getWordMonth](dateplus.md#getwordmonth)
- [setDate](dateplus.md#setdate)
- [setFullYear](dateplus.md#setfullyear)
- [setHours](dateplus.md#sethours)
- [setMilliseconds](dateplus.md#setmilliseconds)
- [setMinutes](dateplus.md#setminutes)
- [setMonth](dateplus.md#setmonth)
- [setSeconds](dateplus.md#setseconds)
- [setTime](dateplus.md#settime)
- [setUTCDate](dateplus.md#setutcdate)
- [setUTCFullYear](dateplus.md#setutcfullyear)
- [setUTCHours](dateplus.md#setutchours)
- [setUTCMilliseconds](dateplus.md#setutcmilliseconds)
- [setUTCMinutes](dateplus.md#setutcminutes)
- [setUTCMonth](dateplus.md#setutcmonth)
- [setUTCSeconds](dateplus.md#setutcseconds)
- [toDateString](dateplus.md#todatestring)
- [toISOString](dateplus.md#toisostring)
- [toJSON](dateplus.md#tojson)
- [toLocaleDateString](dateplus.md#tolocaledatestring)
- [toLocaleString](dateplus.md#tolocalestring)
- [toLocaleTimeString](dateplus.md#tolocaletimestring)
- [toString](dateplus.md#tostring)
- [toTimeString](dateplus.md#totimestring)
- [toUTCString](dateplus.md#toutcstring)
- [valueOf](dateplus.md#valueof)
- [UTC](dateplus.md#utc)
- [now](dateplus.md#now)
- [parse](dateplus.md#parse)

## Constructors

### constructor

• **new DatePlus**()

#### Inherited from

Date.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:882

• **new DatePlus**(`value`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` \| `number` |

#### Inherited from

Date.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:883

• **new DatePlus**(`year`, `month`, `date?`, `hours?`, `minutes?`, `seconds?`, `ms?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `year` | `number` |
| `month` | `number` |
| `date?` | `number` |
| `hours?` | `number` |
| `minutes?` | `number` |
| `seconds?` | `number` |
| `ms?` | `number` |

#### Inherited from

Date.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:884

• **new DatePlus**(`vd`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `vd` | `VarDate` |

#### Inherited from

Date.constructor

#### Defined in

node_modules/typescript/lib/lib.scripthost.d.ts:321

• **new DatePlus**(`value`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` \| `number` \| `Date` |

#### Inherited from

Date.constructor

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:89

## Properties

### getVarDate

• **getVarDate**: () => `VarDate`

#### Type declaration

▸ (): `VarDate`

##### Returns

`VarDate`

#### Inherited from

Date.getVarDate

#### Defined in

node_modules/typescript/lib/lib.scripthost.d.ts:326

## Methods

### [Symbol.toPrimitive]

▸ **[Symbol.toPrimitive]**(`hint`): `string`

Converts a Date object to a string.

#### Parameters

| Name | Type |
| :------ | :------ |
| `hint` | ``"default"`` |

#### Returns

`string`

#### Inherited from

Date.\_\_@toPrimitive

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:114

▸ **[Symbol.toPrimitive]**(`hint`): `string`

Converts a Date object to a string.

#### Parameters

| Name | Type |
| :------ | :------ |
| `hint` | ``"string"`` |

#### Returns

`string`

#### Inherited from

Date.\_\_@toPrimitive

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:118

▸ **[Symbol.toPrimitive]**(`hint`): `number`

Converts a Date object to a number.

#### Parameters

| Name | Type |
| :------ | :------ |
| `hint` | ``"number"`` |

#### Returns

`number`

#### Inherited from

Date.\_\_@toPrimitive

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:122

▸ **[Symbol.toPrimitive]**(`hint`): `string` \| `number`

Converts a Date object to a string or number.

**`throws`** {TypeError} If 'hint' was given something other than "number", "string", or "default".

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hint` | `string` | The strings "number", "string", or "default" to specify what primitive to return. |

#### Returns

`string` \| `number`

A number if 'hint' was "number", a string if 'hint' was "string" or "default".

#### Inherited from

Date.\_\_@toPrimitive

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:131

___

### addZeros

▸ **addZeros**(`seperator?`): `string`

Add's 0s to date (e.g 2020/4/3 => 2020/04/03)

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `seperator` | `string` | "/" | Char the date is seperatred by |

#### Returns

`string`

- Date with zeros

#### Defined in

[src/dateplus.ts:24](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L24)

___

### formatDate

▸ **formatDate**(`format?`, `seperator?`): `string`

Format instantiated into a string in the form YYYY{seperator}MM{seperator}DD

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `format` | [DateFormat](../modules.md#dateformat) | "y:m:d" | Format of string date |
| `seperator` | `string` | "/" | Char to seperate date with |

#### Returns

`string`

Formatted date

#### Defined in

[src/dateplus.ts:35](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L35)

___

### getDate

▸ **getDate**(): `number`

Gets the day-of-the-month, using local time.

#### Returns

`number`

#### Inherited from

Date.getDate

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:755

___

### getDay

▸ **getDay**(): `number`

Gets the day of the week, using local time.

#### Returns

`number`

#### Inherited from

Date.getDay

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:759

___

### getElapsedDays

▸ **getElapsedDays**(`date`): `number`

Calculates number of elapsed days between instantiated date and dae

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed days

#### Defined in

[src/dateplus.ts:63](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L63)

___

### getElapsedHours

▸ **getElapsedHours**(`date`): `number`

Calculates number of elapsed hours between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed hours

#### Defined in

[src/dateplus.ts:73](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L73)

___

### getElapsedMinutes

▸ **getElapsedMinutes**(`date`): `number`

Calculates number of elapsed minutes between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed minutes

#### Defined in

[src/dateplus.ts:83](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L83)

___

### getElapsedMs

▸ **getElapsedMs**(`date`): `number`

Calculates number of elapsed milliseconds between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed milliseconds

#### Defined in

[src/dateplus.ts:103](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L103)

___

### getElapsedSeconds

▸ **getElapsedSeconds**(`date`): `number`

Calculates number of elapsed seconds between date1 and date2

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `Date` | Ending date object to calculate |

#### Returns

`number`

- Number of elapsed seconds

#### Defined in

[src/dateplus.ts:93](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L93)

___

### getElapsedString

▸ **getElapsedString**(`date`, `approx?`): `string`

Calculates elapsed time between current and previous

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `date` | `Date` | `undefined` | End date |
| `approx` | `string` | "about" | Text to append to values from days and on, e.g *about* 1 day aga |

#### Returns

`string`

Time difference in string form, e.g "3 seconds ago"

#### Defined in

[src/dateplus.ts:114](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L114)

___

### getFullYear

▸ **getFullYear**(): `number`

Gets the year, using local time.

#### Returns

`number`

#### Inherited from

Date.getFullYear

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:747

___

### getHours

▸ **getHours**(): `number`

Gets the hours in a date, using local time.

#### Returns

`number`

#### Inherited from

Date.getHours

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:763

___

### getMilliseconds

▸ **getMilliseconds**(): `number`

Gets the milliseconds of a Date, using local time.

#### Returns

`number`

#### Inherited from

Date.getMilliseconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:775

___

### getMinutes

▸ **getMinutes**(): `number`

Gets the minutes of a Date object, using local time.

#### Returns

`number`

#### Inherited from

Date.getMinutes

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:767

___

### getMonth

▸ **getMonth**(): `number`

Gets the month, using local time.

#### Returns

`number`

#### Inherited from

Date.getMonth

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:751

___

### getSeconds

▸ **getSeconds**(): `number`

Gets the seconds of a Date object, using local time.

#### Returns

`number`

#### Inherited from

Date.getSeconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:771

___

### getTime

▸ **getTime**(): `number`

Gets the time value in milliseconds.

#### Returns

`number`

#### Inherited from

Date.getTime

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:745

___

### getTimezoneOffset

▸ **getTimezoneOffset**(): `number`

Gets the difference in minutes between the time on the local computer and Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getTimezoneOffset

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:779

___

### getUTCDate

▸ **getUTCDate**(): `number`

Gets the day-of-the-month, using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCDate

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:757

___

### getUTCDay

▸ **getUTCDay**(): `number`

Gets the day of the week using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCDay

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:761

___

### getUTCFullYear

▸ **getUTCFullYear**(): `number`

Gets the year using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCFullYear

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:749

___

### getUTCHours

▸ **getUTCHours**(): `number`

Gets the hours value in a Date object using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCHours

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:765

___

### getUTCMilliseconds

▸ **getUTCMilliseconds**(): `number`

Gets the milliseconds of a Date object using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCMilliseconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:777

___

### getUTCMinutes

▸ **getUTCMinutes**(): `number`

Gets the minutes of a Date object using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCMinutes

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:769

___

### getUTCMonth

▸ **getUTCMonth**(): `number`

Gets the month of a Date object using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCMonth

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:753

___

### getUTCSeconds

▸ **getUTCSeconds**(): `number`

Gets the seconds of a Date object using Universal Coordinated Time (UTC).

#### Returns

`number`

#### Inherited from

Date.getUTCSeconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:773

___

### getWordDay

▸ **getWordDay**(): `string`

Gets instantiated day of week in word form (e.g 0 => "Sunday")

#### Returns

`string`

Stringed day of week

#### Defined in

[src/dateplus.ts:44](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L44)

___

### getWordMonth

▸ **getWordMonth**(): `string`

Gets instantiated month in word form (e.g 0 => "January")

#### Returns

`string`

Stringed worded month

#### Defined in

[src/dateplus.ts:53](https://github.com/Luke-zhang-04/date-plus/blob/99ef1f9/src/dateplus.ts#L53)

___

### setDate

▸ **setDate**(`date`): `number`

Sets the numeric day-of-the-month value of the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `number` | A numeric value equal to the day of the month. |

#### Returns

`number`

#### Inherited from

Date.setDate

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:842

___

### setFullYear

▸ **setFullYear**(`year`, `month?`, `date?`): `number`

Sets the year of the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `year` | `number` | A numeric value for the year. |
| `month?` | `number` | A zero-based numeric value for the month (0 for January, 11 for December). Must be specified if numDate is specified. |
| `date?` | `number` | A numeric value equal for the day of the month. |

#### Returns

`number`

#### Inherited from

Date.setFullYear

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:866

___

### setHours

▸ **setHours**(`hours`, `min?`, `sec?`, `ms?`): `number`

Sets the hour value in the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hours` | `number` | A numeric value equal to the hours value. |
| `min?` | `number` | A numeric value equal to the minutes value. |
| `sec?` | `number` | A numeric value equal to the seconds value. |
| `ms?` | `number` | A numeric value equal to the milliseconds value. |

#### Returns

`number`

#### Inherited from

Date.setHours

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:829

___

### setMilliseconds

▸ **setMilliseconds**(`ms`): `number`

Sets the milliseconds value in the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | `number` | A numeric value equal to the millisecond value. |

#### Returns

`number`

#### Inherited from

Date.setMilliseconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:789

___

### setMinutes

▸ **setMinutes**(`min`, `sec?`, `ms?`): `number`

Sets the minutes value in the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `number` | A numeric value equal to the minutes value. |
| `sec?` | `number` | A numeric value equal to the seconds value. |
| `ms?` | `number` | A numeric value equal to the milliseconds value. |

#### Returns

`number`

#### Inherited from

Date.setMinutes

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:814

___

### setMonth

▸ **setMonth**(`month`, `date?`): `number`

Sets the month value in the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `month` | `number` | A numeric value equal to the month. The value for January is 0, and other month values follow consecutively. |
| `date?` | `number` | A numeric value representing the day of the month. If this value is not supplied, the value from a call to the getDate method is used. |

#### Returns

`number`

#### Inherited from

Date.setMonth

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:853

___

### setSeconds

▸ **setSeconds**(`sec`, `ms?`): `number`

Sets the seconds value in the Date object using local time.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `sec` | `number` | A numeric value equal to the seconds value. |
| `ms?` | `number` | A numeric value equal to the milliseconds value. |

#### Returns

`number`

#### Inherited from

Date.setSeconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:801

___

### setTime

▸ **setTime**(`time`): `number`

Sets the date and time value in the Date object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `time` | `number` | A numeric value representing the number of elapsed milliseconds since midnight, January 1, 1970 GMT. |

#### Returns

`number`

#### Inherited from

Date.setTime

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:784

___

### setUTCDate

▸ **setUTCDate**(`date`): `number`

Sets the numeric day of the month in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `date` | `number` | A numeric value equal to the day of the month. |

#### Returns

`number`

#### Inherited from

Date.setUTCDate

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:847

___

### setUTCFullYear

▸ **setUTCFullYear**(`year`, `month?`, `date?`): `number`

Sets the year value in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `year` | `number` | A numeric value equal to the year. |
| `month?` | `number` | A numeric value equal to the month. The value for January is 0, and other month values follow consecutively. Must be supplied if numDate is supplied. |
| `date?` | `number` | A numeric value equal to the day of the month. |

#### Returns

`number`

#### Inherited from

Date.setUTCFullYear

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:873

___

### setUTCHours

▸ **setUTCHours**(`hours`, `min?`, `sec?`, `ms?`): `number`

Sets the hours value in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hours` | `number` | A numeric value equal to the hours value. |
| `min?` | `number` | A numeric value equal to the minutes value. |
| `sec?` | `number` | A numeric value equal to the seconds value. |
| `ms?` | `number` | A numeric value equal to the milliseconds value. |

#### Returns

`number`

#### Inherited from

Date.setUTCHours

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:837

___

### setUTCMilliseconds

▸ **setUTCMilliseconds**(`ms`): `number`

Sets the milliseconds value in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ms` | `number` | A numeric value equal to the millisecond value. |

#### Returns

`number`

#### Inherited from

Date.setUTCMilliseconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:794

___

### setUTCMinutes

▸ **setUTCMinutes**(`min`, `sec?`, `ms?`): `number`

Sets the minutes value in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `min` | `number` | A numeric value equal to the minutes value. |
| `sec?` | `number` | A numeric value equal to the seconds value. |
| `ms?` | `number` | A numeric value equal to the milliseconds value. |

#### Returns

`number`

#### Inherited from

Date.setUTCMinutes

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:821

___

### setUTCMonth

▸ **setUTCMonth**(`month`, `date?`): `number`

Sets the month value in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `month` | `number` | A numeric value equal to the month. The value for January is 0, and other month values follow consecutively. |
| `date?` | `number` | A numeric value representing the day of the month. If it is not supplied, the value from a call to the getUTCDate method is used. |

#### Returns

`number`

#### Inherited from

Date.setUTCMonth

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:859

___

### setUTCSeconds

▸ **setUTCSeconds**(`sec`, `ms?`): `number`

Sets the seconds value in the Date object using Universal Coordinated Time (UTC).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `sec` | `number` | A numeric value equal to the seconds value. |
| `ms?` | `number` | A numeric value equal to the milliseconds value. |

#### Returns

`number`

#### Inherited from

Date.setUTCSeconds

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:807

___

### toDateString

▸ **toDateString**(): `string`

Returns a date as a string value.

#### Returns

`string`

#### Inherited from

Date.toDateString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:733

___

### toISOString

▸ **toISOString**(): `string`

Returns a date as a string value in ISO format.

#### Returns

`string`

#### Inherited from

Date.toISOString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:877

___

### toJSON

▸ **toJSON**(`key?`): `string`

Used by the JSON.stringify method to enable the transformation of an object's data for JavaScript Object Notation (JSON) serialization.

#### Parameters

| Name | Type |
| :------ | :------ |
| `key?` | `any` |

#### Returns

`string`

#### Inherited from

Date.toJSON

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:879

___

### toLocaleDateString

▸ **toLocaleDateString**(): `string`

Returns a date as a string value appropriate to the host environment's current locale.

#### Returns

`string`

#### Inherited from

Date.toLocaleDateString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:739

▸ **toLocaleDateString**(`locales?`, `options?`): `string`

Converts a date to a string by using the current or specified locale.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `locales?` | `string` \| `string`[] | A locale string or array of locale strings that contain one or more language or locale tags. If you include more than one locale string, list them in descending order of priority so that the first entry is the preferred locale. If you omit this parameter, the default locale of the JavaScript runtime is used. |
| `options?` | `DateTimeFormatOptions` | An object that contains one or more properties that specify comparison options. |

#### Returns

`string`

#### Inherited from

Date.toLocaleDateString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:4427

___

### toLocaleString

▸ **toLocaleString**(): `string`

Returns a value as a string value appropriate to the host environment's current locale.

#### Returns

`string`

#### Inherited from

Date.toLocaleString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:737

▸ **toLocaleString**(`locales?`, `options?`): `string`

Converts a date and time to a string by using the current or specified locale.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `locales?` | `string` \| `string`[] | A locale string or array of locale strings that contain one or more language or locale tags. If you include more than one locale string, list them in descending order of priority so that the first entry is the preferred locale. If you omit this parameter, the default locale of the JavaScript runtime is used. |
| `options?` | `DateTimeFormatOptions` | An object that contains one or more properties that specify comparison options. |

#### Returns

`string`

#### Inherited from

Date.toLocaleString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:4421

___

### toLocaleTimeString

▸ **toLocaleTimeString**(): `string`

Returns a time as a string value appropriate to the host environment's current locale.

#### Returns

`string`

#### Inherited from

Date.toLocaleTimeString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:741

▸ **toLocaleTimeString**(`locales?`, `options?`): `string`

Converts a time to a string by using the current or specified locale.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `locales?` | `string` \| `string`[] | A locale string or array of locale strings that contain one or more language or locale tags. If you include more than one locale string, list them in descending order of priority so that the first entry is the preferred locale. If you omit this parameter, the default locale of the JavaScript runtime is used. |
| `options?` | `DateTimeFormatOptions` | An object that contains one or more properties that specify comparison options. |

#### Returns

`string`

#### Inherited from

Date.toLocaleTimeString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:4434

___

### toString

▸ **toString**(): `string`

Returns a string representation of a date. The format of the string depends on the locale.

#### Returns

`string`

#### Inherited from

Date.toString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:731

___

### toTimeString

▸ **toTimeString**(): `string`

Returns a time as a string value.

#### Returns

`string`

#### Inherited from

Date.toTimeString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:735

___

### toUTCString

▸ **toUTCString**(): `string`

Returns a date converted to a string using Universal Coordinated Time (UTC).

#### Returns

`string`

#### Inherited from

Date.toUTCString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:875

___

### valueOf

▸ **valueOf**(): `number`

Returns the stored time value in milliseconds since midnight, January 1, 1970 UTC.

#### Returns

`number`

#### Inherited from

Date.valueOf

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:743

___

### UTC

▸ `Static` **UTC**(`year`, `month`, `date?`, `hours?`, `minutes?`, `seconds?`, `ms?`): `number`

Returns the number of milliseconds between midnight, January 1, 1970 Universal Coordinated Time (UTC) (or GMT) and the specified date.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `year` | `number` | The full year designation is required for cross-century date accuracy. If year is between 0 and 99 is used, then year is assumed to be 1900 + year. |
| `month` | `number` | The month as a number between 0 and 11 (January to December). |
| `date?` | `number` | The date as a number between 1 and 31. |
| `hours?` | `number` | Must be supplied if minutes is supplied. A number from 0 to 23 (midnight to 11pm) that specifies the hour. |
| `minutes?` | `number` | Must be supplied if seconds is supplied. A number from 0 to 59 that specifies the minutes. |
| `seconds?` | `number` | Must be supplied if milliseconds is supplied. A number from 0 to 59 that specifies the seconds. |
| `ms?` | `number` | A number from 0 to 999 that specifies the milliseconds. |

#### Returns

`number`

#### Inherited from

Date.UTC

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:903

___

### now

▸ `Static` **now**(): `number`

#### Returns

`number`

#### Inherited from

Date.now

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:904

___

### parse

▸ `Static` **parse**(`s`): `number`

Parses a string containing a date, and returns the number of milliseconds between that date and midnight, January 1, 1970.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `s` | `string` | A date string |

#### Returns

`number`

#### Inherited from

Date.parse

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:892
