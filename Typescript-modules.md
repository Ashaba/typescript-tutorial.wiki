## Introduction
In concept modules in Typescript are files that are executed in their own scope, and not in the global scope. This means that variables, functions, classes, etc. declared in a module are not visible outside the module unless they are explicitly exported using one of the export forms. Conversely, to consume a variable, function, class, interface, etc. exported from a different module, it has to be imported using one of the import forms.

This means that any file containing a top-level import or export is considered a module.

## Exporting a declaration
Any declaration (such as a variable, function, class, type alias, or interface) can be exported by adding the export keyword.

Export statements are handy when exports need to be renamed for consumers, so an example can be written as:

```
export { MainFile as main }
```
You can also re-export a declaration, and in doing so rename it as well.

## Importing a declaration
Importing is just about as easy as exporting from a module. Importing an exported declaration is done through using one of the import forms below:
* Import a single export from a module
* Imports can also be renamed
* Import the entire module into a single variable, and use it to access the module exports. E.g.
```
import * as validator from "./ZipCodeValidator";
let myValidator = new validator.ZipCodeValidator();
```
* Import a module for side-effects only
Though not recommended practice, some modules set up some global state that can be used by other modules. These modules may not have any exports, or the consumer is not interested in any of their exports. To import these modules, use:
```
import "./my-module.js";
```
## Default exports
Each module can optionally export a default export. Default exports are marked with the keyword default; and there can only be one default export per module. default exports are imported using a different import form.

default exports are really handy. For instance, a library like JQuery might have a default export of jQuery or $, which we’d probably also import under the name $ or jQuery.
```
declare let $: JQuery;
export default $;
```
And to import;
```
import $ from "JQuery";

$("button.continue").html( "Next Step..." );
```
Classes and function declarations can be authored directly as default exports. Default export class and function declaration names are optional.

In ZipCodeValidator.ts, 
```
export default class ZipCodeValidator {
    static numberRegexp = /^[0-9]+$/;
    isAcceptable(s: string) {
        return s.length === 5 && ZipCodeValidator.numberRegexp.test(s);
    }
}
```
When importing this, you only provide the name of the file and the default class is imported - well by default.
```
import validator from "./ZipCodeValidator";

let myValidator = new validator();
```

`default` exports can also be numbers
In OneTwoThree.ts
```
export default "123";
```
And we import it as;
```
import num from "./OneTwoThree";

console.log(num); // "123"
```
## export = and import = require()
Both CommonJS and AMD generally have the concept of an exports object which contains all exports from a module.

They also support replacing the exports object with a custom single object. Default exports are meant to act as a replacement for this behavior; however, the two are incompatible. TypeScript supports export = to model the traditional CommonJS and AMD workflow.

The export = syntax specifies a single object that is exported from the module. This can be a class, interface, namespace, function, or enum.

When importing a module using export =, TypeScript-specific import module = require("module") must be used to import the module.

In ZipCodeValidator.ts
```
let numberRegexp = /^[0-9]+$/;
class ZipCodeValidator {
    isAcceptable(s: string) {
        return s.length === 5 && numberRegexp.test(s);
    }
}
export = ZipCodeValidator;
```
And to import 
```
import zip = require("./ZipCodeValidator");

// Some samples to try
let strings = ["Hello", "98052", "101"];

// Validators to use
let validator = new zip();

// Show whether each string passed each validator
strings.forEach(s => {
  console.log(`"${ s }" - ${ validator.isAcceptable(s) ? "matches" : "does not match" }`);
});
```
