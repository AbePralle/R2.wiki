# Index

Link | Description
-----|-------------
`+` `-` `*` `/` `%` `^`                   | [Arithmetic Operators](Operators#Arithmetic-Operators)
`==` `+=` `-=` `*=` `/=` `%=` `^=`<br>`&=` `\|=` `~=`<br>`:<<:=` `:>>:=` `:>>>:=`<br>`.=` | [Assignment Operators](Operators#Assignment-Operators)
`&` `\|` `~` `!`<br>`:<<:` `:>>:` `:>>>:` | [Bitwise Operators](Operators#Bitwise-Operators)
`==` `!=` `<` `<=` `>` `>=`               | [Comparison Operators](Operators#Comparison-Operators)
`.`                                       | [Context Access Operator](Operators#Context-Access-Operator)
`.[...]`                                | [Context Block Operator](Operators#Context-Block-Operator)
`->` `->(as Type)`                        | [Conversion Operators](Operators#Conversion-Operators)
`(...)`                                   | [Expression Grouping Operator](Operators#Expression-Grouping-Operator)
`[...]`                                   | [Indexed Access Operator](Operators#Indexed-Access-Operator)
`and` `or` `xor` `not` `?`                | [Logical Operators](Operators#Logical-Operators)
`is` `is not`                             | [Reference Comparison Operators](Operators#Reference-Comparison-Operators)
`++` `--`                                 | [Stepper Operators](Operators#Stepper-Operators)
`instanceOf` `isType` `isCompound` `isPrimitive` `isReference` | [Type Evaluation Operators](Operators#Type-Evaluation-Operators)
`@property_name`                          | Performs a [direct property access](Classes#Direct-Property-Access) that bypasses
`%value`  | Calls [`description()`](description()-and-to--String) on the value if non-null or else evaluates to literal String `"null"`.
[getter](Classes#Property-Getters) and [setter](Classes#Property-Setters) methods.
[aspect](Aspects) | Aspects are similar to Java *interfaces* but also allow for property and method definitions.
[augment](Augments) | Augments can modify classes outside of their original definitions. This can be used for separation of concerns or to patch a class definition.
[[block]] | An independently-scoped block of code.
[Byte](Primitives#Byte)           | Unsigned 8-bit integer (unsigned char).
[CATEGORIES](Enums)               | The default class section for an `enum`.
[Character](Primitives#Character) | Unsigned 32-bit value designed to hold Unicode characters.
[class](Classes)                  | Define a new datatype as a standard *object class* or a pass-by-value *compound class*.
[[Comments]]   | `# single-line`, `#{...multi-line...}#`, `----...HR comment...`, `====...HR comment...`.
[[Compounds]]  | Compounds are pass-by-value objects.
[[contingent]] | `contingent` control structure (`contingent`/`necessary`/`sufficient`/`escapeContingent`/`satisfied`/`unsatisfied`/`endContingent`).
[[Conversion Methods]] | Methods that define how conversions between various types are performed.
[[$define]]    | Define an identifier as an arbitrary expression.
[enum](Enums)  | Create an enumerated type.
[escapeBlock escapeContingent escapeForEach escapeIf escapeLoop escapeTry escapeWhile](Escape-Commands) | Escape commands analogous to `break` in C-family languages.
[essential](Classes#Attributes) | Ensures unused classes are part of the compiled output. When used on a `[singleton]`, also ensures the singleton is created on launch instead of waiting until the first access.
[[forEach]]    | A control structure to iterate over all the values in a collection or a numerical range.
[Function](Functions) | Defines a function type.
[function](Functions) | Defines a function.
[Functors](Methods) | Convenience syntax that allows objects to be used like functions. If a class defines a `method call(...)`, then writing `obj(...)` translates into `obj.call(...)`. 
[GLOBAL METHODS](Methods#GLOBAL-METHODS) | Begins a [class](Classes#Global-Methods) section that defines global methods (AKA static methods).
[GLOBAL PROPERTIES](Classes#GLOBAL-PROPERTIES) | Begins a class section that defines global properties (AKA static properties).
[if/elseIf/else/endIf](if) | Standard conditional control structure.
[if-local](if#If-Local)    | Similar to Swift's `if-let`.
[[$include]]   | Includes the specified file as part of the project.
[instanceOf](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[isCompound](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[isPrimitive](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[isReference](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[isType](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[Int32](Primitives#Int32) | 32-bit integer (int).
[Int64](Primitives#Int64) | 64-bit integer (long long int).
[[local]] | Declares local variables.
[Logical](Primitives#Logical) | `true` or `false` (boolean).
[loop/loop(n)/endLoop](loop)  | Simple loop structure for infinite loops and fixed count loops.
[METHODS](Methods#METHODS) | Begins a [class](Classes#Methods) section containing object methods.
[module](Modules#module)      | Sets the module (namespace) that any following program elements will belong to.
[NATIVE](Native-Code#NATIVE)  | Begins a native code [class](Classes#NATIVE) section.
[native](Native-Code#nativeC)| Specifies a native property belonging to a class.
[nativeHeader](Native-Code#nativeHeader) | Arbitrary code written to the generated `.h` file.
[nativeCode](Native-Code#nativeCode)     | Arbitrary code written to the generated `.c` file.
[necessary](contingent) | Conditional control change for the enclosing `contingent`.
[null](Objects-and-References#Literal-Null) | A null object reference.
[[Operator Methods]] | Methods that allow math operators (`+`, `-`, etc.) to be used with objects and compounds.
[[Optional Types]] | Any type name ending with `?` is an optional type.
[[Primitives]] | Built-in pass-by-value variable types: Logical, Byte, Character, Int32, Int64, Real32, Real64.
[[print]]      | Print one or more expressions to the standard output.
[[println]]    | Print zero or more expressions to the standard output followed by a newline.
[[PROPERTIES]] | A [class](Classes#Properties) section that declares object properties (instance variables/member variables).
[Real32](Primitives#Real32) | 32-bit real number (float).
[Real64](Primitives#Real64) | 64-bit real number (double).
[return](Routines)  | Terminates execution of the current method or routine, optionally returning a value.
[roguec](RogueC)    | The Rogue compiler.
[routine](Routines) | A global-scope/module-scope procedure (AKA function).
[satisfied](contingent) | A `contingent` clause executed when a contingent has a `sufficient` condition or if all contingent statements execute with all `necessary` conditions evaluating to `true`.
[singleton](Classes#Singletons) | Allows the type name to be used as a reference to a singleton object of that type.
[STATES](State-Machine-Syntax) | Begins a class section of state machine syntax.
[[String]]     | Built-in variable type for storing text.
[sufficient](contingent) | Conditional control change for the enclosing `contingent`.
[[temporarily]]          | Temporarily reassigns an existing value within the scope of this control structure.
ThisType | A special type name that resolves to the current type context.
[[throw]]      | Throws an exception that can be handled with a `try/catch` further up the call stack.
[try/catch](Try-Catch) | Exception handling.
[unsatisfied](contingent) | A `contingent` clause executed when a `necessary` `contingent` condition is false.
[[use]]        | Allows structured access to arbitrary resources.
[uses](Modules#uses) | Includes the specified module file and adds its namespace to the current module.
[which{a:x\|\|y}](which#Inline-Which) | The *inline which* is analogous to C's *decision operator* (AKA ternary operator).
[which/case/others/endWhich](which) | Selection control structure analogous to `switch`.
[whichIs/case/others/endWhichIs](which#whichIs) | Similar to `which` but uses `is` instead of `==` to test.
[while/endWhile](while) | Standard conditional loop.
