# getDateValues()

```ts
type DateFormat = "y:m:d" | "y:d:m" | "m:d:y" | "m:y:d" | "d:m:y" | "d:y:m"
/**
 * Object that stores year, month, and day,
 * with the year, month, and day keys
 */
export interface YearObj extends MonthObj {
    [index: string]: number,
    day: number,
    month: number,
    year: number,
}

/**
 * Gets date values and outputs an object
 * @public
 * @static
 * @param {string} date - date to extract values from, months zero indexed
 * @param {string} format - format of string date
 * @param {string} seperator - Seperator the date works with; leave auto for auto detection, limited to 1 char
 * @returns {Object<string, number>} object with all values
 */
public static getDateValues = (date: string, format: DateFormat = "y:m:d", seperator = "auto") => YearObj
```
