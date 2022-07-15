Command           | Description
------------------|------------------
[`$define ID tokens`](Defines-and-Macros#Defines) | Define an identifier as an arbitrary expression.
[`$id(...)`]($id) | Concatenates and converts one or more tokens into an "identifier" token.
[`$include filepath`]($include) | Includes the specified file as part of the project.
[`$localMacro`](Defines-and-Macros#Macros) | A macro that is scope-limited to the remainder of the current file.
[`$lowercase(...)`]($lowercase) | Concatenates and converts one or more tokens into a literal lowercase string token.
[`$macro`](Defines-and-Macros#Macros) | Create a function-style macro that replaces its call with a parameterized code block.
`$requireRogue "x.y"` | Specifies the minimum version of Rogue required to compile, e.g. `$requireRogue "2.0"`.
`$rogueVersion` | Evaluates to a string containing the version of Rogue supported by the compiler. E.g. `println $rogueVersion` → `2.0`.
`$setSourceLine N` | Resets the source code line numbering beginning with the following line. `$setSourceLine 17` cause the next line to be treated as line number 17 (followed by 18, etc.). This affects the source position of compile error messages. Useful when source code is manipulated before being compiled.
`$sourceFilepath` | Evaluates to the String filepath of the current source file.
`$sourceLine`     | Evaluates to the Int32 value of the current line number.
[`$target("...")`]($target) | Compile-time check to determine if a particular compile target has been specified.