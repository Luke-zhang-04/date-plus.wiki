# Seconds Conversions

## Seconds to Milliseconds
```ts
/**
 * Converts seconds to milliseconds 
 * @public
 * @static
 * @param {number} secs - seconds to convert
 * @returns {number} converted milliseconds
 */
public static secsToMs = (secs: number) => number
public static secondsToMs = (secs: number) => number
```

## Seconds to Minutes
```ts
/**
 * Object that stores minutes, seconds, and milliseconds
 * with the minutes, seconds, and ms keys
 */
export interface MinutesObj {
    [index: string]: number,
    ms: number,
    seconds: number,
    minutes: number,
}
/**
 * Converts seconds to minutes with remainders
 * @public
 * @static
 * @param {number} secs - seconds to convert
 * @returns {Object.<string, number>} converted minutes
 */
public static secsToMins = (secs: number) => MinutesObj
public static secondsToMinutes = (secs: number) => MinutesObj
```

## Seconds to Hours
```ts
/**
 * Object that stores hours, minutes, seconds, and milliseconds
 * with the hours, minutes, seconds, and ms keys
 */
export interface HoursObj extends MinutesObj {
    hours: number,
}

/**
 * Converts seconds to hours with remainders
 * @public
 * @static
 * @param {number} secs - seconds to convert
 * @returns {Object.<string, number>} converted hours
 */
public static secsToHrs = (secs: number) => HoursObj
public static secondsToHours = (secs: number) => HoursObj
```

## Seconds to Days
```ts
/**
 * Object that stores days, hours, minutes, seconds, and milliseconds
 * with the days, hours, minutes, seconds, and ms keys
 */
export interface DaysObj {
    [index: string]: number | undefined,
    ms?: number,
    seconds?: number,
    minutes?: number,
    hours?: number,
    days: number,
}

/**
 * Converts seconds to days with remainders
 * @public
 * @static
 * @param {number} secs - seconds to convert
 * @returns {Object.<string, number>} converted days
 */
public static secsToDays = (secs: number) => DaysObj
public static secondsToDays = (secs: number) => DaysObj
```
