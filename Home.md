# Dateplus Wiki
You will find basic documentation on the usage of the DatePlus object for dateplus@latest, 2.0.0

For use of standard Date methods, see [the MDN guide on the Date object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)

<p>
    <a href="https://github.com/Luke-zhang-04/date-plus/actions?query=workflow%3A%22Node.js+CI%22"><img src="https://img.shields.io/github/workflow/status/luke-zhang-04/date-plus/Node.js CI?logo=github" alt="build status"/></a>
    <a href="https://github.com/Luke-zhang-04/date-plus/blob/master/dist/dateplus.bundle.min.js"><img src="https://img.shields.io/github/size/luke-zhang-04/date-plus/dist/dateplus.bundle.min.js?label=dateplus.bundle.min.js" alt="minified file size"/></a>
    <a href="https://github.com/Luke-zhang-04/date-plus/blob/master/LICENSE"><img src="https://img.shields.io/github/license/luke-zhang-04/date-plus" alt="license"/></a>
    <a href="https://www.npmjs.com/package/@luke-zhang-04/dateplus"><img src="https://img.shields.io/github/v/release/luke-zhang-04/date-plus?include_prereleases" alt="github version"></a>
    <a href="https://www.npmjs.com/package/@luke-zhang-04/dateplus"><img src="https://img.shields.io/npm/v/@luke-zhang-04/dateplus?logo=npm" alt="npm version"/></a>
</p>

## Installation
Download from NPM
```bash
# Using NPM
npm i @luke-zhang-05/dateplus --save

#using Yarn
yarn add @luke-zhang-05/dateplus
```

## Usage
Run in a node environment with a `require` or `import` statement
```js
const DatePlus = require("@luke-zhang-04/dateplus").default
import DatePlus from "@luke-zhang-04/dateplus"

const myDate = new DatePlus()
```

Run in a browser environment by either using webpack or an alternative on the previous solution, or by adding the `dateplus.min.js` to your javascript within the HTML
```html
<script src="js/dateplus.min.js"></script>

<script>
    // Warning: Object destructuring is an ES6 feature
    const {DatePlus} = DatePlus, // DatePlus is exposed to one global Namespace
        myDate = new DatePlus()
</script>
```

No CDN is currently available
