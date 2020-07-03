# Hours Conversions

## Hours to Milliseconds
```ts
/**
 * Converts hours to milliseconds 
 * @public
 * @static
 * @param {number} hours - hours to convert
 * @returns {number} converted milliseconds
 */
public static hrsToMs = (hours: number) => number
public static hoursToMs = (hours: number) => number
```

## Hours to Seconds
```ts
/**
 * Converts hours to seconds 
 * @public
 * @static
 * @param {number} hours - hours to convert
 * @returns {number} converted seconds
 */
public static hrsToSecs = (hours: number) => number
public static hoursToSeconds = (hours: number) => number
```

## Hours to Minutes
```ts
/**
 * Converts hours to minutes
 * @public
 * @static
 * @param {number} hours - hours to convert
 * @returns {number} converted minutes
 */
public static hrsToMins = (hours: number) => number
public static hoursToMinutes = (hours: number) => number
```

## Hours to Days
```ts
/**
 * Object that stores days, hours, minutes, seconds, and milliseconds
 * with the days, hours, minutes, seconds, and ms keys
 */
interface DaysObj {
    [index: string]: number | undefined,
    ms?: number,
    seconds?: number,
    minutes?: number,
    hours?: number,
    days: number,
}

/**
 * Converts hours to days with remainders
 * @public
 * @static
 * @param {number} hrs - hours to convert
 * @returns {Object.<string, number>} converted days
 */
public static hrsToDays = (hrs: number) => DaysObj
public static hoursToDays = (hrs: number) => DaysObj
```
