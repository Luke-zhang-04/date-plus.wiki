# formatDate()

```ts
/**
 * Format date into a string in the form YYYY{seperator}MM{seperator}DD
 * @public
 * @static
 * @param {Date | DatePlus} date - date object to format
 * @param {string} seperator - string to seperate date values with
 * @returns {string} formatted date
 */
public static formatDate = (date: Date | DatePlus,seperator = "/") => string

/**
 * Format instantiated into a string in the form YYYY{seperator}MM{seperator}DD
 * @public
 * @instance
 * @param {string} seperator - char to seperate date with
 * @returns {string} formatted date
 */
public formatDate = (seperator = "/") => string
```