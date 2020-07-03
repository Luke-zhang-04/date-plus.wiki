# Minutes Conversions

## Minutes to Milliseconds
```ts
/**
 * Converts hours to milliseconds 
 * @public
 * @static
 * @param {number} mins - minutes to convert
 * @returns {number} converted milliseconds
 */
public static minsToMs = (mins: number) => number
public static minutesToMs = (mins: number) => number
```

## Minutes to Seconds
```ts
/**
 * Converts hours to seconds
 * @public
 * @static
 * @param {number} mins - minutes to convert
 * @returns {number} converted seconds
 */
public static minsToSecs = (mins: number) => number
public static minutessToSeconds = (mins: number) => number
```

## Minutes to Hours
```ts
/**
 * Object that stores hours, minutes, seconds, and milliseconds
 * with the hours, minutes, seconds, and ms keys
 */
export interface HoursObj {
    [index: string]: number,
    ms: number,
    seconds: number,
    minutes: number,
    hours: number,
}

/**
 * Converts minutes to hours with remainders
 * @public
 * @static
 * @param {number} mins - minutes to convert
 * @returns {Object.<string, number>} converted hours
 */
public static minsToHrs = (mins: number) => HoursObj
public static minutesToHours = (mins: number) => HoursObj
```

## Minutes to Days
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
 * Converts minutes to days with remainders
 * @public
 * @static
 * @param {number} mins - minutes to convert
 * @returns {Object.<string, number>} converted days
 */
public static minsToDays = (mins: number) => DaysObj
public static minutesToDays = (mins: number) => DaysObj
```
