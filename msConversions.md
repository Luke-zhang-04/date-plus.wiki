# Millisecond Conversions

## Milliseconds to Seconds
```ts
/**
 * Object that stores seconds and milliseconds
 * with the seconds and ms keys
 */
interface SecondsObj {
    [index: string]: number,
    ms: number,
    seconds: number,
}

/**
 * Converts milliseconds to seconds with remainders
 * @public
 * @static
 * @param {number} ms - milliseconds to convert
 * @returns {Object.<string, number>} object with seconds and milliseconds
 */
public static msToSecs = (ms: number) => SecondsObj
public static msToSeconds = (ms: number) => SecondsObj
```

## Milliseconds to Minutes
```ts
/**
 * Object that stores minutes, seconds, and milliseconds
 * with the minutes, seconds, and ms keys
 */
interface MinutesObj extends SecondsObj {
    minutes: number,
}

/**
 * Converts milliseconds to minutes with remainders
 * @public
 * @static
 * @param {number} ms - milliseconds to convert
 * @returns {Object.<string, number>} object with minutes, seconds, and milliseconds
 */
public static msToMins = (ms: number) => MinutesObj
public static msToMinutes = (ms: number) => MinutesObj
```

## Milliseconds to Hours
```ts
/**
 * Object that stores hours, minutes, seconds, and milliseconds
 * with the hours, minutes, seconds, and ms keys
 */
interface HoursObj extends MinutesObj {
    hours: number,
}

/**
 * Converts milliseconds to hours with remainders
 * @public
 * @static
 * @param {number} ms - milliseconds to convert
 * @returns {Object.<string, number>} object with hours, minutes, seconds, and milliseconds
 */
public static msToHrs = (ms: number) => HoursObj
public static msToHours = (ms: number) => HoursObj
```

## Milliseconds to Days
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
 * Converts milliseconds to days with remainders
 * @public
 * @static
 * @param {number} ms - milliseconds to convert
 * @returns {Object.<string, number>} object with days, hours, minutes, seconds, and milliseconds
 */
public static msToDays = (ms: number): interfaces.DaysObj
```
