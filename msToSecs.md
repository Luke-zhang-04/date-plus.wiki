# msToSecs()

*Alias* msToSeconds()

```ts
/**
 * Object that stores seconds and milliseconds
 * with the seconds and ms keys
 */
export interface SecondsObj {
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

/**
 * Converts milliseconds to seconds with remainders
 * @public
 * @static
 * @param {number} ms - milliseconds to convert
 * @returns {Object.<string, number>} object with seconds and milliseconds
 */
public static msToSeconds = (ms: number) => SecondsObj
```
