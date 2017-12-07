Typescript embodies two of the first TypeScript design goals, which are:

1. To statically identify constructs that are likely to be errors
1. To provide a structuring mechanism for larger pieces of code

Furthermore, this can be broken down in the following forms:
> TypeScript tries to bring the benefits of statically typed languages to the dynamic world of JavaScript. Those benefits include:
* Making it easier to write correct and predictable code, eliminating common mistakes like typos or incorrect assumptions about a type of value. These mistakes are caught at compile time by a type checker, as opposed to dynamic languages, which typically require writing more unit tests to cover these cases. That does not mean that an application written in TypeScript does not require unit tests, though. It just means that it needs fewer of them.
* With the knowledge about types an IDE can be much more helpful, providing features like autocomplete. This makes APIs more discoverable, freeing a developer from the necessity of checking with the API reference all the time or knowing all of the API details by heart. This often brings a significant productivity boost.
* It makes it possible to perform automatic and safe code refactoring like renaming a function or a variable. Such tooling support, along with the ability to navigate the code more easily (with features like “go to definition” and “find all references”) makes it easier for developers to work with a large codebase and keep it in a maintainable state.
* It supports [ducktyping](http://en.wikipedia.org/wiki/Duck_typing)
* It supports [type inference](https://github.com/Microsoft/TypeScript/wiki/Type%20Inference)
* It supports [generics](https://github.com/Microsoft/TypeScript/wiki/Generics)
> Classes
* When it comes to structuring mechanisms, TypeScript introduces the notion of class-based object-oriented programming. This makes it fairly simple to structure code into classes, create class hierarchies, and manage the scope and visibility of methods and data throughout the system.
> Modules
TypeScript also uses the concept of modules, internal and external.
* In JavaScript every variable or function that is not defined in a function is automatically created in a global scope (window object in browsers). Variables defined with no “var” keyword are also created globally. Polluting the global namespace may cause naming conflicts, in which a variable or function in the global scope can override an existing one with the same name and hence create really hard-to-find issues. This is especially easy to do by mistake with any non-trivial code base and/or teams with multiple developers.
* TypeScript’s internal modules are similar to namespaces (like the ones available in C#) and allow defining symbols (variables, functions, classes) off of the global scope. Internal module declaration can be split into multiple files. This encourages a development team to have a well structured project with small single-purpose files.
> TypeScript Pros
* Here are the strong points of TypeScript:
* Rich IDE support with autocomplete and code navigation features
* Safe automatic refactorings
* Discoverable APIs and more self-explanatory code contracts (through type declarations)
* Typos caught at compilation time
* Class-based OO, with inheritance, private members and interfaces
* Module support
* Existing JavaScript code interoperability:
   Compiles down to idiomatic JavaScript
   Any JavaScript code is a valid TypeScript code
* Relatively low risk of trying TypeScript out:
  You can start with JavaScript code and gradually add type annotations
  Should you want to stop using TypeScript, you can compile it to JavaScript and use it as a new codebase and continue writing JavaScript code