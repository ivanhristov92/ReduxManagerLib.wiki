Structuring Tests

1. Module Exports
* [EXPORTS] default export check for naming (module.default.someName/ module.default.SomeName, etc.)
* [EXPORTS] named export check for naming (module.someName, module.SomeName, etc.)

2. Signatures Of Exports

* [MODULE INITIALIZATION SIGNATURE] module initialization signature
* [RUNTIME SIGNATURE] run-time signature
- both share:
* * [EXPECTS] arguments,correct values
* * * [ACCEPTS] values
* * * * [CORRECT TYPE] correct types (objects, classes, functions, literals, etc);
* * * * [CORRECT VALUE] numeric values, strings, etc.
* * * [THROWS] / [REJECTS] errors
* * * [HANDLES] error handling

* * [RETURNS] return values
* * * [CORRECT TYPE] correct types (objects, classes, functions, literals, etc);
* * * [CORRECT VALUE] numeric values, strings, etc.
	
2.1 [OPERATION] – for testing the way functions operate, that they make the necessary function calls internally, etc.

